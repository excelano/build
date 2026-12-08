# build

build runs Excelano's release builds on GitHub's hosted runners, so a release does not wait on a machine in the office or compete with other work for it. The apps in `excelano/shipping` dispatch its workflows, wait for the run, and download what it built: `build-release` for the Windows and Mac builds a repository's `ship.toml` lists under `runner`, and for every iOS archive; `ship-appstore` for an iOS upload; `ship-macstore` for a Mac App Store upload when `runner` lists `mac`. Nobody runs them by hand in the course of a release.

## Workflows

`windows` and `macos` check out a repository at a commit, give `main` that commit, and run the script `build-release` generates for the build, the same script it runs over ssh on a machine of its own (cmd on `windows-2025`, sh on `macos-26`). The script leaves its artefacts in `out-<name>`, which the run keeps as its `out` artifact. For a Flutter app, `windows` first installs the Flutter version `build-release` names, the one installed where the release runs, and clears `JAVA_HOME`, since the jni package builds a `dartjni.dll` Windows never loads whenever CMake finds a JDK.

`ios` checks out an app's repository at a commit, signs every target under the app's bundle id with the runner's Apple Distribution certificate and the App Store profile for that bundle id, and keeps the exported `.ipa` as the run's `ipa` artifact. Its `flutter` input names the Flutter version for a Flutter app: the runner installs it, generates the iOS project's Flutter files, and archives `<app>/ios/Runner.xcodeproj`, naming the `.ipa` after the app's display name rather than Flutter's `Runner`. It runs on the `xcode-27` image, because App Store Connect takes only builds made with a current SDK.

`upload` takes the `.ipa` attached to an app's GitHub release, validates it with `altool` and uploads it. A validation refused as a duplicate build number counts as uploaded, because App Store Connect's build list can trail an upload by minutes.

`macstore` takes the unsigned Mac executable attached to a release, builds and signs the app and its installer package with the repository's `packaging/macos/build-app.sh --store`, validates the package and uploads it, with the same handling of a duplicate. Its `upload` input set to `false` stops after validating, which tests the signing without sending anything.

A macOS job left queued for about fifteen minutes is cancelled by GitHub before any runner takes it; the apps dispatch it again.

## What the repository holds

`DIST_P12` is an Apple Distribution identity and `MAC_INSTALLER_P12` a Mac Installer Distribution identity, each with its password in a `_PASSWORD` secret, whose keys exist only here, so revoking either certificate in the developer portal cuts the runner off without touching any other machine. `ASC_KEY_P8` is an App Store Connect API key with the App Manager role, named by the `ASC_KEY_ID` and `ASC_ISSUER_ID` variables. The Windows builds are unsigned: the Microsoft Store signs an MSIX on submission, and winget takes the zip as it is.

The other secrets hold the untracked files a build reads, such as the Google OAuth client a desktop app is built with, which ends up inside every copy of the app but stays out of the app's repository so secret scanning has nothing to flag. Each repository that needs any has one secret named after it (`UNITEMPO_FILES`), a JSON object of its files' base64-encoded contents. `windows` looks up only the secret its run names: a run that reads every secret, through `toJSON(secrets)`, is held by GitHub as `action_required` and never starts. `build-release` sets it from the files in the release's checkout before every build, so the checkout's copies are the ones of record.

Being public, the repository checks out only public repositories, and its runner minutes are free.

## Profiles

The runner reads profiles and never makes them. An iOS app's App Store profiles have to list the runner's certificate, which `provision-appstore` arranges by putting every Distribution certificate the team holds on each profile it makes; when `ios` stops with no profile for a bundle id, run `provision-appstore` in the app's repository. A Mac app's Mac App Store profile for the runner is named after the app's own with `Runner` appended and lists the runner's certificate, not the Mac Mini's, so the Mac's profiles are left as they are.
