---
date: 2022-09-01
title: Creating Emotes
description: Tips and guidelines for creating Decentraland Emotes.
categories:
  - emotes
type: Document
aliases:
  - /emotes/creating-and-exporting-emotes/
url: /creator/emotes/creating-and-exporting-emotes
weight: 2
---

This documentation will cover the file specifications, the basics of animation in Blender, the proper way to export an Emote, and how to import one into the Builder.

{% hint style="info" %}
**💡 Tip**: Install the [Decentraland Tools Blender plugin](https://extensions.blender.org/add-ons/decentraland-tools/). It includes several handy functions to help you edit and export 3D models, wearables, and emotes.
{% endhint %}

### Animation Specs Chart

| Frame Rate             | 30 fps                     |
| ---------------------- | -------------------------- |
| Max Length             | 10 seconds (300 frames)    |
| Animations per File    | 1 (2 if the emote has a prop: one for the avatar, one for the prop) |
| Export Format          | .glb                       |
| Sampling Rate          | 1 by default (2 or 3 if needed)        |
| Max File Size          | 3 MB, thumbnail included   |
| Max Animation Distance | 1 meter (front/back, left/right) |
| Max Animation Height   | 4 meters                   |

{% hint style="info" %}
**The Builder checks these specifications for you.** Every emote is measured when you upload it and again when you publish its collection. An **error** has to be fixed before the emote can be published. A **warning** doesn't stop you: a curator from the [Curation Committee](../publishing/curation-committee.md) decides. For the full list of checks, see [Automatic review](../publishing/automatic-review.md).
{% endhint %}

You can find a more detailed explanation of the animation specifications [**below**](#the-animation-specifications).

## **Resources**

This documentation explains the set up for Rig 1.0, its controls, and features.

[Decentraland Blender Rig](../../images/emotes/Avatar_File.blend)

{% hint style="info" %}
If you're using Maya you can download this [Maya Rig](../../images/emotes/DCL_Maya_Rig.ma) and [picker](../../images/emotes/emoteAvatar.pkr) provided by [SparkleStudios](https://www.sparkles.studio/) ❤️.
{% endhint %}

# **Before Starting**

## **Frame Rate**

Before getting started, it’s important to check the frame rate. Decentraland’s animations must have a frame rate of 30 fps. The rig file ships set to 24 fps, so change it to 30 before you animate (a wrong frame rate will affect the speed of the animation). That option can be found in Output Properties (the printer icon) under Format, as shown below:

![Make sure the framerate is set to 30 fps before starting.](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/framerate.png)

Make sure the framerate is set to 30 fps before starting.

## **Pose Mode**

In Blender, a rig can be viewed in three different modes: Object Mode, Edit Mode, and Pose Mode. Animations can only be done in Pose Mode (in that mode, controls have colors). With the rig selected, you’ll find that option in a dropdown menu, at the top right.

![Changing to Pose Mode.](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/changing_pose_mode.gif)

Changing to Pose Mode.

## **Interface for Animations**

In the rig file, other than the two windows for the viewport (front and side view), there are three more at the bottom: a _**Graph Editor**_, _**a Dope Sheet**_, and a _**Timeline**_.

- _**Graph Editor**_: In this editor, it is possible to edit the animation curves of each transform property of the selected controls. Those curves show how the interpolation is being calculated and they can be edited to achieve the wanted effect in the animation. Both in here and in the dope sheet the _**Only Show Selected**_ tool is toggled, which means it’ll only include channels related to the selected control. This can be turned on and off by simply clicking on the arrow icon.
- _**Dope Sheet**_: Here you can edit the keyframes. This is also where you can create new animations or go through the multiple ones created. Keep in mind that in order to have access to the animation, the _**Action Editor**_ must be selected. This option is right next to the _Dope Sheet_ icon, in a dropdown menu.
- _**Timeline**_: This is where the timeline and playback controls are found. In here, the _**Auto Keying**_ is on, which means that every time a control is manipulated it automatically creates a keyframe. You can always disable that function by clicking on the dot next to the playback controls.

With this workspace, you have everything needed to start animating!


![](../../images/emotes/workspace.webp)

These are the bottom windows. The top one is in the _**Graph Editor,**_ the middle one in the _**Dope Sheet,**_ and the bottom one is the _**Timeline.**_ The top red arrow shows the _**Only Show Selected**_ tool and the bottom one shows the _**Auto Keying**_.

{% hint style="info" %}
**💡 Hint!**

Since Blender is highly customizable, this is also a good time to set up the layout that best suits you, adding, adjusting, or removing windows. Each animator has their own preferences, so feel free to edit the layout however you want!
{% endhint %}

# Getting Started

### **Starting Pose**

In the rig file provided, there’s already an action, the _**Starting_Pose**_. Considering that all avatar actions start from the idle pose, **we really encourage starting your animation from that pose and also using it again in the last frame**. This will make for a better transition from Idle to Emote and a more fluid animation.

{% hint style="info" %}
**💡 Hint!**

If you want to do a loop animation, you don’t have to start the animation from the Starting Pose. Feel free to use the pose that makes more sense in your animation!\*\*

{% endhint %}

For a loop to run smoothly, the first and last keyframes must be identical. For example, a 4 second loop at 30 fps needs the same pose on frame 1 and on frame 121. If they differ at all, players see a visible pop every time the clip repeats.

### Animation Area  {#ground-reference-and-animation-area}

In the provided avatar file, you will find a collection called ***Animation_Area_Reference***. It consists of three objects that will visually help setting the animation limits: ***Animation_Area_Reference***, ***Ground_Reference*** and ***Root_Animation_Area***.

- Animation_Area_Reference is a 4x4 cube, which is the bounding box. Avatar mesh and props should stay within this area through the whole animation. Props can be moved around freely as long as they stay within the cube area.
- Ground_Reference is a plane provided to help checking if there’s ground penetration during the animation. It also contains important info: the smaller circle, which has a diameter of 2 meters, defines the area where the avatar root can be moved. That means that, while on the ground, the avatar can only move 1 meter in each direction: front, back, left and right.
- Root_Animation_Area is a cylinder that defines the area where you can move the avatar root/center of gravity (CTRL_Avatar_UpperBody or Avatar_Hips). The cylinder is 4 meters high, which means the root can go all the way up as long as no mesh is outside of the bounding box. Avatar legs, arms and other body parts can be outside of the cylinder, as long as they are never outside of the Animation_Area_Reference.


![Animation area reference.](../../images/emotes/Animation_area.webp)

To summarize, the avatar can move right, left, front and back as long as the root stays within the cylinder, which means 1 meter in any of the four directions.

The Builder measures how far the hips (`Avatar_Hips`) get from the center of the animation area, so the place where the emote starts counts too:

| Movement of the hips                          | Result                                         |
| --------------------------------------------- | ---------------------------------------------- |
| Up to 1 m from the center                     | Accepted                                       |
| Between 1 m and 1.5 m from the center         | Warning: check that the motion is intentional  |
| More than 1.5 m from the center               | Error                                          |
| More than 1 m up or down from the first frame | Warning: check that the motion is intentional  |
| More than 4 m up or down from the first frame | Error                                          |

The Builder also follows every prop through the whole emote. A prop up to 25 cm outside the 4 x 4 x 4 m cube gets a warning, and one that goes further gets an error.

![Avatar movement.](../../images/emotes/avatar_movement.webp)

As for the height, it can go all the way up (max 4 meters) as long as the avatar stays within the bounding box.  Below are some cases on avatar height done right (whole body within bounding box) and some  done wrong (mesh outside of bounding box).

| ![](../../images/emotes/height_right_1.webp) | ![](../../images/emotes/height_right_2.webp) |
|-----------------------------------------|---------------------------------------------|

| ![](../../images/emotes/height_right_3.webp)   | ![](../../images/emotes/height_wrong_1.webp)   |
|-----------------------------------------|---------------------------------------------|


![](../../images/emotes/height_wrong_2.webp)

Here are some examples of emotes that are within the animation area boundaries.

| ![](../../images/emotes/whack-a-frog.webp) | ![](../../images/emotes/love-grenade.webp) |
|-----------------------------------------|---------------------------------------------|

{% hint style="info" %}
**💡 Attention!**

Watch out for these boundaries because crossing them might cause gameplay issues.
{% endhint %}

# **Creating an Animation**

The blend file has an animation clip ready to be edited: *StartingPose_Avatar*. You can duplicate and rename that animation clip as you see fit. There’s no need to create one from scratch!

On the *Browse Action* section, simply click on ***Create A New Action*** button to duplicate the current animation. To rename the clip, just click on the text and type something else.

Belnder 4.4 introduced *Slotted Actions*, the icon to the right of the *Browse Action* section from previous versions. There’s no need to mess with that if you’re creating an emote with no prop, so you can just leave it as it is. If you’re animating the avatar, make sure the slotted action is Avatar_Animation.

![](../../images/emotes/duplicating_animation.webp)

Create a new animation by duplicating the existing one or by clicking on _**Unlink Action**_ and then _**New**_.

## **Browsing and Deleting Animations**

In Blender, you can have multiple animation tracks in the same file. It is possible to browse them by clicking on the Browse Action dropdown menu. All animation with and F (Fake User) will be saved. To delete an animation, press Shift on the keyboard and click on the X. After doing that, the animation will show a 0 next to it, which means that it will be deleted the next time you close Blender or re-open the file.

![](../../images/emotes/deleting_animation.webp)

Browsing animations: The ones with an F will be saved, and the ones with 0 will be deleted.

Another way of deleting animations without having to reload Blender is by changing the Display Mode  from View Layer to Blender File. Expand Actions and delete any unwanted animation by right clicking on them and selecting Delete.

![](../../images/emotes/deleting_animation2.webp)

You can delete animations directly from Blender File under Display Mode in the outliner.

{% hint style="info" %}
**💡 Hint!**

Do not always edit the same animation track. Before making major changes, just duplicate the animation. That way you have a back up version in case you regret deleting or changing something. This is also a nice way to keep track of the progress made so far!
{% endhint %}

![](../../images/emotes/duplicating_animation.webp)

Duplicating animation clips.

## **Naming**

**An animation’s name should start with a capital letter and if the name is more than one word long, the words should be separated by \_.** Do not use spaces or special characters. Here are some examples of naming:

- Snowfall
- Rainbow_Dance
- Throw_Money
- Talk_To_Hand

A name that doesn't start with a capital letter, or that has spaces or special characters, is an error. A word in lowercase after a \_ (for example _Rainbow\_dance_) is a warning.

If the emote has a prop, the avatar's animation must end in **\_Avatar** and the prop's animation in **\_Prop**, for example _Throw\_Money\_Avatar_ and _Throw\_Money\_Prop_. See [Props and Sounds](props-and-sounds.md).

## **Emote Overrides**

Emote overrides happen when deform bones don’t have a keyframe set in one of the parameters. Without a keyframe, that bone won’t have the information of where it should be, how much it has been rotated and scaled, leaving that channel open. The consequence is that if you play an emote in world and then trigger yours while the previous one was still playing, the information of location, rotation and scale will be overridden by the previous emote, which will cause a combination of them both. Unless this is done in purpose, it will affect your animation, sometimes with a fun result, but others with completely messed up the emote. Below is an example of an emote override.

![](../../images//wearables-and-emotes/creating-emotes/01_emote_override.webp)

To avoid that, select all layers with bones in them (which can be found in **_Object Data Properties_** > **_Skeleton_** > **_Layers_**). Then, in **_Pose Mode_**, leave the timeline cursor in the first frame of your animation and, with your mouse in **_Viewport Display_**, press **_A_** to select everything. In the **_Graph Editor_**, click twice on the **_Eye_** icon next to the armature channel to make all channels visible. With all bones selected, press **_I_** to set a keyframe. Do the same for the last frame.

**Make sure to select the deform bones, this is especially important!** The deform bones can be found in the last bottom layer and are shown as green bones in the **_Viewport_**.

![](../../images/emotes/keyframe_bones.webp)
Setting keyframes on all bones in the first and last frames prevents emote overrides.

# **The Animation Specifications**

The Builder checks each of the specifications below. It also checks that:

- **Only bones are animated.** Every animation track must target a bone of the avatar armature, a spring bone or a bone of the prop's armature. A track that targets a mesh or any other object is an error.
- **Loops close.** In an emote set to loop, the last frame should have the same pose as the first one. If it doesn't, the emote gets a warning that lists the bones that snap.
- **The avatar and the props stay in the animation area.** See [Animation Area](#ground-reference-and-animation-area).

## **The Animation Length**

The max length of an animation is **10 seconds** or **300 frames**. A longer animation is an error. Remember to keyframe every control’s properties on the first and last frames.

Animate at **30 fps**. An animation exported at less than 25 fps or more than 35 fps gets a warning. A sampling rate of 2 or 3 can also trigger this warning, because the keyframes are further apart.

{% hint style="warning" %}
⚠️ Channels with visibility turned off in the Graph Editor won’t be keyframed, deleted, or even shown in the Action Editor. Unless it was intentionally done that way, pay extra attention to the visibility.
{% endhint %}

![](../../images/emotes/channel_visibility.webp)

Make channels visible before keyframing!

## **Number of Animations**

If it is a standard emote (with no prop), the exported file can only have one animation. For emotes 2.0 you can have one clip for the avatar and one clip for the prop. If animations were duplicated during the process, make sure you delete all of them before exporting. Keep only the final version. Sequence emotes that need many animations to work (action start, action loop, and action end) are not supported right now.

A social emote can define up to **3 outcomes**, and each outcome must point to an animation that exists in the file. More than 3 outcomes, or an outcome that points to a missing animation, is an error.

## **Format**

Animations should be exported as .**GLB**. The file can only contain the deforming skeleton and the animation. **Mesh, controls, and any other object should not be exported**. More details on how to export can be found [**below**](#exporting).

## **Sampling**

Since constraints can’t be exported, the only way to export the animation clip is by baking it, which means that all the deforming bones’ positions, rotation, and scale will be keyframed in every single frame of the animation. If the clip is too long, like up to 300 frames, it’ll have 300 keyframes after exporting and the more keyframes it has, the heavier the file gets.

Sampling is a good way to optimize the animation. The sampling rate will define how often a keyframe will be baked in the animation. For example, if the sampling rate is set to 2, that means a keyframe will be created at every two frames. A sampling rate of 3 will bake a keyframe every three frames and so on. The higher the sampling rate, the lighter the file.

The drawback, however, is that the animation will start getting less and less fluid since it loses some important keyframes (they are distributed through the animation in an uneven way). It’s also important to notice that **sampling is NOT dividing the number of the animation’s frames by the sampling rate**.

Usually, a **sampling rate of 2 or 3** will do the trick. Those numbers can optimize the animation without compromising the quality.

{% hint style="info" %}
**💡 Hint!**

If the number of frames of the animation can be divided by the sampling rate, that’s a good thing! It means that the final frame will be baked, preserving the transition from end to start of the animation.
{% endhint %}

## **File Size**

The max file size is **3 MB**, counting the emote's thumbnail. If the file is over that after exporting, try checking if the mesh wasn’t exported by accident or if the animation isn’t over 10 seconds. If it is still over 3 MB, try experimenting with the Sampling Rate, as higher values will improve the optimization.

If the emote contains any additional 3D models, the textures in these models can't exceed a size of 1024 pixels.

# **Exporting**

Since we only want the armature and the animation to be exported, turn off the mesh visibility and any object other than the armature before exporting, as shown below:

![](../../images/emotes/mesh_visibility.webp)

Turn off the mesh visibility before exporting!

Your file must also contain only the one action you are exporting. The rig ships with a `Starting_Pose` action, so [delete it](#browsing-and-deleting-animations) along with any other leftover action, otherwise the exported `.glb` carries two clips instead of the [one animation per file](#number-of-animations) that Decentraland expects. Save an editable copy of your `.blend` before you strip anything out.

To export, go to _File_ > _Export_ > _glTF2.0 (.glb, .gltf)_

![](../../images/emotes/export_gltf.webp)

For the export settings, expand Include and in Limit to toggle Visible Objects. Then, expand the Data tab, expand Armature and enable Export Deformation Bones Only.

| ![](../../images/emotes/export_settings.webp) | ![](../../images/emotes/export_settings_GIF.webp) |
|-----------------------------------------|---------------------------------------------|

If you need to sample the animation, expand the Animation tab, expand Sampling Animations and choose the number of samples wanted. 

| ![](../../images/emotes/sampling_rate.webp)   | ![](../../images/emotes/sampling_rate_GIF.webp)   |
|-----------------------------------------|---------------------------------------------|

That’s it for exporting the animation!

## What the Visual Review Looks For {#best-practices}

After you publish a collection, the Builder plays each emote on both body shapes and looks at the start, the middle and the end of the animation, from the front and from the side. It looks for the problems that curators send back most often:

- **Broken poses:** limbs that bend the wrong way or go through the body.
- **Feet that float or sink:** keep the feet on the ground plane, unless the avatar leaves the ground on purpose.
- **A jump at the end:** a looping emote should end on the pose it starts with. An emote that plays once should end near the rest pose.
- **An avatar that barely moves:** an emote should have a visible animation.

Each of these is a warning for a curator to weigh. Scrub the animation in Blender with the Decentraland avatar rig before you export.

# References

If you’re still not sure where to start or need some reference or inspiration, here are some animation clips to help you with that. These can be some nice studying material!

[Idle.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/idle.glb)

[Jump.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/jump.glb)

[Walk.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/walk.glb)

[Run.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/run.glb)

[Pose_Jump.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/pose_jump.glb)

[Pose_Spin.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/pose_spin.glb)

[Spotlight.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/spotlight.glb)

[Fashionista.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/fashionista.glb)

[Chic.glb](https://raw.githubusercontent.com/decentraland/documentation-creators/main/images/emotes/chic.glb)

[Flag_Emote.glb](../../images/emotes/Flag_Emote.glb)

[Flag_Emote.blend](../../images/emotes/Flag_Emote_Final.blend)
