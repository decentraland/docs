---
description: >-
  Detect clicks, taps and button presses in your scene, on a computer and on a
  phone.
---

# Clicks, Taps and Buttons

A Decentraland scene can detect input actions from all of the buttons that are used to control the player's avatar. These include pointer clicks, several action buttons, and the keys that are used to move the avatar around. Button events can come from a mouse and keyboard on the desktop client, from the on-screen controls on the [mobile app](../../../build-for-mobile/mobile-client/overview.md), from a VR controller, or from other input devices — these are all interpreted the same by the SDK.

You can detect input actions against an entity. This involves pressing a button while the player's cursor is pointing at that entity's collider. You can also detect _global_ input event, that involve pressing activating the input at any time, without consideration for where the pointer is aiming.

{% hint style="warning" %}
**📔 Note**: Entities must have a [collider](../../3d-essentials/colliders.md) to respond to input actions. `MeshRenderer` models must also be given a `MeshCollider` component. Models from a `GltfContainer` may have their own embedded collision geometry, or they can be configured to use their visible geometry, they can also be given a `MeshCollider` component.
{% endhint %}

There are several different ways to handle input actions, depending on the use case.

* [**Register a callback**](register-callback.md): The easiest way to add interaction to a single entity. Write a single statement to set up a callback function and hover feedback.
* [**System-based**](system-based-events.md): Ideal for handling multiple entities with similar behavior. Use a system to iterate over similar entities and query for input actions on each, handling them all with the same logic. Hover feedback needs to be set up separately. This approach is also required for handling global input actions.
* [**Advanced**](advanced-button-events.md): Read the raw response data on each entity, including time-stamps and an event history of input events. This can be useful for defining custom interaction patterns.

## In the Scene Editor

The easiest way to handle click events is to select the item and tell the [AI Assistant](../../getting-started/vibe-coding.md#ai-assistant) what should happen, for example: "When a player clicks this, play a sound and open the door".

You can also set it up by hand. Use the no-code **On Click** or **On Input Action** Triggers on an item to call actions when clicking on it. Or use **On Global Click**, **On Global Primary** or **On Global Secondary** Triggers to react to global button events. See [Make any item smart](../../../scene-editor/interactivity/make-any-item-smart.md).

![An On Click trigger event that opens Old Wooden Door.](../../../images/editor/on_click.webp)

## Simple example

To detect clicks on an entity, use `pointerEventsSystem.onPointerDown`.

```ts
pointerEventsSystem.onPointerDown(
	{
		entity: myEntity,
		opts: { button: InputAction.IA_PRIMARY, hoverText: 'Click' },
	},
	function () {
		console.log('clicked entity')
	}
)
```

See [**Register a callback**](register-callback.md) for more information.

## Hover Feedback

It's important to make players aware that an entity is interactive. Otherwise, they might completely miss out on the experience you built. It's not a good experience to be clicking on every object hoping for one to respond.

When you use the [**Register a callback**](register-callback.md) method, two kinds of feedback are displayed whenever the player passes their cursor over the object:

* The entity's edge is highlighted (only on the Decentraland 2.0 Desktop client). The highlight is green if the entity is close enough to click, red if the entity is too far away.
* A hover hint appears near the cursor with UI text, signalling what will happen if they click.

When using the [**System-based**](system-based-events.md) method, you can achieve the same results by adding a `PointerEvents` component to the clickable entities.

Both the entity highlight and the hover hint can be disabled via properties in these methods and components.

The edge highlight outlines the entity whose collider the cursor is on, plus all of that entity's children. It never outlines the entity's parent or its siblings. Only shapes from a `MeshRenderer` and models from a `GltfContainer` get an outline, `TextShape` text doesn't. If you use an invisible box as a bigger clickable area, make the visible parts children of that box entity, otherwise nothing is outlined.

You could also implement [advanced custom hints](system-based-events.md#advanced-custom-hints), for example you could play a sound, making the entity change color, spin or enlarge while being pointed at, etc. Whatever you do, make sure that it's a clear signifier.

## Obstacles

Button events cast rays that only interact with the first entity on their path that is subscribed to the pointer events collision layer. This is true as long as the entity is within its distance limits. If the entity defines distance limits for both the camera and the avatar, it's enough for either one of the two to be close enough.

Register the pointer event on the same entity that has the collider. A pointer event registered on a parent entity, or on a child entity that has no collider of its own, never fires.

For an entity to be intercepted by the ray of a pointer event, either:

* The model must contain [collider meshes](../../../3d-modeling/colliders.md).
* The `GltfContainer` must be configured to use the [visible geometry with collision masks](../../3d-essentials/colliders.md#colliders-on-3d-models).
* The entity must have a [MeshCollider component](../../3d-essentials/colliders.md).

If another entity's collider is standing on the way of the entity that the player wants to interact with it, the player won't be able to click the entity that's behind, unless the entity has no collider, or this collider is configured to not respond to the pointer events collision layer.

```ts
// clickable entity
const clickableEntity = engine.addEntity()
MeshRenderer.setBox(clickableEntity)
MeshCollider.setBox(clickableEntity)
Transform.create(clickableEntity, { position: Vector3.create(8, 1, 8) })

pointerEventsSystem.onPointerDown(
	{
		entity: clickableEntity,
		opts: {
			button: InputAction.IA_POINTER,
			hoverText: 'Click',
		},
	},
	function () {
		console.log('clicked entity')
		const t = Transform.getMutable(clickableEntity)
		t.scale.y += 0.2
	}
)

// non-blocker for clicks
const nonBlocker = engine.addEntity()
MeshRenderer.setBox(nonBlocker)
MeshCollider.setBox(nonBlocker, ColliderLayer.CL_PHYSICS)
Transform.create(nonBlocker, { position: Vector3.create(10, 1, 8) })

// blocker for clicks
const blocker = engine.addEntity()
MeshRenderer.setBox(blocker)
MeshCollider.setBox(blocker, ColliderLayer.CL_POINTER)
Transform.create(blocker, { position: Vector3.create(8, 1, 10) })
```

{% hint style="warning" %}
**📔 Note**: For an entity to not only intercept a pointer event, but also to return data, the entity also needs to have a `PointerEvents` component. The `pointerEventsSystem` helpers also take care of this requirment.
{% endhint %}

## Pointer buttons

The following inputs can be handled by any of the approaches to detect input events.

| Input action | On a computer | On a phone | Shown on phones by default |
| --- | --- | --- | --- |
| `InputAction.IA_POINTER` | **Left mouse button** | Interaction button, bottom right | Yes |
| `InputAction.IA_PRIMARY` | **E** key | **E** button | Yes |
| `InputAction.IA_SECONDARY` | **F** key | **F** button | No |
| `InputAction.IA_ACTION_3` | **1** key | **1** button | No |
| `InputAction.IA_ACTION_4` | **2** key | **2** button | No |
| `InputAction.IA_ACTION_5` | **3** key | **3** button | No |
| `InputAction.IA_ACTION_6` | **4** key | **4** button | No |
| `InputAction.IA_JUMP` | **Space** key | Jump button, the largest one | Yes |
| `InputAction.IA_FORWARD` | **W** key | Joystick | Yes |
| `InputAction.IA_LEFT` | **A** key | Joystick | Yes |
| `InputAction.IA_BACKWARD` | **S** key | Joystick | Yes |
| `InputAction.IA_RIGHT` | **D** key | Joystick | Yes |
| `InputAction.IA_WALK` | **Control** key | | |
| `InputAction.IA_MODIFIER` | **Shift** key | | |

Each `InputAction` is abstracted away from the literal input in the keyboard so that it can be mapped to different inputs depending on the device. For this same reason, not all buttons on the keyboard can be tracked for button events, only the buttons that are used for movement and interaction. This intentional limitation ensures that content is compatible across desktop, the [mobile client](../../../build-for-mobile/mobile-client/overview.md), and future devices like VR controllers and other game controllers.

## On phones

The on-screen controls send the same input actions as a keyboard and mouse, so most scenes work on a phone without any changes. What differs is which buttons players can reach.

<figure><img src="../../../images/touch-controls/full-input.webp" alt="The on-screen controls with the + menu expanded, showing every input button"><figcaption><p>The on-screen controls with the "+" menu expanded: every input action is visible</p></figcaption></figure>

A scene built with SDK 7.32.0 or later starts with only three buttons visible: the interaction button, the E button and the jump button. `IA_SECONDARY` (F) and `IA_ACTION_3` to `IA_ACTION_6` (the `1`, `2`, `3` and `4` buttons) are **hidden by default**, so a key action bound to one of them has no button on a phone unless your scene shows it. On older SDKs all eight buttons show, with the lowest-priority ones behind a "+" overflow that is not easily reachable during gameplay.

For key actions, prefer:

* `IA_POINTER` for the main tap or interaction.
* `IA_PRIMARY` for a second action.
* `IA_JUMP` when an action maps naturally to jumping. It's the largest and most reachable button.
* [Trigger areas](../../3d-essentials/trigger-areas.md) when an action should fire automatically as the player approaches an entity.

If you need F or a numbered button, show it with [On-screen Controls](../touch-screen-controls.md).

### Joystick and gestures

* The **joystick** starts wherever the thumb lands inside its touch area, the lower-left part of the screen, not only on its resting spot.
* **Dragging** on the screen rotates the camera. It isn't exposed as an `InputAction`.
* **Pinching** switches between first and third person. It isn't exposed as an `InputAction` either. Players can also switch in **Settings** > **Gameplay**. Neither works while your scene forces the camera mode, for example with a [`CameraModeArea`](../../3d-essentials/camera.md).

### Change the touch controls

Scenes can reconfigure the on-screen controls: hide the joystick or crosshair, hide any button (including jump), change what the central button does, swap button icons, or replace the native controls entirely with custom UI. See [On-screen Controls](../touch-screen-controls.md) and [UI Input Binding](../../2d-ui/ui_input_binding.md).

<figure><img src="../../../images/touch-controls/custom-main-action.webp" alt="Customized on-screen controls"><figcaption><p>A customized HUD: joystick hidden, F shown, and a custom icon on the central jump button</p></figcaption></figure>

## Types of pointer events

Each input can produce the following types of pointer events. Each of the following is a value in the `PointerEventType` enum.

* `PET_DOWN`: Player pushes down a specific button while having the cursor pointing at the entity's collider.
* `PET_UP`: Player releases a specific button while having the cursor pointing at the entity's collider.
* `PET_HOVER_ENTER`: Player's cursor starts pointing at the entity's collider.
* `PET_HOVER_LEAVE`: Player's cursor stops pointing at the entity's collider.
* `PET_PROXIMITY_ENTER`: Player walks within the entity's proximity range while roughly facing it, regardless of where the cursor points. Desktop only.
* `PET_PROXIMITY_LEAVE`: Player moves out of the entity's proximity range. Desktop only.

See [**Proximity Events**](proximity-events.md) for how to use proximity-based interactions.

## Data from an input action

All input actions include data about the event, including things like the button that was activated, and where the pointer was pointing at at the time.

The following information can be obtained from any input event:

* `analog`: Optional number, only present on events from an analog input (like a joystick), storing the input's analog value.
* `button`: Which button id was pressed. The number corresponds to the `InputAction` enum, that lists all of the available buttons.
* `state`: Type of pointer event, from the enum `PointerEventType`. _0_ refers to `PointerEventType.PET_UP`, _1_ to `PointerEventType.PET_DOWN`, _2_ to `PointerEventType.PET_HOVER_ENTER`, _3_ to `PointerEventType.PET_HOVER_LEAVE`, _4_ to `PointerEventType.PET_PROXIMITY_ENTER`, _5_ to `PointerEventType.PET_PROXIMITY_LEAVE`

* `timestamp`: A [lamport timestamp](https://en.wikipedia.org/wiki/Lamport_timestamp) to identify each button event.

  > Note: This timestamp is not numbered based on the current time. Think of it as a counter that starts at 0 and is incremented by 1 for each event.

* `hit`: An object that contains the following data about the hit event:

  * `entityId`: Id number of the entity that was hit by the ray.
  * `meshName`: _String_ with the internal name of the specific mesh in the 3D model that was hit. This is useful when a 3D model is composed of multiple meshes.
  * `globalOrigin`: _Vector3_ for the position where the ray originates (relative to the scene)
  * `direction`: _Vector3_ with the direction vector of the ray, in global coordinates
  * `position`: _Vector3_ for the position where the ray intersected with the hit entity (relative to the scene)
  * `length`: Length of the ray from its origin to the position where the hit against the entity occurred.
  * `normalHit`: _Vector3_ with a normalized direction vector, describing the angle of the normal of the hit in world space.

This data is accessed in different ways depending on what approach you're using to handle input actions.

Using the [**Register a callback**](register-callback.md) approach, the first parameter passed to the callback function contains this entire data structure.

```ts
pointerEventsSystem.onPointerDown({ entity: myEntity }, function (cmd) {
	console.log(cmd.hit?.entityId)
})
```

Using the [**System-based**](system-based-events.md) approach, use `inputSystem.getInputCommand()` to fetch this data.

```ts
engine.addSystem(() => {
	const cmd = inputSystem.getInputCommand(
		InputAction.IA_POINTER,
		PointerEventType.PET_DOWN,
		myEntity
	)
	if (cmd) {
		console.log(cmd.hit?.entityId)
	}
})
```

{% hint style="warning" %}
**📔 Note**: For an entity to not only intercept a pointer event, but also to return data, the entity also needs to have a `PointerEvents` component. The `pointerEventsSystem` helpers also take care of this requirment.
{% endhint %}

Using the [**Advanced**](advanced-button-events.md) approach, the `PointerEventsResult` contains a list with a recent history of all pointer events against that entity.

```ts
engine.addSystem(() => {
	for (const [entity] of engine.getEntitiesWith(PointerEventsResult)) {
		const pointerEvents = PointerEventsResult.get(entity)

		for (const event of pointerEvents) {
			console.log(event.hit?.entityId)
		}
	}
})
```

## Lock or unlock the cursor

{% hint style="info" %}
**💡 Note**: `PointerLock` is a desktop-client concept (locked vs. unlocked mouse cursor). It has no effect on the [mobile app](../../../build-for-mobile/mobile-client/overview.md), where input is touch-based, so it's safe to leave in your scene.
{% endhint %}

Players in Decentraland's desktop client can toggle between two distinct interaction modes with their cursor:

* Locked cursor: moving the mouse shifts the camera and click events occur in the crosshair at the center of the screen 
* Unlocked cursor: the cursor is free to move independently of the camera, and players can click anywhere on the screen to interact with either the 3D space or the UI

These modes of interaction are ideal for different kinds of game mechanics, and you may want to make players adopt one or the other depending on what suits your scene best. You may also want to momentarily ensure the player's cursor is unlocked to allow them to interact with a UI, this is especially helpful for new players that aren't familiar with how this is controlled.

To change the player's cursor state, use the `PointerLock` component on the `engine.CameraEntity` entity.

```ts
import {PointerLock} from '@dcl/sdk/ecs'
    
PointerLock.createOrReplace(engine.CameraEntity, {isPointerLocked: false})
```

{% hint style="warning" %}
**📔 Note**: The engine provides a `PointerLock` component on the `engine.CameraEntity` by default. Use `createOrReplace()` or `getMutable()` rather than `create()`, which throws an error if the component already exists.
{% endhint %}

You can also query the player's cursor state by reading the `PointerLock` component's state.

```ts
import {PointerLock} from '@dcl/sdk/ecs'

const isPointerLocked = PointerLock.getOrNull(engine.CameraEntity)?.isPointerLocked
```

Use the `.onChange` function to react in changes in the pointer state. The following example enforces that the cursor is always unlocked.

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
