---
description: Teleport the player, or walk them to a new position inside your scene
---

# Move the Player

To change the player's position in the scene, use the `movePlayerTo()` function. Use it to respawn players, set up checkpoints, or make a player walk to a spot as part of a cutscene.

{% hint style="info" %}
**💡 Tip**: The easiest way to move the player is to use the [Scene Editor in Creator Hub](../../../scene-editor/get-started/about-editor.md). Use the no-code **Move player** or the **Move player here** Actions, see [Make any item smart](../../../scene-editor/interactivity/make-any-item-smart.md).
{% endhint %}

This function takes an object with the following properties:

* `newRelativePosition`: Where to position the player, expressed as a Vector3.
* `cameraTarget`: (optional) The direction to make the camera face, expressed as a Vector3 representing the coordinates of a point in space to look at. If no value is provided, the camera will maintain the same rotation as before moving.
* `avatarTarget`: (optional) The direction to make the avatar face, expressed as a Vector3 representing the coordinates of a point in space to look at. If no value is provided, the avatar will maintain the same rotation as before moving. If the player is in 1st person camera mode, the camera and avatar rotation are the same.
* `duration`: (optional) How long the transition should take, in seconds. If no value is provided, the transition will occur instantly. If a duration is provided, the avatar will walk or run to this new position.

{% hint style="warning" %}
**📔 Note**: During the transition, the avatar is not affected by colliders, so it can pass through objects.

{% endhint %}


```ts
import { movePlayerTo } from '~system/RestrictedActions'

// create entity
const myEntity = engine.addEntity()
MeshRenderer.setBox(myEntity)
MeshCollider.setBox(myEntity)

Transform.create(myEntity, {
	position: { x: 4, y: 1, z: 4 },
})

// give entity behavior
pointerEventsSystem.onPointerDown(
	{
		entity: myEntity,
		opts: { button: InputAction.IA_POINTER, hoverText: 'Click' },
	},
	function () {
		// respawn player
		movePlayerTo({
			newRelativePosition: Vector3.create(1, 0, 1),
			cameraTarget: Vector3.create(8, 1, 8),
			avatarTarget: Vector3.create(8, 1, 8),
		})
	}
)
```

The player's movement occurs instantly, without any confirmation screens or camera transitions.

{% hint style="warning" %}
**📔 Note**: Players can only be moved if they already are standing inside the scene's bounds, and can only be moved to locations that are inside the limits of the scene's bounds. You can't use `movePlayerTo()` to transport a player to another scene. To move a player to another scene, see [Teleports](../external-links.md#teleports).
{% endhint %}

The `movePlayerTo()` function is awaitable, so if the movement has a duration, you can use `await` to wait for the player to reach their destination.

```ts
import { movePlayerTo } from '~system/RestrictedActions'

pointerEventsSystem.onPointerDown(
	{
		entity: myEntity,
		opts: { button: InputAction.IA_POINTER, hoverText: 'Click' },
	},
	async function () {
		await movePlayerTo({
			newRelativePosition: Vector3.create(1, 0, 1),
			cameraTarget: Vector3.create(8, 1, 8),
			avatarTarget: Vector3.create(8, 1, 8),
			duration: 2,
		})
	}
)
```

{% hint style="warning" %}
**📔 Note**: Without a `duration`, the promise resolves as soon as the teleport is queued, not once the player has arrived. Code after the `await` runs while `Transform.get(engine.PlayerEntity)` still reports the old position, and the move that lands a moment later can cut off an emote you started there. If something has to happen on arrival, poll the player's position instead:

```ts
import { engine, Transform } from '@dcl/sdk/ecs'
import { Vector3 } from '@dcl/sdk/math'
import { movePlayerTo } from '~system/RestrictedActions'

function teleportThen(target: Vector3, onArrive: () => void) {
	void movePlayerTo({ newRelativePosition: target })

	let waited = 0
	function waitForArrival(dt: number) {
		waited += dt
		const pos = Transform.getOrNull(engine.PlayerEntity)?.position
		// compare on X and Z only, so a height difference can't stall the wait
		const arrived = pos !== undefined && Math.hypot(pos.x - target.x, pos.z - target.z) < 0.2
		if (!arrived && waited < 1.5) return // give up after 1.5s
		engine.removeSystem(waitForArrival)
		onArrive()
	}

	engine.addSystem(waitForArrival)
}
```
{% endhint %}

On the desktop client, if the player attempts to move during the duration of their transition, the transition is interrupted: the player stays where they are, and `movePlayerTo` resolves with `success` set to _false_. You can prevent this behavior by disabling all inputs while the transition is in progress using the `InputModifier` component, see [Restrict locomotion](locomotion.md#restrict-locomotion).

```ts
import { movePlayerTo } from '~system/RestrictedActions'
import {InputModifier, engine} from '@dcl/sdk/ecs'

pointerEventsSystem.onPointerDown(
	{
		entity: myEntity,
		opts: { button: InputAction.IA_POINTER, hoverText: 'Click' },
	},
	async function () {

		// disable all inputs
		InputModifier.create(engine.PlayerEntity, {
			mode: InputModifier.Mode.Standard({
				disableAll: true,
			}),
		})

		// move player
		await movePlayerTo({
			newRelativePosition: Vector3.create(1, 0, 1),
			cameraTarget: Vector3.create(8, 1, 8),
			avatarTarget: Vector3.create(8, 1, 8),
			duration: 2,
		})

		// enable all inputs
		InputModifier.deleteFrom(engine.PlayerEntity)
	}
)
```

{% hint style="warning" %}
**📔 Note**: To find out if a move was interrupted, compare with _false_: `if (result.success === false)`. Don't use `if (!result.success)`: the mobile app never sets `success`, so that check would treat every move as failed. The mobile app also ignores `duration` and moves the player at once. If your code needs to be sure that the player arrived, check their position, as in `teleportThen()` above.
{% endhint %}

{% hint style="info" %}
**💡 Tip**: To move a player to a different scene, or to different coordinates in the Genesis City map, see [Teleports](../external-links.md#teleports).
{% endhint %}
