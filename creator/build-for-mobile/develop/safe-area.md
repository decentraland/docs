---
description: >-
  Keep your scene's UI readable and easy to tap on every screen, clear of the
  notch and of Decentraland's own controls.
---

# Fit Every Screen

The same UI shows on a wide monitor and on a phone with touch controls. This page covers where to place it, how to size it, and what to avoid on small screens. These are the current best practices, distilled from work on real scenes. Treat them as a starting point and test on a real device.

{% embed url="https://www.youtube.com/watch?v=5OmTTzpPdDc" %}

## Pick the area your UI uses

On a phone, two unrelated things eat into the screen space your UI can safely use:

* **The device's hardware margins** — the notch or camera cutout, the status bar, the home indicator, and rounded corners. UI drawn underneath them is partly hidden or hard to tap.
* **The Decentraland client's own controls** — joystick, chat, profile, camera controls, action buttons. Scene UI placed under them clashes visually and competes for the same taps.

You don't have to measure either one. The client reports both areas at runtime and the SDK positions your UI inside the one you pick, with the [`screenInset`](../../sdk7/2d-ui/onscreen-ui.md#screen-inset-area) renderer option:

| What you want | What to pass |
|---|---|
| Clear of the hardware margins | nothing — `screenInset: 'device'` is the default |
| Clear of the hardware margins **and** the client controls | `screenInset: 'interactable'` |
| The whole screen, margins are yours to handle | `screenInset: 'none'` |

```ts
// Recommended for scene UI that must not clash with the mobile controls
ReactEcsRenderer.setUiRenderer(uiComponent, { screenInset: 'interactable' })
```

{% hint style="warning" %}
**Client support**: `'interactable'` needs mobile client `1.12.1` or newer. On older clients the area is reported as zero and the UI falls back to covering the whole screen. That same release normalizes the `'device'` area between Android and iOS.

**It is not a no-op on desktop** — the desktop client reserves roughly the left 25% of the screen for its own UI, so `'interactable'` changes your desktop layout too. Branch with [`isMobile()`](detect-platform.md) if you only want the inset on phones.
{% endhint %}

See [Screen inset area](../../sdk7/2d-ui/onscreen-ui.md#screen-inset-area) for the full reference: the three areas side by side on a real device, per-renderer behavior, and how they relate to the [virtual screen](../../sdk7/2d-ui/onscreen-ui.md#default-virtual-size).

### Where the client controls live

`'interactable'` gives you the area **each explorer designates for scene UI** — that is deliberately not a promise that every client control is outside it. On the mobile client it is the device safe area minus the left-hand column (chat, profile, joystick, emotes); the action buttons on the bottom right are drawn over the area **by design**.

<figure><img src="../../.gitbook/assets/screeninset-interactable.webp" alt="Scene UI inset to the area the mobile client reports as free of its own HUD"><figcaption><p><code>screenInset: 'interactable'</code> on mobile client <code>1.12.1</code>. The magenta rectangle is the scene UI, green outlines the interactable area. The left-hand column is excluded; the action buttons on the bottom right sit over the area.</p></figcaption></figure>

So even with `'interactable'`, treat these as crowded:

* **Bottom right** — the action buttons and the interaction button are drawn on top. Anything you place here is still reachable, but it competes for taps.
* **Top right** — profile and camera controls sit just outside the area, so UI hugging that corner reads as part of the client's HUD.

What the area covers is each explorer's call and can change between versions. Read it at runtime, never hardcode it, and check it on the platforms you target.

### Wrap part of your UI instead

If you opted out with `screenInset: 'none'` and want to protect only part of your UI, wrap it in the `ScreenInsetArea` or the `InteractableArea` component. Each reads its matching area and applies it to its children. Import them from `@dcl/sdk/react-ecs`:

```tsx
import ReactEcs, { ReactEcsRenderer, UiEntity, ScreenInsetArea } from '@dcl/sdk/react-ecs'
import { Color4 } from '@dcl/sdk/math'

export function setupUi() {
  ReactEcsRenderer.setUiRenderer(() => (
    <ScreenInsetArea>
      {/* A child sized 100% × 100% fills the safe inset area exactly */}
      <UiEntity
        uiTransform={{ width: '100%', height: '100%' }}
        uiBackground={{ color: Color4.create(0, 0, 0, 0.5) }}
      />
    </ScreenInsetArea>
  ), { screenInset: 'none' })
}
```

Both components position themselves absolutely using the values the client reports, so the `positionType` and `position` fields of their `uiTransform` are reserved — any value you set for them is ignored. All other `uiTransform` properties (`padding`, `flexDirection`, `alignItems`, …) and UI components (`uiBackground`, `onMouseDown`, …) work as usual. They react automatically when the area changes, for example on rotation or when system bars appear or hide, and they compensate for the [UI scale factor](../../sdk7/2d-ui/onscreen-ui.md#screen-virtual-scale), so the margins land correctly whatever your virtual screen size is.

{% hint style="warning" %}
**📔 Don't apply the inset twice:** the `screenInset: 'none'` in the snippet above matters. Wrapping your UI in a component while the renderer is also applying the matching inset pushes your UI inwards by double the margin. Pick one or the other.
{% endhint %}

{% hint style="info" %}
**📱 Mobile only:** the device insets only have real values on the **mobile client**. On the **desktop client** they are `(0, 0, 0, 0)`, so `screenInset: 'device'` and the `ScreenInsetArea` component have no effect there and your UI renders exactly as it would without them. The interactable area, unlike the device insets, *is* non-zero on desktop.
{% endhint %}

## Where to put scene UI

* **Center of the screen** — actionable dialogs, anything the player needs to read and respond to.
* **Top-center** — non-actionable messages, status, and notifications.
* **Center-bottom, above the interaction button** — context-sensitive hints.
* **Not the bottom-right corner** — even inside the interactable area, it belongs to the action buttons. Taps there go to the client's buttons, not to your scene.

## Full-screen UI over the action buttons

`screenInset: 'interactable'` keeps your UI clear of the left-hand controls, but the action buttons in the bottom-right are drawn over that area by design. A panel that fills the area is still covered there, and taps in that region trigger the client's buttons instead of your UI.

For a **gameplay HUD** that must stay usable while the player moves, keep it out of the lower-right corner: anchor it top-right or top-center.

For a **UI that interrupts gameplay**, such as a scoreboard, a shop, or a results screen, hide the touch controls while it's open and restore them on close:

```ts
import { TouchScreenControls } from '@dcl/sdk/ecs'

function openScoreboard() {
  TouchScreenControls.hideAll()
  TouchScreenControls.hideJoystick()
  // ... show your UI
}

function closeScoreboard() {
  TouchScreenControls.showDefault()
  TouchScreenControls.showJoystick()
  // ... hide your UI
}
```

Use `showDefault()` rather than `showAll()` to restore the buttons: scenes start with only jump, pointer and primary visible, so `showAll()` would bring back five buttons the player never had. Both the three-button default and `showDefault()` need SDK 7.32.0 or later; on older SDKs all eight buttons show and `showAll()` is the only way to restore them. `showDefault()` only restores the gamepad buttons, so pair it with `showJoystick()`. Both helpers do nothing on desktop, so there's no need to branch on the platform. See [On-screen Controls](../../sdk7/interactivity/touch-screen-controls.md) for the full component.

If the avatar should also stop moving while the panel is open, add an [input modifier](../../sdk7/interactivity/avatars/locomotion.md#freeze-the-player) on top.

## Sizing

The old rule of thumb — *design on desktop, then scale UI sizes by 3× for mobile* — predates two SDK changes and should no longer be applied blindly. Most of that 3× is now applied for you:

* **`devicePixelRatio` takes no part in UI layout.** Pixel-sized UI now renders `devicePixelRatio` times larger than it used to — typically **2–3× on a phone**, and on retina laptops too. There is no opt-out.
* **The virtual screen defaults per platform**, `1600x720` on mobile against `1920x1080` on desktop and web, so the same pixel value already covers about 1.2× more of the screen on a phone.

Start from your desktop sizes unchanged, measure on a real device — see [Preview on a phone](../../sdk7/getting-started/preview-scene.md#preview-on-a-phone) — and scale up only where tap targets or text actually come up short. Branch with [`isMobile()`](detect-platform.md) when the two genuinely need to differ.

## DOs

* **Design mobile-specific UIs**, or vary your UI by screen size and platform. Use [`isMobile()`](detect-platform.md) to branch.
* **Minimize options.** Show only what the player needs right now and progressively disclose the rest.

## DON'Ts

* **Don't size UI elements purely in pixels without a virtual screen in mind.** Pixel values are scaled against the `virtualWidth` / `virtualHeight` reference resolution described in [On-screen UI](../../sdk7/2d-ui/onscreen-ui.md#screen-virtual-scale) — `1600x720` by default on mobile, `1920x1080` on desktop and web. Know which reference resolution your pixel values are authored against, pass it explicitly if it isn't the default, and pair it with platform-aware sizing. Only disable the virtual screen (by passing a size of `0`) if you genuinely want raw canvas pixels.
* **Don't place elements outside the safe area.** They will clash with the client's controls.
* **Don't anchor UI to the top-left or the left edge.** That's where the client draws chat, the profile and the virtual joystick, all on top of your scene UI. Anchor right or center instead, or use `screenInset: 'interactable'`. See [Never anchor your UI to the top-left](../../sdk7/design-experience/ux-ui-guide.md#never-anchor-your-ui-to-the-top-left).
* **Don't rely on small buttons.** Small targets are unreliable to tap on a touch screen.
* **Don't bind key actions to `IA_SECONDARY` or `IA_ACTION_3`–`IA_ACTION_6`** (the `F` and `1`/`2`/`3`/`4` keys on a keyboard) unless your scene shows those buttons. They are hidden by default on mobile (SDK 7.32.0+). See [Clicks, taps and buttons](../../sdk7/interactivity/button-events/click-events.md#on-phones).

## Why it matters

Scene UI that overlaps the client's controls will:

* Be partially hidden behind the joystick, interaction button, or camera controls.
* Compete for taps with those controls — players will accidentally trigger one or the other.
* Make your scene feel broken on mobile, which hurts featuring and retention.

Always verify on a real device using the [preview QR code](../../sdk7/getting-started/preview-scene.md#preview-on-a-phone).

## Related

* [Screen inset area](../../sdk7/2d-ui/onscreen-ui.md#screen-inset-area): the full `screenInset` reference.
* [Detect the platform from code](detect-platform.md): use `isMobile()` to swap layouts.
* [Feature support](../mobile-client/missing-features.md): what isn't available yet in the mobile app.
* [UX & UI Guide](../../sdk7/design-experience/ux-ui-guide.md)
