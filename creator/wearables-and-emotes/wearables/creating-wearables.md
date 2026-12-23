---
description: Tips And Guidelines For Creating Decentraland Wearables
---

# Creating Wearables

![](../../images/wearables-and-emotes/creating-wearables/00_creating_wearables_banner.webp)

## Intro

This guide introduces the basics for creating custom 3D models for Decentraland wearables. It explains how the Decentraland avatar system works, and it illustrates how to properly model your own wearables.

_Note: this guide assumes that you already have some basic to intermediate knowledge of 3D modeling. If you’re new to 3D modeling,_ [_start here_](https://docs.decentraland.org/creator/3d-modeling/3d-models/)_._

{% hint style="info" %}
**💡 Tip**: Install the [Decentraland Tools Blender plugin](https://extensions.blender.org/add-ons/decentraland-tools/). It includes several handy functions to help you edit and export 3D models, wearables, and emotes.
{% endhint %}

Before you get started, download the example files for reference meshes and textures: [**Wearables Reference Models**](https://drive.google.com/drive/u/1/folders/12hOVgZsLriBuutoqGkIYEByJF8bA-rAU)

## The Decentraland Avatar System

The Decentraland "avatar system" is the broad collection of different body components and subcomponents that can be decorated with custom wearables. These components are:

* Body shape
* Head
  * Head shape
  * Eyebrows
  * Eyes
  * Mouth
* Upper body
* Lower body
* Handwear
* Feet
* Accessories

### **Base Body Shape**

After downloading the base avatar example file, load the model into your 3D editor, like Blender.

You’ll notice that each model contains 8 different meshes related to an armature. These meshes represent the head, eyebrows, eyes, mouth, upper body, lower body, hands and feet. You can use these example models as a reference and starting point for your own custom wearable.

Currently, there are two body shapes: A or B. Shape A (`AvatarShape_A.blend`) is the **female** body, used for the `BaseFemale` representation. Shape B (`AvatarShape_B.blend`) is the **male** body, used for `BaseMale`. The file names don't make this obvious, so double-check before you build: a body-hugging wearable built on the wrong file ends up with its two representations swapped.

![](../../images/wearables-and-emotes/creating-wearables/1_creating_wearables.webp)

### **Head**

![](../../images/head.webp)

_The base head includes different meshes attached that can be customizables as wearables: Eyebrows, Eyes and Mouth work as transparency masks rendered in front of the face._

### **Upper Body**

![](../../images/wearables-and-emotes/creating-wearables/3_upper_body.webp)

_The upper body, or torso, of an avatar. Does not includes the hands._

### **Lower Body**

![](../../images/wearables-and-emotes/creating-wearables/4_lower_body.webp)

_The lower body includes the pelvis and legs of an avatar._

### **Hands**

![](../../images/wearables-and-emotes/creating-wearables/54_hands.webp)

_The hands are the same for Shape A and B, and start on the wrists of an avatar._

To make gloves, rings, watches or other hand accessories, see [Handwear](#handwear).

### **Feet**

![](../../images/wearables-and-emotes/creating-wearables/5_feet.webp)

_Feet include ankles and foot._

{% hint style="warning" %}
**Important: Do not modify the vertices "cuts/stitches" between the head, upper and lower body.**
{% endhint %}

Each part of the body has caps, making them "water tight". These caps exist to prevent unsightly glitches if there are any animation clipping problems due to bad skin weighting. It’s best to not remove these caps when editing the mesh.

![](../../images/wearables-and-emotes/creating-wearables/14_body_parts.webp)

## Building 3D Models for Wearables

{% hint style="info" %}
**The Builder checks these limits for you.** Every item is measured when you upload it and again when you publish its collection. An **error** has to be fixed before the item can be published. A **warning** doesn't stop you: a curator from the [Curation Committee](../publishing/curation-committee.md) decides. For the full list of checks, see [Automatic review](../publishing/automatic-review.md).
{% endhint %}

#### **Tris, materials and texture limitations**

To ensure that Decentraland runs smoothly for all players, it is important to create wearable models without using too many triangles, materials and textures. The goal is to keep the 3D models as simple as possible so they can be easily rendered, without sacrificing too much detail.

**Triangles**

Each category has its own triangle budget:

| Category                                               | Triangles |
| ------------------------------------------------------ | --------- |
| hat, helmet, hair, upper body, lower body, feet        | 1,500     |
| mask, eyewear, earring, tiara, top\_head, facial hair   | 500       |
| hand accessories (hands\_wear)                          | 1,000     |
| skin                                                   | 5,000     |

An item that goes up to 10% over its budget gets a warning. More than 10% over is an error.

{% hint style="warning" %}
**Wearable Tris Combiner:**

If a wearable hides other slots, it adds their budgets to its own. For example, a jumpsuit made as an upper body that hides the lower body has 1,500 + 1,500 = 3,000 triangles.

* Hiding the base hands adds 500 triangles. A hand accessory that replaces the hands has 1,000 + 500 = 1,500.
* An item that hides the head adds the budgets of all head slots (mask, eyewear, earring, tiara, top\_head, facial\_hair, hat, helmet and hair). A helmet adds the budgets of the slots it hides. Both are capped at 4,000 triangles.
* A skin always has 5,000 triangles, whatever it hides.
{% endhint %}

**Textures**

* No more than 2 textures per wearable, or 5 for a skin. The texture of the skin material (AvatarSkin\_MAT) doesn't count.
* Textures must be square and 1024x1024px or smaller. Use power-of-two sizes (256, 512, 1024): other sizes get a warning.
* Textures must be PNG or JPEG images with 8 bits per channel.

**Materials**

* No more than 2 materials per wearable, not counting AvatarSkin\_MAT.
* A third material is allowed when one of the materials is emissive or transparent, because base color, emission and alpha can't share one material.
* A skin can use up to 5 materials.

**File size**

The whole item, including its thumbnail and rarity image, can't be larger than 3 MB, or 9 MB for a skin. Shrinking the textures is the fastest way to reduce it.

#### Max Width, Height and Depth Dimension of the Wearables

There is a distance limit for wearables to ensure that they do not obstruct the visibility of other players screens or invading the scene space in an excessive way.

The dimension for the wearables cannot exceed:

> `Height: 2.42 m`, `Width: 2,42 m`, `Depth: 1,4 m`

![](../../images/wearables-and-emotes/creating-wearables/12_max_width_height.webp) ![](../../images/wearables-and-emotes/creating-wearables/13_max_depth.webp)

#### **Maps**

Decentraland wearables currently supports 3 types of maps, which are:

1. **Base Color**: This is the main texture with the colors and details of your model.
2. **Emission**: This map is for the parts that are glowing in your model. The emission map goes in a separated material specifically for emission.
3. **Alpha**: This map is to handle transparency. It uses the opacity channel of the texture. (_It is always preferable to use Alpha Clip rather than Alpha Blend, using a black and white texture for the cutout_)

![](../../images/wearables-and-emotes/creating-wearables/6_maps.webp)

Because the Decentraland reference client uses a Toon Shader for the avatar materials, the other maps are **ignored**. They don't show in-world, but they still count toward the texture limit and the file size:

* **Normal maps:** textures used to simulate high-resolution details on low-polygon models by encoding surface normals as RGB values.
* **Roughness and metallic maps:** textures used to define the surface roughness and metalness of 3D objects.
* **Occlusion maps:** textures used to darken the areas that receive less light.

An item that includes any of these maps gets a warning. To keep that detail in Decentraland, bake it into the base color texture. You can find more info about baking textures here: [https://docs.blender.org/manual/en/latest/render/cycles/baking.html](https://docs.blender.org/manual/en/latest/render/cycles/baking.html)

#### **Normals**

**Decentraland engine render only one side normals.** (That means that a plane only will be visible from one side, the other side won’t be rendered) So, to ensure that your 3D is absolutely correct with the normals we can check that in two different ways.

The first one is to toggle the "Backface culling" on the Material properties settings, this is a good practice for spot inverted normals, like in this image:

![](../../images/wearables-and-emotes/creating-wearables/8_normals.webp) ![](../../images/wearables-and-emotes/creating-wearables/9_backface_culling.webp)

The second way to check if the normals are right is by toggling "Face orientation" on the viewport overlay options. It will turn your model blue, but don’t worry. The blue faces are the correct ones and the red ones are the ones that needs to be corrected, you can find this option here:

![](../../images/wearables-and-emotes/creating-wearables/10_normals_face.webp)

#### **Armature**

Remember not to change any of the specifications, naming conventions, hierarchy, or transforms of the given armature. Changing any of these will cause the wearable to stop working in the client after exporting.

![](../../images/wearables-and-emotes/creating-wearables/50_armature.webp)

Be sure that the armature imported has no any _end_ or _neutral_ bones, otherwise the wearable is not going to work after exporting to the builder. If you are importing an .fbx that has this issue you can toggle _**Ignore Leaf Bones**_ when importing the armature.

![](../../images/wearables-and-emotes/creating-wearables/53_ignore_leaf_bones.webp)

{% hint style="info" %}
**Spring Bones:** Wearables can include extra bones beyond the base armature for dynamic physics (e.g., swaying hair, dangling earrings). These bones must contain `springbone` in their name. See [Spring Bones](https://docs.decentraland.org/creator/wearables-and-emotes/wearables/spring-bones) for full details.
{% endhint %}

#### **Eyebrows, Eyes and Mouth**

These meshes work with a transparent shader so you don’t have to do anything aside from creating your own png texture for the new eyebrow, eye, or mouth style you want and placing it correctly into the UV map. These textures must be square, 1024x1024px or smaller, and need to have an alpha channel for transparency. A small texture such as 256x256px is usually enough.

Here are some example png textures:

![](../../images/wearables-and-emotes/creating-wearables/21_eyes.webp) ![](../../images/wearables-and-emotes/creating-wearables/22_eyebrows.webp) ![](../../images/wearables-and-emotes/creating-wearables/23_eyes_mask_uv.webp)

_Eyes and Eyewbrows use the same mesh and UV map._

![](../../images/wearables-and-emotes/creating-wearables/24_mouth.webp) ![](../../images/wearables-and-emotes/creating-wearables/25_mouth_mask_uv.webp)

_Mouth mesh and UV map._

To visualize the final result you’ll need to use these nodes (in Blender):

![](../../images/wearables-and-emotes/creating-wearables/26_eyes_nodes.webp) ![](../../images/wearables-and-emotes/creating-wearables/27_eyes_alpha.webp)

**Masks:** The Avatar Editor has different color options that players can choose from to customize their avatars.

![](../../images/wearables-and-emotes/creating-wearables/28_eyes_tone.webp)

These color choices are applied to a specific mask in the wearable.

![](../../images/wearables-and-emotes/creating-wearables/29_eyes_mask.webp) ![](../../images/wearables-and-emotes/creating-wearables/30_eyes_base.webp)

The black area in the image on the left (Eyes Mask) indicates the area of the texture on the right (Eyes Base) that will be colored. It’s important to remember that irises always need to have a grey scale (if the iris is pure black, the tint isn’t going to work. By the contrary, if the iris is pure white it would be fully tinted by the selected color using the editor).

#### **Handwear**

There are two types of **Handwear** you can do under the same category.

1. **Replacing Hands:**

![](../../images/wearables-and-emotes/creating-wearables/55_gloves.webp)

If you want to create handwear that replaces both hands you would probably need to override the _**hand**_ base mesh. Doing that, the limit for the handwear wearable would be 1500 tris.

2. **Hand Accessories:**

![](../../images/wearables-and-emotes/creating-wearables/56_dclwatch.webp)

Also you can create hand accessories like watches, bracelets, rings, etc. In that sense, the hand doesn't need to be overridden and the limit is 1000 tris per item.

{% hint style="warning" %}
Note: The **handwear** category is for hand accessories and items that replace the hands. All of them must follow the avatar armature with proper skinning: at least half of the item's skin weight has to be on the hand bones (`Avatar_LeftHand`, `Avatar_RightHand` and the fingers). An item that isn't skinned to the hands, like a sword or another prop held in the hand, gets a warning and a curator decides.

An item can only hide the base hands (in the Builder, **Overrides > Hidden base body parts > Hands**) when it models both hands. Otherwise the avatar's arms end at the wrist, and the item gets an error.
{% endhint %}

#### **Hair and Facial Hair**

{% hint style="success" %}
**Tip:** Hair and other hanging accessories can now use **spring bones** to move dynamically in response to avatar movement and gravity. Instead of static hair, you can add spring bone chains to make ponytails, braids, and long hair sway naturally. See [Spring Bones](https://docs.decentraland.org/creator/wearables-and-emotes/wearables/spring-bones) for a complete guide.
{% endhint %}

There are two important things to remember when creating custom hair wearables.

First, try to follow the shape of the head. You can always refer to the head mesh provided in the example files if you need a place to start.

![](../../images/wearables-and-emotes/creating-wearables/20_hair_base.webp)

Second, if you want users to be able to change the color of the hair or facial hair using the avatar editor, then you need to paint the hair in grayscale and use "Hair" in the naming of the material (example "M\_Hair\_Short"). If you want to include other object which doesn't is influenced by tint just don't add that naming convention.

![](../../images/wearables-and-emotes/creating-wearables/32_hair_mat.webp) ![](../../images/wearables-and-emotes/creating-wearables/33_hair_tx.webp) ![](../../images/wearables-and-emotes/creating-wearables/49_tint_hair.webp)

_Lower tones of gray will appear darker and higher tones of gray will appear brighter, multiplied by the color selected from the user in the avatar editor._

### **Base Materials and Textures**

There are three basic materials for avatar models. One is the material used for the wearable itself, another one is used for the skin and another one for the eyebrows, eyes and mouth.

![](../../images/wearables-and-emotes/creating-wearables/15_avatar_skin_mat.webp)

Each base mesh comes with its own skin texture.

![](../../images/wearables-and-emotes/creating-wearables/16_Avatar_MaleSkinBase.webp) ![](../../images/wearables-and-emotes/creating-wearables/17_Avatar_FemaleSkinBase.webp)

The skin texture is made in grayscale so it allows the render engine to tint the skin of the avatar using the editor according to the user’s preference. In order to be able to tint the skin color using the editor the name of the material must be _AvatarSkin\_MAT_.

![](../../images/wearables-and-emotes/creating-wearables/18_skin_tone.webp)

{% hint style="warning" %}
Important: always preserve the UV mapping for any body part that is exposed by a wearable, like the legs exposed by the shorts or skirts.
{% endhint %}

You can create custom textures for your wearables! However, it’s always best to use a single, very small, texture file for each wearable. Using the default AvatarWearable\_MAT texture provided in the example files will guarantee that your wearables are performant!

![](../../images/wearables-and-emotes/creating-wearables/20_wearables_uv.webp)

{% hint style="warning" %}
To prevent triggering facial feature-specific shaders, do not include '\_mouth,' '\_eyebrows,' or '\_eyes' in the naming of any meshes. These terms are reserved for facial features, and using them inappropriately will apply the wrong shader to the mesh.
{% endhint %}

✨ In the case you want to do your own textures for the model we recommend the following addons for better UV Unwrapping:

**UVPacker**

UvPacker is a free addon that helps you to pack and organize your uvs with just a few clicks. As Decentraland works with textures of up to 1024x for the wearables this tool is a great assist to create better and more organized textures.

You can download directly from the website here:

[**https://www.uv-packer.com/download/**](https://www.uv-packer.com/download/)

**UVToolKit**

UvToolKit is a addon that helps you to expand your UV settings and options to create great UVs in blender.

Here is the link for the download: [**https://alexbel.gumroad.com/l/NbMya**](https://alexbel.gumroad.com/l/NbMya)

### **Skin Weighting**

Skin weighting is the process of determining which bones in the avatar’s rigging affect which wearables during an animation.

When skin weighting our new wearables, there are several considerations we need to keep in mind.

Each asset must be weighted to the full skeleton. For example, an upper body asset will look like this when applying skin weights:

![](../../images/wearables-and-emotes/creating-wearables/34_rig.webp)

Wearables that meet at intersections between body parts must be fully weighted to the same bone. For example, in these two green zones, the vertices in the neck need to be fully weighted to the "Neck" bone only.

![](../../images/wearables-and-emotes/creating-wearables/35_head_cuts.webp)

#### **Key Bones**

The "key" bones to use when skin weighting are:

**Head Bone:** for the hair, earrings, tiaras, eyes, eyebrows, mouth and any accessory that needs to follow the head’s movement.

**Neck Bone:** for the main head and upper body’s intersecting vertices.

**Hips Bone:** for the upper body and lower body’s intersecting vertices.

**Right Leg and Left Leg Bones:** for the lower body and feet intersecting vertices.

**Right Forearm and Left Forearm** for the hands intersecting vertices.

{% hint style="warning" %}
⚠️ **Hint**

* Remember, you can use any bone to influence any mesh’s vertices! For example, you could create a new foot mesh for a tall pair of boots, and skin weight the top of the boot to the "Leg Bones". Or, you could create some long hair and use the "Shoulder" or "Spine" bones to influence the hair when the avatar moves around.
* It's always recommendable to keep a symmetry from both sides of the rig, left and right should have similar bone influences.
* A vertex can't be influenced by more than 4 bones or joints, and its weights must add up to 1. In Blender's Weight Paint mode, use **Weights > Limit Total** (4) and then **Weights > Normalize All**.
* Every vertex needs weights. A vertex without weights stays frozen in place while the avatar moves, and gets a warning.
* Keep in mind to export the armature exactly as the one provided in the documentation. If it has any other bones like _"\_end\_bones"_ or similar is not going to work on the client.
{% endhint %}

#### **How the Builder checks the skinning**

The Builder skins your mesh the same way the Decentraland client does and looks for parts that would break when the avatar moves. Most of these problems don't show in Blender:

* **Unknown or leftover bones.** Every bone the mesh is weighted to must be one of the 62 bones of the avatar armature or a spring bone. Renamed bones and leftover _"\_end"_ or _"\_neutral"_ bones are an error.
* **Changed armature.** The client matches bones by their position in the file, not by their name. An armature that was moved, scaled, re-oriented or reordered makes the mesh collapse or spike in-world. Use the armature from the reference files as it is, and don't apply its transforms (Ctrl+A): the avatar's bones keep their 0.01 scale.
* **One side without weights.** When a mesh is the same on both sides, its left and right weights should match. The quickest fix is to attach the mesh to the armature again: **Alt+P > Clear and Keep Transformation**, then **Ctrl+P > With Automatic Weights**. **Weights > Mirror** doesn't work with the avatar's bone names.
* **Parts that stretch.** The Builder moves the arms, head, torso and legs through standard poses and measures how much the edges of the mesh stretch. Small hanging parts should follow the bone of the piece they hang from.
* **Head items.** Hats, hair and other head items should have at least half of their weight on `Avatar_Head`.

Before exporting, pose the armature with the arms down, the arms up and the head turned, and look for spikes.

#### **Male and female versions**

When an upper body or lower body wearable has a different model for each body shape, both models should sit on their bodies in the same way. If one is much higher, lower or bigger than the other, the item gets a warning: it is usually a broken export. Check the item on both body shapes in the Builder preview.

#### **Rigid Parts**

For parts that shouldn't bend, like a backpack, a jetpack or armor plates, weight every vertex of the part 100% to a single bone. For example, use `Avatar_Spine2` for anything on the back. Then join the part into the wearable's mesh, so the wearable stays a single skinned mesh.

`Avatar_Spine2` sits at the same place on both body shapes, so a part weighted to it can use the same position on both.

A rigid part on the back can look like it floats, because the back curves away from a flat part. Measure the gap under the part's whole footprint and place its front face about 4 mm from the furthest point of the back. Alternatively, add a small mount block between the part and the back, and weight the mount's front vertices like the body vertices they touch, so the mount bends with the spine.

#### **Exporting Wearables**

When exporting wearables, make sure there are no other bones outside of the given Armature, **except for spring bones** (bones with `springbone` in their name, used for dynamic physics). A common problem when importing armatures between different software is the appearance of _"\_end"_ or _"\_neutral"_ bones. Be sure to remove those before exporting. Otherwise, it is very likely that the wearables will not work on the client afterwards.

![](../../images/wearables-and-emotes/creating-wearables/51_export_wearables.webp)

To export the wearable, select the object and then the armature. Be sure to not export anything else, such as cameras, lights, or empty objects. A file that includes cameras or lights gets an error. In Blender's glTF export panel, untick **Cameras** and **Punctual Lights**.

A valid wearable made of a single mesh has 64 nodes in its exported file: the `Armature`, its 62 bones and the skinned mesh. Spring bones add one node each.

Next, export the wearable in _glTF2.0_ format, as a single **.glb** file. A **.gltf** file also works when its textures and buffers are embedded in it. Make sure you only export the wearable with its skinning properties, and without any other unnecessary features like animation or shape keys. The engine ignores them on wearables, so they only add to the file size, and the item gets a warning.

![](../../images/wearables-and-emotes/creating-wearables/52_export_wearables.webp)

## What the Visual Review Looks For {#best-practices}

After you publish a collection, the Builder renders each item on both body shapes, from the front, the side and the back, standing and running. It then looks at those images for the problems that curators send back most often:

* **Clipping:** the avatar's skin pokes through the item. Adjust the mesh, or hide the body part that the item covers.
* **Broken skinning:** parts that stretch, float or stay behind when the avatar moves. Re-weight those vertices to the right bones.
* **Texture problems:** missing textures or faces that are inside out. Embed and assign every texture, and flip the inverted normals.
* **Wrong scale:** the item is too big or too small for the body. Export it at avatar scale: the avatar is about 2 m tall.

Each of these is a warning for a curator to weigh. An item that doesn't show at all on one of its body shapes gets an error.

Check your item on both body shapes in the Builder preview before you publish.

## Good Practices For Modeling

### **Change Your Mesh From T-Pose To A-Pose**

When you’re making wearables, the best way to visualize the final result, and to facilitate how you handle topology and position of the wearable is to work with the model in A-Pose. In order to do that you have to follow this simple steps:

1. First select the upper body, then you have to toggle "**Edit mode**" and "**On cage**" in the armature modifier.

![](../../images/wearables-and-emotes/creating-wearables/36_60_1.webp)

2. Now, in pose mode you can rotate the arms 60°.

![](../../images/wearables-and-emotes/creating-wearables/37_60_2.webp)

3. You can edit your mesh in A-Pose instead of T-pose.

![](../../images/wearables-and-emotes/creating-wearables/38_60_3.webp)

4. But it is also good to keep in mind that you can easily alternate from A-Pose to T-Pose just toggling back the "Edit mode" and "On cage" in the armature modifier.

![](../../images/wearables-and-emotes/creating-wearables/39_60_4.webp)

### **Joint deformation:**

In order to get the best results on the wearable topology when it comes to joints (arms or legs, for example) it's important to have good practices when creating loops. Here we can see the difference on the deformation of the mesh for different loop cuts:

![](../../images/wearables-and-emotes/creating-wearables/40_joints.webp)

A good way to ensure that everything is deforming correctly is to do a weight paint like the following example:

![](../../images/wearables-and-emotes/creating-wearables/41_joint_weight.webp) ![](../../images/wearables-and-emotes/creating-wearables/42_joint_weight_02.webp)

### **Skirts**

A useful tip and good practice when modeling skirts/dresses is to add additional loopcuts in the intersections of the folds. This will be very handy when you have to paint the weights of the rig.

![](../../images/wearables-and-emotes/creating-wearables/43_skirt.webp)

With this loopcuts the vertex influence look a lot more smooth and give you better results when you’re animating a skirt/dress.

Here is an example of how the bone influence should be:

![](../../images/wearables-and-emotes/creating-wearables/44_skirt.webp)

### **Hats**

A good practice when creating hats is to add a hair to the base mesh of the hat and then hide the category _hair_ using the editor. Doing this is going to prevent that the hat clips with other hairs and reduce unexpected results.

![](../../images/wearables-and-emotes/creating-wearables/45_hat.webp)

### **Add Polygon Count**

A valuable tip is to always keep on track of the polycount of your models. To do that in blender you need to turn on statistics on the viewport overlays panel.

![](../../images/wearables-and-emotes/creating-wearables/46_poly_count.webp)

### Resources

In this shared folder you can find base models, textures, and various other resources, including examples of fully-created wearables. Feel free to leverage these resources when creating your own.

[**Wearables Reference Models**](https://drive.google.com/drive/u/1/folders/12hOVgZsLriBuutoqGkIYEByJF8bA-rAU)
