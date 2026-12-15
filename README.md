# Today I Learned

> So you don't have to.

A small collection of write-ups for patterns, recipes, and gotchas worth
remembering — captured once, plainly, so the next person (often future-me)
can skip the part where I learned it the hard way.

Each entry stands on its own. No required reading order. Project-specific
identifiers are scrubbed; the shape of each pattern is what's portable.

## Index

- [**Shipping iOS from GitHub to TestFlight with Xcode Cloud**](./github-to-testflight.md) —
  build `main` on request, not on every merge, with no Mac and no Apple credentials outside
  Apple. A verify lane (archive only) and a ship lane (archive and upload to internal TestFlight)
  each start on their own branch prefix; a tiny build-request commit is the trigger, a post-clone
  guard makes sure only `main`'s exact code ever builds, and the result comes back to GitHub as a
  check run and commit status, so a person or a coding agent can read it with `gh api`. Covers the
  one-time App Store Connect setup, the two workflows, the three repo files, reading results, and
  the gotchas.
- [**Shipping iOS to TestFlight from GitHub Actions**](./github-to-testflight-fastlane.md)
  *(historical)* — the earlier flow this replaced: GitHub Actions runners, fastlane Match signing
  from a separate certs repo, an optional self-hosted Mac with automatic fallback, and
  agent-readable PR failure comments. Still useful if you need manual signing or Actions-based
  builds.

## License

[MIT](./LICENSE). Use any of this, adapt it, ship it.
