---
title: Vibe Coding with AI
description: >-
  Build your scene by chatting with AI: with the AI Assistant in the Creator
  Hub, or with Claude Code, ChatGPT, Cursor and other tools.
---

# Vibe Coding with AI

Pick the tool you want to work with. You can switch between them at any time, they all edit the same scene folder.

| Tool | Choose it if |
| --- | --- |
| [AI Assistant](#ai-assistant) in the Creator Hub | You want the easiest start. It sees the scene you have open and edits it live. |
| [Desktop AI app](#use-a-desktop-ai-app) | You already use the Claude or ChatGPT app. |
| [Code editor](#use-a-code-editor-with-ai) | You want to read and edit the code too. |

Whichever you pick:

1. **Give it the Decentraland skills**, so it knows how the SDK works. The Creator Hub installs them for you, or [install them yourself](#install-skills-for-any-ai-agent).
2. **[Install Blender](#create-3d-models-with-blender)**, so it can make 3D models.
3. **Ask for one thing at a time**, and preview each change. See [prompts to copy](#prompts-to-copy).

To connect your agent to creative tools such as Affinity, Blender and REAPER, see [Configuring MCPs](configuring-mcps.md).

## AI Assistant

The AI Assistant is a chat panel inside the Creator Hub. It sees your open scene and edits it for you.

1. Open a scene in the Creator Hub and click the **AI Assistant** button (the sparkles icon) in the top bar.

![The editor top bar, with the scene name on the left and the AI Assistant, Optimize, Code, Play and Publish buttons on the right.](../../images/editor/editor-top-bar.webp)

2. The first time, [connect a coding CLI](#connect-a-coding-cli), such as Claude or Codex. The assistant runs on your subscription to that tool.
3. Type what you want, for example: "Add a wooden door here that opens when a player clicks it", and send it.
4. Watch the changes appear on the canvas. If you don't like them, click **Undo AI changes** on the reply.

![The AI Assistant panel when first opened: a New Chat dropdown and a CLI dropdown reading Claude at the top, a welcome message, an About AI usage card, the Ask Assistant input, and the Plan Game and Promote Game quick actions.](../../images/editor/ai-assistant-panel.webp)

{% hint style="warning" %}
**📔 Note**: The assistant runs a coding CLI that you install and sign into, with full access to your machine, the same reach it has in your terminal. Only enable it if you trust what you ask it to do.
{% endhint %}

### What it can do

The assistant works on the scene you have open. It can:

* **Edit the scene**: create and delete entities, change components, place [smart items](../../scene-editor/interactivity/smart-items.md), attach [scripts](../../scene-editor/code/script-component.md), and read and write `scene.json`.
* **Write code** in your scene's files.
* **Run the preview** and drive it: take screenshots, walk around, click things, read the logs, and check performance.
* **Add many items in one step**: ask for a forest or a row of street lights, and one undo takes them all back.
* **Read your selection**, so you can select an entity and say "make this one taller".

Changes are saved as they happen and go into the normal undo history. To take back a whole exchange at once, use **Undo AI changes** on the assistant's reply. For chat history, settings and more, see [More about the AI Assistant](#more-about-the-ai-assistant).

![The AI Assistant panel after a request to rename an entity: the reply lists the tools it ran, describes the result, and shows an Undo AI Changes button beneath it.](../../images/editor/ai-assistant-reply.webp)

While the assistant works, its changes show up live in the entity tree and the canvas.

![The full Scene Editor with the AI Assistant panel docked on the right, next to the properties panel, after it renamed an entity.](../../images/editor/ai-assistant-docked.webp)

### Connect a coding CLI

The assistant does not use an API key of its own. It runs a coding CLI that you install and sign into, so the work is billed to that tool's own subscription.

Four are supported: Claude, Codex, Cursor and Gemini. You install each one with its vendor's own installer, from a terminal.

#### Install a CLI

Run the command for your operating system:

| CLI | macOS and Linux | Windows |
| --- | --- | --- |
| Claude | `curl -fsSL https://claude.ai/install.sh \| bash` | `winget install Anthropic.ClaudeCode` |
| Codex | `curl -fsSL https://chatgpt.com/codex/install.sh \| sh` | `powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 \| iex"` |
| Cursor | `curl https://cursor.com/install -fsS \| bash` | `powershell -ExecutionPolicy ByPass -c "irm 'https://cursor.com/install?win32=true' \| iex"` |
| Gemini | `npm install -g @google/gemini-cli` | `npm install -g @google/gemini-cli` |

You don't have to copy these by hand. The Creator Hub shows the exact commands for your operating system in two places, along with a link to that vendor's install guide:

* The setup card in the chat panel, which appears the first time you open the panel with no CLI connected.
* The settings, on the **AI** tab under **Connect**, in the **Via Terminal** section below each CLI. Each command there has a **Copy** button.

The vendor guides:

* [Claude Code install guide](https://code.claude.com/docs/en/terminal-guide)
* [Codex CLI install guide](https://developers.openai.com/codex/cli)
* [Cursor CLI](https://cursor.com/cli)
* [Gemini CLI install guide](https://www.geminicli.com/docs/get-started/installation)

After installing, click **Recheck** on the chat panel's setup card so the Creator Hub picks up the new CLI, with no need to restart the app. The **AI** tab checks again on its own each time you open it.

{% hint style="warning" %}
**📔 Note**: Claude Desktop is not the same thing as Claude Code. The assistant needs Claude Code, Anthropic's terminal tool, and signing into the desktop app does not sign you into it. If the Creator Hub finds Claude Desktop without Claude Code, it says so and shows you the install command.

Gemini CLI needs a paid Gemini API key, or a Gemini Code Assist Standard or Enterprise license.
{% endhint %}

#### Sign in

| CLI | Sign in |
| --- | --- |
| Claude | `claude auth login` |
| Codex | `codex login` |
| Cursor | `cursor-agent login` |
| Gemini | run `gemini` and follow the prompts |

Run the sign-in command in a terminal. It finishes in your browser.

Codex has a shortcut: if it isn't installed yet, the Creator Hub can install it and sign you in for you. Click **Sign in with Codex** on the chat panel's setup card, or **Sign in** next to Codex under **Connect** on the **AI** tab. The Creator Hub runs the login and opens your browser, and a **Sign out** link then appears in the same place. If you installed Codex yourself with the command above, there is no button: sign in from a terminal like the others.

A green dot and **Connected** next to a CLI mean it is ready to use. If it later asks you to sign in again, see [When an agent asks you to sign in again](#when-an-agent-asks-you-to-sign-in-again). To pay per token instead of using a subscription, see [Bill to an API key instead](#bill-to-an-api-key-instead).

{% hint style="info" %}
**💡 Tip**: If you have more than one CLI signed in, a dropdown in the chat panel lets you switch between them.
{% endhint %}

### Plan or promote your game

A new chat shows two quick actions under the message box:

* **Plan Game**: work out your game's idea and write it down as a plan, saved in `design/gdd.md`.
* **Promote Game**: write social media posts for your scene, collected in a `promote/index.html` page.

Click one to fill the message box with a prompt. Nothing is sent yet: complete it with your own details, then send it. The buttons go away after your first message, and come back when you start a new chat.

Once the files exist, open them from the two icons at the top of the folder tree in the [**Local Assets**](../../scene-editor/build/import-items.md#find-a-file) tab.

For what to fill in, see [Design your experience](dev-workflow.md#design-your-experience) and [Promote](dev-workflow.md#promote).

### Get your scene ready to publish

Before you publish, ask the assistant: "Get this scene ready to publish". It looks for leftovers such as debug settings, unused files and template text you never changed, and tells you what it found. It asks before it deletes anything.

Then follow [Publish Scene](../../scene-editor/publish/publish-scene.md).

### Attach files to a prompt

Sometimes it's easier to show the assistant something than to describe it. You can attach files to any message in three ways:

* Click the paperclip icon on the left of the message box, labeled **Attach files**, and pick one or more files.
* Drag files from your file explorer onto the message box. A **Drop files to attach** hint appears while you drag.
* Paste an image straight from your clipboard, for example a screenshot you just took.

Each attached file shows up as a chip above the message box, with an icon for its kind: image, 3D model (`.glb`, `.gltf`), audio (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.flac`), or a generic file for anything else. Click the **Remove** cross on a chip to drop it before sending. You can attach up to 8 files to a single message, and you can send attachments with no text at all.

Files you drag in or pick from disk are handed to the assistant by their real path, so nothing is copied and there is no size limit. The assistant can look at images directly, and it can reference a model or audio file by its path when it writes scene code. Pasted images have no file on disk, so the Creator Hub saves them to a temporary file first; those are capped at 8 MB each.

If your Claude CLI is too old, the panel shows a warning. Run `claude update` in a terminal to fix it.

### Point at an asset in your prompt

Attaching a file sends its contents. Mentioning an asset is lighter: it just tells the assistant which asset in your project you mean, so you can say "use this one" instead of typing out a path.

With the assistant open, double-click any asset in the **Local Assets** tab. It appears as a chip above the message box, reading **Asset: _filename_**, or **Built-in animation: _name_** for one of the built-in avatar animations.

* Mention as many assets as you like. Each one gets its own chip and its own **Remove** cross.
* Mentions sit next to the **Selection** chip, so you can point at an entity in your scene and an asset at the same time: "put this animation on that NPC".
* Mentions apply to your next message only. They clear once you send it.

{% hint style="info" %}
**💡 Tip**: Selecting the Scene root counts as selecting nothing, so it is never sent to the assistant. Select a real entity when you want the assistant to act on it.
{% endhint %}

### Record what you say and do

Sometimes it's easiest to show the assistant what you mean while you talk: "delete this one", "make that twice as big". The **Record** button next to **Send** records your voice together with what you do in the editor, so the assistant can tell what "this" and "that" point at. It's in the docked panel and in the popped-out chat window, and only appears while the AI Assistant is on.

1. Click **Record**. The first time, a dialog explains what is recorded and kept. Click **Got it** to continue. On macOS, the system also asks for access to your microphone.
2. Talk while you work. The assistant gets a timeline of your clicks, selections, edits, menus and searches, what is under your pointer, and, with the [Bevy renderer](../../scene-editor/get-started/about-editor.md#scene-renderer), what appears and disappears while the scene plays.
3. Click **Stop** or **Send** when you're done. Your speech is transcribed and becomes the message, added after anything you already typed, and the action timeline goes with it.

A recording stops by itself after 10 minutes. To throw one away instead of sending it, click **Discard recording**.

Recording uses your system's default microphone. To use another one, change the input device in your system's sound settings.

#### What stays on your computer

* Nothing is recorded until you click **Record**. Closing the project or the Creator Hub stops a recording at once.
* Speech is transcribed on your computer. Your first recording downloads the speech-to-text tools, about 270 MB.
* The audio is deleted as soon as the recording ends.
* Only the transcript and the action timeline are sent to your AI provider, and only when you send them. The audio never is.
* The Creator Hub keeps each project's 20 most recent recording sessions, and deletes sessions untouched for 30 days.

## Use a desktop AI app

Point the app at your scene's folder and chat. No code editor or terminal needed:

- **[Claude Code desktop app](https://code.claude.com/docs/en/desktop-quickstart)**: open the Claude app and pick the **Code** tab. Choose **Local**, then select your scene's folder. Claude Code needs a paid plan.
- **[ChatGPT desktop app](https://chatgpt.com/download/)**: choose **Codex** in the sidebar, then add a project and select your scene's folder.

To get started:

1. Open the Creator Hub and create or open a scene. If it offers to install the Decentraland skills, accept: both apps find them in your scene's folder. You can also [install them yourself](#install-skills-for-any-ai-agent).
2. Open the same scene folder in the AI app.
3. Describe what you want, then run a preview to see the result.

If you keep the scene open in the Creator Hub, you can also let these apps edit it live, so their changes show up on the canvas. See [Edit the open scene from another tool](#edit-the-open-scene-from-another-tool).

## Use a code editor with AI

This works with [Cursor](https://www.cursor.com/), or VS Code with GitHub Copilot or Claude Code.

1. Open your scene in the Creator Hub. If it offers to install the Decentraland skills, accept.
2. Click the **Code** button to open the scene in your code editor.
3. Ask the editor's AI chat for changes. The preview updates each time a file is saved.

## Prompts to copy

Change the details to fit your scene:

| To | Ask |
| --- | --- |
| **Place things** | "Add a row of six street lights along the path, 4 meters apart." |
| **Make something interactive** | "Add a door at position (8, 0, 8) that opens with a rotation animation when clicked, and plays a creak sound effect." |
| **Connect two items** | "Make the red button on the table trigger the elevator to go up." |
| **Add a character** | "Add a shopkeeper behind the counter who greets players and sells three items." |
| **Build a UI** | "Add a scoreboard UI in the top-right corner that also fits on a phone." |
| **Add sound or video** | "Play quiet forest sounds in the whole scene, and put a video screen on the back wall." |
| **Go multiplayer** | "Sync the doors, so all players see the same ones open. Keep the scores on the Multiplayer Server, so nobody can cheat." |
| **Fix a bug** | "The elevator doesn't move when I step on it. Read the logs and tell me why, then fix it." |
| **Speed it up** | "Find what's slowing the scene down, fix it, and show me before and after measurements." |

### Get better results

- **Be specific.** "Make my scene better" gives the AI nothing to work with. Say what, where, and what should happen.
- **Split big requests into steps.** For example:
  1. "Add a scoreboard UI in the top-right corner"
  2. "Add a counter that increases when the player clicks the target"
  3. "Display the counter value on the scoreboard"
- **Preview after each change**, then say what to adjust: "Move the NPC 2 meters to the left and make it face the player". Click **Play** in the Creator Hub, or run `npm run start`.
- **Ask it to prove the result**: "Play it through and confirm that it can be won". See [Let the AI see your scene in-world](#let-the-ai-see-your-scene-in-world).
- **Guide it through complex game logic** one rule at a time, and test each rule before adding the next.
- **Mind the [scene limits](../optimizing/scene-limitations.md)**: ask it to check triangle counts, file sizes and parcel boundaries, on phones too.

### Build a whole game from one prompt

Try these on a fresh copy of the [SDK7 scene template](https://github.com/decentraland/sdk7-scene-template/).

A labyrinth:

```
Scrap the current scene code and make a small, simple labyrinth game in 1 parcel. The walls can be cubes, and they should have collision.

The game starts when the player enters the labyrinth at point A, and finishes when they exit at point B, the only exit.

Add 3 different doors in the maze that players must open by clicking them.

Verify that the player can actually play and win.
```

A platformer:

```
Scrap the current scene code and build a simple platformer game.

Verify that the game can be won before considering it finished.
```

## Create 3D models with Blender

AI agents can create and edit 3D models for your scene, not only place existing ones. They do it through [Blender](https://www.blender.org/download/), a free 3D modeling tool, so we recommend you download and install it, even if you never open it yourself.

There are two ways for an agent to use Blender:

- **In the background**: the agent writes a script and runs it in Blender without opening its window (also called "headless"). You only need Blender installed. This is the simplest way to start.
- **In your open Blender window**: with the [Blender MCP server](https://www.blender.org/lab/mcp-server/), the agent works in the Blender that you have open. You see the model as it's built, and can edit it too. It takes some extra setup.

The `add-3d-models` skill teaches the agent both ways, and what a model needs to work in Decentraland: scale, colliders, textures and triangle count. For example, ask:

> "Model a low-poly wooden market stall in Blender, about 3 meters wide, with a striped canopy and a simple collider. Export it to my scene and place it next to the fountain."

> "The statue is too heavy. Reduce its triangles in Blender, keep its shape, and show me before and after."

If the agent says it can't find Blender, tell it where you installed it.

Simple, stylized props are a good fit. For detailed characters or organic shapes, expect several rounds, or start from an existing model. See [Useful Resources](useful-resources.md#3d-art-assets) for asset libraries and generative AI tools that make 3D models, and always check the result in a preview.

## Edit the open scene from another tool

If you already work in Claude Code, Cursor, Codex, or another tool that speaks MCP, you can connect it to the scene you have open in the Creator Hub, so its changes show up live on the canvas. MCP (Model Context Protocol) is a standard way for an AI tool to call out to another program.

This is off by default. To turn it on:

1. Open the main menu from the Creator Hub logo, select **Settings**, and go to the **AI** tab.
2. Switch on **Allow other AI apps to edit your scenes**.

![The AI tab of the Settings dialog with Allow other AI apps to edit your scenes switched on, showing the configuration box with the server URL and a hidden token, and a copy button.](../../images/editor/ai-settings-external-access.webp)

This switch is separate from **Enable AI Assistant**: the built-in assistant doesn't need it, and turning it off doesn't affect the assistant.

### Connect Claude Code

While the switch is on, the Creator Hub writes a `.mcp.json` file into the scene you have open in the editor. Claude Code started in that scene's folder reads it and connects on its own, with no setup.

The Creator Hub only writes this file if your scene doesn't already have a `.mcp.json` of its own. It adds the file to your `.gitignore` first, and deletes it when you close the scene, turn the switch off, or quit the Creator Hub.

### Connect any other tool

Below the switch, click **Copy configuration** and paste it into your tool's MCP configuration. It looks like this, with a real port and token filled in:

```json
{
  "mcpServers": {
    "creator-hub": {
      "type": "http",
      "url": "http://127.0.0.1:<PORT>/mcp",
      "headers": { "Authorization": "Bearer <TOKEN>" }
    }
  }
}
```

The Creator Hub also keeps the same details in an `mcp-server.json` file in its application data folder, so tools that know where to look can find them without you copying anything.

### When an AI app asks for access

An AI app on your computer can ask to connect while the switch is off. The Creator Hub then shows **An AI app on this computer wants to see and change your open scene.** Click **Allow** to turn the switch on, or **Don't allow** to keep it off. Nothing connects until you click **Allow**.

### What connected tools can do

A connected tool works on the scene you have open in the editor. When no scene is open, it gets the answer **No scene is open.**

If an outside tool changes the scene while the built-in assistant is answering, **Undo AI changes** on that answer refuses to run, because it would also remove the other tool's changes. Use **Undo** in the editor instead.

{% hint style="warning" %}
**📔 Note**: Only apps on your own computer can connect. The port and the token change every time the Creator Hub restarts. Turning the switch off also replaces the token and disconnects every tool right away, but the port stays the same. If your tool suddenly gets a `401` error, copy the configuration again.
{% endhint %}

## Let the AI see your scene in-world

Let the agent test its own work: it takes screenshots, reads the console, walks the player around, clicks on things, then fixes what it finds and looks again.

The [AI Assistant](#ai-assistant) in the Creator Hub already does this, with nothing to set up. For any other tool, connect it to the **MCP server** of the Decentraland desktop client as described here.

{% hint style="info" %}
**💡 Tip**: Install the `unity-explorer-mcp` skill before trying this. It teaches the agent how to launch the client, frame useful screenshots, cross-check what it sees against the scene's actual state, and recover when the scene stops loading.

```bash
npx skills add decentraland/sdk-skills --skill unity-explorer-mcp
```

{% endhint %}

### What you need

- The **Decentraland desktop client** installed (the same one the Creator Hub launches for previews).
- An AI agent that can connect to MCP servers over HTTP: Claude Code, Cursor, Cline, VS Code with an MCP-capable extension, and others.
- An up-to-date SDK in your scene: run `npm i @dcl/sdk@latest` if the `--mcp` flag below is rejected as an unknown option.

### 1. Launch the scene with the MCP server enabled

From your scene folder:

```bash
npm run start -- --mcp
```

This does what `npm run start` always does (serves your scene at `http://127.0.0.1:8000` and hot-reloads it whenever you save a file), and also launches the desktop client with the MCP server listening on `http://127.0.0.1:8123/unity-explorer-mcp`.

Log in when the client opens. The agent can only start working once you're through the login screen and the world has loaded.

### 2. Connect your AI agent to the server

In **Claude Code**, register it once:

```bash
claude mcp add --transport http --scope user explorer http://127.0.0.1:8123/unity-explorer-mcp
```

In **any other MCP client**, add the server the way that client documents, using these details:

| Setting   | Value                                            |
| --------- | ------------------------------------------------ |
| Transport | Streamable HTTP (not stdio — there's no command to run, the server lives inside the running client) |
| URL       | `http://127.0.0.1:8123/unity-explorer-mcp`        |
| Auth      | None                                              |
| Name      | `explorer`                                        |

Many clients use a JSON config file for this (`.cursor/mcp.json`, `mcp.json`, and similar — check your client's docs for the exact key names):

```json
{
  "mcpServers": {
    "explorer": {
      "type": "http",
      "url": "http://127.0.0.1:8123/unity-explorer-mcp"
    }
  }
}
```

Restart or reload your AI client after registering the server, so it picks up the connection. If the agent says the Explorer tools aren't available, the usual cause is that the client wasn't running when the agent started — reconnect the server (in Claude Code, run `/mcp`) with the Explorer open.

{% hint style="info" %}
**Is this safe?** The server only runs while you launch the client with `--mcp`, only accepts connections from your own machine (`127.0.0.1`), and rejects requests coming from web pages. Nothing is exposed to the internet, and it's completely off in a normal client launch.
{% endhint %}

### 3. Ask for what you want, and let it verify

Ask for work the way you normally would, and ask the agent to check the result:

> "Add a treasure chest at the center of the parcel that opens when clicked, then walk over and click it to confirm the lid animates."

> "The neon sign looks too dim. Take a screenshot, adjust the emissive intensity, and show me a before/after."

> "Something's wrong with the elevator. Walk onto the platform, watch the logs, and tell me why it doesn't move."

Behind the scenes the agent can:

- **See** — take screenshots, read the scene's `console.log` output and errors, check whether the scene loaded or crashed, list the scene's entities and inspect their components, and read the player and camera position.
- **Control** — move and teleport the player, walk in a direction through real collisions, aim the camera, place a free camera for a specific shot, switch camera modes, click on scene objects, send chat messages and `/commands`, trigger emotes, and reload the scene.
- **Measure** — read live counts of the scene's content (triangles, entities, textures, materials, and more) against Decentraland's limits, rank which 3D models contribute the most to that load from any viewpoint, and sample the real frame rate the player experiences at any spot.

### Use it to optimize your scene

The agent can also measure. It can check your scene against the [scene limitations](../optimizing/scene-limitations.md), identify which 3D models are the heaviest, measure the frame rate at specific spots, and, most importantly, re-measure after making changes to prove that they helped:

> "Check if my scene is within Decentraland's content limits, and tell me which budget is closest to the cap."

> "The scene feels choppy near the fountain. Stand there, measure the frame rate, and tell me which models cost the most from that spot."

> "Optimize the scene: find what's dragging the frame rate down, fix it, and show me before and after measurements."

For best results, install the `optimize-scene` skill together with `unity-explorer-mcp`, so the agent also knows Decentraland's optimization best practices. See [Performance Optimization](../optimizing/performance-optimization.md#optimize-with-ai) for more on this workflow, including how to let the agent fix the 3D models themselves in Blender.

### Tips

- **Ask for proof, not claims.** "Verify with a screenshot" or "confirm from the logs" is what makes this workflow pay off. A good agent cross-checks both: pixels can look right while the underlying state is broken, and the reverse.
- **Screenshots cost tokens.** Each screenshot the agent looks at consumes part of its context. If you want a long visual sweep — an animation over time, a walk-through of many spots — ask it to capture frames to files and only read the ones that matter. The `unity-explorer-mcp` skill ships a script that does exactly this.
- **Save once, not five times in a row.** Rapid successive saves can make the client load a half-written bundle and drop the scene entirely, which needs a client restart to recover. Ask the agent to batch its edits into a single save.
- **Keep the client open.** If you close it, the connection dies and the agent loses its eyes. Relaunching with the same command brings it back.
- **Teleports behave differently in local scene development.** Moving between parcels with `/goto` is disallowed there, so the agent should reposition the player within the scene instead of teleporting.

## Debug a Deployed Multiplayer Scene

The `authoritative-server` skill can search persistent server logs, follow logs for a bounded period, and retrieve CPU, memory, and other metrics when you ask it to investigate a deployed scene. Update your skills and the scene's `auth-server` SDK first; see [Scene Insights](../debugging/scene-insights.md) for setup, permissions, and limits.

For example, ask:

> Investigate errors and CPU or memory growth in my deployed multiplayer scene over the last two hours. Use Scene Insights and correlate the logs and metrics with the source code.

You approve the wallet login yourself in the browser. The assistant can then reuse the read-only session; it does not need your private key or session file.

## Install Skills for Any AI Agent

Skills are instructions that teach your AI agent the right patterns, APIs and limits of the Decentraland SDK. The Creator Hub installs them for you. To install them yourself, run one of these in your scene's folder:

```bash
# Choose which Decentraland skills to install from an interactive picker
npx skills add decentraland/sdk-skills

# Or install all Decentraland skills
npx skills add decentraland/sdk-skills --all

# Or pick specific skills
npx skills add decentraland/sdk-skills --skill create-scene

# Install globally (available in all projects)
npx skills add decentraland/sdk-skills -g
```

### Updating Skills

To get the latest versions, re-run the install command with `--all`:

```bash
npx skills add decentraland/sdk-skills --all
```

This refreshes the skills you have and adds any new ones. If you installed the skills globally, add `-g`.

{% hint style="warning" %}
**📔 Note**: Don't use `npx skills update` for this. It only refreshes the skills already on your machine, so any skills added to the repository after your last install are silently skipped. Always use `npx skills add decentraland/sdk-skills --all` instead.
{% endhint %}

### Skills in the Creator Hub

When the AI Assistant runs, the Creator Hub downloads the official Decentraland skills and links them into your project, so the assistant follows verified SDK7 patterns instead of guessing.

They are linked at `.claude/skills` and `.agents/skills` inside your project folder, and both are added to a `.gitignore` for you, so they never end up in your repo.

### Keep your scene's own copy of the skills current

Those links stay on your computer and never reach your repo. A scene can also have its own copy of the skills, which you can commit and share, for example to use them with your own AI tool. Each time you open a scene, the Creator Hub compares the scene's skills with the latest version and offers to install or update them:

- **This scene doesn't have the Decentraland AI skills**, with an **Install** button. It appears every time you open a scene without them.
- **AI skills update available for this scene**, with an **Update** button.

Installing or updating shows **Installing the latest AI skills...** and then **AI skills are up to date**. The Creator Hub writes real skill folders into `.claude/skills` and `.agents/skills`, plus a `skills-lock.json` file, so you can commit them with your scene. It installs every skill except those for creating, publishing and migrating scenes, which the Creator Hub does for you.

The check follows the **Scene Dependencies** setting on the **SCENES** tab of the settings, the same one that handles SDK updates. See [Change the scenes folder](../../scene-editor/get-started/manage-scenes.md#change-the-scenes-folder).

- **Notify me of new version updates**: shows the notices above.
- **Auto-update all my scenes**: installs or updates the skills without asking, then shows **AI skills are up to date**.
- **Do nothing**: doesn't check.

### Available AI Skills

When you install skills into your agent, the following capabilities are available:

| Skill | What it does |
| --- | --- |
| `sdk-scenes` | Entry point with agent guidelines and index of all topic skills |
| `create-scene` | Scaffold a new SDK7 scene project from scratch |
| `migrate-sdk6-to-sdk7` | Port a legacy SDK6 scene to SDK7 |
| `dcl-gdd` | Design a game: idea, core loop, audience and scope, written down as a game design document |
| `dcl-prototype` | Build small playable prototypes to test a design question |
| `add-3d-models` | Add 3D models (`.glb`/`.gltf`), and create or edit your own with [Blender](#create-3d-models-with-blender) |
| `add-interactivity` | Pointer events, triggers, raycasts |
| `build-ui` | 2D screen-space UI: HUDs, menus, dialogs |
| `fonts` | Built-in and custom fonts for 3D and UI text |
| `animations-tweens` | GLTF model animations with Animator, SDK tweens |
| `avatar-animations` | Find or create animations for avatars |
| `multiplayer-sync` | Peer-to-peer multiplayer using CRDT networking |
| `authoritative-server` | Multiplayer Server for server-validated scenes, and diagnosing deployed scenes |
| `audio-video` | Sound effects, music, audio streaming, video players and live streams |
| `audio-analysis` | Real-time amplitude and frequency data for audio-reactive scenes |
| `deploy-scene` | Deploy scenes to Genesis City (LAND-based) |
| `deploy-worlds` | Deploy scenes to Worlds (personal 3D spaces) |
| `optimize-scene` | Performance optimization, scene limits, best practices |
| `camera-control` | Camera mode detection, cinematic camera, virtual cameras |
| `composites` | Composite file format reference for static scene content |
| `creator-hub-mcp` | Edit the scene open in the Creator Hub live |
| `lighting-environment` | Dynamic lighting, shadows, skybox, fog, environment settings |
| `particle-system` | Particle effects: fire, smoke, sparks, snow, fireworks |
| `npcs` | Non-player characters: NPC smart item, avatars and custom models |
| `htn-npcs` | NPCs that plan and cooperate |
| `npc-navigation` | NPCs that find their way around obstacles |
| `player-avatar` | Player position, profile, avatar customization, attachments |
| `player-physics` | Physics forces: impulses, knockback, continuous forces |
| `nft-blockchain` | NFT display and blockchain/crypto interactions |
| `advanced-rendering` | Billboard, TextShape, PBR materials, video materials |
| `advanced-input` | System-level input polling and player movement control |
| `scene-runtime` | Cross-cutting runtime APIs: async work, HTTP, messaging |
| `script-components` | Script component classes for the Creator Hub |
| `unity-explorer-mcp` | Drive a running Explorer to test and verify a scene in-world |
| `scene-feedback` | Plan playtests and collect feedback from players |
| `promote-scene` | Write social media posts and make images to promote a scene |
| `wearables` | Create wearable files, ready to upload |
| `smart-wearables` | Create wearables that run code |
| `report-sdk-issue` | Report SDK bugs to the Decentraland team |
| `scene-retro` | Review how a scene was built, to improve the skills |

Note: Some of these skills involve fetching 3D models or other assets from free asset catalogs. The AI agent should always get confirmation from the user before downloading any new assets to a scene project.

## More about the AI Assistant

### Manage your chats

* **New Chat** starts a fresh conversation.
* **Chat history** lists earlier conversations with how long ago they ran. Conversations are saved per project, so reopening a scene brings its chats back.
* **Open in a separate window** pops the assistant out into its own window, which is handy on a second monitor. **Dock back in the editor** returns it.
* The panel can be dragged wider or narrower.

When a reply names a file of your scene, click it to open it. Code and text files open in your code editor, and web pages in your browser.

An **About AI usage** card reminds you that the assistant consumes tokens from your connected account. Keep an eye on that account's usage.

The assistant runs one message at a time. While a reply is in progress, a **Thinking…** indicator stays up until the turn finishes, including during long tool calls. Sending a second message doesn't cancel the first one: wait for the reply, or press **Stop** to end the turn yourself.

Some replies ask you a question before continuing. If you leave one unanswered for too long, it closes with "This question is no longer active." and you can ask again.

### When an agent asks you to sign in again

A saved sign-in can expire while the CLI still looks connected. When a CLI answers a message with "not logged in", the Creator Hub shows a **Sign-in needed** state with an amber dot instead of passing the raw command line through to the chat.

The chat panel and the **Via Terminal** section on the **AI** tab show the two commands to run, one at a time, finishing in your browser:

| CLI | Sign out, then sign back in |
| --- | --- |
| Claude | `claude auth logout`, then `claude auth login` |
| Codex | `codex logout`, then `codex login` |
| Cursor | `cursor-agent logout`, then `cursor-agent login` |
| Gemini | run `gemini`, then `/auth logout`, then `/auth login` |

If the Creator Hub installed Codex for you, use **Sign out** and then **Sign in** on the **AI** tab instead.

Send your message again once you are signed in. The agent stays enabled the whole time, so you don't have to set it up from scratch.

### Assistant settings

The assistant is on by default. To change its settings, click the Creator Hub logo in the top-left corner, select **Settings**, and go to the **AI** tab. There you find:

![The AI tab of the Settings dialog, with the Enable AI Assistant switch, the Bill this to an API key instead checkbox, and the Connect section listing Claude, Codex, Cursor and Gemini.](../../images/editor/settings-ai.webp)

* **Enable AI Assistant**: shows or hides the assistant.
* **Bill this to an API key instead**: see [Bill to an API key instead](#bill-to-an-api-key-instead).
* **Connect**: the list of coding CLIs, see [Connect a coding CLI](#connect-a-coding-cli).
* **Allow other AI apps to edit your scenes**: see [Edit the open scene from another tool](#edit-the-open-scene-from-another-tool).

### Bill to an API key instead

If you would rather pay per token than use a CLI subscription, switch on **Bill this to an API key instead** on the **AI** tab of the settings. It reads your provider's API key from your environment: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `CURSOR_API_KEY` or `GEMINI_API_KEY`. This is off by default.

This is also a way around a sign-in you can't complete. When a CLI is in the **Sign-in needed** state, the Creator Hub shows an **Or use an API key** hint with the matching variable name.

### Files the assistant leaves in your scene folder

The assistant can read and edit your open scene through a local MCP server. Each CLI is told about that server differently, so depending on which one you use, you may find new files in your project:

| CLI | What appears in the scene folder |
| --- | --- |
| Cursor | `.cursor/mcp.json`, plus `.cursor/rules/creator-hub.mdc` |
| Gemini | `.gemini/settings.json` |
| Claude | Nothing. The configuration goes in a temporary file outside your project. |
| Codex | Nothing. The configuration is passed on the command line. |

If you already have one of those configuration files, the Creator Hub merges its entry into it instead of overwriting your own servers.

{% hint style="warning" %}
**📔 Note**: `.cursor/mcp.json` is the one file that contains the access token itself, because Cursor's configuration format has no way to read it from the environment. The Creator Hub adds it to your `.gitignore` before writing it, so don't commit it or remove that line. The Gemini file references the token through a `$CREATOR_HUB_MCP_TOKEN` environment variable instead, so it holds no secret and isn't ignored.
{% endhint %}

## Next steps

- [From idea to launch](dev-workflow.md): plan, build and promote a game with AI.
- [Useful resources](useful-resources.md): more AI tools, asset libraries, and add-ons.
- [Combine with code](../../scene-editor/code/overview.md): mix visual editing with code.
- [Using the Script Component](../../scene-editor/code/script-component.md): attach behavior to an entity from a file.
- [Example scenes](../../tutorials/examples.md): scenes the AI can learn from, or that you can start from.
