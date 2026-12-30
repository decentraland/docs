---
title: REAPER MCP
description: Set up REAPER and an MCP server for local audio production.
---
# Reaper MCP

Reaper is a software DAW (Digital Audio Workstation) which can be used to edit and create sound effects.

It can create sounds from scratch, combine existing sounds to create new ones, or edit them with various effects.

Giving your agent access to Reaper allows it to edit existing sound effects to better fit your game, remove excessive lead-ins, change their style, repair audio artefacts, or even create entirely new sound effects and music tracks from scratch!

This means you no longer have to settle for freely available sound effects as they come.

## Install Reaper

Download Reaper from here:

- [Reaper - Download](https://www.reaper.fm/download.php)

You do not need a license to install the evaluation version of Reaper.

## Connect Reaper to your agent

Reaper MCP has two parts: a server that your agent runs, and a bridge script that runs inside Reaper.

### Automatic setup

Source: [https://twelvetake.com/tools/reaper-mcp/#get-started](https://twelvetake.com/tools/reaper-mcp/#get-started)

If your agent can run commands on your system it can install this for you automatically by asking the following:

```
Set up the TwelveTake Studios REAPER MCP server for me.
1. Install uv if it is not installed, so the uvx command is available.
2. Add an MCP server named "reaper" to your settings that runs:
   uvx twelvetake-reaper-mcp
3. Install the REAPER bridge and have REAPER start it at launch:
   uvx twelvetake-reaper-mcp --install-bridge --autostart
4. Tell me to restart REAPER and this app, then to ask you how many
   tracks are in my project.
```

If this works, then move on to [Test the connection](#test-the-connection). Otherwise, try the manual steps below.

### Manual setup

#### Install the bridge with ReaPack

Follow the [Reaper MCP manual installation instructions](https://github.com/TwelveTake-Studios/reaper-mcp#installing-the-bridge-with-reapack) to install the bridge using ReaPack, then follow the instructions there to run it in Reaper.

#### Configure your agent

Most agents (such as Claude) can configure themselves, so installation can be completed by asking it the following:

> Add the REAPER MCP server to my config. It runs with `uvx twelvetake-reaper-mcp`. Make sure `uv` is installed first, back up the config before editing, and tell me if I need to restart the app.

To configure it yourself instead, follow the steps for your agent.

**Claude**

- Go to ***Settings -> Desktop app -> Extensions***, under ***Local MCP servers*** click the ***Edit config*** button.
- Find and edit the `mcpServers` property to have the following:

```json
  "mcpServers": {
    "reaper": {
      "command": "uvx",
      "args": [
        "twelvetake-reaper-mcp"
      ]
    }
  },
```

**ChatGPT/Codex**

- Go to ***Settings -> Plugins -> MCPs -> Add -> Add MCP Server***
  ![Adding an MCP server in Codex](images/codex-plugins-add-mcp.webp)
  
- Use the following settings:
	- Name: `Reaper`
	- Command to launch: `uvx`
	- Arguments: `twelvetake-reaper-mcp`

## Test the connection

- Start Reaper
- Ask your agent to confirm the Bridge is working as expected:

> Test the Reaper MCP Bridge and confirm you can connect to it

## Build a sound library

Your agent gets better results when it has real recordings to layer, trim and process. Keep a folder of sound effects on your computer, and give your agent access to it.

- **Cover a range of sounds**: impacts, footsteps, doors, UI clicks, whooshes, ambiences and creatures.
- **Use descriptive file and folder names**, such as `impacts/wood-heavy-01.wav`. Reaper MCP doesn't send audio to your agent, so it chooses sounds by name.
- **Save each sound's source and licence** next to the file.

See [Sound Effects](useful-resources.md#sound-effects) for free libraries.

## Get better results

- **Describe the sound and its use**: "Make a heavy wooden door slam, under 1 second, from three layered sounds."
- **Ask for variations**: "Make five versions of this footstep with small pitch changes."
- **Ask for cleanup**: trim silence, add short fades and match loudness across a set.
- **Name a region for each sound**, so your agent can export them all as separate files.
- **Listen to every result.** Your agent can measure loudness and tone, but it can't hear the sound.
- **Use `.ogg` in your scene.** It generally sounds better than `.mp3` at the same file size, although both work. Region exports are `.wav`, so ask your agent to convert them. See [Sounds](../3d-essentials/sounds.md) for how to add them to your scene.
