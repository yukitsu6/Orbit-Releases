# Orbit · Windows 11 x64

[日本語](README.md) · [User guide](manual.en.md) · [Release notes](RELEASE-NOTES.md)

Orbit is an independent Windows browser for organizing the official ChatGPT and Codex websites by project. It is not affiliated with or endorsed by OpenAI. This repository is for distribution only. The application source is private.

## Features

- Name tabs, group them by project and work in separate windows or split views.
- Adjust interface and page zoom independently. Choose colors and switch between English and Japanese.
- View memory use and request lighter resource use for hidden tabs. Mark running tasks and pending approvals manually. Orbit never automatically suspends tabs or approves actions.

## Installation

Requires Windows 11 x64, internet access and both runtimes below.

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/download/dotnet/10.0) · [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

1. Once published, download Orbit-v0.2.1-win-x64.zip and its .sha256 file from [Releases](https://github.com/grimoire1520-code/Orbit-Releases/releases). GitHub's automatic Source code archives contain documentation only.
2. In PowerShell in the download directory, run `Get-FileHash .\Orbit-v0.2.1-win-x64.zip -Algorithm SHA256` and compare Hash with the first value in the .sha256 file. Stop if they differ.
3. Close any older version, extract to a new folder, read the [license](LICENSE.txt) and launch Orbit.exe.
4. Sign in on the official website with your own account. Open Settings → User guide for details.

## Known limitations

The executable is unsigned. Keep Windows protections enabled. Embedded Google sign-in is unavailable. Use a regular browser if your registered sign-in method is unavailable. Session continuity, live image delivery and AI recognition remain unverified. Drafts and attachments can be lost on exit. Memory savings vary.

## License

Orbit is free to use. Modification and redistribution are prohibited. See [third-party notices](THIRD-PARTY.md) and [original terms](licenses/). External services have separate terms, fees and usage limits.
