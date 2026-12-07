# build

build runs Excelano's release builds on GitHub's hosted runners, so a release does not wait on a machine in the office or compete with other work for it. `build-release` in `excelano/shipping` dispatches its workflows for a repository whose `ship.toml` names `runner` as the machine, waits for the run, and downloads what it built; nobody runs them by hand in the course of a release.

The `windows` workflow checks out a repository at a commit, gives `main` that commit, and runs the cmd script `build-release` generates for the build, the same script it runs over ssh on a Windows machine of its own. The script leaves its artefacts in `out-<name>`, which the run keeps as its `out` artifact.

## What the repository holds

Nothing secret. The Windows builds are unsigned: the Microsoft Store signs an MSIX on submission, and winget takes the zip as it is. Being public, the repository checks out only public repositories, and its runner minutes are free.
