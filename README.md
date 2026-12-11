# Awaken: Street Fighter 6

Awaken runs AI sparring opponents and an in-game overlay inside Street Fighter 6 for offline Training Mode and offline Versus Mode. It is distributed by Trygentic, Inc. and is in beta.

This repository holds the release notes, license, and public builds. It does not hold source code.

## Install

Install and launch through the Unrest Launcher. Download Unrest from [unrest.ai/download](https://unrest.ai/download), sign in, open the Awaken Games directory, and install Street Fighter 6.

## Required game data

You must own a legal Steam installation of Street Fighter 6 (Steam AppID `1364780`). Use Auto-Detect Steam Install and the one-click REFramework mod kit installer in the Unrest Launcher to connect Awaken to your local game directory.

This software operates in offline Training Mode and offline Versus Mode only. It refuses to take control in any online mode (Ranked, Casual, Battle Hub, or Custom Room). No Capcom game files, binaries, or assets are included.

## Features

- Four AI difficulty levels: Beginner, Intermediate, Expert, and Master.
- In-game menu and live overlay showing match and decision state.
- Shared configuration with the Unrest Launcher.

## Platforms

Release `v0.1.0-beta.1` currently attaches macOS Apple Silicon (`macos-arm64`) archives. Windows and Linux builds are coming in follow-up CI releases.

## License

The Awaken runtime binaries and scripts in this release are distributed under the Awaken Runtime License in [LICENSE.md](LICENSE.md). Personal, non-commercial use is free. Commercial use requires a paid Trygentic subscription. You may not redistribute the runtime, extract its models or decision logic, or bypass its license checks. The license text in [LICENSE.md](LICENSE.md) governs.

REFramework is third-party software licensed under the MIT License. See [LICENSE.md](LICENSE.md) for details.

## Problems and feedback

Report problems on the [Issues](https://github.com/trygentic/awaken-sf6/issues) page. Do not attach game files or proprietary assets.
