---
description: >-
  Share state between players in your Decentraland scene, validate it on a
  server, and connect to external APIs and services.
---

# Multiplayer

Keep all players in sync, store their progress, and connect your scene to outside services.

## Choose an approach

| Approach | Best for | Complexity |
| --- | --- | --- |
| [Serverless multiplayer](../sdk7/networking/serverless-multiplayer.md) | Simple shared scenes, where players have no reason to cheat | Low |
| [Multiplayer Server](../sdk7/networking/authoritative-servers.md) | Competitive games, anti-cheat, and state validated by a server | Medium |
| [Connect to APIs](../sdk7/networking/network-connections.md) | Fetching external data, REST APIs, WebSockets | Low to medium |
| [Third-party servers](../sdk7/networking/third-party-servers.md) | REST APIs, WebSockets, Colyseus, and mixed approaches | Medium |

**Serverless multiplayer** is the simplest option. You mark entities as synced, or send MessageBus messages between players directly, with no server. The state isn't kept once all players leave.

**The Multiplayer Server** lets you write one TypeScript codebase that runs both for players and on a server. The server validates every change and is the single source of truth for all players. Use it when players have a reason to cheat: it reads verified player positions, and blocks players from changing state that the server owns.

**Connecting to APIs** lets your scene fetch live data, post scores, or work with other services over REST or WebSockets.

{% hint style="info" %}
**💡 Tip**: Smart items can be shared between players without code. See [Multiplayer](../scene-editor/interactivity/smart-items.md#multiplayer) in Smart items.
{% endhint %}

To view and edit the data your server stores while the scene is live, see [Server data](../scene-editor/live-ops/server-data.md).
