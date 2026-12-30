---
description: Learn how to use lights in your scene
---

# Lights

Lights are a fundamental part of 3D graphics. They are used to illuminate the scene and create a sense of depth and realism, and can be used to create different moods and atmospheres.

By default, the scene is lit with a single directional light. This is a light that shines in a specific direction, and is used to simulate the sun or the moon. See [Skybox Control](../interactivity/skybox-control.md) for more information.

You can add up to 1 light per parcel in your scene.

There are two supported types of lights:

- Point light: A light that shines in all directions from a specific point.
- Spot light: A light that shines in a specific direction, and covers only a cone-shaped area.

{% hint style="warning" %}
**📔 Note**: Lights that are embedded inside a `.glb` or `.gltf` file are ignored by Decentraland. If your 3D model was exported with lights in it, they won't illuminate anything in the scene. The only valid sources of light are entities that have the `LightSource` component. If you want a lamp model to shine, add a `LightSource` to the same entity, or to a child entity positioned where the bulb is.
{% endhint %}

{% hint style="info" %}
**💡 Tip**: The Creator Hub asset catalog has ready-made **Spotlight** and **Point Light** smart items, in the **lights** category. Each bundles a model, a configured `LightSource`, and Turn On, Turn Off, and Toggle actions, so you don't need to write any code. There is also a decorative **Spotlight** under **decorations**, which is a model only and casts no light. Pick from the **lights** category when you want real illumination.

![The Point light and Spotlight smart items in the asset catalog.](../../images/editor/light-items.webp)

<img src="../../images/editor/light-settings.webp" alt="The Light Settings panel of a Point light, with its Color and Intensity." width="400">
{% endhint %}

## Adding a light

To add a light to your scene, you need to create a light entity and add the `LightSource` component to it.

```ts
import { engine, LightSource } from '@dcl/sdk/ecs'

const light = engine.addEntity()

Transform.create(light, {
  position: Vector3.create(10, 3, 10),
})

LightSource.create(light, {
  type: LightSource.Type.Point({})
})
```

{% hint style="warning" %}
**📔 Note**: A light with the default brightness will be hardly visible with the midday sun, like in the real world. You can use the [Skybox Control](../interactivity/skybox-control.md) to force the skybox to night time, or increase the brightness by setting the `intensity` property of the `LightSource` component to a higher value.
{% endhint %}

## Spot lights

Spot lights are lights that shine in a specific direction, and cover a specific cone-shaped area. The direction of the light is defined by the entity's Transform component: the light shines along the entity's forward direction (its local +Z axis). The aperture of the cone is defined by the `innerAngle` and `outerAngle` properties of the `LightSource` component.

The example below rotates the entity 90 degrees around its X axis, so the light points straight down. A rotation of -90 degrees points it at the sky.

```ts
import { engine, LightSource } from '@dcl/sdk/ecs'

const light = engine.addEntity()

Transform.create(light, {
  position: Vector3.create(10, 3, 10),
  rotation: Quaternion.fromEulerDegrees(90, 0, 0),
})

LightSource.create(light, {
	type: LightSource.Type.Spot({
      innerAngle: 30,
      outerAngle: 60
    }),
	shadow: true
})
```

The `innerAngle` is the angle of the inner cone, where the light is at full brightness, and the `outerAngle` is the angle of the outer cone, where the light gradually fades out towards the edges of the cone. You can play with these values to create different effects, for lights that are more focused or more diffuse.

## Intensity and color

All lights, both point and spot, have a color and an intensity. The color is defined by the `color` property of the `LightSource` component, and the intensity is defined by the `intensity` property.

```ts
import { engine, LightSource } from '@dcl/sdk/ecs'

const light = engine.addEntity()

Transform.create(light, {
  position: Vector3.create(10, 3, 10),
})

LightSource.create(light, {
  type: LightSource.Type.Point({}),
  color: Color3.Red(),
  intensity: 10000,
})
```

The color is a `Color3` object, if not specified it will be white. You can set this to any color you want, which can have a big impact on the mood of the scene.

The intensity is expressed in candels (lumens/m^2 at 1 m distance, or lumens divided by 4\*pi).

The defualt intensity is 16000, this is the brightness of an average lightbulb in the real world and can be seen up to around 10 meters away from the light source. If you need the light to be visible from further away, or during the day, you can increase the intensity.

The distance at which the light is visible is the fourth root of the intensity value (`intensity^0.25`).

- At an intensity of 625, the light is visible up to around 5 meters away.
- At an intensity of 10000, the light is visible up to around 10 meters away.
- At an intensity of 160000, the light is visible up to around 20 meters away.

## Shadows

Each light can cast shadows or not. By default they don't, but you can enable them by setting the `shadow` property of the `LightSource` component to `true`.

```ts
import { engine, LightSource } from '@dcl/sdk/ecs'

const light = engine.addEntity()

Transform.create(light, {
  position: Vector3.create(10, 3, 10),
  rotation: Quaternion.fromEulerDegrees(90, 0, 0),
})

LightSource.create(light, {
	type: LightSource.Type.Spot({
      innerAngle: 30,
      outerAngle: 60
    }),
	shadow: true
})
```

{% hint style="warning" %}
**📔 Note**: Shadows are only supported for spot lights. Point lights don't support shadows. If there are multiple lights in the scene, some of them may not be casting shadows, see [Light optimization](lights.md#light-optimization) for more information.
{% endhint %}

## Switching a light on and off

The LightSource component has a `active` property that can be used to switch a light on and off. This is useful if you want to turn a light off without removing it from the scene, or without setting the `intensity` to 0 and losing reference of what the original intensity was.

```ts
import { engine, LightSource } from '@dcl/sdk/ecs'

const light = engine.addEntity()

Transform.create(light, {
  position: Vector3.create(10, 3, 10),
  rotation: Quaternion.fromEulerDegrees(90, 0, 0),
})

LightSource.create(light, {
	type: LightSource.Type.Spot({
      innerAngle: 30,
      outerAngle: 60
    }),
	shadow: true,
	active: true
})

const lightSwitch = engine.addEntity()

Transform.create(lightSwitch, {
  position: Vector3.create(8, 1, 10),
})

MeshRenderer.setBox(lightSwitch)

MeshCollider.setBox(lightSwitch)

pointerEventsSystem.onPointerDown(
	{
		entity: lightSwitch,
		opts: {
			button: InputAction.IA_POINTER,
			hoverText: 'Click',
		},
	},
	function () {
		const lightSource = LightSource.getMutable(light)
		lightSource.active = !lightSource.active
	}
)
```

## Light optimization

Light sources can have a pretty big impact on the performance of your scene. For this reason, the engine will automatically optimize the scene by disabling some of the lights or their shadows, starting with the ones that are further away.

The number of active lights in a scene is capped at one per parcel, with a maximum of 4 lights per scene. The player's quality settings also matter:

- Low quality: no scene lights at all
- Medium and High quality: the per-scene cap above applies. These presets also set a separate rendering limit (6 on Medium, 10 on High), but it doesn't raise the per-scene cap.
- Mobile: the app has its own presets, from no scene lights on Very Low up to 8 lights on High. See [Lights and particles on mobile](../optimizing/scene-limitations.md#lights-and-particles).

The quality settings slider can lower a preset's rendering limit further.

If there are more lights than allowed, the engine automatically turns off the lights furthest from the camera. As the camera moves, the engine turns lights back on when they are close enough. In normal play the camera follows the player, so in practice these are the lights nearest the player.

{% hint style="warning" %}
**📔 Note**: On the Low quality preset, scene lights are switched off completely. A correctly built `LightSource` then shows nothing, and no amount of intensity, range or material tuning changes that. If a light "doesn't work", check the quality setting before anything else. Treat Medium as the lowest setting your scene supports, rather than requiring High.

An emissive material that glows is not proof that a light is working. A glowing lamp mesh and the light it casts on nearby surfaces are two separate things to check.
{% endhint %}

Because some players see no scene lights at all (Low quality on desktop, Very Low on mobile), make sure your scene still works without them. Anything players need to see, like the path forward or an object they can interact with, should stand out through emissive materials, textures or the skybox. Use `LightSource` as an extra, not as the only cue. The same goes for shadows: don't make a shadow the only way to tell where an object is.

In all cases, the engine renders shadows for at most 3 lights: the 3 spot lights nearest the camera. This count includes spot lights that have `shadow` turned off. Spot lights further away still light the scene, but without shadows. Point lights never cast shadows.

Shadows also depend on distance from the camera. On desktop, a spot light with `shadow` enabled behaves the same on the Medium and High presets:

- Less than 20 meters away: the light casts hard-edged shadows. Desktop never renders soft shadows for scene lights.
- More than 20 meters away: the light still shines, but casts no shadows.

The light sources themselves keep illuminating the scene at much larger distances: they are only disabled when they are more than 160 meters (10 parcels) from the camera. This makes lights suitable for large-scale setups like stage lighting at live events, where most of the audience is far from the light sources.

It's also important to note that lights are only rendered if the player is standing inside the scene. If the player is outside the scene, the lights will not be rendered.

## Light range

The lightSource component has a `range` property that can be used to set the maximum distance at which the light is visible. By default, the value of the `range` property is -1, which means that the light range depends on the intensity of the light.

The range is calculated as the fourth root of the intensity value (`intensity^0.25`).

- At an intensity of 16000, the range is around 11 meters.
- At an intensity of 160000, the range is around 20 meters.
- At an intensity of 1600000, the range is around 36 meters.

The default setting ensures that the dropoff curve is smooth and looks natural. But in case you want to limit the range of the light, you can set the `range` property to a positive number.

```ts
import { engine, LightSource } from '@dcl/sdk/ecs'

const light = engine.addEntity()

Transform.create(light, {
  position: Vector3.create(10, 3, 10),
})

LightSource.create(light, {
  type: LightSource.Type.Point({}),
  intensity: 16000,
  range: 20,
})
```

{% hint style="warning" %}
**📔 Note**: Setting the `range` property to a positive number will abruptly cut the light at the provided distance. This is useful if you want to create a light that is only visible in a specific area, or to optimize the performance of your scene. Setting the `range` to a value that is larger than what the light can actually reach with its current intensity will not have any effect.
{% endhint %}

## Light masks

You can use a light mask to produce some interesting effects. Instead of illuminating the entire area, you can apply a texture to be used as a filter that will only illuminate parts of the area.

Masks are more typically used with spot lights, but they can also be used with point lights. Below is an example of a spot light with a mask applied.

```ts
import { engine, LightSource } from '@dcl/sdk/ecs'

const light = engine.addEntity()

Transform.create(light, {
  position: Vector3.create(10, 3, 10),
})

LightSource.create(light, {
	type: LightSource.Type.Spot({
      innerAngle: 30,
      outerAngle: 60
    }),
	shadow: true,
	shadowMaskTexture: Material.Texture.Common({src: "assets/scene/images/lightmask1.png"})
})
```

For example, you can apply the image below to produce a fun effect where the light is only visible in the areas where the texture is white. You can can use this with lights of any color and intensity.

![](../../images/lightmask1.webp)

With a black and white image, the light is either hitting an area or not. It's also possible to pass an image with colors, and these colors will tint your light on each area, this can be used to project a colored logo or image onto a surface.

{% hint style="warning" %}
**📔 Note**: The image used as a mask must have a height and width in pixels that is a power of 2 (eg: 1024, 512, 256). This feature doesn't work for images that have different dimensions.
{% endhint %}

When applying a mask to a point light, the texture will be wrapped as a cube around the light source. If you want to avoid having visible edges between the sides of the cube, make sure the texture has continuity in the edges.

```ts
import { engine, LightSource } from '@dcl/sdk/ecs'

const light = engine.addEntity()

Transform.create(light, {
  position: Vector3.create(10, 3, 10),
})

LightSource.create(light, {
	type: LightSource.Type.Point({}),
	shadowMaskTexture: Material.Texture.Common({src: "assets/scene/images/point-light-mask1.png"})
})
```

For example, the image below displays each of the letters on different sides of the cube (Y on top, -Y on the bottom, X on the right, -X on the left, Z on the front, -Z on the back).

![](../../images/point-light-mask1.webp)

{% hint style="info" %}
**💡 Tip**: Combine lights with a [Particle System](particle-system.md) for richer visual effects. For example, pair an additive-blend fire particle system with a warm point light to create a convincing campfire.
{% endhint %}

{% hint style="info" %}
**💡 Tip**: For a working example of this component, see the [`0,4-dynamic-lights`](https://github.com/decentraland/sdk7-test-scenes/tree/main/scenes/0,4-dynamic-lights) test scene, which covers both `LightSource.Type.Point` and `LightSource.Type.Spot`, runtime changes via `LightSource.getMutable()`, shadows, and `shadowMaskTexture`.
{% endhint %}

## Lights in the dark

Lights are easiest to appreciate when the sky doesn't compete with them. The `Skybox`, `Sun` and `EnvironmentFog` components can black out the sunlight, the sky colors (and with them the ambient light), the fog, the clouds and the stars, so that your lights become the only source of illumination. See [Complete darkness](../interactivity/skybox-control.md#complete-darkness).

On the Low quality preset, scene lights don't render at all, so a fully dark scene appears completely black for those players. Use emissive materials to keep anything essential visible. The mobile app supports these components from v1.16.3, released at the end of November 2026. Mobile players on an earlier version keep seeing the regular sky.
