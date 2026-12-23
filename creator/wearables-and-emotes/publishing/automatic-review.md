---
description: Every check the Builder runs on wearables and emotes, and how to fix what it finds.
---

# Automatic Review

The Builder checks every wearable and emote against the rules on this page. It measures the files, so you get the result in minutes.

## When the checks run

1. **When you upload an item and before you pay.** The Builder checks the 3D model, the animation and the thumbnail in your browser. You see the result on each item, and again when you click **Publish Collection**.
2. **After you publish.** An automated review runs every check on this page, including the ones that render the item on the avatar. It takes about 5 minutes.
3. **Approval.** A collection that passes the automated review, with no errors, is approved automatically, even if it has warnings. Some collections still go to a curator from the [Curation Committee](curation-committee.md), who approves them or requests fixes: see [Publishing Collections](publishing-collections.md#4-curator-review).

See [Publishing Collections](publishing-collections.md) for the whole process.

## Errors and warnings

Each finding tells you what is wrong, in which file, the value that was measured, the limit, and how to fix it.

| Result      | What it means                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------- |
| **Error**   | The item breaks a rule. Fix it before the collection can move on.                               |
| **Warning** | The item may have a problem. It doesn't stop the collection, and most warnings don't stop its automatic approval, but you should check it. See [which collections go to a curator](publishing-collections.md#4-curator-review). |

{% hint style="warning" %}
The checks that render the item, read its files in full or review its code run **after** you pay the publication fee, and they can find errors. The fee isn't refunded. Fix the items and request the review again: you don't pay a second time.
{% endhint %}

If you think that the automated review flagged an item by mistake, click **Request curator review** and a curator looks at it instead.

## Limits of the automated review

* You can run up to **5 automated reviews per day**, counting all your collections. The count resets at 00:00 UTC. After that, you can wait or request a curator review.
* The automated review checks up to **50 items** at a time. A collection with more items goes to a curator.
* [Linked Wearables](../wearables/linked-wearables.md) don't go through the automated review. A curator reviews them.

## What a curator still reviews

The automated review doesn't judge whether the content is yours to publish or whether it is appropriate. When a collection reaches a curator, the curator checks that it respects the [Content Policy](https://decentraland.org/content/): no copies of other creators' work, no use of intellectual property without permission, and no offensive content. The curator also weighs its warnings.

## Files and item information

The Builder checks the thumbnail when you upload the item and before you pay. The other checks in this group run in the automated review, after you publish the collection.

### File format {#file-format}

Wearables must be exported as a single .glb file (a .gltf works too when everything is embedded in it). Eyebrows, eyes and mouth items are PNG images with a transparent background instead of a 3D model.

* **Result:** Error. Warning when the size of an eyebrows, eyes or mouth image is not a power of two.
* **How to fix it:** In Blender: File → Export → glTF 2.0, format 'glTF Binary (.glb)'. For eyebrows/eyes/mouth, export a square PNG with a transparent background instead.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### glTF validity {#gltf-valid}

The 3D file must be valid and readable. Corrupt or incomplete exports can't be loaded by the engine.

* **Result:** Error.
* **How to fix it:** Re-export the model from Blender — the file is corrupt or was cut off mid-export. If it keeps failing, re-import the .glb into a fresh Blender scene to find what breaks.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Metadata {#metadata}

The item's information (name, category, rarity) must be complete and valid.

* **Result:** Error. A difference between the information you entered and the one inside the file is a warning.
* **How to fix it:** Fill in the item's name, category and rarity in the Builder. If you uploaded a .zip with a wearable.json or emote.json file, correct the field that the finding names.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#properties)

### Representations {#representations}

The item must include a model for the body shapes it supports, and every listed file must be present in the upload.

* **Result:** Error.
* **How to fix it:** Make sure every body shape the item supports has its model file. In the Builder, open the item and add the missing representation, or upload the item again.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#adding-another-representation)

### File size {#file-size}

The full item — model, thumbnail and rarity image included — must stay under 3 MB (9 MB for skins) so it loads fast in-world.

* **Result:** Error.
* **How to fix it:** Shrink textures first (biggest win): halve them (1024×1024 → 512×512) and re-bake. Then remove unused geometry and merge duplicated meshes. The thumbnail and rarity image count toward the limit too.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Thumbnail {#thumbnail}

The thumbnail is the preview image shown in the marketplace and backpack: a square PNG with a transparent background, up to 1024×1024 and 1 MB — the same limits the catalyst enforces.

* **Result:** Error when the thumbnail is missing, is not a PNG, or is larger than 1024x1024px or 1 MB. Warning when it is not square or its background is not transparent.
* **How to fix it:** Export a square PNG of at most 1024×1024 with a transparent background (in Blender: render with Film → Transparent; in Photoshop/GIMP: delete the background layer before saving).
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#custom-thumbnails)

### Name & description {#name-description}

Names are limited to 32 characters and descriptions to 64, and neither may contain the ':' character. An item can have up to 20 tags.

* **Result:** Error.
* **How to fix it:** Shorten the name (max 32 chars) or description (max 64), remove any ':' characters, and keep up to 20 tags.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#description)

### Category {#category}

The item must declare a valid category (hat, upper body, feet…). Base body shapes can't be published as wearables.

* **Result:** Error.
* **How to fix it:** Pick a valid wearable slot (hat, upper body, feet…) or emote category (dance, fun, greetings…) in the Builder. Base body shapes can't be published.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#category)

### Content integrity {#content-integrity}

Each uploaded file's hash must match its content, proving nothing was altered or corrupted after export.

* **Result:** Error.
* **How to fix it:** Upload the item again. A file changed after the item was put together.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#uploading-your-file)

### glTF hygiene {#gltf-hygiene}

The model must not include cameras, lights or unsupported extensions — the engine ignores them, they only add weight.

* **Result:** Error for cameras, lights and required extensions that are not supported. Warning for other unknown extensions.
* **How to fix it:** Delete cameras and lights from the scene before exporting (or untick 'Cameras' and 'Punctual Lights' in Blender's glTF export panel). Disable unsupported material extensions.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Smart wearable {#smart-wearable}

Smart wearables must include a complete scene bundle, request only allowed permissions, and keep the preview video under 250 MB.

* **Result:** Error for an incomplete scene, an empty file or a video over the limit. Warning for a permission outside the allowed set.
* **How to fix it:** Include the complete scene bundle (scene.json + code), request only allowed permissions, and keep the preview video under 250 MB.
* **Learn more:** [Smart Wearables](../../sdk7/projects/smart-wearables.md)

## 3D model

These checks run on wearables: when you upload the item, before you pay, and again in the automated review. Eyebrows, eyes and mouth items are images, so the mesh checks do not apply to them.

### Texture count {#texture-count}

Models may use at most 2 textures (5 for skins).

* **Result:** Error.
* **How to fix it:** Bake your textures into a single atlas (Blender: UV → Pack Islands, then bake all materials to one image) so the model references at most 2 images.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Texture size {#texture-size}

Textures must be square and at most 1024×1024 pixels.

* **Result:** Error when a texture is over the limit or not square. Warning when its size is not a power of two.
* **How to fix it:** Resize the texture to 1024×1024 or smaller and make it square — re-bake or scale it in any image editor.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Texture format {#texture-format}

Textures must be standard 8-bit PNG or JPEG images.

* **Result:** Error.
* **How to fix it:** Convert the texture to 8-bit PNG or JPEG. In Blender's image settings pick 'RGBA 8-bit'; 16-bit and exotic formats aren't supported.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Texture maps {#texture-maps}

Only base color, emission and alpha textures are supported. Normal, roughness, metallic and occlusion maps are ignored by the avatar renderer: they do not show in-world and only add to the file size. They are a warning, not a rejection.

* **Result:** Warning.
* **How to fix it:** Remove normal, roughness, metallic and occlusion maps — the avatar renderer ignores them. Bake any detail you want to keep into the base color texture.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Material count {#material-count}

Models may use at most 2 materials, or 3 when one of them is emissive or transparent (5 for skins), not counting the skin material (AvatarSkin_MAT).

* **Result:** Error.
* **How to fix it:** Merge materials: join meshes and assign one shared material with an atlas texture. At most 2 materials, or 3 when one is emissive or transparent (5 for skins), not counting the skin material (any material with "skin" in its name, such as AvatarSkin_MAT).
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Material & mesh names {#material-names}

The material that shows skin should be named AvatarSkin_MAT so the engine can tint it to the player's skin color. The engine tints any material with "skin" in its name, so a copy such as AvatarSkin_MAT.001 works too.

* **Result:** Error for a mesh that uses a reserved name. Warning for a skin without a skin material.
* **How to fix it:** Rename the material that shows skin to 'AvatarSkin_MAT' so the engine can tint it. Avoid reserved mesh-name patterns (_mouth, _eyebrows, _eyes) on non-facial items.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#base-materials-and-textures)

### Triangle count {#triangle-count}

Each category has a triangle budget (for example 1,500 for upper body, 500 for eyewear). Hiding other categories adds their budget to yours: hiding the base hands adds 500, and an item that hides the whole head may reach 4,000. A skin keeps its own budget (5,000) whatever it hides. Up to 10% over the budget is a warning; more than that is rejected.

* **Result:** Warning up to 10% over the budget. Error above that.
* **How to fix it:** Reduce geometry in Blender: add a Decimate modifier, delete faces that are never visible (inside the body), and merge tiny details into textures. Hiding other slots adds their budget to yours, except for skins.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Bounding box {#bounding-box}

The model must fit within the avatar's bounds: 2.42 m high, 2.42 m wide, 1.4 m deep.

* **Result:** Error.
* **How to fix it:** Scale the model down to fit the avatar bounds (2.42 × 2.42 × 1.4 m) and apply the scale (Ctrl+A in Blender). Check your export units are meters.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Skeleton {#skeleton}

The model must be rigged to the standard avatar skeleton (62 named bones). Renamed, missing or leftover helper bones break the item in-world.

* **Result:** Error.
* **How to fix it:** Rig on the official skeleton: import Avatar_File.blend from the Blender toolkit and skin to those bones without renaming them. Delete leftover '_end' helper bones before export.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#skin-weighting)

### Bone weights {#bone-weights}

Each vertex may be influenced by at most 4 bones, and its weights must add up to 1. Anything else deforms badly during animation.

* **Result:** Error for more than 4 bones per vertex or weights that do not add up to 1. Warning for vertices without weights.
* **How to fix it:** In Blender Weight Paint: Weights → Limit Total (4), then Weights → Normalize All. Re-check any vertex the finding names.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#skin-weighting)

### Hands geometry {#hands-geometry}

Hand accessories must be skinned to the hand bones — worn items like gloves, not held items like swords.

* **Result:** Warning.
* **How to fix it:** Skin the accessory to the hand bones (Avatar_RightHand / fingers) so it moves with the hand — held props like swords aren't wearables.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#hands)

### Hides/replaces {#hides-replaces}

The hides list (Overrides in the Builder) says which slots and body parts disappear when the item is worn. An item cannot hide its own category, so that entry does nothing. A skin replaces the whole avatar: the engine hides the body, hair, facial hair, clothes, shoes and hand accessories under it, but a mask, eyewear, earring, tiara, top-head item, hat or helmet the player also wears is still drawn on top unless the skin hides those slots. Curators ask skins to hide all of them.

* **Result:** Warning.
* **How to fix it:** In the Builder, open the item, go to Overrides and edit the two lists (**Hidden base body parts** and **Hidden wearable categories**). Remove the item's own category. For a skin, under **Hidden wearable categories** select mask, eyewear, earring, tiara, top head, hat and helmet (and every other option offered), then save and publish again.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#overrides)

### Hides match the model {#hides-coverage}

Hiding a body part removes it from the avatar. An item that hides the head has to be a head (a helmet that encloses it, a full mask): a hat or a top-head item that hides the head leaves the avatar headless. An item that hides the hands has to model both hands: a top or pants that hide the hands leave the arms ending at the wrist. And a long garment has to hide the slot it covers: a dress in the upper body slot that reaches the lower legs without hiding the lower body lets the pants or skirt the player wears poke through it.

* **Result:** Error when the item hides the head or the hands without covering them. Warning for a long upper body that does not hide the lower body.
* **How to fix it:** In the Builder, open the item and go to Overrides. Under **Hidden base body parts**, unselect Head or Hands unless the model really replaces them: a head item has to reach from above the head bone down past it towards the neck, and a hands item needs both hands modelled, not one. For a dress, coat or jumpsuit that reaches the lower legs, select Lower body under **Hidden wearable categories** (and model the legs it leaves visible), or shorten the garment.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#overrides)

### Static mesh {#static-mesh}

Wearable models shouldn't contain animations or shape keys — the engine ignores them on wearables, so they only add file size.

* **Result:** Warning.
* **How to fix it:** Delete leftover animations and shape keys before exporting a wearable (in Blender: remove actions in the Dope Sheet and shape keys in Object Data) — they're ignored in-world and only add file size.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Spring bones {#spring-bones}

Spring bones (bouncing hair, tails, earrings) are limited to 12 per item, with their physics values inside the allowed ranges.

* **Result:** Warning for more than 12 spring bones. Error for a parameter outside its range.
* **How to fix it:** Keep at most 12 spring bones (names containing 'springbone') and keep stiffness/gravity/drag inside the allowed ranges.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#spring-bones)

### Male and female versions {#representations-match}

The male and female avatars differ at the chest, waist and hips. The two versions of an upper- or lower-body garment should sit on their bodies the same way: one far higher, lower or bigger than the other is usually a broken export, and curators send back waistbands at the wrong height and broken hip seams. Hair, hats and other items can differ by body on purpose and are not compared.

* **Result:** Warning.
* **How to fix it:** Wear the item on both base bodies in the Builder preview. If one version is far higher, lower or bigger than the other, fix its scale or position in your 3D tool and upload it again.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Skin deformation {#skin-deformation}

The avatar moves your mesh with its own bones. If the file lists its joints in another order than the avatar's skeleton, was bound to a different skeleton pose, lost its weights on one side, or has a part weighted to the wrong bone, it collapses, stretches or spikes as soon as the avatar moves, even when it looks right in Blender.

* **Result:** Warning or error, depending on the problem and on how much of the mesh is affected.
* **How to fix it:** Rig on the official armature from the Blender toolkit (Avatar_File.blend) without moving, scaling or re-orienting its bones, and don't apply the armature's transforms (Ctrl+A): the avatar's bones keep their 0.01 scale. In Weight Paint, check that both sides are painted the same, that small hanging parts follow the bone of the piece they hang from, and that head items are weighted to Avatar_Head. Then pose the armature (arms down, arms up, head turned) and look for spikes.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#skin-weighting)

## Emotes

These checks run on emotes: when you upload the item, before you pay, and again in the automated review.

### Duration {#duration}

Emotes are limited to 10 seconds (300 frames at 30 fps).

* **Result:** Error over 10 seconds. Warning when the frame rate is under 25 or over 35 fps.
* **How to fix it:** Trim the animation to 10 seconds — 300 frames at 30 fps. Set the scene to 30 fps and cut keys past frame 300.
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#the-animation-length)

### Animation clips {#animation-clips}

An emote has one avatar animation — plus one prop animation of the same length if it uses a prop — named with the _Avatar/_Prop convention.

* **Result:** Error.
* **How to fix it:** Keep exactly one avatar action (plus one prop action of the same length if the emote has a prop) and name them Name_Avatar / Name_Prop.
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#number-of-animations)

### Bone targets {#bone-targets}

Animation tracks may only target the avatar's bones (or the prop's). Tracks pointing anywhere else won't play in-world.

* **Result:** Error.
* **How to fix it:** Remove animation tracks that target meshes or non-avatar objects — only the avatar's rig bones (and the prop armature) can be animated.
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#the-animation-specifications)

### Loop seam {#loop-seam}

Looping emotes must start and end on the same pose, or the loop visibly snaps on every repeat.

* **Result:** Warning.
* **How to fix it:** Copy the first frame's pose and paste it on the last frame so the loop closes cleanly (Blender: select all bones, Copy Pose on frame 1, Paste on the last frame).
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#the-animation-specifications)

### Root motion {#root-motion}

The animation must keep the avatar inside the animation area: within the documented radius of its centre (the cylinder in the reference file and the Builder) and near the ground. A little past the radius is a warning; further is rejected.

* **Result:** Warning when the hips get more than 1 m from the center or travel more than 1 m up or down. Error over 1.5 m from the center or 4 m up or down.
* **How to fix it:** Keep the hips within the animation area's radius of its centre and near the ground — remove keys that walk the avatar away, or start the emote closer to the centre.
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#the-animation-specifications)

### Clip names {#clip-names}

Animation names use Capitalized_Words_With_Underscores — no spaces or special characters.

* **Result:** Error for a name that does not start with a capital letter or uses spaces or special characters. Warning for a word in lowercase.
* **How to fix it:** Rename the action to Capitalized_Words_With_Underscores — no spaces or special characters (e.g. 'Party_Dance_Avatar').
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#naming)

### Props {#props}

Emote props are limited to 3,000 triangles, 2 materials, 2 textures and 62 bones.

* **Result:** Error.
* **How to fix it:** Reduce the prop to 3,000 triangles, 2 materials and 2 textures, and parent it to an armature named 'Armature_Prop'.
* **Learn more:** [Props and Sounds](../emotes/props-and-sounds.md#the-basics-and-limitations)

### Audio {#audio}

Emote audio must be .mp3 or .ogg, within the size limit, and roughly the same length as the animation.

* **Result:** Error for a format other than .mp3 or .ogg, or audio over 3 MB. Warning when the audio and the animation differ by more than half a second.
* **How to fix it:** Convert the sound to .mp3 or .ogg, trim it to the animation's length, and keep total audio under the size limit.
* **Learn more:** [Props and Sounds](../emotes/props-and-sounds.md#format-and-limitations-for-audio-clips)

### Social outcomes {#social-outcomes}

Social emotes may define up to 3 outcomes, each pointing to an animation that exists in the file.

* **Result:** Error.
* **How to fix it:** Define at most 3 outcomes and make each one point to an animation clip that exists in the GLB.
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#number-of-animations)

### Prop area {#prop-area}

Props can move freely inside the animation area, a 4 x 4 x 4 m cube centred on the avatar, but must not leave it at any moment of the emote. How far a prop goes below the ground is not limited.

* **Result:** Warning when a prop goes up to 25 cm outside the cube. Error when it goes further, or when the props have too many vertices to measure.
* **How to fix it:** Open the Animation_Area_Reference collection of the avatar file in Blender, play the whole clip and move or scale down every prop that leaves the cube. A prop that waits outside until it appears must be scaled to 0 until then.
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#ground-reference-and-animation-area)

## Content

This check runs on every texture and thumbnail, in the automated review, after you publish the collection.

### QR codes {#qr-code}

Scannable QR codes are rejected — their target can change after review.

* **Result:** Error. Warning when an image couldn't be checked, for example because it is too large.
* **How to fix it:** Remove the QR code from the texture or thumbnail — QR targets can change after review, so they're rejected outright.
* **Learn more:** [Content Policy](https://decentraland.org/content-policy/)

## Rendered review

For these checks the Builder renders the item on the avatar and looks at the images. They run in the automated review, after you publish the collection.

### Renders at all {#render-valid}

Before anything else is judged, the item has to show up: a model that loads but draws nothing (missing textures, broken materials, wrong scale) is broken for everyone who equips it.

* **Result:** Error when nothing shows. Warning when the item shows very small.
* **How to fix it:** Open the exported GLB in the Builder preview or Blender's glTF import. If it shows nothing, re-export with textures embedded, materials assigned, and the mesh at avatar scale (about 2 m tall). If it shows but tiny, check its scale against the avatar.
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#building-3d-models-for-wearables)

### Thumbnail honesty {#thumbnail-honesty}

The thumbnail should show the item people will actually receive, with the same recognizable shape, colors, textures and included props.

* **Result:** Warning.
* **How to fix it:** Regenerate the thumbnail from the current item. Remove accessories or effects that are not included, and show its actual geometry and textures in a clear view.
* **Learn more:** [Uploading Wearables](../manage-collections/uploading-wearables.md#custom-thumbnails)

### Visual quality {#visual-quality}

What players see on the avatar has to look right: no skin poking through the garment, no stretched or floating parts, no missing textures or inside-out faces, and a size that fits the body. These are the defects curators most often send back.

* **Result:** Warning.
* **How to fix it:** Check the item on both body shapes in the Builder preview: fix clipping by adjusting the mesh or hiding the affected body part, re-weight stretched vertices to the right bones, embed and assign every texture, flip inverted normals, and export at avatar scale (about 2 m tall).
* **Learn more:** [Creating Wearables](../wearables/creating-wearables.md#best-practices)

### Emote visual quality {#emote-quality}

An emote is judged by what it looks like in motion: broken poses, feet floating or sinking, a visible jump when it loops, or an avatar that barely moves are the things curators send back.

* **Result:** Warning.
* **How to fix it:** Scrub the clip in Blender with the Decentraland avatar rig: keep the feet on the floor plane, end a looping clip on the same pose it starts with, end a one-shot clip near the rest pose, and keep the root from drifting.
* **Learn more:** [Creating Emotes](../emotes/creating-emotes.md#best-practices)

## Smart wearable code

This check runs on smart wearables, in the automated review, after you publish the collection.

### Smart wearable code {#smart-wearable-code}

A smart wearable runs its code on the client of every player who wears it. That code must not harm or deceive players (taking their data, asking for wallet signatures, running code from elsewhere, moving them or opening links on its own) and must not push ads or promotions at them.

* **Result:** Error for malicious code or spam. Code that is too large or too obscure to review goes to a curator.
* **How to fix it:** Remove the code the finding points at. Keep a smart wearable's code to its effect: animations, sounds, UI and interactions the player starts. Declare every permission the code needs in scene.json.
* **Learn more:** [Smart Wearables](../../sdk7/projects/smart-wearables.md)

