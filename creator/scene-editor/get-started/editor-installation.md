---
title: Creator Hub Installation
description: How to install the scene editor.
---

# Creator Hub Installation

![Creator Hub](../../images/editor/icon-creator-hub.webp)

Download the Creator Hub [HERE](https://decentraland.org/download/creator-hub).

## Supported systems

The Creator Hub runs on:

* **macOS 13 (Ventura) or newer**, on Apple silicon and Intel Macs.
* **Windows**, 64-bit.
* **Linux**, 64-bit (x64), as an AppImage or a `.deb` package. The AppImage runs on most distributions, and the `.deb` package installs on Debian and Ubuntu. Both need glibc 2.35 or newer, which Ubuntu 22.04 and later have.

Each release's installers are also listed on the [Creator Hub releases](https://github.com/decentraland/creator-hub/releases) page on GitHub.

## Updating the Creator Hub

The Creator Hub application checks for updates every time you open it, and self-updates if there's a new version available.

You can also check for updates manually. For this,

1. Click the Creator Hub logo in the top-left corner of the screen to open the main menu.
2. Click **Check for Updates**.

![The Creator Hub main menu, opened from the logo in the top-left corner, with the options About Creator Hub, Check for Updates, Settings, Report an issue, and Help & Support.](../../images/editor/main-menu.webp)

The main menu is also where you find the app **Settings**, **Report an issue** to tell the team about a problem without leaving the app (see [Report a Bug](../../sdk7/debugging/report-bug.md#report-an-issue-from-the-creator-hub)), and links to get support.

## Editing code

If you also plan on reading and editing code in your scene, you'll also need to install either:

* <img src="../../images/editor/vscode.webp" alt="VS Code" data-size="line"> [Visual Studio Code](https://code.visualstudio.com/): This is the recommended option for experienced developers.
* <img src="../../images/editor/cursor-icon.webp" alt="Cursor" data-size="line"> [Cursor AI](https://www.cursor.com/): This is a powerful code editor that is integrated with AI. It lets you pick different AI models to help you write code; a free tier is available, and more advanced models require a paid plan. This is a good option for developers who are new to Decentraland or TypeScript, or if you want to save time writing code.

You may need to select your Code Editor in the settings of the Creator Hub. To do this,

1. Click the Creator Hub logo in the top-left corner of the screen and select **Settings**.
2. Open the **EDITOR** tab.
3. Under **Code editor of choice**, select your Code Editor. You may find your editor listed in the dropdown, or you may need to select **Choose from your device...** to find it.

![The EDITOR tab of the Settings dialog, with Visual Studio Code as the code editor of choice, the Play Options and App Warnings checkboxes, and the Use the Bevy renderer switch.](../../images/editor/settings-editor.webp)

### AI skills

If you plan to use an AI agent to help you write code, we recommend installing the Decentraland SDK skills. These are ready-made instruction sets that teach your AI agent how to work with the Decentraland SDK, so it makes fewer mistakes and gives better results from the very first prompt. To install all of them, run the following command in your scene project's folder:

```bash
npx skills add decentraland/sdk-skills --all
```

See [Vibe coding](../../sdk7/getting-started/vibe-coding.md) for more details on installing specific skills and how to use them.

## Troubleshooting

If you run into issues, see the [troubleshooting](../../sdk7/debugging/troubleshooting.md) section.
