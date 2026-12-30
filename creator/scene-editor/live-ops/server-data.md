---
description: View and edit the live data stored by your scene's Multiplayer Server.
---

# Server Data

Scenes that use a [Multiplayer Server](../../sdk7/networking/authoritative-servers.md) can persist data on the server: leaderboards, player progress, environment changes like doors opened or items placed, and more. This data is updated **live** as players interact with your published scene.

You can view all of this data from a web UI, and you can also **change it directly from there**. Any edits you make take effect on the live scene, without needing to republish. This includes:

- **Scene data**: values shared by all players, like a leaderboard or the state of a door.
- **Player data**: values stored for a single player, like their progress or preferences.
- **Environment variables**: configuration values and secrets that only the server can read.

## Access the storage UI

You can open the storage UI directly at [decentraland.org/storage](https://decentraland.org/storage).

Sign in with your wallet, then choose a location: pick it from the **Worlds**, **My scenes**, **LAND** or **Shared** tabs, or type a World name or LAND coordinates and click **Open**. If a World has several scenes, you then pick one of them, because each scene has its own data.

For a World, you can also reach it from the Creator Hub:

1. Open the **Manage** page of the Creator Hub, on the **Worlds** tab.
2. Click the **three dots** on the World's card.
3. Select **View Storage**.

<img src="../../images/editor/view-storage.webp" alt="View Storage option in the Creator Hub" width="400"/>

A scene's data is organized into three tabs: **Scene**, **Players**, and **Environment**.

{% hint style="info" %}
**💡 Tip**: This data only exists for scenes that use a Multiplayer Server and that store data via the `Storage` API. See [Multiplayer Server](../../sdk7/networking/authoritative-servers.md) to learn how to set that up.
{% endhint %}

## Scene data

The **Scene** tab lists all the stored variables that are shared across all players, for example a leaderboard or the current state of the environment.

<img src="../../images/scene-data.webp" alt="Scene data tab"/>

From this tab you can:

- **Edit a value**: click **Edit** next to it, change the JSON value, then click **Save** and confirm.
- **Add a value**: click **Set key**.
- **Delete values**: tick them, then click **Delete selected**. This can't be undone.

The list shows the values from when you opened the page. Reload it to see what players changed since then. Your changes are picked up by the running scene, so this is a handy way to tweak live values, like resetting a leaderboard, without republishing.

## Player data

The **Players** tab lists the wallet addresses of all the players that have any data stored on your server. Click an address to see that player's data, or paste one in **Player address** and click **Open player**. You can't search by player name.

You can edit, add and delete values the same way as with scene data.

This is especially useful for support: if a particular player reports an issue in your scene, you can look them up and inspect their stored data to understand their situation. If they ended up wedged in a bad state, for example with contradicting data from an older version of your scene, you can edit or clear their records to restore them to a stable state, without redeploying anything.

## Download the data

At the bottom of the **Scene** and **Players** tabs, click **JSON** or **CSV** to download all the scene and player data in one file. Use it to make a backup, or to go through the data in a spreadsheet. Environment variables aren't included.

## Environment variables

The **Environment** tab lists all the environment variables defined for your scene. These are configuration values that only the server can read, which makes them the right place for **secrets** like private keys or reward claim codes: the values never travel through a player's machine or appear in your scene's published code.

<img src="../../images/environment-variables.webp" alt="Environment variables tab"/>

From this tab you can add a variable with **Set variable**, overwrite one with **Replace**, or tick variables and click **Delete selected**. Note that you can't _read_ the current value of a variable, this is intentional, to protect sensitive data. You can only replace or delete it.

Environment variables are also great for feature flags or game parameters, like a match duration or a maximum player count, that you may want to adjust on the live scene without republishing.

## Learn more

To learn how to read and write this data from your scene's code, including best practices for changing the structure of stored data over time, see [Multiplayer Server](../../sdk7/networking/authoritative-servers.md).
