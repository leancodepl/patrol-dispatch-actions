# Patrol Dispatch actions

GitHub Actions for Patrol Dispatch.

## create-build

`create-build` builds the app in develop mode and keeps the build with Patrol Dispatch, unless a
kept build already fits the checkout. Patrol Dispatch refuses a session or test run on a commit
that no kept build fits.

Put the action in `.github/workflows/patrol-dispatch-build.yml` on your default branch, after your
toolchain steps. The job authenticates with the workflow's identity token, so the workflow needs
`id-token: write` and no secret. If the workflow is missing, your project's settings page in the
Patrol Dispatch dashboard links to GitHub with the whole workflow already written.

```yaml
permissions:
  contents: read
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      # Your toolchain steps: Java, Flutter and `flutter pub get`.
      - uses: leancodepl/patrol-dispatch-actions/create-build@v0
```

[`action.yml`](create-build/action.yml) describes the inputs.

### An iOS build

Once iOS builds are enabled for your team, Patrol Dispatch keeps them too. Add a job on
`macos-latest` beside the Android one, in the same `patrol-dispatch-build.yml`, since the job
authenticates as that workflow. Pass it the same dart-defines as the Android job.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    # The Android job above.
  build-ios:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      # Your toolchain steps: Flutter and `flutter pub get`.
      - uses: leancodepl/patrol-dispatch-actions/create-build@v0
        with:
          platform: ios
```

The iOS build also needs:

- `PATROL_INTEGRATION_TEST_IOS_RUNNER(RunnerUITests)` in `ios/RunnerUITests/RunnerUITests.m`.
  Build-time test discovery is not supported on iOS, so the build refuses its static runner.
- For a flavored app, `patrol.ios.flavor` or `patrol.flavor` in `pubspec.yaml`.
- On CocoaPods, a committed `ios/Podfile.lock` that the job's `pod install` leaves unchanged. The
  upload refuses a build whose `ios/` differs from its commit. A Patrol project on static
  libraries also needs `use_modular_headers!` in `ios/Podfile`.
- On Swift Package Manager, `FlutterGeneratedPluginSwiftPackage` under
  **RunnerUITests > General > Frameworks and Libraries**, as Patrol's setup says. Without it the
  build fails with `Module 'patrol' not found`.
- On Swift Package Manager with plugins that still come from CocoaPods, `RunnerUITests` left out
  of `ios/Podfile`, on Runner's `Flutter/Debug.xcconfig` and `Flutter/Release.xcconfig`.
  CocoaPods' `Pods-Runner-RunnerUITests` configurations leave `FLUTTER_ROOT` empty, so the
  `xcode_backend` phases fail with `/bin/sh: /packages/flutter_tools/bin/xcode_backend.sh: No
  such file or directory`.
- On Swift Package Manager with plugins that still come from CocoaPods, `OTHER_LDFLAGS = ""` on
  `RunnerUITests`. `Flutter/Debug.xcconfig` includes the app's CocoaPods link flags. Without the
  setting, the test runner links the pods' frameworks without embedding them, and fails to load
  with `Library not loaded: @rpath/...`.
- On Swift Package Manager, when linking fails with `ld: framework 'XCTest' not found`,
  `ENABLE_TESTING_SEARCH_PATHS = YES` on `Runner`. Patrol's package links XCTest into the app.

When the build fails in Xcode, the job's log shows the `error:` lines of `xcodebuild`.

## Versions

`v0` points at the newest `0.y.z` release. No input is removed or renamed behind `v0`, and no
behavior changes in a way that breaks a workflow. Such a change ships as `v1`.

To pin a commit instead, write the version beside it. Dependabot then updates both:

```yaml
- uses: leancodepl/patrol-dispatch-actions/create-build@<commit sha> # v0.1.0
```

The action installs the newest Patrol Dispatch CLI from the control plane in every job. A fix to
the CLI reaches you without a new version of the action.

[`CHANGELOG.md`](CHANGELOG.md) lists every release.

## Releasing

1. Open a pull request that moves the `Unreleased` entries in `CHANGELOG.md` under
   `## [0.y.z] - <date>` and updates the links at the bottom of the file. Merge it.
2. Publish the release from the merge commit:

   ```bash
   gh release create v0.y.z -R leancodepl/patrol-dispatch-actions --target <commit sha> --title v0.y.z --notes "<the version's section>"
   ```

3. Move `v0` to the same commit:

   ```bash
   gh api -X PATCH repos/leancodepl/patrol-dispatch-actions/git/refs/tags/v0 -f sha=<commit sha> -F force=true
   ```

A published release is immutable, so a mistake ships as the next version.
