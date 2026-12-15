# Shipping iOS from GitHub to TestFlight with Xcode Cloud

**What this is.** A complete, opinionated pattern for shipping iOS apps from a GitHub repository to
internal TestFlight with Xcode Cloud, with no Mac of your own in the loop. Merging to `main` builds
nothing. A build happens only when someone (a person or a coding agent) asks for one, and the ask is
a single `git push` of a tiny "build request" commit to a dedicated branch. Two lanes share that
mechanism: a **verify** lane that proves `main` archives cleanly and uploads nothing, and a **ship**
lane that archives and uploads to internal TestFlight. A post-clone guard makes sure only `main`'s
exact code is ever built, and the pass/fail result comes back to GitHub, so whoever asked can read
it with the GitHub API instead of signing in to App Store Connect.

**Why it's shaped this way.** The whole loop (code, review, merge, build, ship) runs from a browser
or a cloud coding agent. The agent can push to GitHub and read the GitHub API; it holds no Apple
credentials, no signing material and no Mac. Every Apple-side secret lives in Apple's own service,
and the only lever a pusher has is "build `main` now". That keeps the blast radius small enough to
hand the lever to an agent.

**Supersedes** the earlier [GitHub Actions + fastlane Match flow](./github-to-testflight-fastlane.md),
kept as history. [What changed](#what-changed-from-the-github-actions--fastlane-flow) summarizes the
differences.

**Last verified in December 2026** against Xcode 27.2 on Xcode Cloud, with two apps in two
repositories shipping this way. Apple renames buttons; the shape of the pattern doesn't move.

---

## Table of contents

**Part 1 — The pattern**

1. [What changed from the GitHub Actions + fastlane flow](#what-changed-from-the-github-actions--fastlane-flow)
2. [When this pattern fits (and when it doesn't)](#when-this-pattern-fits-and-when-it-doesnt)
3. [Architecture](#architecture)
4. [The rules the pattern enforces](#the-rules-the-pattern-enforces)

**Part 2 — One-time setup**

5. [Prerequisites](#prerequisites)
6. [Connect the repository to Xcode Cloud](#connect-the-repository-to-xcode-cloud)
7. [Signing and Xcode project settings](#signing-and-xcode-project-settings)
8. [The two workflows](#the-two-workflows)
9. [Choosing branch prefixes](#choosing-branch-prefixes)

**Part 3 — The repository files**

10. [`ci_scripts/ci_post_clone.sh` — the guard](#ci_scriptsci_post_clonesh--the-guard)
11. [`ci_scripts/build-request.txt` — the request file](#ci_scriptsbuild-requesttxt--the-request-file)
12. [`scripts/ship.sh` — the trigger](#scriptsshipsh--the-trigger)

**Part 4 — Running it**

13. [Asking for a build](#asking-for-a-build)
14. [Reading the result from GitHub](#reading-the-result-from-github)
15. [When a build fails](#when-a-build-fails)

**Part 5 — Limits and gotchas**

16. [Gotchas — real errors you will hit, with fixes](#gotchas--real-errors-you-will-hit-with-fixes)
17. [Limits of the design](#limits-of-the-design)
18. [Cost](#cost)

**Appendix**

19. [Multi-app pattern](#multi-app-pattern)
20. [Extension points](#extension-points)
21. [References](#references)

---

# Part 1 — The pattern

## What changed from the GitHub Actions + fastlane flow

| | Old flow (GitHub Actions + fastlane) | This flow (Xcode Cloud) |
|---|---|---|
| Build machine | GitHub-hosted macOS runner, optionally a self-hosted Mac with a fallback chooser | Apple's Xcode Cloud machines; no runner of your own |
| Signing | Manual signing, fastlane Match, a second private repo of encrypted certificates, a deploy key, a Match password | Automatic, cloud-managed signing; no certificates or profiles leave Apple |
| Apple credentials in GitHub | App Store Connect API key, issuer ID and `.p8` as Actions secrets | None |
| What starts a build | Every push to `main` | An explicit build request pushed to a dedicated branch; merges build nothing |
| Build number | fastlane reads the latest TestFlight number and adds one | Xcode Cloud's own counter |
| Workflow definition | `.github/workflows/*.yml` in the repo | Two workflows in App Store Connect, plus `ci_scripts/` in the repo |
| Result | GitHub Actions run | Xcode Cloud check run and commit status on the request commit |
| Tooling to keep current | Ruby, Bundler, fastlane, pinned action SHAs, runner image, Xcode pin | The Xcode version selected in each workflow |

Why move: the old flow worked, but almost all of its moving parts existed to get Apple credentials
safely onto a machine Apple doesn't run. Xcode Cloud already holds them. Deleting the certs repo,
the Match password, the API key secrets, the runner and the Ruby toolchain removed most of what could
break or leak. Building only on request, instead of on every merge, also stopped spending TestFlight
uploads and build minutes on commits nobody was going to install.

What carried over unchanged: the [Xcode project settings](#signing-and-xcode-project-settings) that
App Store Connect validates on upload, and the habit of reading results from the GitHub API.

---

## When this pattern fits (and when it doesn't)

**Fits:**
- Solo developer or small team shipping to **internal** TestFlight
- Cloud-first development (a cloud coding agent, Codespaces, the GitHub web UI): nobody needs a Mac
  to ship
- Coding agents that can push branches and call the GitHub API but should never hold Apple
  credentials
- You want builds to be deliberate ("ship `main` now") rather than a side effect of every merge
- Apple's included Xcode Cloud hours cover your build volume (see [Cost](#cost))

**Fits less well:**
- External TestFlight or App Store submission on every build: Apple requires a clean build for
  external distribution, and Beta App Review adds a human step. The pattern extends to it, but the
  defaults here are tuned for internal builds.
- Heavy test suites you want run on every pull request: add a separate PR workflow (see
  [Extension points](#extension-points)) rather than bolting tests onto the ship lane.
- Build steps that need `sudo`, a GPU, a private network or long-lived caches you control: Xcode
  Cloud scripts can't get administrator rights, and the machine is temporary.
- Several apps in one repository: possible, but the guard and request file below assume one app per
  repository. See the [multi-app pattern](#multi-app-pattern).

---

## Architecture

```mermaid
flowchart LR
    dev[Coding agent or developer]
    builder[Build session<br/>runs scripts/ship.sh]
    main[GitHub: main<br/>merged, reviewed code]
    branch[GitHub: xc-verify-* or xc-ship-*<br/>main + one request commit]
    xcc[Xcode Cloud<br/>workflow for that prefix]
    guard[ci_post_clone.sh<br/>guard: tree must equal main]
    tf[TestFlight<br/>internal testers]
    gh[GitHub check run<br/>+ commit status]

    dev -- PR, review, merge --> main
    builder -- merge main, commit request, push --> branch
    branch -- branch-prefix start condition --> xcc
    xcc --> guard
    guard -- pass --> xcc
    xcc -- ship lane only --> tf
    xcc -- pass / fail --> gh
    builder -. reads .-> gh

    classDef repo fill:#e6f2ff,stroke:#0066cc
    classDef apple fill:#fff3e0,stroke:#cc7a00
    class main,branch,gh repo
    class xcc,guard,tf apple
```

Key properties:

- **Nothing on the GitHub side holds an Apple secret.** Xcode Cloud reads the repository through
  its GitHub app; signing, upload and distribution all happen inside Apple's service.
- **The only thing a pusher can do is "build `main` now".** A build branch may differ from `main` in
  exactly one file, the request file, and the guard fails any build where that isn't true.
- **Merges are cheap; builds are deliberate.** Merging to `main` starts nothing. Each build is one
  request commit, so every build is attributable to an ask, a time and an exact `main` commit.
- **Results come back where the asker already is.** Xcode Cloud posts a check run and a commit
  status on the request commit, readable with `gh api` and no App Store Connect sign-in.

---

## The rules the pattern enforces

These are the invariants; everything in Parts 2–4 exists to make them true.

1. **Only `main` ships.** Code reaches a build only after it merges to `main` through your normal
   review. A build branch is `main` plus a request file and nothing else.
2. **Merges don't build.** No workflow starts on `main` changes. Builds start only on pushes to
   branches with a build prefix.
3. **One prefix per lane.** Pushes to `xc-verify-*` start the Verify workflow (archive only, no
   upload); pushes to `xc-ship-*` start the Ship workflow (archive and upload to internal
   TestFlight).
4. **Every request is a new commit.** The trigger script rewrites the request file each time, so
   every ask is a real push that Xcode Cloud sees, even when `main` hasn't moved.
5. **Only dedicated build sessions use the build prefixes.** Coding sessions and feature branches
   never do, so a routine push can never start a build by accident.
6. **The trigger never waits.** It pushes and returns. The result is read later from GitHub.
7. **Fix forward.** A failed build is fixed by a normal PR to `main`, then a new request.

---

# Part 2 — One-time setup

## Prerequisites

1. **Apple Developer Program membership.** It includes a monthly allowance of Xcode Cloud compute
   hours (see [Cost](#cost)).
2. **An app record in App Store Connect** for each bundle ID. Xcode Cloud won't create it for you
   (see [Gotchas](#gotchas--real-errors-you-will-hit-with-fixes)).
3. **The app's repository on GitHub**, with `main` as the default branch and branch protection that
   requires a pull request to change `main`. Nothing else here needs special GitHub settings.
4. **A Mac with Xcode, once.** Apple requires the first Xcode Cloud setup for a project to happen in
   Xcode. After the first build you manage everything in App Store Connect from any browser.
5. **An internal tester group** in TestFlight with the Apple IDs that should receive builds. If the
   Apple ID on your phone isn't the one that owns the developer account, invite it to the team and
   add it to the group.
6. **`gh`** (the GitHub CLI) wherever you'll read results, or any other way to call the GitHub REST
   API.

---

## Connect the repository to Xcode Cloud

1. Open the project in Xcode and start Xcode Cloud setup (**Integrate → Create Workflow**, or the
   Cloud tab of the Report navigator). Pick the app's product and scheme.
2. When Xcode asks for source control access, **grant access to the GitHub repository**. This
   installs Apple's Xcode Cloud GitHub app on your account or organization. Scope it to the
   repositories you're building; it is also the app that later posts results back to GitHub.
3. Let Xcode create its suggested first workflow and start one build so the product exists in
   App Store Connect. You'll replace that workflow next.
4. From here on, edit workflows in **App Store Connect → your app → Xcode Cloud → Manage
   Workflows**. No Mac needed.

If your project depends on other private repositories (Swift packages, submodules), Xcode Cloud asks
you to grant access to each one, during setup or when a build first fails to fetch it. Grant it the
same way, through the Xcode Cloud GitHub app.

---

## Signing and Xcode project settings

**Signing: let Xcode Cloud do it.** Use automatic signing for the Release configuration
(`CODE_SIGN_STYLE = Automatic`, your `DEVELOPMENT_TEAM` set). Xcode Cloud uses cloud-managed
certificates and creates the App Store provisioning profile itself during the archive's export. You
keep no certificates, no `.p8` and no profiles anywhere. When you add a new signable target (a
widget, an extension), register its App ID and capabilities in the developer portal; the next build
creates its profile.

If you're migrating from manual signing with fastlane Match, switch Release to automatic signing and
remove `PROVISIONING_PROFILE_SPECIFIER`. You can leave the old certificates repository alone until
you're sure you won't go back.

**Settings App Store Connect validates on upload** (these carried over from the old flow unchanged,
because they're about the upload, not the build machine):

- `GENERATE_INFOPLIST_FILE = YES`, so the build settings below become `Info.plist` keys.
- `INFOPLIST_KEY_CFBundleIconName = AppIcon` — without it the upload is rejected (error 90713).
- An `AppIcon` set in the asset catalog with a 1024×1024 PNG — without it, error 90022.
- `INFOPLIST_KEY_ITSAppUsesNonExemptEncryption = NO` if the app only uses exempt encryption such as
  HTTPS through `URLSession`. It answers the export-compliance question in the build, so builds don't
  sit in TestFlight marked "Missing Compliance". Set `YES` only if you implement your own encryption.
- `INFOPLIST_KEY_UILaunchScreen_Generation = YES` unless you ship a launch storyboard.
- `IPHONEOS_DEPLOYMENT_TARGET` and `TARGETED_DEVICE_FAMILY` set to what you actually support.

**Swift macros.** If any dependency uses Swift macros, a headless build stops at Xcode's "Trust &
Enable" prompt. On Xcode Cloud, skip macro fingerprint validation in the post-clone script (shown in
[the guard script](#ci_scriptsci_post_clonesh--the-guard)). Only do this for macro packages you've
reviewed and pinned.

---

## The two workflows

Create two workflows per app in App Store Connect. Names matter: they appear in the GitHub check
names you'll read results from. This guide uses **Verify** and **Ship**; any names work if you use
them consistently.

| Setting | Verify | Ship |
|---|---|---|
| **Purpose** | Prove `main` archives and signs; upload nothing | Archive, sign and upload to internal TestFlight |
| **Environment → Xcode / macOS** | Pin a specific released Xcode version, not "Latest Release" | Same pin as Verify |
| **Environment → Clean** | Off | Off (turn on only if you add external distribution, which requires it) |
| **Environment variables** | Any your build needs, e.g. `GIT_LFS_SKIP_SMUDGE=1` (see gotchas) | Same as Verify |
| **Start condition: Branch Changes** | Custom branches → *Branches beginning with* `xc-verify-` | Custom branches → *Branches beginning with* `xc-ship-` |
| **Files and Folders** | Any file (no custom condition) | Any file (no custom condition) |
| **Auto-cancel Builds** | On: a newer verify request supersedes an older one | Your choice: on means a second ship request cancels an in-flight one; off means both upload |
| **Start condition: Manual Start** | Optional; if added, limit it to `main` | Limit it to the `main` branch only |
| **Actions** | Archive — iOS (your scheme) | Archive — iOS (your scheme) |
| **Archive → Distribution preparation** | None (or TestFlight and App Store; it doesn't upload without a post-action) | TestFlight (Internal Testing Only), or TestFlight and App Store |
| **Post-actions** | None | TestFlight Internal Testing → your internal group |

Notes on the choices:

- **No `main` branch condition anywhere.** That's what makes "merges don't build" true. If Xcode's
  suggested workflow had *Branch Changes → main*, delete that condition.
- **Pin the Xcode version.** "Latest Release" moves on Apple's schedule, not yours. Bump the pin
  deliberately, run Verify, then ship. Apple occasionally retires images and asks you to update
  workflows; do it in both at once.
- **Limit Manual Start to `main`.** Out of the box a manual start can build any branch, which skips
  every rule above. Restricted to `main`, the App Store Connect *Start Build* button becomes a safe
  human fallback that builds exactly `main` (the guard passes trivially, since `main` equals `main`).
- **Why no Test action.** This pattern treats the ship lane as packaging, not verification: tests
  run before merge, wherever you run them. Every action you add costs compute hours on every
  request. If you want tests in Xcode Cloud, put them in Verify or in a separate PR workflow (see
  [Extension points](#extension-points)), not in Ship.
- **Build numbers are Xcode Cloud's.** Xcode Cloud sets `CFBundleVersion` from its own per-product
  counter. Remove any script or fastlane step that increments the build number. Verify builds draw
  from the same counter, so TestFlight build numbers will skip the numbers verify builds used.

---

## Choosing branch prefixes

Xcode Cloud matches *Branches beginning with* against the whole branch name, so the prefix you
type in App Store Connect must be the full start of the branch name.

- **Plain setup:** `xc-verify-` and `xc-ship-`, with the app name after it: `xc-ship-<app>`,
  `xc-verify-<app>`. A per-request suffix is fine too (`xc-ship-<app>-<id>`).
- **Agent harnesses with a fixed branch namespace:** some cloud coding agents can only push branches
  under a fixed prefix (for example `claude/`). Nest the build prefix under it and type the nested
  prefix in App Store Connect: `claude/xc-verify-`, `claude/xc-ship-`.
- **Keep the build prefixes unique.** No feature branch, bot or tool should ever create a branch that
  starts with them. The trigger script refuses to run anywhere else, and the guard catches the rest.

**Why branches and not tags?** Tag Changes is a valid start condition, but branches work better
here: a request commit lives on a branch you can push again for the next request, every push is a
new commit (so nothing is ever "already built"), and some cloud agent environments refuse tag pushes
entirely.

---

# Part 3 — The repository files

Three files make the pattern: a guard Xcode Cloud runs, a request file the trigger rewrites, and the
trigger itself. All three are generic; replace the placeholders and they work as written.

```
<repo>/
├── <App>.xcodeproj
├── ci_scripts/                 ← next to the .xcodeproj or .xcworkspace
│   ├── ci_post_clone.sh        ← the guard (must be executable)
│   └── build-request.txt       ← rewritten by every request
└── scripts/
    └── ship.sh                 ← the trigger
```

## `ci_scripts/ci_post_clone.sh` — the guard

Xcode Cloud runs `ci_post_clone.sh` from the `ci_scripts` directory after it clones the repository
and before it resolves Swift packages. It must sit in a `ci_scripts` directory next to your
`.xcodeproj` or `.xcworkspace`, be committed executable (`chmod +x`), and start with a shebang;
otherwise Xcode Cloud runs it with `zsh`, which can fail in odd ways.

The guard is step 3. Steps 1 and 2 are optional fixes for problems many projects hit; delete them if
you don't need them.

```sh
#!/bin/sh
# Xcode Cloud runs this after cloning, before Swift package resolution.
# Lives at <repo>/ci_scripts/, next to <App>.xcodeproj. Must be committed executable (chmod +x).
set -eu

# 1. (Optional) Swift macros: skip the "Trust & Enable" fingerprint check that would stop a
#    headless build. Only for macro packages you've reviewed and pinned.
defaults write com.apple.dt.Xcode IDESkipMacroFingerprintValidation -bool YES

# 2. (Optional) Dependencies that reference Git LFS objects you can't fetch: skip LFS smudging.
#    An exported variable doesn't survive past this script, so set it in git's global config.
#    Also set GIT_LFS_SKIP_SMUDGE=1 in each workflow's Environment section as a second guard.
git config --global filter.lfs.smudge "git-lfs smudge --skip -- %f"
git config --global filter.lfs.process "git-lfs filter-process --skip"
git config --global filter.lfs.required false

# 3. Build only main's exact code. A build starts on any push to an xc-verify- or xc-ship- branch,
#    so a stray push could otherwise build, or ship to TestFlight, code that isn't on main.
#    Fail unless this commit matches origin/main in every file but ci_scripts/build-request.txt,
#    and fail closed if main can't be read.
cd "${CI_PRIMARY_REPOSITORY_PATH:-$(dirname "$0")/..}"
if ! git fetch --quiet --no-tags origin main; then
  echo "ci_post_clone: GUARD FAIL: could not fetch origin/main; failing closed" >&2
  exit 1
fi
if ! git diff --quiet FETCH_HEAD HEAD -- . ':(exclude)ci_scripts/build-request.txt'; then
  echo "ci_post_clone: GUARD FAIL: ${CI_BRANCH:-this build} at $(git rev-parse --short HEAD) differs from main ($(git rev-parse --short FETCH_HEAD)) outside its build request. Only main's exact code may build. If main moved after the request, request again." >&2
  exit 1
fi
echo "ci_post_clone: guard pass: ${CI_BRANCH:-HEAD} at $(git rev-parse --short HEAD) matches main ($(git rev-parse --short FETCH_HEAD)) outside its build request"
```

How the guard works:

- `CI_PRIMARY_REPOSITORY_PATH` is where Xcode Cloud cloned the repository. The clone keeps an
  `origin` remote that can fetch other branches of the same repository, so the script can read
  `main` directly.
- It compares **trees, not commits.** The build branch's history contains request commits that
  `main` doesn't, so the commit IDs never match. What must match is every file except the request
  file.
- It **fails closed.** If `main` can't be fetched, nothing builds.
- A nonzero exit fails the whole build, before any compile time is spent.

Put any other pre-build work (installing a tool, building a native library) *after* the guard, so
it only ever runs for `main`'s code.

## `ci_scripts/build-request.txt` — the request file

A plain text file that exists only to change. The trigger rewrites it on every request, which makes
every request a new commit and records what was asked for:

```
# scripts/ship.sh rewrites this file for each build request on an xc-verify- or xc-ship-
# branch, so every run pushes a new commit. Never edit it by hand.
mode: ship
requested: 20261215T160000Z
branch: xc-ship-<app>
main: <full 40-character sha of main>
```

Commit it on `main` once with placeholder values (`mode: none`, `main: none`). It is the one file
a build branch may hold that differs from `main`, which is why the guard excludes it.

## `scripts/ship.sh` — the trigger

The trigger runs on a build branch, brings that branch to `origin/main`, rewrites the request file,
commits it as `<mode> <UTC timestamp> main=<sha>`, pushes, and returns. The push starts the workflow.
It refuses to run on any branch that doesn't carry the right prefix for the mode.

```bash
#!/usr/bin/env bash
# ship.sh — ask Xcode Cloud to build main.
#   scripts/ship.sh             ship: archive and upload to internal TestFlight (run on xc-ship-<app>)
#   scripts/ship.sh --verify    verify: archive only, no upload (run on xc-verify-<app>)
#   scripts/ship.sh --dry-run   say what would happen; change and push nothing
# Pushes a new request commit and returns without waiting. Read the result from GitHub.
set -uo pipefail

PREFIX="${SHIP_BRANCH_PREFIX:-}"     # e.g. "claude/" if your agent can only push under a namespace
REQUEST=ci_scripts/build-request.txt

cd "$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)" || exit 2

mode=ship; dry=0
for arg in "$@"; do
  case "$arg" in
    --verify) mode=verify ;;
    --dry-run) dry=1 ;;
    -h|--help) sed -n '2,7p' "$0"; exit 0 ;;
    *) echo "ship: unknown argument: $arg" >&2; exit 2 ;;
  esac
done

branch="$(git symbolic-ref --quiet --short HEAD)" || { echo "ship: not on a branch" >&2; exit 2; }
case "$branch" in
  "${PREFIX}xc-$mode-"?*) ;;
  *) echo "ship: a $mode build runs only from a ${PREFIX}xc-$mode-<app> branch; this is $branch" >&2; exit 2 ;;
esac

git fetch --quiet --no-tags origin "+refs/heads/main:refs/remotes/origin/main" \
  || { echo "ship: fetch failed" >&2; exit 2; }
git fetch --quiet --no-tags origin "+refs/heads/$branch:refs/remotes/origin/$branch" 2>/dev/null || true

target="$(git rev-parse origin/main)"
stamp="$(date -u +%Y%m%dT%H%M%SZ)"
msg="$mode $stamp main=$target"

if [ "$dry" = 1 ]; then
  echo "dry run: would bring $branch to main ${target:0:12}, commit \"$msg\" and push $branch"
  exit 0
fi

# A build branch holds main plus its request, nothing else.
git diff --quiet HEAD -- && git diff --cached --quiet \
  || { echo "ship: $branch has uncommitted changes" >&2; exit 2; }
if git rev-parse --verify --quiet "refs/remotes/origin/$branch" >/dev/null; then
  git merge --quiet --ff-only "refs/remotes/origin/$branch" \
    || { echo "ship: local $branch has diverged from origin/$branch; reset it to origin/$branch" >&2; exit 2; }
fi
git merge --quiet --no-edit origin/main \
  || { git merge --abort >/dev/null 2>&1; echo "ship: could not merge origin/main" >&2; exit 2; }
git diff --quiet origin/main HEAD -- . ":(exclude)$REQUEST" \
  || { echo "ship: $branch differs from main outside $REQUEST" >&2; exit 2; }

cat > "$REQUEST" <<EOF
# scripts/ship.sh rewrites this file for each build request on an xc-verify- or xc-ship-
# branch, so every run pushes a new commit. Never edit it by hand.
mode: $mode
requested: $stamp
branch: $branch
main: $target
EOF
git add -- "$REQUEST" && git commit --quiet -m "$msg" -- "$REQUEST" \
  || { echo "ship: could not commit the request" >&2; exit 2; }

for attempt in 1 2 3 4; do
  if out="$(git push --quiet origin "HEAD:refs/heads/$branch" 2>&1)"; then
    echo "pushed $branch at $(git rev-parse --short HEAD): $msg"
    echo "Xcode Cloud starts the $mode workflow on this push. Read the result on that commit in GitHub."
    exit 0
  fi
  printf '%s\n' "$out" >&2
  case "$out" in *" 403"*|*denied*|*rejected*) break ;; esac   # a refusal, not a network blip
  [ "$attempt" -lt 4 ] && sleep $(( 2 ** attempt ))
done
echo "ship: could not push $branch" >&2
exit 2
```

Design notes:

- **Merging `main` into the branch, not resetting to it.** The branch keeps its history of request
  commits, so the push is always a fast-forward and needs no force push (which branch protection or
  an agent's sandbox may forbid anyway). The guard doesn't care about history, only the tree.
- **The tree check before committing** catches a branch that picked up anything besides requests,
  before it wastes a build.
- **It never waits.** A build takes as long as it takes; blocking an agent session on it buys
  nothing. Reading the result is a separate, cheap step.
- **It never skips.** Every run is a build. Run it only when a build is wanted.
- **Retries only network errors.** A `403`, "denied" or "rejected" is a permission or protection
  decision; retrying it is pointless and, in some agent sandboxes, looks like trying to route around
  a control.

---

# Part 4 — Running it

## Asking for a build

**From a coding agent.** Start a **separate** build session whose branch is the build branch
(`xc-verify-<app>` or `xc-ship-<app>`), and have it run `scripts/ship.sh --verify` or
`scripts/ship.sh`. Keep build sessions separate from coding sessions: a coding session never
checks out a build prefix, so nothing it pushes can start a build. Creating the session or the
branch starts nothing; only the push from `ship.sh` does.

**From a terminal.**

```bash
git fetch origin
git switch xc-ship-<app> 2>/dev/null || git switch -c xc-ship-<app> origin/main
scripts/ship.sh            # or: scripts/ship.sh --verify on xc-verify-<app>
```

**From App Store Connect.** Xcode Cloud → the Ship workflow → **Start Build** on `main`. Manual
start is limited to `main`, so this builds exactly `main` with no request file needed.

**A good habit:** verify first after anything that could break the archive (a new dependency, a
project-file change, an Xcode bump), then ship. Ship directly for routine changes. Bundle related
work into one ship rather than shipping every merge; TestFlight uploads and compute hours are both
finite.

## Reading the result from GitHub

Xcode Cloud reports each build back to GitHub on the commit it built, which is the request commit.
Two things appear there:

| What | Name | Where |
|---|---|---|
| **Check run** (one per action) | `<Product> \| <Workflow> \| <Action>`, e.g. `MyApp \| Ship \| Archive - iOS` | `GET /repos/{owner}/{repo}/commits/{sha}/check-runs`, from the app with slug `xcode-cloud` |
| **Commit status** (one per workflow) | `<Product> \| <Workflow>`, e.g. `MyApp \| Ship` | `GET /repos/{owner}/{repo}/commits/{sha}/status` |

```bash
SHA=$(git rev-parse origin/xc-ship-<app>)    # the request commit ship.sh pushed

# Per-action detail: status, conclusion, and the archive's error/warning counts
gh api "repos/<owner>/<repo>/commits/$SHA/check-runs" \
  --jq '.check_runs[] | select(.app.slug == "xcode-cloud")
        | [.name, .status, (.conclusion // "-"), .output.title] | @tsv'

# One line per workflow
gh api "repos/<owner>/<repo>/commits/$SHA/status" \
  --jq '.statuses[] | [.context, .state, .description] | @tsv'
```

What you get and what you don't:

- **Pass/fail, per workflow and per action**, plus the error and warning counts in the check run's
  summary. That's enough for "did the ship work?".
- **A link to the build in App Store Connect** (`details_url` on the check run, `target_url` on the
  status), for when you do want the full log.
- **No build number.** It isn't in either object. If you need it, it's in App Store Connect, or
  `CI_BUILD_NUMBER` inside the build's own scripts.
- **No "it reached TestFlight".** Processing after upload happens afterwards on Apple's side. A green
  ship check means the upload succeeded; the build appears in TestFlight once Apple finishes
  processing it.
- **The results sit on a commit no PR points at.** That's fine for the API. In the GitHub web UI,
  open the commit (or the branch's commit list) to see the checks.

To wait for a result in a script, poll the check-runs endpoint until every `xcode-cloud` run for
your workflow has `status: completed`, then fail if any `conclusion` isn't `success`. Filter by
`started_at` after the request's timestamp if the same commit could have older runs. Poll slowly
(a minute or more between calls); archives take a while.

Note that reading results needs GitHub API access. Some cloud agent environments allow `git push`
but not arbitrary GitHub API calls; in those, read the check on the commit page in a browser, or
have a session with API access read it.

## When a build fails

1. Read the failing check's summary and open its `details_url` for the log.
2. **Guard failure** (the log shows `GUARD FAIL`): either `main` moved after the request was pushed,
   or the branch picked up a change. Request again; `ship.sh` re-merges `main`.
3. **Build or upload failure:** fix it on a normal branch, merge to `main` through review, then
   request a new build. Never commit a fix to a build branch: the guard will fail it, by design.
4. **Upload rejected by App Store Connect:** see the gotchas; these are almost always project
   settings or a missing app record.

---

# Part 5 — Limits and gotchas

## Gotchas — real errors you will hit, with fixes

### 1. A merge to `main` during a build fails the guard

**Symptom:** A request that was fine when pushed fails in post-clone with `GUARD FAIL … differs from
main`.

**Cause:** The guard compares the build branch with `main` *as it is when the build runs*. If
something merged in between, they differ.

**Fix:** Request again. It's the cheap, intended outcome: the guard would rather fail than build a
`main` that no longer exists. Avoid it by not merging while a ship is in flight.

### 2. Creating a build branch or session doesn't start a build

**Symptom:** You created `xc-verify-<app>` (or an agent session on it) and nothing happened.

**Cause:** Xcode Cloud's Branch Changes condition fires on pushed commits. Creating a branch from an
existing commit, or opening a session, pushes nothing new.

**Fix:** Run `scripts/ship.sh`. The fresh request commit is what starts the build.

### 3. Manual start builds a branch the guard was meant to protect

**Symptom:** Someone pressed *Start Build* in App Store Connect on a feature branch and it built.

**Cause:** A Manual Start condition applies to whatever branches you configure it for, and a broad
setting lets anyone with App Store Connect access build any branch. The guard then fails the build,
since the branch differs from `main`, but only after Xcode Cloud has cloned and started it.

**Fix:** Restrict the Manual Start condition to the `main` branch in both workflows.

### 4. `[ci skip]` in a commit message skips the build

**Symptom:** A request pushed fine but no build appeared.

**Cause:** Xcode Cloud skips a push whose latest commit title or message contains `[ci skip]`.

**Fix:** The request commit's message is generated by `ship.sh` and never contains it. If you
customize the message, keep it that way.

### 5. The post-clone script doesn't run, or fails strangely

**Symptom:** The guard's log lines never appear, or the script fails on syntax that works in your
shell.

**Cause:** The script isn't executable in git, has no shebang, sits somewhere other than a
`ci_scripts` directory next to the project or workspace, or has a different name. Without a shebang
on an executable file, Xcode Cloud runs it with `zsh`.

**Fix:** `chmod +x ci_scripts/ci_post_clone.sh`, commit (git records the mode), keep `#!/bin/sh`
first. Helper scripts can live in `ci_scripts/` too; don't prefix them with `ci_`.

### 6. Package resolution fails on Git LFS objects

**Symptom:** Swift package resolution fails while checking out a dependency that references Git LFS
files you don't need.

**Cause:** Some upstream packages track large files in LFS that can't be fetched anonymously.

**Fix:** Skip LFS smudging globally in `ci_post_clone.sh` (an `export` in the script doesn't survive
into later steps) and set `GIT_LFS_SKIP_SMUDGE=1` in each workflow's environment as a second guard.

### 7. The archive stops on a Swift macro

**Symptom:** The archive fails with "Target must be enabled before it can be used" or hangs on macro
trust.

**Cause:** Swift macros need a one-time trust decision that a headless build can't make.

**Fix:** `defaults write com.apple.dt.Xcode IDESkipMacroFingerprintValidation -bool YES` in the
post-clone script, for macro packages you've reviewed and pinned.

### 8. Upload rejected: missing icon or `CFBundleIconName`

**Symptom:** The archive succeeds, the TestFlight post-action fails with error 90022 (no app icon)
or 90713 (missing `CFBundleIconName`).

**Fix:** See [Signing and Xcode project settings](#signing-and-xcode-project-settings): an
`AppIcon` set with a 1024×1024 PNG, and `INFOPLIST_KEY_CFBundleIconName = AppIcon`.

### 9. "Missing Compliance" on every build

**Fix:** `INFOPLIST_KEY_ITSAppUsesNonExemptEncryption = NO` if your encryption is exempt, so the
answer ships inside the build.

### 10. The first ship fails because the app record doesn't exist

**Fix:** Create the app in App Store Connect (**Apps → +**) with the exact bundle ID before the
first ship. Xcode Cloud setup alone doesn't create it.

### 11. The build is in TestFlight but not on your phone

**Cause:** The Apple ID on the phone isn't in the internal tester group, or isn't a member of the
team.

**Fix:** Invite that Apple ID to the team in **Users and Access**, accept the invite, then add it to
the internal group the Ship workflow's post-action distributes to.

### 12. A workflow stops building after an Xcode Cloud image update

**Cause:** Apple retires older Xcode and macOS images and asks you to move workflows to a supported
version.

**Fix:** Update the Xcode pin in both workflows together, request a verify build, then ship.

---

## Limits of the design

- **The guard catches accidents, not intent.** It runs from the branch being built, so someone who
  can push a build branch can also push an edited guard. It stops stray pushes and forgotten feature
  branches, which is what it's for. The real control is who can push to the repository and merge to
  `main`.
- **No tests at ship.** The workflows archive; they don't test. If tests matter to a build, they
  have to have passed before merge.
- **One request, one build.** There's no queueing logic of your own. With Auto-cancel on, a newer
  request for the same workflow cancels an older one still running.
- **Results need the GitHub API.** A pusher that can't call it has to read the commit page instead.
- **No build number in GitHub.** Correlating a TestFlight build number with a commit means opening
  App Store Connect (or adding a post-xcodebuild script that reports it somewhere you can read).
- **TestFlight upload limits.** Apple limits how many builds you can upload per app per day and
  doesn't publish a clear number. Bundle work into fewer ships; use Verify for "does it build?".

---

## Cost

- **Xcode Cloud:** Apple Developer Program membership includes 25 compute hours per month. Apple
  sells larger monthly plans (100, 250, 1,000 and 10,000 hours), and unused hours don't roll over.
  Only an archive per request runs in this pattern, so the included hours go a long way; adding a
  Test action to every request is what eats them.
- **GitHub:** nothing. No Actions minutes, no runners, no secrets.
- **Your Mac:** nothing after the one-time setup.

---

# Appendix

## Multi-app pattern

- **One repository per app** is the simplest: each repository gets its own Verify and Ship
  workflows, its own `ci_scripts/`, and its own `ship.sh`. Use the app name in the branch
  (`xc-ship-<app>`) so a glance at the branch tells you which app it is, even though each
  repository's workflows only see their own branches.
- **One build session per app.** A build session builds one app; start another for the other.
- **Several apps in one repository:** Xcode Cloud allows only one `ci_scripts` directory per
  repository, and each app is a separate Xcode Cloud product with its own workflows. Give each app
  its own prefixes (`xc-ship-<app>-`) and its own request file (`ci_scripts/build-request-<app>.txt`),
  have `ship.sh` take the app name, and have the guard exclude only that app's request file
  (`CI_PRODUCT` or `CI_WORKFLOW` tells the script which app is building).

## Extension points

- **Tests in the cloud.** Add a Test action to Verify, or a separate workflow on *Pull Request
  Changes* targeting `main`, so PRs get an Xcode Cloud check. Keep Ship as packaging only.
- **Notifications.** Add a Slack post-action, or email notifications, to the Ship workflow if you
  want a push when a build lands.
- **Report the build number.** A `ci_post_xcodebuild.sh` can post `CI_BUILD_NUMBER`, `CI_COMMIT` and
  `CI_XCODEBUILD_EXIT_CODE` somewhere you can read (it runs even when `xcodebuild` fails). Use a
  workflow environment variable marked **Secret** for any token it needs.
- **Start builds from the API instead of a push.** The App Store Connect API can start workflow
  runs directly. That avoids the request branch, but puts an App Store Connect API key wherever the
  trigger runs, which is exactly what this pattern keeps out of agent sessions.
- **External TestFlight.** Add an External Testing post-action to a separate workflow with Clean
  enabled; external distribution requires a clean build and goes through Beta App Review.

## References

- Apple, [Xcode Cloud workflow reference](https://developer.apple.com/documentation/xcode/xcode-cloud-workflow-reference)
  — environment, Clean, Auto-cancel Builds, actions and post-actions.
- Apple, [Configuring start conditions](https://developer.apple.com/documentation/xcode/configuring-start-conditions)
  — Branch Changes with *Branches beginning with*, Manual Start, Files and Folders, `[ci skip]`.
- Apple, [Writing custom build scripts](https://developer.apple.com/documentation/xcode/writing-custom-build-scripts)
  — `ci_scripts` location, script names, shebang and `zsh`, no `sudo`.
- Apple, [Environment variable reference](https://developer.apple.com/documentation/xcode/environment-variable-reference)
  — `CI_PRIMARY_REPOSITORY_PATH`, `CI_BRANCH`, `CI_BUILD_NUMBER`, `CI_WORKFLOW` and the rest.
- Apple, [Get started with Xcode Cloud](https://developer.apple.com/xcode-cloud/get-started/) —
  included compute hours and plans.
- GitHub, REST API: [check runs](https://docs.github.com/en/rest/checks/runs) and
  [commit statuses](https://docs.github.com/en/rest/commits/statuses).
- [The earlier GitHub Actions + fastlane flow](./github-to-testflight-fastlane.md) — history, and
  still the reference for fastlane Match if you need manual signing.
