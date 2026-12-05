# Code Signing Policy

Free code signing provided by [SignPath.io](https://about.signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

## Scope

SignPath signing is used for EFIBootEditor Windows release binaries built by GitHub Actions from the [Neverous/EFIBootEditor](https://github.com/Neverous/EFIBootEditor) source repository.

The signed Windows artifacts are:

- the Windows installer
- `efibooteditor.exe` binary

Bundled third-party DLLs are not signed with the SignPath subscription. They are included as open-source runtime dependencies produced by the CI build.

Release signing requests are submitted from GitHub-hosted Actions runners and require manual approval in SignPath before release-signed artifacts are published.

## Roles

- Committers and reviewers: [Maciej Szeptuch](https://github.com/Neverous)
- Approvers: [Maciej Szeptuch](https://github.com/Neverous)

## Privacy

This program will not transfer any information to other networked systems.
