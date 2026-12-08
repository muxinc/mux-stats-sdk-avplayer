# Releasing Mux Data for AVPlayer

This guide describes the maintainer release process for this SDK. The flow is
**tag-driven**: a release branch validates the change, and the `vX.Y.Z` tag
publishes it.

## How To Use This Guide

- This runbook is the execution procedure for an AI agent preparing or
  publishing a release. Follow the sections in order.
- A condensed human quick-reference is maintained separately. Do not
  reintroduce it here.
- Keep this file public-safe. Do not add internal documentation URLs, private
  repository names, team-only links, credentials, or screenshots.

## How Distribution Works

New versions are distributed via **Swift Package Manager** from the `vX.Y.Z`
tag. CocoaPods Trunk has been **permanently read-only since 2026-12-02** and no
longer accepts new podspecs, so `pod trunk push` is not part of this process.
Versions through 4.17.0 remain installable from trunk; later versions are not
on trunk.

The tag drives everything that is published:

- The **release branch** `releases/vX.Y.Z` carries the version bump and runs
  the release validation (version check, changelog, full SPM test, pod lint)
  on its PR — before anything is published.
- When that PR merges to `master`, `.github/workflows/tagged-release-pr.yml`
  (GitHub) **creates the `vX.Y.Z` tag** on the merge commit **and the draft
  GitHub release** (notes taken from the PR body). GitHub owns the release object.
- The tag drives the rest:
  - Swift Package Manager resolves the version directly from the tag.
  - **Buildkite builds the tag.** The tag-only `Publish Release Artifacts`
    step runs `scripts/build-pod.sh` (signed xcframework, zip, podspec) then
    `scripts/publish-release.sh`, which **verifies and uploads** the artifacts
    to that draft release. Buildkite owns the binaries.
- A maintainer reviews the draft release and **publishes it manually**.
- Nothing is pushed to CocoaPods Trunk. The podspec and zip stay attached to
  the release so CocoaPods users who cannot move to SPM can point a
  `:podspec =>` Podfile entry or a private specs repo at them (see
  "CocoaPods (Read-Only Trunk)" below).

The release version must stay in sync across:

- `scripts/MUXSDKStatsFramework.xcconfig` - `MARKETING_VERSION`
- `Sources/MUXSDKStats/MUXSDKPlayerBinding.m` - `MUXSDKPluginVersion`
- the release branch name, the PR, and the `vX.Y.Z` tag

The MuxCore dependency version must stay consistent across:

- `Package.swift`
- `scripts/build-pod.sh` - `MUXCORE_VERSION`

`scripts/build-pod.sh` generates these release artifacts:

- `Cocoapods-Mux-Stats-AVPlayer.zip`
- `Mux-Stats-AVPlayer.podspec`

## Infrastructure Prerequisites

These must be true for the automated steps to work. Confirm them once; if any
is missing, stop and ask a maintainer rather than working around it.

- Buildkite is configured to **build tags** for this pipeline.
- The Buildkite macOS agent provides a **GitHub token** in the environment as
  `GITHUB_TOKEN`, scoped to `contents: write` on this repository (a GitHub App
  installation token or fine-grained token — not a personal token), and has
  `gh` on `PATH`.
- CocoaPods trunk access is **not** required. Trunk is read-only and nothing
  in this runbook pushes to it.
- Xcode 26.6 is installed at `/Applications/Xcode_26.6.app` for linting the
  released podspec. Xcode 27 rejects the podspec's iOS and tvOS 12.0 deployment
  targets, so `pod spec lint` runs with `DEVELOPER_DIR` pointed at Xcode 26.6
  for that process only (see "CocoaPods (Read-Only Trunk)").
- The Xcode used for linting has simulator runtimes matching its SDK version
  for every platform declared by the podspec (iOS, tvOS, and visionOS). Check
  with `xcodebuild -version` and `xcrun simctl list runtimes` before validation.

## Release Runbook

Follow this section when using an AI agent to prepare or publish a new SDK
version.

### Agent Rules

- Ask for the target version before changing files. Do not infer patch, minor,
  or major unless the maintainer explicitly asks you to.
- Release branches use the `releases/vX.Y.Z` format. Do not use personal or
  agent prefixes for release branches.
- Keep release PRs small. A release PR should only include release metadata
  changes unless the maintainer explicitly includes another release-related
  change.
- Do not paste tokens or credentials into chat. Use existing local auth,
  configured connectors, or MCP access. If access is unavailable, ask for a
  manual handoff instead of asking for secrets.
- GitHub release publishing is a maintainer approval point. Stop for approval
  before publishing the draft release.
- Do not run `pod trunk push`, `pod trunk register`, or any other command that
  writes to CocoaPods Trunk. Trunk is read-only and refuses new podspecs. If a
  `pod` command asks for trunk registration or email confirmation, stop and
  report the exact prompt; nothing in this runbook needs trunk access.
- If validation, merge, tagging, the Buildkite build, the draft release, the
  podspec lint, or docs steps fail, stop and report the failure, the command or
  external step that failed, and the safest next step.
- When asked to continue an interrupted release, inspect the current branch,
  PR, tag, Buildkite build, GitHub release and its assets, and docs state
  first. Resume from the first incomplete step instead of starting over.

### Prepare The Release PR

1. Confirm the target version with the maintainer.
   - Example: `4.14.0`
   - The release branch and tag will be `releases/v4.14.0` and `v4.14.0`.

2. Verify the intended feature changes are already merged to `master`.
   ```sh
   git fetch origin master --tags
   ```
   Confirm `origin/master` contains the intended release contents.

3. Check the current version and release state.
   ```sh
   git tag --list 'v*' --sort=-version:refname
   gh release list --limit 20
   git show origin/master:scripts/MUXSDKStatsFramework.xcconfig
   git show origin/master:Sources/MUXSDKStats/MUXSDKPlayerBinding.m | grep MUXSDKPluginVersion
   ```

4. Create a release branch from `origin/master`.
   ```sh
   git switch -c releases/vX.Y.Z origin/master
   ```

5. Confirm the MuxCore dependency is consistent.
   - `Package.swift`: points at the intended released MuxCore version.
   - `scripts/build-pod.sh`: `MUXCORE_VERSION` uses the same major/minor line.
   - If `Package.swift` uses a local development dependency, stop and ask.

6. Set the release version with the script (keeps both files in sync):
   ```sh
   scripts/set-version.sh X.Y.Z
   ```
   This updates `MARKETING_VERSION` (`scripts/MUXSDKStatsFramework.xcconfig`) and
   `MUXSDKPluginVersion` (`Sources/MUXSDKStats/MUXSDKPlayerBinding.m`).

7. Confirm the values match.
   ```sh
   grep -n 'MARKETING_VERSION' scripts/MUXSDKStatsFramework.xcconfig
   grep -n 'MUXSDKPluginVersion' Sources/MUXSDKStats/MUXSDKPlayerBinding.m
   ```

8. Validate locally where possible.
   ```sh
   for test_script in scripts/tests/test-*.sh; do bash "$test_script"; done
   ./scripts/build-package.sh
   ./scripts/unit-test-package.sh
   git diff --check
   ```
   Do not use plain `swift build` or `swift test`: they target native macOS,
   which the MuxCore XCFramework does not support. The repository scripts build
   and test the supported Apple platforms instead. If a platform leg fails
   because its matching simulator runtime is unavailable, install that runtime
   before continuing.
   Do not claim Buildkite has passed before it has.

9. Commit, push, and open the release PR.
   ```sh
   git add scripts/MUXSDKStatsFramework.xcconfig Sources/MUXSDKStats/MUXSDKPlayerBinding.m
   git commit -m "Version Bump"
   git push -u origin releases/vX.Y.Z
   ```
   - Base: `master`, Head: `releases/vX.Y.Z`, Title: `Releases/vX.Y.Z`.

10. Wait for the changelog workflow to update the PR, then review and curate the
    release notes with the maintainer. On a release branch, Buildkite also runs
    the version check, full SPM test, and pod lint — confirm these pass.
    Compare the changes since the previous release tag; do not accept notes that
    only say `Version Bump` when customer-facing changes are included.

11. Stop until the PR is approved and merged.

### Tag, Build, And Draft (Automated)

Continue only after the release PR is merged to `master`.

1. Merging the `releases/vX.Y.Z` PR triggers
   `.github/workflows/tagged-release-pr.yml`, which creates the `vX.Y.Z` tag on
   the merge commit and the draft GitHub release with notes. Confirm both:
   ```sh
   git fetch origin --tags
   git rev-list -n 1 vX.Y.Z
   gh release view vX.Y.Z --json isDraft,url
   ```

2. The tag triggers the Buildkite `Publish Release Artifacts` step, which builds
   the pod and runs `scripts/publish-release.sh`. That script:
   - verifies the podspec version, the `releases/download/vX.Y.Z` source URL,
     and the zip `:sha256` checksum,
   - uploads `Cocoapods-Mux-Stats-AVPlayer.zip` and
     `Mux-Stats-AVPlayer.podspec` to the draft release (creating the draft only
     as a fallback if the workflow did not), and confirms both are attached.

   If the build fails, summarize the failing step from the Buildkite logs and
   stop for maintainer direction. Do not upload artifacts by hand.

3. Confirm the draft release has both assets.
   ```sh
   gh release view vX.Y.Z --json isDraft,assets,url
   ```

4. Stop for maintainer approval before publishing the GitHub release.

### Publish The GitHub Release

Continue only after the maintainer approves the notes and attached artifacts.

1. Finalize the notes from the draft (the PR body / changelog). Remove internal
   ticket IDs and implementation-only details. If the maintainer edits notes,
   treat the maintainer's version as final.

2. Publish the draft.
   ```sh
   gh release edit vX.Y.Z --title "vX.Y.Z" --notes "<release notes>" --draft=false
   ```

3. Verify.
   ```sh
   gh release view vX.Y.Z --json tagName,isDraft,isPrerelease,assets,url
   git fetch origin master --tags
   git merge-base --is-ancestor vX.Y.Z origin/master && echo "tag is on master"
   ```
   Confirm it is published (not a draft), not an unintended prerelease, the tag
   is on `master` (the ancestor check succeeds — `origin/master` may have moved
   past the tag, which is fine), and both artifacts are attached.

### CocoaPods (Read-Only Trunk)

Continue only after the GitHub release is published (the podspec's source zip URL
only resolves once the release is public).

CocoaPods Trunk became permanently read-only on 2026-12-02 and no longer accepts
new podspecs. **Do not run `pod trunk push`**; trunk refuses it. Versions through
4.17.0 remain installable from trunk. New versions ship via Swift Package
Manager from the `vX.Y.Z` tag.

The tag build still attaches `Mux-Stats-AVPlayer.podspec` and
`Cocoapods-Mux-Stats-AVPlayer.zip` to the release. CocoaPods users who cannot
move to SPM yet can consume them without trunk, either with a `:podspec =>`
Podfile entry that points at the release's podspec asset:

```ruby
pod 'Mux-Stats-AVPlayer', :podspec => 'https://github.com/muxinc/mux-stats-sdk-avplayer/releases/download/vX.Y.Z/Mux-Stats-AVPlayer.podspec'
```

or by adding that podspec to a private specs repo they maintain. Either way,
the podspec's `Mux-Core` dependency must also be resolvable from their spec
sources.

Verify the attached podspec so those paths work:

1. Download the podspec from the release and verify it.
   ```sh
   gh release download vX.Y.Z --pattern 'Mux-Stats-AVPlayer.podspec'
   grep -q "s.version *= *'X.Y.Z'" Mux-Stats-AVPlayer.podspec
   grep -q "releases/download/vX.Y.Z/" Mux-Stats-AVPlayer.podspec
   ```
   Both greps must succeed — the version and source URL match this release.

2. Lint the downloaded podspec with Xcode 26.6 selected for this process only.
   ```sh
   (
     export DEVELOPER_DIR=/Applications/Xcode_26.6.app/Contents/Developer
     xcodebuild -version
     xcrun simctl list runtimes
     pod spec lint Mux-Stats-AVPlayer.podspec
   )
   ```
   Xcode 27 rejects the podspec's iOS and tvOS 12.0 deployment targets (it
   requires 15.0 or later), so lint fails under Xcode 27 even when the podspec
   is correct. Set `DEVELOPER_DIR` per-process as above rather than changing
   the global `xcode-select` path. Do not raise the deployment targets to make
   lint pass: that drops support for older OS versions and is a separate,
   customer-facing change. Confirm Xcode 26.6 has matching iOS, tvOS, and
   visionOS runtimes. Do not bypass a missing-platform failure with skip flags.

3. Report the podspec asset URL in the release summary so CocoaPods users can
   be pointed at it.

**Open decision:** whether Mux hosts its own CocoaPods specs repo for versions
after 4.17.0 has not been decided. This runbook does not assume one. If a
maintainer decides to host one, adding the release podspec to it becomes a new
step here; until then, do not push the podspec anywhere.

### Update Public Docs

After the release is published, update public documentation in a separate PR
when release notes or customer-facing behavior require it.

1. Read the final release notes.
   ```sh
   gh release view vX.Y.Z --repo muxinc/mux-stats-sdk-avplayer --json body,url,name,tagName
   ```

2. Update docs when the release changes customer-facing behavior, setup,
   defaults, installation, or API usage. CocoaPods installation guidance should
   say that trunk stops at 4.17.0 and that newer versions use Swift Package
   Manager or the release's podspec asset. In particular, update the release-notes
   section of the [Monitor AVPlayer guide](https://docs.mux.com/guides/monitor-avplayer#release-notes)
   (its source lives in the internal docs repo). Add a changelog post for
   significant updates. If no docs change is needed, report that decision and why.

3. Open the docs PR from the docs repo's default branch and wait for review.

## Common Pitfalls

- Use `scripts/set-version.sh` to bump the version so `MARKETING_VERSION` and
  `MUXSDKPluginVersion` stay in sync; don't edit them by hand.
- Do not leave `Package.swift` pointing at a local development dependency for a
  release PR.
- Do not create a release branch with a personal or agent prefix. Use
  `releases/vX.Y.Z`.
- Do not create the `vX.Y.Z` tag by hand for a normal release; merging the
  release PR creates it. Tagging by hand will start the publish build early.
- Do not upload release artifacts by hand. The tag build attaches them; if it
  fails, fix the build rather than working around it.
- Do not publish the GitHub release before reviewing the attached artifacts.
- Do not run `pod trunk push`. CocoaPods Trunk has been read-only since
  2026-12-02; the push is refused, and nothing in this runbook depends on it.
  Do not try to register, re-authorize, or retry past the refusal.
- Do not lint the released podspec under Xcode 27 — it rejects the 12.0
  deployment targets. Run `pod spec lint` with `DEVELOPER_DIR` pointed at
  Xcode 26.6 for that process, and do not raise the targets to get past it.
- Do not lint the podspec before the GitHub release is published — its source
  URL will not resolve while the release is a draft.
- Do not publish the auto-drafted release notes if a maintainer edited the final notes.
