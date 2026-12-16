---
title: Affinity MCP
description: Connect an AI assistant to Affinity for creating graphics.
---
# Affinity MCP

## What?

Affinity (by Canva) is an image and design tool for creating vector and bitmap graphics.

## Why?

Giving your agent access to Affinity lets it help create and edit icons, sprites, textures, and UI graphics for your game.

## How?

Affinity (by Canva) has a built-in local MCP server. This is separate from the online Canva MCP server.

### 1. Install Affinity

- Download and install the latest version of [Affinity by Canva](https://www.affinity.studio/)

### 2. Enable the Affinity MCP server

- Launch Affinity
- Open **Settings -> Model Context Protocol**
- Enable **Affinity MCP**, and choose the permissions you want to grant. 
- Quit and re-open Affinity.
- ![Affinity MCP settings](images/affinity-settings.png)

The server runs at `http://localhost:6767/sse` while Affinity is open. Source: [Affinity MCP community project](https://github.com/aboalrejalai/affinity-mcp#quick-start).

### 3. Configure your agent

#### Claude Code

Run the following command to add the local server:

```sh
claude mcp add --scope user --transport sse affinity http://localhost:6767/sse
```

#### Claude Desktop 

- Go to *Settings* -> *Plugins* and scroll down to *Find and add more plugins*
  ![Claude plugins](images/claude-plugins.png)
  
- Search for "Affinity"
- Choose "Install", and then "Enable"

#### ChatGPT/Codex

- Go to *Settings - Plugins - MCPs - Add - Add MCP Server*  
  ![Adding an MCP server in Codex](images/codex-plugins-add-mcp.png)
  
- Use the following settings
	- Name: *Affinity by Canva*
	- Type: `Steamable HTTP`
	- URL: `http://localhost:6767/sse`

![Codex MCP server settings](images/codex-add-mcp.png)

- Click *Save*

### 4. Test the Affinity MCP

Open a document in Affinity and ask your agent:

> Connect to Affinity via the MCP and tell me about the open document.

If it cannot connect, check that Affinity is open, MCP is enabled, and your AI app is configured to connect to the local server. Review your permissions in Affinity before allowing the assistant to edit a document.
