---
description: >-
  Make your Decentraland scene respond to players: clicks and taps, trigger
  areas, smart items, movement, animations, raycasts and links.
---

# Interactivity

Make your scene respond to what players do, and make things move.

| I want to | Scene Editor | Code |
| --- | --- | --- |
| React to a click or a tap | Describe it to the [AI Assistant](../sdk7/getting-started/vibe-coding.md#ai-assistant) | [Clicks, taps and buttons](../sdk7/interactivity/button-events/click-events.md) |
| React when a player enters an area | [Trigger Area smart item](../sdk7/3d-essentials/trigger-areas.md#in-the-scene-editor), then describe the reaction | [Trigger areas](../sdk7/3d-essentials/trigger-areas.md#in-code) |
| Add a ready-made door, lever or button | [Smart items](../scene-editor/interactivity/smart-items.md) | [Reference editor items](../scene-editor/code/reference-items.md) |
| Move, rotate or scale something over time | [Tween settings](../sdk7/3d-essentials/move-entities.md#in-the-scene-editor) | [Move entities](../sdk7/3d-essentials/move-entities.md) |
| Play a 3D model's animation | [About playing animations](../scene-editor/interactivity/smart-items-advanced.md#about-playing-animations) | [Model animations](../sdk7/3d-essentials/3d-model-animations.md) |
| Teleport players, or open a website | [Teleports](../scene-editor/interactivity/smart-items.md#teleports) | [Links and teleports](../sdk7/interactivity/external-links.md) |
| Find what's in front of a player or an object | | [Raycasting](../sdk7/interactivity/raycasting.md) |
| Follow the mouse, or drag things | | [Mouse movement](../sdk7/interactivity/mouse-movement.md) |
| Know when players arrive, leave or change something | | [Scene events](../sdk7/interactivity/event-listeners.md) |

{% hint style="info" %}
**💡 Tip**: The AI Assistant needs a coding CLI that you install and sign into. See [Connect a coding CLI](../sdk7/getting-started/vibe-coding.md#connect-a-coding-cli).
{% endhint %}

## More on clicks, taps and buttons

The same input works with a mouse and keyboard and with the touch controls on a phone.

* [Input on phones](../sdk7/interactivity/button-events/click-events.md#on-phones): which touch button each input maps to, and which ones are hidden by default.
* [Touch controls](../sdk7/interactivity/touch-screen-controls.md): show, hide or change the buttons on a phone's screen.
* [Callbacks](../sdk7/interactivity/button-events/register-callback.md): run a function when a player interacts with an entity.
* [Events in a system](../sdk7/interactivity/button-events/system-based-events.md): check for input on every frame.
* [Advanced events](../sdk7/interactivity/button-events/advanced-button-events.md): read the raw data of button events.
* [Proximity events](../sdk7/interactivity/button-events/proximity-events.md): let players interact with things close to them, without aiming.

## More on smart items

* [Advanced smart items](../scene-editor/interactivity/smart-items-advanced.md): connect items to each other, and configure them in detail.
* [Custom items](../scene-editor/interactivity/custom-items.md): save your own items to use again.
* [States and conditions](../scene-editor/interactivity/states-and-conditions.md): make an item behave differently depending on its state.
* [Make any item smart](../scene-editor/interactivity/make-any-item-smart.md): add actions and triggers to an item by hand.
