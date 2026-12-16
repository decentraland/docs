---
title: REAPER MCP
description: Set up REAPER and an MCP server for local audio production.
---
# Reaper MCP
## What?

Reaper is a software DAW (Digital Audio Workstation) which can be used to edit and create sound effects.

It can create sounds from scratch, combine existing sounds to create new ones, or edit them with various effects.

## Why?

Giving your agent access to a DAW allows it to edit existing sound effects to better fit your game, remove excessive lead-ins, change their style, repair audio artefacts, or even create entirely new sound effects and music tracks from scratch!

Having a local DAW means you no longer have to settle for freely available sound effects.  

## How?

### 1. Install Reaper

Download reaper from here:

- [Reaper - Download](https://www.reaper.fm/download.php)

You do not need a license to install the evaluation version of Reaper.

### 2. Install the Reaper Bridge (automatic)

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

If this works, then move on to **3) Test Reaper**. Otherwise, try the manual steps below.

### 2. Install the Reaper Bridge (manual)
#### 1. Install the Reaper Bridge with ReaPack

Follow the [Reaper MCP manual installation instructions](https://github.com/TwelveTake-Studios/reaper-mcp#installing-the-bridge-with-reapack) to install the bridge using ReaPack, then follow the instructions there to run it in Reaper.

#### 2. Configure your agent

##### Automatic

Most agents (such as Claude) can configure themselves, so installation can be completed by asking it the following:

> Add the REAPER MCP server to my config. It runs with `uvx twelvetake-reaper-mcp`. Make sure `uv` is installed first, back up the config before editing, and tell me if I need to restart the app.
##### Manual

###### Claude
- Go to ***Settings -> Desktop app -> Extensions***, under ***Local MCP** servers* click the ***Edit config*** button.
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

###### ChatGPT/Codex
- Go to ***Settings -> Plugins -> MCPs -> Add -> Add MCP Server****
  ![Adding an MCP server in Codex](images/codex-plugins-add-mcp.png)
  
- Use the following settings:
	- Name: `Reaper`
	- Command to launch: `uvx`
	- Arguments: `twelvetake-reaper-mcp`

### 3. Test Reaper

- Start Reaper
- Ask your agent to confirm the Bridge is working as expected:

> Test the Reaper MCP Bridge and confirm you can connect to it
