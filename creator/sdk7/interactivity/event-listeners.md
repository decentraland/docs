---
description: Events that the scene can track, related to player actions and scene changes.
---

# Event Listeners

There are several events that the scene can subscribe to, to know the actions of the player while in or near the scene.

For button and click events performed by the player, see [Button events](button-events/click-events.md).

## Player enters or leaves scene

Whenever an avatar steps inside or out of the parcels of land that make up your scene, or teleports in or out, this creates an event you can listen to.

This event is triggered by all avatars, including the player's. For the player's own avatar, the scene compares the player's position with its parcels: `onEnterScene` fires each time the player steps onto the scene, including when the scene loads while the player is already standing in it, and `onLeaveScene` fires each time they step off.

```ts
import { onEnterScene, onLeaveScene } from '@dcl/sdk/src/players'

export function main() {
	onEnterScene((player) => {
		if (!player) return
		console.log('ENTERED SCENE', player)
	})

	onLeaveScene((userId) => {
		if (!userId) return
		console.log('LEFT SCENE', userId)
	})
}
```

On the `onEnterScene` event, the function can access all of the data returned by [get player data](user-data.md#get-player-data) via the `player` property.
On the `onLeaveScene` event, the function only has access to the player's ID.

{% hint style="warning" %}
**📔 Note**: Tracking the player's own avatar this way needs version 7.34.0 or newer of `@dcl/sdk`. Older versions fire `onEnterScene` for the player only once, when the scene starts, and never fire `onLeaveScene` for them. If your scene uses the `@dcl/sdk@auth-server` build for a [Multiplayer Server](../networking/authoritative-servers.md), check the version it installed in `package.json`: that build follows its own release schedule, and a version below 7.34.0 has the old behavior.
{% endhint %}

### Only current player

You can filter out the triggered events to only react to the player's avatar, rather than other avatars that may be around.

```ts
import { getPlayer, onEnterScene, onLeaveScene } from '@dcl/sdk/src/players'

export function main() {
	let myPlayer = getPlayer()

	onEnterScene((player) => {
		if (!player) return
		console.log('ENTERED SCENE', player)

		if (myPlayer && player.userId == myPlayer.userId) {
			console.log('I CAME IN')
		}
	})

	onLeaveScene((userId) => {
		if (!userId) return
		console.log('LEFT SCENE', userId)

		if (myPlayer && userId == myPlayer.userId) {
			console.log('I LEFT')
		}
	})
}
```

This example first obtains the player's id, then subscribes to the events and compares the `userId` returned by the event to that of the player.

### Query all players in scene

Go over the full list of players who are currently on your scene by iterating over all entities with a `PlayerIdentityData` component.

```ts
import { engine, PlayerIdentityData, Transform } from '@dcl/sdk/ecs'

export function main() {
	for (const [entity, data, transform] of engine.getEntitiesWith(
		PlayerIdentityData,
		Transform
	)) {
		console.log('PLAYER: ', { entity, data, transform })
	}
}
```

## Player changes camera mode

Knowing the camera mode can be very useful to fine-tune the mechanics of your scene to better adjust to what's more comfortable using this mode. For example, small targets are harder to click when on 3rd person.

The following snippet uses the `onChange` function to fire an event each time the camera changes. It also fires an event when the scene loads, with the player's initial camera mode.

```ts
import { engine, CameraMode } from '@dcl/sdk/ecs'

export function main() {
	CameraMode.onChange(engine.CameraEntity, (cameraComponent) => {
		if (!cameraComponent) return
		console.log('Camera mode changed', cameraComponent?.mode)
		// 0 = first person
		// 1 = third person
	})
}
```

See [Check player's camera mode](user-data.md#check-the-players-camera-mode).

## Player plays animation

Use the `onChange` function on the `AvatarEmoteCommand` component to fire an event each time the player plays an emote. This includes both base emotes (dance, clap, wave, etc) and emotes from tokens.

```ts
import { AvatarEmoteCommand } from '@dcl/sdk/ecs'

export function main() {
	AvatarEmoteCommand.onChange(engine.PlayerEntity, (emote) => {
		if (!emote) return
		console.log('Emote played: ', emote.emoteUrn)
	})
}
```

The event includes the following information:

* `emoteUrn`: Name of the emote performed (ie: _wave_, _clap_, _kiss_)
* `loop`: If the emote is looping or playing once
* `timestamp`: When the emote was triggered.
* `state`: A value of the `EmoteState` enum describing the lifecycle event: `ES_STARTED` (the emote started, and also the value when the field is absent), `ES_FINISHED` (a non-looping emote played through to its end), or `ES_INTERRUPTED` (the emote was cut short by movement, teleport, another emote, an explicit stop, or leaving the scene). See [Detect when an emote finishes](avatars/avatar-animations.md#detect-when-an-emote-finishes).

You can also detect emotes from other players in the scene by passing a reference to the other player instead of `engine.PlayerEntity`.

{% hint style="info" %}
**💡 Tip**: For a working example of emote playback events, see the [`4,23-emote-finish`](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/4,23-emote-finish) test scene, which logs every `AvatarEmoteCommand` entry appended to the player entity as `STARTED`, `FINISHED` or `INTERRUPTED` — play an emote out fully to see `FINISHED`, or walk away mid-playback to see `INTERRUPTED`.
{% endhint %}

## Player changes profile

Use the `onChange` function on the `AvatarEquippedData` component to fire an event each time the player changes one of their wearables, or their listed emotes on the quick access wheel. Similarly, use the `onChange` function on the `AvatarBase` to fire an event each time the player changes their base avatar properties, like hair color, skin color, avatar shape, or name.

```ts
import { AvatarEquippedData, AvatarBase } from '@dcl/sdk/ecs'

export function main() {
	AvatarEquippedData.onChange(engine.PlayerEntity, (equipped) => {
		if (!equipped) return
		console.log('New wearables list: ', equipped.wearableUrns)
		console.log('New emotes list : ', equipped.emoteUrns)
	})

	AvatarBase.onChange(engine.PlayerEntity, (body) => {
		if (!body) return
		console.log('New eyes color: ', body.eyesColor)
		console.log('New skin color: ', body.skinColor)
		console.log('New hair color: ', body.hairColor)
		console.log('New body URN: ', body.bodyShapeUrn)
	})
}
```

The event on `AvatarEquippedData` includes the following information:

* `wearableUrns`: The list of wearables that the player currently has equipped.
* `wearables`: One entry per item of `wearableUrns`, with the item's `urn` and a `visible` flag. `visible` is unset until the metadata of every item has loaded, and the event fires again once it's set. A model that fails to load after its metadata loaded still reads `true`. See [Read what the player wears](avatars/scene-wearables.md#read-what-the-player-wears).
* `emoteUrns`: The list of emotes that the player currently has equipped in the quick access wheel.

The event on `AvatarBase` includes the following information:

* `name`: The player's name.
* `bodyShapeUrn`: The ids corresponding to male or female body type.
* `skinColor`: Player skin color as a `Color3`
* `eyesColor`: Player eye color as a `Color3`
* `hairColor`: Player hair color as a `Color3`
* `talking`: _true_ while the player is speaking in voice chat, _false_ when they're silent, `undefined` when the client isn't reporting voice activity.

Because `talking` lives on `AvatarBase`, this callback also fires every time the player starts or stops speaking. If you only care about looks, compare the fields you need instead of reacting to every change. See [Detect when a player is speaking](user-data.md#detect-when-a-player-is-speaking).

You can also detect changes in wearables or avatars from other players in the scene, simply pass a reference to the other player instead of `engine.PlayerEntity`.

You can also detect changes on the profiles of other players in the scene, simply pass a reference to the other player instead of `engine.PlayerEntity`.

## Player locks or unlocks cursor

Players can switch between two cursor modes: _locked cursor_ mode to control the camera or _unlocked cursor_ mode for moving the cursor freely over the UI.

Players unlock the cursor by clicking the _Right mouse button_ or pressing the _Esc_ key, and lock the cursor back by clicking anywhere in the screen.

Add a `PointerLock` component to the `engine.CameraEntity` entity in your scene, and use the `onChange` function on the `PointerLock` component to fire an event each time the player changes between the two cursor modes.

```ts
import {PointerLock} from '@dcl/sdk/ecs'

export function main() {
    PointerLock.onChange(engine.CameraEntity, (pointerLock) => {
		    if (!pointerLock) return
		    if(pointerLock.isPointerLocked){
			    // Show hint about cursor mode
		   }
	})
}
```

You can use this information to nudge the player subtly, like showing a UI popup saying that this game is better experienced with an unlocked cursor. Or you can also force the player's cursor mode by changing the `isPointerLocked` on the component. The following example always sets the cursor mode to unlocked:

```ts
import {PointerLock} from '@dcl/sdk/ecs'

export function main() {
    PointerLock.createOrReplace(engine.CameraEntity, {isPointerLocked: false});
    PointerLock.onChange(engine.CameraEntity, (pointerLock) => {
		    if (!pointerLock) return
		    if(pointerLock.isPointerLocked){
			    PointerLock.getMutable(engine.CameraEntity).isPointerLocked = false
		   }
	})
}
```

## Open explorer panels

Your scene can open the Explorer's built-in panels (map, settings, backpack, etc.) using the `openExplorerUi` restricted action. Most of them take over the screen, but not all of them do. This is useful for directing players to specific Explorer features from your scene's UI.

The player has to ask for it. Call `openExplorerUi` from inside a click handler, not on its own:

```ts
// Open the map when the player clicks a cube
import { openExplorerUi } from '~system/RestrictedActions'
import { engine, ExplorerUi, InputAction, MeshCollider, MeshRenderer, pointerEventsSystem, Transform } from '@dcl/sdk/ecs'
import { Vector3 } from '@dcl/sdk/math'

const mapButton = engine.addEntity()
Transform.create(mapButton, { position: Vector3.create(8, 1, 8) })
MeshRenderer.setBox(mapButton)
MeshCollider.setBox(mapButton)

pointerEventsSystem.onPointerDown(
	{ entity: mapButton, opts: { button: InputAction.IA_POINTER, hoverText: 'Open map' } },
	() => {
		void openExplorerUi({ ui: ExplorerUi.EU_MAP })
	}
)
```

The `ExplorerUi` enum has the following values:

* `EU_SETTINGS` (0)
* `EU_MAP` (1)
* `EU_BACKPACK` (2)
* `EU_CAMERA_REEL` (3)
* `EU_COMMUNITIES` (4)
* `EU_PLACES` (5)
* `EU_EVENTS` (6)
* `EU_ITEM_PURCHASE` (7): the item-purchase confirmation modal. Unlike the other values, it is a modal rather than a fullscreen panel, and it needs the urn of the item to sell. See [Sell an item from your scene](#sell-an-item-from-your-scene).
* `EU_SHOP` (8): the in-game shop, on its overview.
* `EU_SHOP_NAMES` (9): the in-game shop, on its Names section, where the player can claim a NAME.

{% hint style="warning" %}
**Note:** Like other restricted actions (`movePlayerTo`, `triggerEmote`), `openExplorerUi` only works while the player is standing inside the scene's parcels.
{% endhint %}

### Only a player action can open a panel

A panel opens only when the call is a direct response to something the player just did. A call that isn't, is refused.

**Works:**

* Clicking a 3D entity, with `pointerEventsSystem.onPointerDown` or `pointerEventsSystem.onPointerUp`.
* Clicking an element of your scene's UI, with `onMouseDown`.
* Pressing or releasing one of the activation buttons, `E`, `F` or `1` to `4`, detected with `inputSystem.isTriggered` and `PointerEventType.PET_DOWN` or `PointerEventType.PET_UP` (`IA_PRIMARY`, `IA_SECONDARY`, `IA_ACTION_3` to `IA_ACTION_6`).

**Does not work:**

* Calling from `main()`, so a panel can't greet the player on load.
* Calling from a timer, or after the player's action has passed.
* Calling after an `await` on something that takes time, such as a `fetch` or another restricted action. The player action only counts for about one frame. Do the work first, then open the panel.
* Hovering. `PET_HOVER_ENTER` and `PET_HOVER_LEAVE` are not player actions.
* Movement keys. Walking, running and jumping don't count, only the activation buttons listed above.

`openExplorerUi` resolves with an `openResult` that tells you what happened:

| Value                            | Meaning                                        |
| -------------------------------- | ---------------------------------------------- |
| `UNSPECIFIED` (0)                | No result was reported.                        |
| `OPENED` (1)                     | The panel opened.                              |
| `WAS_ALREADY_OPEN` (2)           | The place on screen this panel uses was already taken. Fullscreen panels share a single slot, so only one of them can be open at a time. The purchase confirmation has a slot of its own, so it can open over a fullscreen panel, but only one purchase confirmation can be open at a time. |
| `REJECTED_NOT_CURRENT_SCENE` (3) | The player isn't standing in your scene.       |
| `REJECTED_FEATURE_DISABLED` (4)  | The Explorer has that panel turned off, or the `ui` value isn't a panel it knows. |
| `REJECTED_NO_USER_GESTURE` (5)   | The call wasn't a response to a player action. |

{% hint style="warning" %}
**Note:** If nothing opens and you see no error, check `openResult`. `REJECTED_NO_USER_GESTURE` (5) means your call ran outside a player action, usually because it sits in `main()`, in a timer, or after an `await`.
{% endhint %}

`WAS_ALREADY_OPEN` isn't only about your scene calling twice. The fullscreen panels all occupy the same slot, so any one of them being on screen refuses any other, and the player may have opened that one by hand a moment earlier, with no involvement from your scene. Treat it as a normal outcome, not as a bug in your code. With `openExplorerUiAndWait()`, described below, the same situation arrives as a `notOpened` outcome.

### Wait until the player closes a panel

`openExplorerUiAndWait()` opens a panel and hands you a promise that resolves once the player closes it. Use it when your scene should carry on only after the player is done, for example after sending them to the backpack to put on a wearable.

```ts
import { openExplorerUiAndWait, ExplorerUi } from '@dcl/sdk/explorer-ui'

// Open the backpack, then continue once the player closes it
async function openBackpack() {
	try {
		const outcome = await openExplorerUiAndWait({ ui: ExplorerUi.EU_BACKPACK })

		if (outcome.$case === 'closed') {
			console.log('The player closed the backpack')
		}
	} catch (error) {
		console.log('The wait failed:', error)
	}
}
```

Call `openBackpack()` from a click handler, the same as `openExplorerUi`. The `await` happens inside the function, after the panel is requested, so the player action still counts.

The object you get back has a `$case` field that tells you how the wait ended:

* `closed`: the player closed the panel your scene opened. This is the normal outcome.
* `notOpened`: nothing opened. The `openResult` field says why, using the values in the table above.
* `timedOut`: the time limit you set ran out while the panel was still open.
* `matched`: an `until` condition ended the wait early, so the panel may still be on screen.

When the panel can't open, the promise resolves immediately with `notOpened`. Your scene never sits waiting for a panel that isn't there.

Those four outcomes cover every ordinary ending, but the promise can still reject: the request to the Explorer can fail outright, two channels can be registered under the same name, or an event can arrive that the helper can't attribute to any of the calls in flight. That's why the example above is wrapped in a `try`/`catch`. A rejection inside an `async` function called from a pointer handler is reported nowhere at all, so without the `catch` the wait simply never comes back and nothing tells you why.

{% hint style="warning" %}
**📔 Note**: `openExplorerUiAndWait()` requires `@dcl/sdk` version 7.30.0 or newer. It comes from the `@dcl/sdk/explorer-ui` module, which also re-exports `ExplorerUi`.
{% endhint %}

#### Set a time limit

There is no time limit by default. A player can leave a panel open for several minutes, and the promise stays pending all that time. Pass `timeoutMs` when your scene needs to move on regardless.

```ts
import { openExplorerUiAndWait, ExplorerUi } from '@dcl/sdk/explorer-ui'

// Stop waiting after 30 seconds, whether or not the map is still open
async function openMap() {
	const outcome = await openExplorerUiAndWait({ ui: ExplorerUi.EU_MAP }, { timeoutMs: 30000 })

	if (outcome.$case === 'timedOut') {
		console.log('The player is still looking at the map')
	}
}
```

#### Stop on an event instead

The `until` option ends the wait as soon as an event arrives on a channel, resolving with `matched` rather than `closed`. Channels are exported from the same module: `ExplorerUiEvents` for panel open and close events, and `ItemPurchase` for the result of a purchase flow. Add the same channel to the `collect` option if you also want the events themselves, which arrive in the outcome's `events` array.

Pass the channel on its own to stop on any of its events, or wrap it in `variant()` to stop on one kind of event only:

```ts
import { ExplorerUi, ExplorerUiEvents, openExplorerUiAndWait, variant } from '@dcl/sdk/explorer-ui'

// Carry on as soon as the backpack is on screen, without waiting for the player to close it
async function openBackpack() {
	const outcome = await openExplorerUiAndWait(
		{ ui: ExplorerUi.EU_BACKPACK },
		{ until: variant(ExplorerUiEvents, 'opened'), collect: [ExplorerUiEvents] }
	)

	if (outcome.$case === 'matched') {
		console.log('The backpack is open, collected', outcome.events.length, 'events')
	}
}
```

The `$case` values `variant()` accepts are the ones the channel's events carry: `opened` and `closed` on `ExplorerUiEvents`.

### Observe when panels open or close

Use the `ExplorerUiEventsResult` component to follow the panels your own scene opened. This is a grow-only component on `engine.RootEntity`, similar to `PointerEventsResult`. Each panel your scene opens with `openExplorerUi` adds one event when it appears, and another when it goes away, including when the player dismisses it with _Esc_.

{% hint style="warning" %}
**Note:** This isn't a scene-wide view of the Explorer's UI. A panel the player opens by hand, from the Explorer's own menus, produces no events here. A scene that never calls `openExplorerUi` never sees a single one.
{% endhint %}

`get()` hands you the whole set of events accumulated so far, up to the 100 most recent, not the ones that arrived since the last frame. A system that iterates it blindly reacts to every past event on every tick. Compare each event's `timestamp` against the last tick you handled:

```ts
import { engine, ExplorerUiEventsResult, ExplorerUi } from '@dcl/sdk/ecs'

let lastHandledTick = -1

engine.addSystem(() => {
	let newestTick = lastHandledTick

	for (const event of ExplorerUiEventsResult.get(engine.RootEntity)) {
		// The set keeps every event, so skip the ticks already handled
		if (event.timestamp <= lastHandledTick) continue
		if (event.timestamp > newestTick) newestTick = event.timestamp

		if (event.event?.$case === 'opened') {
			console.log('Panel opened:', event.ui)
		}
		if (event.event?.$case === 'closed') {
			console.log('Panel closed:', event.ui)
		}

		// Check which specific panel
		if (event.ui === ExplorerUi.EU_MAP && event.event?.$case === 'closed') {
			console.log('Player closed the map')
		}
	}

	// Only after the loop, so several events on the same tick are all handled
	lastHandledTick = newestTick
})
```

`ExplorerUiEventsResult.onChange()` on `engine.RootEntity` is the other way to read the stream: the callback runs once per new event, so there's no bookkeeping to keep right.

Each event contains:

* `ui`: Which panel the event is about (an `ExplorerUi` value).
* `timestamp`: The scene tick the event happened on.
* `requestId`: The id your scene passed on the `openExplorerUi` call that opened this panel, or `0` if the call passed none. Use it to tell apart several calls in flight.
* `event`: Either `{ $case: 'opened' }` or `{ $case: 'closed' }`.

{% hint style="info" %}
**💡 Tip**: For a working example of everything in this section so far, see the [`80,-6-explorer-ui-events`](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/80,-6-explorer-ui-events) test scene. It prints every verdict and every event to its own HUD, and covers the gesture gate, a panel already open, `requestId` correlation and each outcome of `openExplorerUiAndWait()`.
{% endhint %}

### Sell an item from your scene

`EU_ITEM_PURCHASE` opens the Explorer's purchase confirmation for one wearable or emote, so players can buy it with Credits without leaving your scene. Your scene only passes the item's urn. The Explorer looks up the price, shows the confirmation, and handles the payment and the wallet. Your scene never sees a price, a balance or a transaction.

{% hint style="warning" %}
**Note:** In-scene purchases work in the Decentraland desktop client, but they aren't guaranteed to work in every client yet. Other clients, such as mobile, may not support them yet, and answer `REJECTED_FEATURE_DISABLED`. Always keep another way for players to get the item, as described in [Where it works](#where-it-works).
{% endhint %}

Pass the urn in `itemPurchase` and collect the `ItemPurchase` channel to learn how the purchase ended:

```ts
import { engine, InputAction, MeshCollider, MeshRenderer, pointerEventsSystem, Transform } from '@dcl/sdk/ecs'
import { Vector3 } from '@dcl/sdk/math'
import { ExplorerUi, ItemPurchase, openExplorerUiAndWait } from '@dcl/sdk/explorer-ui'

const ITEM_URN = 'urn:decentraland:matic:collections-v2:0x1234567890abcdef1234567890abcdef12345678:0'

const shop = engine.addEntity()
Transform.create(shop, { position: Vector3.create(8, 1, 8) })
MeshRenderer.setBox(shop)
MeshCollider.setBox(shop)

pointerEventsSystem.onPointerDown(
	{ entity: shop, opts: { button: InputAction.IA_POINTER, hoverText: 'Buy' } },
	() => {
		// Call it first thing in the handler, never after an await
		openExplorerUiAndWait(
			{ ui: ExplorerUi.EU_ITEM_PURCHASE, itemPurchase: { urn: ITEM_URN } },
			{ collect: [ItemPurchase], timeoutMs: 10 * 60 * 1000 }
		)
			.then((outcome) => {
				if (outcome.$case === 'notOpened') {
					console.log('Not opened:', outcome.openResult)
					return
				}
				if (outcome.$case === 'timedOut') return

				const result = outcome.events.find((e) => e.channel === 'itemPurchase')
				switch (result?.event.status?.$case) {
					case 'purchased':
						console.log('Bought! Give the player their reward')
						break
					case 'dismissed':
						console.log('The player closed the confirmation')
						break
					case 'failed':
						console.log('The purchase could not be completed')
						break
				}
			})
			.catch((error) => console.log('The wait failed:', error))
	}
)
```

The Explorer reports the result of the purchase before it reports the confirmation as closed, so a `closed` outcome already holds the `itemPurchase` event in `outcome.events`.

The purchase ends with one of three statuses:

* `purchased`: the player confirmed and the item was bought.
* `dismissed`: the player closed the confirmation. A purchase that is still being processed when the confirmation closes also reports `dismissed`, so don't treat it as proof that nothing was bought.
* `failed`: the purchase couldn't be completed. The Explorer deliberately doesn't say why. A urn that doesn't name a buyable item reports `failed` without showing anything to the player.

#### What can be sold

* Wearables and emotes from a collection, with a urn in the form `urn:decentraland:<matic|amoy>:collections-v2:<contract>:<itemId>`.
* The item needs a primary listing (sold by its creator) that can be paid with Credits.
* Use `matic` urns in production, and `amoy` urns when testing against the `.zone` environment.

{% hint style="warning" %}
**Note:** Purchases are real: a confirmed purchase spends the player's Credits and mints the item. The same rules as for the other panels apply: the call must come from a player action, and the player must be standing in your scene. Each confirmation uses up the player action that opened it, so after a dismissal your scene needs a new click to ask again.
{% endhint %}

#### Read the result without the helper

If you call `openExplorerUi` directly, pass `itemPurchase: { urn }` and read the `ExplorerItemPurchaseResult` component on `engine.RootEntity`. Like `ExplorerUiEventsResult`, it is a grow-only set, so filter it by `timestamp` or use `onChange()`. Each entry has `urn`, `timestamp`, `requestId` and `status` (`purchased`, `dismissed` or `failed`). Pass a `requestId` of 1 or higher on the call to match each result to the call that caused it.

#### Where it works

Not every client can make purchases yet. Where purchases aren't available, the call answers `REJECTED_FEATURE_DISABLED` and nothing opens. Check `openResult`, and keep another option in your scene, such as a link to the item in the Marketplace.

{% hint style="info" %}
**💡 Tip**: See the [`79,-5-item-purchase`](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/79,-5-item-purchase) test scene for a complete example, with a wearable, an emote and an invalid urn.
{% endhint %}

### Open the in-game shop

`EU_SHOP` opens the in-game shop on its overview, and `EU_SHOP_NAMES` opens it on its Names section, where the player can claim a NAME. Unlike `EU_ITEM_PURCHASE`, they take no parameters: the player browses and buys inside the shop itself, and your scene isn't told what they bought.

```ts
import { openExplorerUi } from '~system/RestrictedActions'
import { engine, ExplorerUi, InputAction, MeshCollider, MeshRenderer, pointerEventsSystem, Transform } from '@dcl/sdk/ecs'
import { Vector3 } from '@dcl/sdk/math'

const namesBooth = engine.addEntity()
Transform.create(namesBooth, { position: Vector3.create(8, 1, 8) })
MeshRenderer.setBox(namesBooth)
MeshCollider.setBox(namesBooth)

pointerEventsSystem.onPointerDown(
	{ entity: namesBooth, opts: { button: InputAction.IA_POINTER, hoverText: 'Claim a NAME' } },
	() => {
		void openExplorerUi({ ui: ExplorerUi.EU_SHOP_NAMES })
	}
)
```

Both follow the same rules as the other panels: a player action, the player standing in your scene, and `REJECTED_FEATURE_DISABLED` in clients that don't have the shop.

### Practical uses

Opening Explorer panels directly from your scene's content removes friction for players who might not know where to find these menus. Some ideas:

* **Performance settings**: If your scene detects that the player is running at a low frame rate, show a UI prompt suggesting they lower their graphics settings, with a button that opens the settings panel. See [Help players adjust their settings](../optimizing/performance-optimization.md#help-players-adjust-their-settings) for a full example.
* **Onboarding**: If your experience relies on wearables or emotes, add a mirror or wardrobe that opens the backpack panel so players can equip them without leaving the flow of your scene. Use `openExplorerUiAndWait()` to carry on once they close it.
* **In-scene shops**: A vending machine or shop counter that opens the purchase confirmation for a wearable or emote, and rewards the player once the result is `purchased`. Or a sign that opens the in-game shop, or its Names section for players who don't have a NAME yet.
* **Photo opportunities**: Next to a scenic photo spot, add a sign that opens the camera reel panel so players can review the pictures they've taken.
* **Events and places**: In a lobby or hub scene, add a billboard that opens the events or places panel so players can find what to do next.

Not every panel exists in every client. The camera reel, places and events panels sit behind feature flags and can be switched off, and the communities panel may be unavailable to some players. In those cases the call answers `REJECTED_FEATURE_DISABLED` and nothing opens. Check `openResult` and keep a fallback inside your scene for anything a player genuinely needs.
