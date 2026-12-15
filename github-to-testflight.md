# Shipping iOS from GitHub to TestFlight with Xcode Cloud

**What this is.** A complete, opinionated pattern for shipping iOS apps from a GitHub repository to
internal TestFlight with Xcode Cloud, with no Mac of your own in the loop. Merging to `main` builds
nothing. A build happens only when someone (a person or a coding agent) asks for one, and the ask is
a single `git push` of a tiny "build request" commit to a dedicated branch. Two lanes share that
mechanism: a **verify** lane that archives `main` and uploads nothing, and a **ship** lane that
archives and uploads to internal TestFlight. The pass/fail result comes back to GitHub, so whoever
asked can read it with the GitHub API instead of signing in to App Store Connect.

**Why it's shaped this way.** The whole loop (code, review, merge, build, ship) runs from a browser
or a cloud coding agent. The agent can push to GitHub and read the GitHub API; it holds no Apple
credentials, no signing material and no Mac. Every Apple-side secret lives in Apple's own service. A
build branch should differ from `main` only in the request file, and a guard fails any build where it
doesn't. The guard stops accidents; who may push build branches is the real control.

**Supersedes** the earlier [GitHub Actions + fastlane Match flow](./github-to-testflight-fastlane.md),
kept as history. [Migrating from fastlane](#migrating-from-the-github-actions--fastlane-flow) covers
the differences.

**Last verified in December 2026** against Xcode 27.2 on Xcode Cloud: about 25 builds over three
weeks, three failures, all of them compile errors. Apple renames buttons; the shape of the pattern
doesn't move.

## The pattern in five steps

1. Two Xcode Cloud workflows start on branch prefixes: `xc-verify-*` archives, `xc-ship-*` archives
   and uploads to internal TestFlight. Nothing starts on `main`.
2. A post-clone script fails any build whose files differ from `main` outside one request file.
3. To ask for a build, a script on a build branch merges `main`, rewrites the request file, commits
   and pushes. The push starts the build; the script returns at once.
4. Xcode Cloud posts a check run and a commit status on that request commit.
5. Read pass or fail from GitHub and stop. A failure is fixed by a normal PR to `main` and a new
   request.

---

## Table of contents

**Part 1 — The pattern**

1. [When this pattern fits (and when it doesn't)](#when-this-pattern-fits-and-when-it-doesnt)
2. [Architecture and rules](#architecture-and-rules)

**Part 2 — One-time setup**

3. [Prerequisites](#prerequisites)
4. [Connect the repository to Xcode Cloud](#connect-the-repository-to-xcode-cloud)
5. [Signing and Xcode project settings](#signing-and-xcode-project-settings)
6. [The two workflows](#the-two-workflows)

**Part 3 — The repository files**

7. [`ci_scripts/ci_post_clone.sh` — the guard](#ci_scriptsci_post_clonesh--the-guard)
8. [`ci_scripts/build-request.txt` — the request file](#ci_scriptsbuild-requesttxt--the-request-file)
9. [`scripts/ship.sh` — the trigger](#scriptsshipsh--the-trigger)

**Part 4 — Running it**

10. [Asking for a build](#asking-for-a-build)
11. [Reading the result from GitHub](#reading-the-result-from-github)
12. [When a build fails](#when-a-build-fails)

**Part 5 — What running it taught us**

13. [Lessons from the first 25 builds](#lessons-from-the-first-25-builds)
14. [Failure catalogue](#failure-catalogue)
15. [Limits of the design](#limits-of-the-design)
16. [Cost](#cost)

**Appendix**

17. [Migrating from the GitHub Actions + fastlane flow](#migrating-from-the-github-actions--fastlane-flow)
18. [Several apps, and vendored packages](#several-apps-and-vendored-packages)
19. [Extension points](#extension-points)
20. [References](#references)

---

# Part 1 — The pattern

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
- Teams that want every pull request compiled for Apple platforms before merge: add a PR workflow
  (see [Extension points](#extension-points)). Without one, the archive is your first Apple compiler,
  and [that has a cost](#lessons-from-the-first-25-builds).
- Build steps that need `sudo`, a GPU, a private network or long-lived caches you control: Xcode
  Cloud scripts can't get administrator rights, and the machine is temporary.

---

## Architecture and rules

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

These are the rules; everything in Parts 2–4 exists to make them true.

1. **Nothing on the GitHub side holds an Apple secret.** Xcode Cloud reads the repository through
   its GitHub app; signing, upload and distribution all happen inside Apple's service.
2. **Only `main` ships.** Code reaches a build only after it merges to `main` through your normal
   review. A build branch is `main` plus a request file and nothing else, and the guard fails any
   build where that isn't true.
3. **Merges don't build.** No workflow starts on `main` changes. Builds start only on pushes to
   branches with a build prefix.
4. **One prefix per lane.** Pushes to `xc-verify-*` start the Verify workflow (archive only, no
   upload); pushes to `xc-ship-*` start the Ship workflow (archive and upload to internal
   TestFlight).
5. **Every request is a new commit.** The trigger rewrites the request file each time, so every ask
   is a real push that Xcode Cloud sees, even when `main` hasn't moved, and every build is
   attributable to an ask, a time and an exact `main` commit.
6. **Only dedicated build sessions use the build prefixes.** Coding sessions and feature branches
   never do, so a routine push can never start a build by accident.
7. **The trigger never waits.** It pushes and returns. The result is read later from GitHub, where
   the asker already is.
8. **Fix forward.** A failed build is fixed by a normal PR to `main`, then a new request.

---

# Part 2 — One-time setup

## Prerequisites

1. **Apple Developer Program membership.** It includes a monthly allowance of Xcode Cloud compute
   hours (see [Cost](#cost)).
2. **An app record in App Store Connect** for each bundle ID. Create it before the first ship
   (**Apps → +**, exact bundle ID).
3. **The app's repository on GitHub**, with `main` as the default branch and branch protection that
   requires a pull request to change `main`. Consider a ruleset that limits who can create or push
   branches under the build prefixes; that, not the guard, is what decides who can start a build.
4. **A Mac with Xcode, once.** Apple requires the first Xcode Cloud setup for a project to happen in
   Xcode. After the first build you manage everything in App Store Connect from any browser.
5. **An internal tester group** in TestFlight with the Apple IDs that should receive builds. If the
   Apple ID on your phone isn't the one that owns the developer account, invite it to the team in
   **Users and Access** and add it to the group.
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

**Coming from another build system?** Xcode Cloud's build numbers start at 1. If you keep the same
marketing version and already uploaded builds under it, a reused number is rejected. Set the next
build number in the product's Xcode Cloud settings (Build Number; needs the Admin or App Manager
role) above your highest, or bump the version.

---

## Signing and Xcode project settings

**Signing: let Xcode Cloud do it.** Use automatic signing for the Release configuration
(`CODE_SIGN_STYLE = Automatic`, your `DEVELOPMENT_TEAM` set). Xcode Cloud uses cloud-managed
certificates and creates the distribution profile itself during export. You keep no certificates,
no `.p8` and no profiles anywhere. When you add a new signable target (a widget, an extension),
register its App ID and capabilities in the developer portal first; automatic signing should then
pick it up on the next build.

**Settings App Store Connect validates on upload.** These are about the upload, not the build
machine, so they apply whatever builds the app:

- `GENERATE_INFOPLIST_FILE = YES`, so the build settings below become `Info.plist` keys.
- `INFOPLIST_KEY_CFBundleIconName = AppIcon`: without it the upload is rejected (error 90713).
- An `AppIcon` set in the asset catalog with a 1024×1024 PNG: without it, error 90022.
- `INFOPLIST_KEY_ITSAppUsesNonExemptEncryption = NO` if the app only uses exempt encryption such as
  HTTPS through `URLSession`. It answers the export-compliance question in the build, so builds don't
  sit in TestFlight marked "Missing Compliance". Set `YES` only if you implement your own encryption.
- `INFOPLIST_KEY_UILaunchScreen_Generation = YES` unless you ship a launch storyboard.
- `IPHONEOS_DEPLOYMENT_TARGET` and `TARGETED_DEVICE_FAMILY` set to what you actually support.

**Swift macros.** If any dependency uses Swift macros, a headless build stops at Xcode's "Trust &
Enable" prompt. Skip macro fingerprint validation in the post-clone script (shown in
[the guard script](#ci_scriptsci_post_clonesh--the-guard)), only for macro packages you've reviewed
and pinned.

---

## The two workflows

Create two workflows per app in App Store Connect. Names matter: they appear in the GitHub check
names you'll read results from. This guide uses **Verify** and **Ship**; any names work if you use
them consistently.

| Setting | Verify | Ship |
|---|---|---|
| **Purpose** | Archive `main`; upload nothing | Archive and upload to internal TestFlight |
| **Environment → Xcode / macOS** | Pin a specific released Xcode version, not "Latest Release" | Same pin as Verify |
| **Environment → Clean** | Off | Off (turn on only if you add external distribution, which requires it) |
| **Environment variables** | Only what your build needs (see the LFS entry in the [failure catalogue](#failure-catalogue)) | Same as Verify |
| **Start condition: Branch Changes** | Custom branches → *Branches beginning with* `xc-verify-` | Custom branches → *Branches beginning with* `xc-ship-` |
| **Files and Folders** | Any file | Any file |
| **Auto-cancel Builds** | On: a newer verify request supersedes an older one | Your choice: on means a second ship request cancels an in-flight one; off means both upload |
| **Start condition: Manual Start** | None | Limited to the `main` branch |
| **Actions** | Archive — iOS (your scheme) | Archive — iOS (your scheme) |
| **Archive → Distribution preparation** | Set it the same as Ship if you want Verify to exercise export and signing | TestFlight (Internal Testing Only), or TestFlight and App Store |
| **Post-actions** | None | TestFlight Internal Testing → your internal group |

Notes on the choices:

- **No `main` branch condition anywhere.** That's what makes "merges don't build" true. If Xcode's
  suggested workflow had *Branch Changes → main*, delete that condition.
- **The prefix is the whole trigger.** We tried an extra Files and Folders condition that started a
  build only when the request file changed. It added nothing: nothing pushes to a build branch except
  the trigger script, so the branch prefix is enough. Leave Files and Folders on "any file".
- **Manual Start.** Without a Manual Start condition, expect hand-started builds to be limited to
  the refs the workflow's other conditions cover (we didn't test this). If you add one, limit it to `main`: then the App Store Connect
  *Start Build* button is a safe human fallback that builds exactly `main`, and the guard passes
  trivially.
- **Pin the Xcode version.** "Latest Release" moves on Apple's schedule, not yours. Bump the pin
  deliberately, run Verify, then ship. When Apple retires an image, move both workflows at once.
- **No Test action.** Both lanes archive; neither tests. Every action you add costs compute hours on
  every request, and runs `ci_post_clone.sh` again. If you want tests or a PR compile in Xcode Cloud,
  put them in a separate PR workflow (see [Extension points](#extension-points)). A check summary
  that reads "Test Failures: 0" doesn't mean tests ran.
- **Build numbers are Xcode Cloud's.** Xcode Cloud sets `CFBundleVersion` from its own per-product
  counter. Remove any script or fastlane step that increments it. Verify builds draw from the same
  counter, so TestFlight build numbers skip the numbers verify builds used.

### Choosing branch prefixes

Xcode Cloud matches *Branches beginning with* against the whole branch name, so the prefix you type
in App Store Connect must be the full start of the branch name.

- **Plain setup:** `xc-verify-` and `xc-ship-`, with the app name after it: `xc-ship-<app>`,
  `xc-verify-<app>`. A per-request suffix is fine too (`xc-ship-<app>-<id>`).
- **Agent harnesses with a fixed branch namespace:** some cloud coding agents can only push branches
  under a fixed prefix (say `<agent>/`). Nest the build prefix under it and type the nested prefix in
  App Store Connect: `<agent>/xc-verify-`, `<agent>/xc-ship-`.
- **Keep the build prefixes unique.** No feature branch, bot or tool should ever create a branch that
  starts with them. The trigger script refuses to run anywhere else, and the guard catches the rest.

**Choose a trigger your automation is allowed to create.** Tag Changes is a valid start condition,
and an earlier version of this pattern used release tags. It stopped working the day builds moved
to sandboxed coding agents: their git access could push their own branch but refused tag pushes. A
branch also suits the job better: you can push it again for the next request, and every push is a
new commit, so nothing is ever "already built".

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

Xcode Cloud runs `ci_post_clone.sh` from the `ci_scripts` directory after it clones the repository,
for every action in the workflow. It must sit in a `ci_scripts` directory next to your `.xcodeproj`
or `.xcworkspace`, be committed executable (`chmod +x`), and start with a shebang; otherwise Xcode
Cloud runs it with `zsh`, which can fail in odd ways.

The guard is step 3. Steps 1 and 2 are optional fixes for problems many projects hit; delete them if
you don't need them. (Step 1 uses `defaults`, so the script runs only on macOS.)

```sh
#!/bin/sh
# Xcode Cloud runs this after cloning the repository.
# Lives at <repo>/ci_scripts/, next to <App>.xcodeproj. Must be committed executable (chmod +x).
set -eu

# 1. (Optional) Swift macros: skip the "Trust & Enable" fingerprint check that would stop a
#    headless build. Only for macro packages you've reviewed and pinned.
defaults write com.apple.dt.Xcode IDESkipMacroFingerprintValidation -bool YES

# 2. (Optional) Dependencies that reference Git LFS objects that can't be fetched: skip LFS
#    smudging for everything cloned after this point. An exported variable doesn't survive past
#    this script, so set it in git's global config.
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
echo "ci_post_clone: guard pass: ${CI_WORKFLOW:-?} build ${CI_BUILD_NUMBER:-?} of ${CI_BRANCH:-HEAD} at $(git rev-parse --short HEAD) matches main ($(git rev-parse --short FETCH_HEAD)) outside its build request"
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
- The pass line logs the workflow and `CI_BUILD_NUMBER` next to the commit, so the build log in
  App Store Connect ties a request commit to a build number.

Put any other pre-build work (installing a tool, building a native library) *after* the guard, in a
helper script whose name doesn't start with `ci_`, so it only ever runs for `main`'s code.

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
a build branch may hold that differs from `main`, which is why the guard excludes it. The push
starts the build; the file only makes each push a fresh, auditable commit.

## `scripts/ship.sh` — the trigger

The trigger runs on a build branch, brings that branch to `origin/main`, rewrites the request file,
commits it as `<mode> <UTC timestamp> main=<sha>`, pushes, and returns. The push starts the workflow.
It refuses to run on any branch that doesn't carry the right prefix for the mode. It's written for
the `bash` 3.2 that ships with macOS as well as for Linux.

```bash
#!/usr/bin/env bash
# ship.sh — ask Xcode Cloud to build main.
#   scripts/ship.sh             ship: archive and upload to internal TestFlight (run on xc-ship-<app>)
#   scripts/ship.sh --verify    verify: archive only, no upload (run on xc-verify-<app>)
#   scripts/ship.sh --dry-run   say what would happen; change and push nothing
# Pushes a new request commit and returns without waiting. Read the result from GitHub.

# No `set -e`: every step below checks its own result and says what failed.
set -uo pipefail

PREFIX="${SHIP_BRANCH_PREFIX:-}"     # e.g. "<agent>/" if your agent can only push under a namespace
REQUEST=ci_scripts/build-request.txt

cd "$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)" || exit 2

mode=ship; dry=0
for arg in "$@"; do
  case "$arg" in
    --verify) mode=verify ;;
    --dry-run) dry=1 ;;
    -h|--help) sed -n '2,6p' "$0"; exit 0 ;;
    *) echo "ship: unknown argument: $arg" >&2; exit 2 ;;
  esac
done

branch="$(git symbolic-ref --quiet --short HEAD)" || { echo "ship: not on a branch" >&2; exit 2; }
case "$branch" in
  "${PREFIX}xc-$mode-"?*) ;;
  *) echo "ship: a $mode build runs only from a ${PREFIX}xc-$mode-<app> branch; this is $branch" >&2; exit 2 ;;
esac

# Fetch main and every build branch in one call, and fail loudly if the network is down.
git fetch --quiet --no-tags origin \
    "+refs/heads/main:refs/remotes/origin/main" \
    "+refs/heads/${PREFIX}xc-*:refs/remotes/origin/${PREFIX}xc-*" \
  || { echo "ship: could not fetch from origin" >&2; exit 2; }

target="$(git rev-parse origin/main)"
stamp="$(date -u +%Y%m%dT%H%M%SZ)"
msg="$mode $stamp main=$target"

if [ "$dry" = 1 ]; then
  echo "dry run: would bring $branch to main $target, commit \"$msg\" and push $branch"
  exit 0
fi

# The merge below can create a merge commit, which needs a git identity.
git config user.name >/dev/null && git config user.email >/dev/null \
  || { echo "ship: set git user.name and user.email first" >&2; exit 2; }

# A build branch holds main plus its request, nothing else.
git diff --quiet HEAD -- \
  || { echo "ship: $branch has uncommitted changes" >&2; exit 2; }
if git rev-parse --verify --quiet "refs/remotes/origin/$branch" >/dev/null; then
  git merge --quiet --ff-only "refs/remotes/origin/$branch" \
    || { echo "ship: local $branch has diverged from origin/$branch; reset it to origin/$branch" >&2; exit 2; }
fi
# -X theirs: if main ever changes the request file's header, take main's copy; it's rewritten below.
git merge --quiet --no-edit -X theirs origin/main \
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
git add -- "$REQUEST" && git commit --quiet --allow-empty -m "$msg" -- "$REQUEST" \
  || { echo "ship: could not commit the request" >&2; exit 2; }

for attempt in 1 2 3 4; do
  if out="$(git push --quiet origin "HEAD:refs/heads/$branch" 2>&1)"; then
    echo "pushed $branch at $(git rev-parse HEAD): $msg"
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
- **It never waits.** An earlier version polled for the result by default. In a sandbox that could
  push but not read GitHub statuses, the wait always timed out and reported nothing. Reading the
  result is a separate, cheap step, done by whoever can read GitHub.
- **It never skips.** Every run is a build. Run it only when a build is wanted.
- **Retries only network errors.** A `403`, "denied" or "rejected" is a permission or protection
  decision; retrying it is pointless and, in some agent sandboxes, looks like trying to route around
  a control.
- **It prints the full request commit SHA**, which is what you query in the next step.

---

# Part 4 — Running it

## Asking for a build

**From a coding agent.** Start a **separate** build session whose branch is the build branch
(`xc-verify-<app>` or `xc-ship-<app>`), and have it run `scripts/ship.sh --verify` or
`scripts/ship.sh`. Keep build sessions separate from coding sessions: a coding session never
checks out a build prefix, so nothing it pushes can start a build. Opening the session starts
nothing; only the push from `ship.sh` does.

**From a terminal.**

```bash
git fetch origin
git switch xc-ship-<app> 2>/dev/null || git switch -c xc-ship-<app> origin/main
scripts/ship.sh            # or: scripts/ship.sh --verify on xc-verify-<app>
```

**From App Store Connect.** Xcode Cloud → the Ship workflow → **Start Build** on `main`, if you gave
Ship a Manual Start condition limited to `main`. It builds exactly `main` with no request file.

**When to verify first.** Verify right after merging anything Xcode hasn't compiled yet: a
dependency or vendored-package refresh, a project-file change, an Xcode bump, or any Swift change
if nothing compiles your PRs for Apple platforms. Be clear about what that buys. A ship that fails
at compile uploads nothing and costs about as much as a failed verify, so verify isn't
cheaper. It tells you sooner, without spending a TestFlight build. Bundle related work into one
ship rather than shipping every merge; TestFlight uploads and compute hours are both finite.

## Reading the result from GitHub

Xcode Cloud reports each build back to GitHub on the commit it built, which is the request commit
`ship.sh` printed. Two things appear there:

| What | Name | Read it with |
|---|---|---|
| **Check run**, one per action | `<Product> \| <Workflow> \| <Action>`, e.g. `MyApp \| Ship \| Archive - iOS` | `GET /repos/{owner}/{repo}/commits/{sha}/check-runs` (app slug `xcode-cloud`) |
| **Commit status**, one per workflow | `<Product> \| <Workflow>`, e.g. `MyApp \| Ship` | `GET /repos/{owner}/{repo}/commits/{sha}/status` |

```bash
SHA=<request commit printed by ship.sh>

# The workflow's verdict: this is the one to trust for a ship
gh api "repos/<owner>/<repo>/commits/$SHA/status" \
  --jq '.statuses[] | [.context, .state, .description] | @tsv'

# Per-action detail: conclusion, and error/warning counts in the title
gh api "repos/<owner>/<repo>/commits/$SHA/check-runs" \
  --jq '.check_runs[] | select(.app.slug == "xcode-cloud")
        | [.name, .status, (.conclusion // "-"), .output.title] | @tsv'

# On a failure: each error and warning with file and line
gh api "repos/<owner>/<repo>/commits/$SHA/check-runs" \
  --jq '.check_runs[] | select(.app.slug == "xcode-cloud") | .output.text'
```

How to read them:

- **The commit status is the verdict.** It reads `success` / `succeeded` or `failure` / `failed`
  once the whole workflow, post-actions included, has finished. The archive check run finishes
  first; on a ship, the status landed between 30 seconds and about 3 minutes after a green archive
  check, while the upload ran. A green archive check alone doesn't mean the build reached TestFlight.
- **A failed check run's conclusion is `action_required`, not `failure`.** Test for "anything but
  `success`", never for `failure`.
- **The details are on GitHub.** The check run's `output.title` carries the counts ("37 warnings",
  "1 error, 21 warnings"). `output.summary` is only a table of counts: errors, test failures,
  analysis issues and warnings. `output.text` lists each error and warning with its file, line and
  message. The annotations endpoint is empty. If `output.text` is empty or isn't enough, the check
  run's `details_url` (or the status's `target_url`) opens the build report in App Store Connect.
- **No build number.** It isn't in either object; it's in App Store Connect.
- **No full log.** GitHub has the error and warning list, not a downloadable `xcodebuild` transcript.
- **Duplicates happen.** GitHub sometimes records the same terminal status twice; the combined
  status endpoint above already returns the latest per context.
- **The results sit on a commit no PR points at.** That's fine for the API. In the GitHub web UI,
  open the commit to see the checks.

**Report pass or fail and stop.** What happens after upload (TestFlight processing, availability to
the group) is Apple's and isn't on GitHub. Don't chase it; if a build doesn't show up in TestFlight,
the person installing it will notice. And never call a cancelled, failed or missing result a ship.

If a script has to wait, poll the status endpoint slowly (a minute or more between calls) until the
workflow's context appears with a state other than `pending`. By the clock, passing archives took
roughly 7–17 minutes and up to about 21 minutes from push to final status; compile failures reported
in about 5–8. These are elapsed times, not compute usage.

Reading results needs GitHub API access. Some cloud agent environments allow `git push` but not
arbitrary GitHub API calls; in those, read the checks on the commit page in a browser, or have a
session with API access read them.

## When a build fails

1. Read the failing check's `output.text`: it names the file, line and error. Open the build report
   in App Store Connect only if that isn't enough.
2. **Guard failure** (the log shows `GUARD FAIL`): either `main` moved after the request was pushed,
   or the branch picked up a change. Request again; `ship.sh` re-merges `main`.
3. **Compile failure:** fix it on a normal branch, merge to `main` through review, then request a new
   build. Never commit a fix to a build branch: the guard will fail it, by design. If the error came
   from a vendored package, fix it upstream, add a check that fails on the old source, then refresh
   the vendored copy.
4. **Upload rejected by App Store Connect:** see the
   [upload validation settings](#signing-and-xcode-project-settings); these are almost always
   project settings or a missing app record.

---

# Part 5 — What running it taught us

## Lessons from the first 25 builds

Over three weeks, two apps sent about 25 requests through this pattern: a little over half verify,
the rest ship. Three failed. None was a signing, upload or guard failure.

- **The archive is the first Apple compiler.** In this setup, pull requests merged on a Linux-only
  check, and nothing compiled Swift for Apple platforms before the archive. All three failures were
  compile errors that no pre-merge check caught: a Swift 6 strict-concurrency error (a captured
  `var` used in concurrently executing code), a missing explicit framework import, and a result
  builder annotation left on the wrong function after a refactor. Each was fixed forward by a small
  PR within 10–12 minutes, and the next request passed.
- **Portable checks hide Apple-only errors.** One failure passed every Linux check because a
  compatibility shim supplied the function the real build couldn't find. SwiftUI isn't available on
  Linux, so a Linux check leaves out the real views and never type-checks them. Result builders
  themselves are a Swift language feature and compile anywhere; the error was in a view the portable
  check didn't include. If your pre-merge checks run elsewhere, expect the archive to find what they
  leave out.
- **Failures are usually faster, but not always.** Compile failures reported in about 5–8 minutes;
  passing archives took 7–17. The ranges overlap, so don't read anything into how long a build is
  taking. Wait for the status.
- **Vendored packages compile only in their host.** Two of the three failures were in a package
  vendored into an app from another repository that has no Apple build lane of its own. Its code is
  first compiled for iOS inside the host app's archive, so verify the host after every refresh.
- **The fix pattern that worked:** fix upstream, add a check that fails on the old source, merge
  under normal review, then send exactly one new request. Don't remove features to get past the
  compiler.
- **Simple won twice.** We tried a Files and Folders start condition on the request file, and an
  Xcode Cloud Slack post-action so agents could read results. Both were dropped: the branch prefix
  alone starts the right build, and the GitHub status gives agents the result without another
  channel to watch.
- **Tags were the wrong trigger for agents.** See
  [Choosing branch prefixes](#choosing-branch-prefixes).
- **Warning counts are a free trend line.** Each check title carries the warning count. A jump means
  new deprecations or concurrency warnings, often after an Xcode bump.

## Failure catalogue

### Seen in production

**Compile error in the archive.** *Symptom:* the check run's conclusion is `action_required`, its
title reads "1 error, N warnings", the status is `failure` after about 5–8 minutes. *Fix:* read
`output.text` for the file and line, fix on a normal branch, merge, request again. See
[Lessons](#lessons-from-the-first-25-builds).

### Designed against

**A merge to `main` between the request and the guard fails the build.** The guard compares the build branch with
`main` as it is when the build runs. If something merged in between, they differ and the build fails
with `GUARD FAIL … differs from main`. Request again; the guard would rather fail than build a `main`
that no longer exists. The window closes once the post-clone step has run, so avoid merging in the few minutes after a
request.

**Opening a build session starts nothing.** A branch that exists only locally, or an agent session
that hasn't pushed, starts nothing; the fresh request commit from `ship.sh` is what starts the
build. Pushing a new build branch that points at an existing commit is untested here; don't rely on
it either way.

**A broad Manual Start builds any branch.** If a Manual Start condition covers feature branches,
anyone with App Store Connect access can build them. The guard then fails the build, but only after
Xcode Cloud has cloned and started it. Limit Manual Start to `main`, or leave it off.

**`[ci skip]` in a commit message skips the build.** Xcode Cloud skips a push whose latest commit
message contains it. `ship.sh` generates the message and never includes it; keep it that way if you
customize the message.

**The post-clone script doesn't run, or fails strangely.** The script isn't executable in git, has
no shebang, sits somewhere other than a `ci_scripts` directory next to the project or workspace, or
has a different name. Without a shebang, Xcode Cloud runs it with `zsh`. `chmod +x`, commit (git
records the mode), keep `#!/bin/sh` first, and don't prefix helper scripts with `ci_`.

**Package resolution fails on Git LFS objects.** Some Swift package dependencies reference LFS files
that can't be fetched. Skip LFS smudging in `ci_post_clone.sh`, and if needed set
`GIT_LFS_SKIP_SMUDGE=1` in each workflow's environment. That variable also applies to Xcode Cloud's
own clone of your repository, so don't set it if your app's repository needs its own LFS files;
use only the post-clone config, which affects later clones.

**The archive stops on a Swift macro.** "Target must be enabled before it can be used", or a hang on
macro trust. Skip macro fingerprint validation in the post-clone script, for macro packages you've
reviewed and pinned.

**A workflow stops building after an Xcode image is retired.** Update the Xcode pin in both
workflows together, request a verify build, then ship.

### Upload validation

Errors 90022 and 90713, "Missing Compliance" and a first ship with no app record are all project or
account settings, listed under [Signing and Xcode project settings](#signing-and-xcode-project-settings)
and [Prerequisites](#prerequisites). If a build passes on GitHub but isn't on your phone, check in
App Store Connect, in this order: the build is listed under TestFlight; its status (Missing
Compliance, Invalid Binary, Not Available for Testing and Expired all block testing); the build is in
your internal group; and the tester is an App Store Connect user on the team, in that group, who has
accepted the invitation in the TestFlight app. A wrong Apple ID is one cause among several. How an
upload failure shows on GitHub is
untested here, since none happened; expect the archive check to pass and the workflow status to
fail.

---

## Limits of the design

- **The guard catches accidents, not intent.** It runs from the branch being built, so someone who
  can push a build branch can also push an edited guard and ship code that isn't on `main`. The real
  control is who can push build branches and merge to `main`.
- **No tests at ship, and maybe no Apple compile before merge.** The workflows archive; they don't
  test. If nothing compiles your Swift for Apple platforms before merge, the archive is your first
  compiler; expect compile failures there.
- **One request, one build.** There's no queueing logic of your own. With Auto-cancel on, a newer
  request for the same workflow cancels an older one still running.
- **Results need the GitHub API.** A pusher that can't call it has to read the commit page instead.
- **No build number in GitHub.** Correlate through App Store Connect, or a
  post-xcodebuild script that reports it somewhere you can read.
- **TestFlight upload limits.** Apple limits how many builds you can upload per app per day and
  doesn't publish a clear number. Bundle work into fewer ships; use Verify for "does it build?".

---

## Cost

- **Xcode Cloud:** Apple Developer Program membership includes 25 compute hours per month. Apple
  sells larger monthly plans (100, 250, 1,000 and 10,000 hours), and unused hours don't roll over.
  Elapsed build time isn't what Apple counts: it reports usage separately, and the two differ. To
  budget, read your actual usage in App Store Connect or the Apple Developer app rather than
  multiplying build times. Adding a Test action to every request adds to it.
- **GitHub:** nothing. No Actions minutes, no runners, no secrets.
- **Your Mac:** nothing after the one-time setup.

---

# Appendix

## Migrating from the GitHub Actions + fastlane flow

| | Old flow (GitHub Actions + fastlane) | This flow (Xcode Cloud) |
|---|---|---|
| Build machine | GitHub-hosted macOS runner, optionally a self-hosted Mac | Apple's Xcode Cloud machines; no runner of your own |
| Signing | Manual signing, fastlane Match, a private certificates repo, a deploy key, a Match password | Automatic, cloud-managed signing; no certificates or profiles leave Apple |
| Apple credentials in GitHub | App Store Connect API key, issuer ID and `.p8` as Actions secrets | None |
| What starts a build | Every push to `main` (or a release tag) | An explicit build request pushed to a dedicated branch; merges build nothing |
| Build number | fastlane reads the latest TestFlight number and adds one | Xcode Cloud's own counter (raise its next number, or bump the version, when you migrate) |
| Workflow definition | `.github/workflows/*.yml` in the repo | Two workflows in App Store Connect, plus `ci_scripts/` in the repo |
| Result | GitHub Actions run | Xcode Cloud check run and commit status on the request commit |
| Tooling to keep current | Ruby, Bundler, fastlane, pinned action SHAs, runner image, Xcode pin | The Xcode version selected in each workflow |

Why move: the old flow worked, but almost all of its moving parts existed to get Apple credentials
safely onto a machine Apple doesn't run. Xcode Cloud already holds them. Deleting the certificates
repository, the Match password, the API key secrets, the runner and the Ruby toolchain removed most
of what could break or leak. Building only on request also stopped spending TestFlight uploads and
build minutes on commits nobody was going to install.

Migration steps:

1. Switch Release to automatic signing and remove `PROVISIONING_PROFILE_SPECIFIER`.
2. Set Xcode Cloud's next build number above the highest build you already uploaded for the
   current version, or bump the version.
3. Add `ci_scripts/` and `scripts/ship.sh`, merge them, then create the two workflows.
4. Run one verify, then one ship, and read both results from GitHub.
5. Disable the old workflow files. Keep the certificates repository and secrets until you're sure
   you won't go back.

The [upload validation settings](#signing-and-xcode-project-settings) carry over unchanged.

## Several apps, and vendored packages

- **One repository per app** is the simplest: each gets its own Verify and Ship workflows, its own
  `ci_scripts/` and its own `ship.sh`. Put the app name in the branch (`xc-ship-<app>`) so a glance
  tells you which app it is, and use one build session per app.
- **Several apps in one repository:** Xcode Cloud uses the `ci_scripts` directory next to the
  project or workspace a workflow builds. If several apps share one project or workspace, give each
  app its own prefixes and request file, and have the guard exclude only the building
  app's request file (`CI_PRODUCT` or `CI_WORKFLOW` tells it which).
- **A package vendored into an app** has no build lane of its own; its iOS build is the host app's
  archive. Keep its own checks in its repository, but treat a verify of the host as the real compile
  after every refresh.

## Extension points

- **Compile pull requests.** If compile errors keep reaching the archive, add a separate workflow on
  *Pull Request Changes* targeting `main` with a Build (or Test) action, so PRs get an Xcode Cloud
  check before merge. Keep Ship as packaging only.
- **Notifications.** A Slack or email post-action on Ship gives people a push when a build lands.
  For agents, the GitHub status is simpler; we tried Slack for that and dropped it.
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
- Apple, [Reviewing Xcode Cloud usage data](https://developer.apple.com/documentation/xcode/reviewing-xcode-cloud-usage-data)
  — where usage is reported, and why it differs from elapsed build time.
- Apple, [App build statuses](https://developer.apple.com/help/app-store-connect/reference/app-uploads/app-build-statuses)
  and [Add internal testers](https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers)
  — why a build can be uploaded but not testable.
- GitHub, REST API: [check runs](https://docs.github.com/en/rest/checks/runs) and
  [commit statuses](https://docs.github.com/en/rest/commits/statuses).
- [The earlier GitHub Actions + fastlane flow](./github-to-testflight-fastlane.md) — history, and
  still the reference for fastlane Match if you need manual signing.
