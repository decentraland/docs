---
description: Features available on the Decentraland desktop client that are not yet supported in the mobile app, and known cross-platform inconsistencies.
---

# Missing Features

{% hint style="info" %}
This page tracks the feature gap between the Decentraland desktop (Unity) client and the mobile app. It is sourced from the [godot-explorer feature parity tracker](https://github.com/decentraland/godot-explorer/issues/2402) and updated regularly. ETAs are estimates and subject to change.

Last updated: **December 2026** (mobile app v1.16.5).
{% endhint %}

## Recently Shipped

This is no longer a gap as of mobile app **v1.16.5**, released in December 2026. Mobile players may still be on an earlier version, which has it:

- [`AvatarNametag`](../../sdk7/interactivity/avatars/avatar-nametags.md) shows on the player's own avatar and on NPCs. It doesn't show on other players yet — v1.16.5

These gaps closed between **v1.15.0** and **v1.16.5**:

- Player movement and collisions, second Unity-parity pass: [slopes, edges, walls, landing and moving platforms](https://github.com/decentraland/godot-explorer/issues/2852), [glide behavior](https://github.com/decentraland/godot-explorer/issues/2854), and [thin colliders, invisible blockers and SDK collision layers](https://github.com/decentraland/godot-explorer/issues/2853)
- Spawn, landing and jump animations, and movement blending ([#1553](https://github.com/decentraland/godot-explorer/issues/1553), [#1554](https://github.com/decentraland/godot-explorer/issues/1554), [#2855](https://github.com/decentraland/godot-explorer/issues/2855), [#2856](https://github.com/decentraland/godot-explorer/issues/2856))
- [Emotes from Bevy Web and Unity players that didn't play on mobile](https://github.com/decentraland/godot-explorer/issues/2986)
- [In a Creator Hub mobile preview, the mobile player's avatar wasn't visible to desktop testers](https://github.com/decentraland/godot-explorer/issues/2773)
- ["Session ended" notice when the same account signs in on another device](https://github.com/decentraland/godot-explorer/issues/2880)

These are no longer gaps as of mobile app **v1.16.3**:

- [`fov` on `VirtualCamera`](../../sdk7/3d-essentials/camera.md#field-of-view). Earlier versions show every scene camera at about 60 degrees — v1.16.3
- [`Skybox`, `Sun` and `EnvironmentFog`](../../sdk7/interactivity/skybox-control.md#custom-sky-sun-and-fog). Earlier versions show the regular sky, sun and fog — v1.16.3

These are no longer gaps as of mobile app **v1.16.2**:

- [Custom fonts (`fontSrc` on `TextShape`, `Label`, `Button`, `Input` and `Dropdown`)](../../sdk7/2d-ui/ui_text.md#custom-fonts), including Google Fonts family names. Earlier versions ignore `fontSrc` and render the fallback `font`.

These are no longer gaps as of mobile app **v1.15.0**:

- [`stopEmote` restricted action](../../sdk7/interactivity/avatars/avatar-animations.md#animate-only-the-upper-body). Upper-body emotes started by a scene also pause when the player leaves the scene, resume on return, and stop when the scene unloads — v1.15.0
- [`Tween` `MoveRotateScale` mode](../../sdk7/3d-essentials/move-entities.md#simultaneous-tweens) — v1.15.0
- Other players' positions are reported to scenes relative to the scene, like the local player's (`getPlayer({ userId }).position`, `onEnterScene`, items attached to other players) — v1.15.0
- Player movement, first Unity-parity pass: capsule size, step height, jump arc and gravity, run speed and air control — v1.15.0
- Downward raycasts from the player report the correct `hitDistance` on sloped geometry — v1.15.0
- Upper-body emotes are seen as upper-body by other mobile players — v1.15.0

## Coming in v2.0.0

These are done, and ship in mobile app **v2.0.0**, planned for the end of January 2027. Versions 1.16.x don't have them:

- [`UiBackground` nine-slice textures tile instead of stretching](https://github.com/decentraland/godot-explorer/issues/2060)
- [`borderRadius` in UI elements is limited to half the element's size, and accepts percentages](https://github.com/decentraland/godot-explorer/issues/3124)
- [Tween sequences run by the app itself](https://github.com/decentraland/godot-explorer/issues/3537), instead of by the SDK inside your scene. See [Cross-Platform Inconsistencies](#cross-platform-inconsistencies) for how they behave until then
- [Profile and scene badges](https://github.com/decentraland/godot-explorer/issues/3104)
- [Discover categories (browse experiences by category)](https://github.com/decentraland/godot-explorer/issues/3037)

## SDK Features Missing on Mobile

- [`AvatarNametag`](../../sdk7/interactivity/avatars/avatar-nametags.md) on other players. Show ranks or teams somewhere else too, such as a list in the UI — No ETA
- [`PET_PROXIMITY_ENTER` and `PET_PROXIMITY_LEAVE`](../../sdk7/interactivity/button-events/proximity-events.md#proximity-enter-and-leave) events. Use a trigger area instead — No ETA
- [Opening Explorer panels from a scene](../../sdk7/interactivity/event-listeners.md#open-explorer-panels) (`openExplorerUi()` and `openExplorerUiAndWait()`), including the in-game shop and the [purchase confirmation for an item](../../sdk7/blockchain/sell-items.md). The calls throw an error, so catch it and show another way forward, such as a Marketplace link
- [Reading a finger drag, for drag-to-aim or swipe mechanics](https://github.com/decentraland/godot-explorer/issues/3252) — No ETA
- [Reflections that match the scene's own sky](https://github.com/decentraland/godot-explorer/issues/3350) — v2.1.0
- Draco mesh compression (`KHR_draco_mesh_compression`) — the mobile app has no runtime Draco decoder. Draco-compressed `.gltf`/`.glb` models load only from the scene's optimized assets, where the asset server has already decompressed them. When a scene has no optimized assets, as in local preview, they fail to load without an error. Export your models without Draco compression to be safe. An error dialog for this case is tracked in [#2432](https://github.com/decentraland/godot-explorer/issues/2432), for v2.1.0. Loading them — No ETA
- [`propagateToChildren` on `VisibilityComponent`](../../sdk7/3d-essentials/shape-components.md#propagate-visibility): the mobile app only applies the component to its own entity, so child entities stay visible

## Desktop Client Features Not in Mobile

Version **v2.1.0** comes after v2.0.0 and has no date yet.

- [Proximity Voice Chat](https://github.com/decentraland/godot-explorer/issues/888) — Q1 2027 (v2.1.0)
- [Point-At In World](https://github.com/decentraland/godot-explorer/issues/1736) — v2.1.0
- [Nameplate Color Change](https://github.com/decentraland/godot-explorer/issues/1684) — v2.1.0
- [Communities](https://github.com/decentraland/godot-explorer/issues/656) — Q1 2027 (v2.1.0)
- [Photo Gallery](https://github.com/decentraland/godot-explorer/issues/680) — v2.1.0
- [Community Streams](https://github.com/decentraland/godot-explorer/issues/676) — Q1 2027 (v2.1.0)
- [Daily Quests](https://github.com/decentraland/godot-explorer/issues/682) — v2.1.0
- [Chat Reactions](https://github.com/decentraland/godot-explorer/issues/1824) — Q1 2027 (v2.1.0)
- [Chat Auto-Translation](https://github.com/decentraland/godot-explorer/issues/2260) — Q1 2027 (v2.1.0)
- [Chat: Direct Messages](https://github.com/decentraland/godot-explorer/issues/1120) — Q1 2027 (v2.0.0)
- [DCL Cast Support on mobile](https://github.com/decentraland/godot-explorer/issues/1881) — v2.1.0
- [YouTube / Google Drive Video URLs unsupported](https://github.com/decentraland/godot-explorer/issues/2081) — Restricted in mobile for store compliance
- [Outfit Slots in Backpack](https://github.com/decentraland/godot-explorer/issues/1625) — v2.1.0
- [Gifting wearables to other players](https://github.com/decentraland/godot-explorer/issues/2957) — v2.1.0

## Cross-Platform Inconsistencies

- [A fixed time of day in `scene.json`](../../sdk7/interactivity/skybox-control.md#fixed-time-of-day) (`skyboxConfig.fixedTime`) has no effect on mobile. Set the `SkyboxTime` component in your code as well.
- [Texture tweens](../../sdk7/3d-essentials/materials.md#texture-tweens) that move the `offset` reset the material's `tiling` to 1 on mobile, and it stays at 1 after the tween ends. If the texture has to repeat, build the repeats into the image or into the model's UVs.
- [Tween sequences (`TweenSequence`)](../../sdk7/3d-essentials/move-entities.md#tween-sequences) play on mobile, including the empty-sequence back-and-forth loop. On mobile the SDK inside your scene starts each next leg once the app reports the previous one finished, so expect a short pause between legs and at the loop point. Test looping motion on a phone. Until v2.0.0, two kinds of `TL_YOYO` loop behave differently on mobile: in a sequence with several steps, only the last step plays backward, and a loop that ends in a `MoveRotateScale` tween throws an "Invalid tween" error in your scene. [`tweenSystem.tweenCompleted`](../../sdk7/3d-essentials/move-entities.md#on-tween-finished) also differs: on mobile it reports the end of each leg, and on desktop only the end of the whole sequence. App versions from before August 2026 also snapped a looping `Rotate` sequence backward at the loop point ([#2320](https://github.com/decentraland/godot-explorer/issues/2320)).
- [Avatar teeth render dark/gray instead of white](https://github.com/decentraland/godot-explorer/issues/1994) — v2.1.0
- [Models look flat around dawn and dusk](https://github.com/decentraland/godot-explorer/issues/3493), about 04:16 to 06:18 and 18:56 to 21:07 in-world time, because the app applies no sun or moon light then. Desktop keeps models shaded at every hour — No ETA
- [Flag emoji show as flags on mobile and as two letters on desktop](https://github.com/decentraland/godot-explorer/issues/3215) — No ETA
- [Some desktop players intermittently don't receive chat messages sent from mobile](https://github.com/decentraland/godot-explorer/issues/3038) — No ETA

## Input/Platform Constraints

- **Touch-only input** — no mouse hover states, keyboard shortcuts, or right-click.
- **Limited gesture support** — pinch-to-zoom (switching between first- and third-person camera) was added in v1.14.0; no other gestures are currently planned.

## Report a Missing Feature

If you hit a limitation that is not listed here, please [report it](../../sdk7/debugging/report-bug.md) so we can document and prioritize it.
