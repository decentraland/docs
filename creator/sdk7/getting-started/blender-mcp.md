---
title: Blender MCP
description: Set up Blender and its MCP server for creating 3D assets.
---

# Blender MCP

## What?

Blender is a free, open-source tool for creating 3D models, materials, and animations.

## Why?

Giving your agent access to Blender lets it help create and edit models for your scene, adjust materials, or help optimise existing assets.

## How?

This guide uses the official Blender Lab MCP server. It is separate from the community Blender MCP linked in [Useful Resources](useful-resources.md).

### 1. Install Blender

Download and install [Blender](https://www.blender.org/download/). The Blender Lab MCP add-on requires Blender 5.1 or newer.

It's currently recommend to use the **Blender 5.2 LTS** build for long-term pipeline stability.

### 2. Install the Blender MCP add-on

- Open Blender 
- Visit the [Blender MCP Server page](https://www.blender.org/lab/mcp-server/)
- Under the "Add-on" section, drag the "Drag and Drop into Blender" buttons into Blender

### 3. Install uv

This is a package manager for python. It is required to run the Blender MCP server. Follow the installation instructions for your operating system here:

- https://docs.astral.sh/uv/getting-started/installation/

### 4. Configure your agent

#### Claude
- Go to *Settings* -> *Plugins* and scroll down to *Find and add more plugins*
- Search for "Blender"
- Choose "Install", and then "Enable"

#### ChatGPT/Codex

Codex can connect to the Blender MCP server using a local command. These steps use the official Blender Lab server and the `uv` installation above.

1. Install [Git](https://git-scm.com/downloads) if you don't already have it.
2. Open a terminal, choose a folder where you want to keep the server, and run:

   ```sh
   git clone https://projects.blender.org/lab/blender_mcp.git
   ```

3. Add the server to Codex. Replace the path below with the full path to the `mcp` folder inside the downloaded `blender_mcp` folder. Keep the quotes if your path contains spaces:

   ```sh
   codex mcp add blender -- uv --directory "FULL_PATH_TO_blender_mcp/mcp" run blender-mcp
   ```

   For example, on Windows the path might be `C:\Users\your-name\blender_mcp\mcp`. Keep the downloaded folder in place, as Codex uses it to start the server.

4. Run `codex mcp list` to check that the server is registered. Restart Codex or start a new session, then continue to **5. Test Blender**.

The Codex app and CLI share MCP settings on the same machine. This configures Codex, including Codex in the ChatGPT desktop app; it does not automatically add the server to ordinary ChatGPT chats. See [Codex MCP setup](https://learn.chatgpt.com/docs/extend/mcp?surface=app) and [Blender's setup instructions](https://projects.blender.org/lab/blender_mcp/wiki/Setup).

The `.mcpb` download is a bundle for clients that support installing MCP bundles. Codex's documented setup uses a server command instead, so these steps don't require the `.mcpb` file.

For other clients, follow the [Blender MCP setup instructions](https://projects.blender.org/lab/blender_mcp/wiki/Setup) for your operating system and client. Keep Blender open with the add-on installed while you connect.

### 5. Test Blender

Open Blender and ask your agent:

> Connect to Blender and tell me what objects are in the current scene.

If it cannot connect, check that the add-on is installed and that your AI app has the Blender MCP server configured. Restart your AI app after changing its configuration.

Blender warns that the server can run AI-generated code without guards against deleting or sending data. Use a virtual machine or a system without sensitive files, as recommended on the [Blender MCP Server page](https://www.blender.org/lab/mcp-server/).
