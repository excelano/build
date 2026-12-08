# build

build runs Excelano's release builds on GitHub's hosted runners, so a release does not wait on a machine in the office or compete with other work for it. `build-release` in `excelano/shipping` dispatches its workflows for a repository whose `ship.toml` names `runner` as the machine, waits for the run, and downloads what it built; nobody runs them by hand in the course of a release.

The `windows` workflow checks out a repository at a commit, gives `main` that commit, and runs the cmd script `build-release` generates for the build, the same script it runs over ssh on a Windows machine of its own. The script leaves its artefacts in `out-<name>`, which the run keeps as its `out` artifact. For a Flutter app it first installs the Flutter version `build-release` names, the one installed where the release runs.

## What the repository holds

No signing keys. The Windows builds are unsigned: the Microsoft Store signs an MSIX on submission, and winget takes the zip as it is. Being public, the repository checks out only public repositories, and its runner minutes are free.

Its Actions secrets hold the untracked files a build reads, such as the Google OAuth client a desktop app is built with, which ends up inside every copy of the app but stays out of the app's repository so secret scanning has nothing to flag. Each repository that needs any has one secret named after it (`UNITEMPO_FILES`), a JSON object of its files' base64-encoded contents. The workflow looks up only the secret its run names: a run that reads every secret, through `toJSON(secrets)`, is held by GitHub as `action_required` and never starts. `build-release` sets it from the files in the release's checkout before every build, so the checkout's copies are the ones of record and the secret matches them at every build.
