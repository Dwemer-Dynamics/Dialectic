<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/dialectic-title-dark.png">
    <img src="assets/readme/dialectic-title-light.png" alt="DIALECTIC" height="96">
  </picture>
</p>

<p align="center"><b>AI Framework for Fallout: New Vegas and Tale of Two Wastelands.</b></p>

<p align="center">
  <a href="https://www.nexusmods.com/newvegas/mods/99233?tab=files"><img src="https://img.shields.io/badge/Download%20Dialectic-Nexus%20Mods-d98f40?style=for-the-badge" alt="Download Dialectic on Nexus Mods"></a>
  <a href="https://dwemerdynamics.com/dialectic/installation/"><img src="https://img.shields.io/badge/Install%20guide-dwemerdynamics.com-555?style=for-the-badge" alt="Install guide"></a>
  <a href="https://discord.gg/NDn9qud2ug"><img src="https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://www.patreon.com/DwemerDynamics"><img src="https://img.shields.io/badge/Patreon-Support-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon"></a>
</p>

<p align="center">
  <a href="https://github.com/Dwemer-Dynamics/DwemerDistro-Installer/releases/latest"><img src="assets/readme/download-dwemerdistro.png" alt="Download DwemerDistro" width="440"></a>
</p>

## What is Dialectic?

Dialectic is a powerful AI roleplay mod for Fallout: New Vegas and Tale of Two Wastelands. Any NPC can talk with you by voice or text, remember you and react to the world around them.

- **Talk your way.** Speak through a microphone or type in the in-game chatbox, in the Mojave or the Capital Wasteland.
- **Wasteland characters.** Humans, ghouls, super mutants and robots join in automatically, grounded by their biographies, factions and SPECIAL.
- **They know the world.** Location, quests, nearby people, weather, time and equipment shape every reply.
- **Living conversations.** Nearby NPCs keep talking with each other, and you can cut in at any time.
- **Voices and memory.** Fallout voice types, lip sync, subtitles and 3D audio, plus memories and profiles that grow over your playthrough.

## Get started

You need Fallout: New Vegas on Windows. Tale of Two Wastelands is supported but not required.

1. **Install [DwemerDistro](https://github.com/Dwemer-Dynamics/DwemerDistro-Installer/releases/latest).** It runs the Dialectic server. Follow the [install guide](https://dwemerdynamics.com/dialectic/installation/).
2. **Install the Dialectic server.** In the DwemerDistro **Quickstart**, click **Update Distro**, select **Dialectic**, click **Install Selected Mods**, then **Continue to Start Server**.
3. **Set up your AI.** On the **Mods** page, click **DIALECTIC Webpage**. In the web Quickstart, paste an [OpenRouter](https://openrouter.ai/) key, pick your voice services and click **Save and Continue**.
4. **Install the required mods.** Follow the [required mods list](https://dwemerdynamics.com/dialectic/installation/#RequiredMods), including xNVSE, JIP LN NVSE and the Mod Configuration Menu.
5. **Install Dialectic and play.** Download the main Dialectic archive and the Custom INI archive from [Nexus Mods](https://www.nexusmods.com/newvegas/mods/99233?tab=files). Install both in Mod Organizer 2 with Custom INI after Dialectic, enable `Dialectic.esp`, then start the game.

## Help

- [FAQ](https://dwemerdynamics.com/dialectic/faq/)
- [Log files and debugging](https://dwemerdynamics.com/dialectic/log-files-and-debugging/)
- [Linux setup](https://dwemerdynamics.com/dialectic/linux-setup-guide/) and [remote hosting](https://dwemerdynamics.com/dialectic/remote-hosting-guide/)
- Still stuck? Ask in [Discord](https://discord.gg/NDn9qud2ug).

<details>
<summary><b>For developers</b></summary>

For AI assistants and coding agents, start with [AGENTS.md](AGENTS.md).
The [bundled guides](Mod/Data/docs/Dialectic/AGENTS.md) cover troubleshooting,
builds and custom integrations and are included in the installed mod.

Dialectic is the Fallout: New Vegas and Tale of Two Wastelands client for AI
NPC interaction.

- `Plugin/`: native 32-bit xNVSE plugin source for `dialectic.dll`.
- `Mod/Data/`: deployable ESP, MCM, JIP script-runner, UI, and voice assets.
- `docs/`: native-runtime migration and validation records.

### Requirements

#### Game and Runtime

- [Fallout: New Vegas](https://store.steampowered.com/app/22380/Fallout_New_Vegas/).
  [Tale of Two Wastelands](https://taleoftwowastelands.com/) is supported but
  is not required; `Dialectic.esp` only has `FalloutNV.esm` as a master.
- [xNVSE 6.3.3 or newer](https://github.com/xNVSE/NVSE/releases).
- [JIP LN NVSE Plugin 57 or newer](https://www.nexusmods.com/newvegas/mods/58277).
- [JohnnyGuitar NVSE 5.17 or newer](https://www.nexusmods.com/newvegas/mods/66927).
- [SUP NVSE 8.55 or newer](https://www.nexusmods.com/newvegas/mods/73160) is
  required for the optional PipVision screenshot-context hotkey.
- [ITR NVSE 1.0.0 or newer](https://www.nexusmods.com/newvegas/mods/96922).
  Dialectic uses its dialogue and sound events to capture and suppress vanilla
  dialogue correctly while AI speech is playing.
- [Microsoft Visual C++ 2015-2022 Redistributable (x86)](https://aka.ms/vs/17/release/vc_redist.x86.exe).
  The 32-bit runtime is required even on 64-bit Windows.

#### MCM

The in-game configuration menu and hotkey binding require the current versions
of:

- [The Mod Configuration Menu](https://www.nexusmods.com/newvegas/mods/42507).
- [MCM Extender](https://www.nexusmods.com/newvegas/mods/93642).
- [ShowOff xNVSE](https://www.nexusmods.com/newvegas/mods/72541) and
  [UIO](https://www.nexusmods.com/newvegas/mods/57174), which are requirements
  of MCM Extender.

Install these framework mods before Dialectic. Hotkeys are unbound by default,
so MCM is part of the supported installation rather than an optional convenience.

#### Server

Dialectic requires a running, matching-version
[DialecticServer](https://github.com/Dwemer-Dynamics/DialecticServer), normally
installed and managed through DwemerDistro. The client can use launcher
autodiscovery or a manually configured server address in
`dialectic_custom.ini`.

### Build

```powershell
cd Plugin
cmake --preset x86-release
cmake --build --preset x86-release
```

Fallout: New Vegas is 32-bit, so release builds must use the Win32/x86 preset.

Validate the tracked package before release:

```powershell
powershell -ExecutionPolicy Bypass -File Plugin\tests\verify-release-tree.ps1
```

### Development Flow

Changes move through `feature/* -> unstable -> dev -> dialectic`. Open normal
pull requests against `unstable`; promotion pull requests move the accumulated
changes from `unstable` to `dev`, then from `dev` to the release branch
`dialectic`. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full policy.

### Voice Samples

Dialectic does not distribute voice audio extracted from Fallout game files.
`Mod/Data/Dialectic/fallout_builtin_voices.csv` maps voice types to samples in
the installed game's `Data/Sound/Voice` tree. Dialectic imports those samples
when an NPC is encountered.

### Runtime

JIP LN runs `Mod/Data/NVSE/Plugins/scripts/ln_DialecticBootstrap.txt` once for
each new game or loaded save. That script is the single owner of runtime bridge
registration. Hotkeys are unbound by default and configured through MCM.

Other xNVSE mods can use Dialectic's actor-bound public events for exact TTS,
contextual speech, reactions, questions, prompt opening, and deterministic
follower control. See [Public xNVSE Event API](docs/XNVSE_EVENT_API.md).

</details>

## License

See [LICENSE](LICENSE).

<p align="center"><a href="https://dwemerdynamics.com"><sub>A Dwemer Dynamics project</sub></a></p>
