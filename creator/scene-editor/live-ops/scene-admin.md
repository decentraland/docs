---
description: >-
  Scene administrators have special control over what happens in the scene in
  real time.
---

# Scene Admin

Grant certain players the special role of **admin** on your scene.

During a live event, an admin can spontaneously control what happens in the scene from inside Decentraland, without needing to pre-schedule actions or relying on a 3rd party service. Start playing the music when enough of a crowd gathered, drop confetti or make a spaceship appear when the time feels right.

{% embed url="https://www.youtube.com/watch?v=efjJN7Jr7Qo" %}

When a scene admin visits your scene, they see a special admin panel on the top-right corner that only they are able to see. The panel uses icon tabs along the top to switch between sections (Video, Announcements, Smart Items, Permissions). Through this UI they can play videos or live streams, send announcements, ban players, or activate any smart item that is configured to be activated like this. These actions are seen by all other players in the scene that are connected to the same comms island as the admin.

![ ](../../images/editor/admin/admin-console.webp)

## Setting up admins

To assign admins, you need to add the **Admin Tools** smart item to your scene.

![The Admin Tools smart item, a pink cube with the letter A and a lightning icon.](../../images/editor/admin/admin-smart-item.webp)

{% hint style="warning" %}
**📔 Note**: The Admin Tools smart item needs `@dcl/sdk` 7.35.1 or later in your scene. If your scene has an older SDK, the Creator Hub doesn't add the item and shows a **Dependency Update Required** message instead. Click **Update SDK**, then add Admin Tools again. You can also update ahead of time with **Update** on the "New dependencies version detected" notice.

<img src="../../images/editor/admin/update-dependencies.webp" alt=" " data-size="original">
{% endhint %}

Admin Tools is a script: its settings appear as groups of fields in the item's Script component. You can also change how the admin panel looks, see [Customize the admin panel](#customize-the-admin-panel).

![The Script panel of Admin Tools, with Admin Permissions set to PUBLIC and the groups Authorized Admin Users, Moderation Control, Text Announcement Control, Video Control and Smart Items Control.](../../images/editor/admin/admin-tools-panel.webp)

While you're developing the scene and trying it locally, you are always an admin. Once the scene is published, anyone with publish permissions to the scene is also automatically an admin. This includes:

- The owner of the LAND parcels or World NAME where the scene is published
- Anyone who is granted **Operator rights** on these parcels or name. See [Give permissions](https://docs.decentraland.org/player/marketplace/land-manager/#give-permissions).
- Any user renting that land. See [Rentals](https://docs.decentraland.org/player/marketplace/rentals/).

To assign additional admins that don't have publish permission but can do live-ops in the scene, add their wallet addresses before publishing, in the **Admin Allow List** of the **Authorized Admin Users** group. Or add them once the scene is live:

1. Publish the scene and visit the live version as an admin
2. Open the **Permissions** tab (via the icon tabs at the top of the admin panel).

   ![ ](../../images/editor/admin/moderation-tools.webp)

3. Write the wallet address of the person you want to add next to **Add an Admin** and click **Add**.

You can see who is an admin in the scene by clicking the **View Admin List** button. From this screen you can also **Remove** people from the admin list.

![ ](../../images/editor/admin/admin-list.webp)

{% hint style="warning" %}
**📔 Note**: It's only possible to remove the admin role from players that were added manually to the list via the **Permissions & Moderation** tab. Players who are owners, operators, or renters of the scene are displayed on this list but can't be removed from their admin roles from this UI. To remove an admin role from an operator, you must first remove their operator role.
{% endhint %}

Whenever an admin player is in the scene, they will see a special UI on the top-right corner. Non-admin players don't see this UI.

![ ](../../images/editor/admin/admin-console.webp)

### Check admin status via code

It is also possible to know if a Player is an Admin of a scene using code. This allows for other behaviors to be available (or not) for a Player, for example, allowing interactions with a specific Entity of the scene.

```ts
import { isAdmin } from "@dcl/asset-packs/dist/admin";

async function onPlayerSpawn() {
  const isAdminUser = await isAdmin();
  if (isAdminUser) {
    // Show admin-only UI, teleport to stage, show entity, etc.
  }
}
```

{% hint style="info" %}
**💡 Tip**: For more information about async functions, see [Async Functions](../../sdk7/programming-patterns/async-functions.md).
{% endhint %}

## Video playing

One of the most common actions for admins to do is to play videos. The admin panel includes a video player section where they can control anything related to videos.

To enable this, you need to add a **Video Screen** smart item to your scene and link it to the Admin Tools smart item.

1.  Add a **Video Screen** smart item to your scene

    ![The Video Screen smart item, a white screen with a lightning icon.](../../images/editor/admin/video-player-item.webp)

    See [Video Screen](../../sdk7/media/video-playing.md) for more details on how you can configure the default media source and other settings of the Video Screen smart item. Most of these configurations can be overriden by the admin once the scene is running.

    {% hint style="warning" %}
    **📔 Note**: An admin can only manage videos that play on the Video Screen smart item, not on screens added via SDK code.

    You can include as many video screens as you want. In general, avoid having more than one different video playing at the same time, as that hurts performance a lot.
    {% endhint %}

2.  Open the Admin Tools smart item and expand the **Video Control** group. Make sure **Is Enabled** is checked. Under **Video Players**, click **Add**, pick the screen in the **Entity** field (it only lists Video Screen items) and give it a **Custom Name** to display on the admin panel. You can add as many screens as you want, each screen is controlled independently.

    <img src="../../images/editor/admin/multi-video-setup.webp" alt="The Admin Tools settings with the Video Control group open: Is Enabled is checked, and two video players are listed with an entity and a custom name each." width="300"/>

Once the above is configured, admin users in your scene can open the admin panel and select the video tab (via the icon tabs at the top) to control these video screens.

<img src="../../.gitbook/assets/video-sources.webp" alt="Scene name" width="300"/>

If your scene has multiple independent video screens, the **Screen** dropdown lets you pick which video screen to control. The list displays the names you gave to each video screen on the Admin Tools smart item configuration.

{% hint style="info" %}
**💡 Tip**: To show the same video on multiple screens that can be controlled as one, see [Multiple Video Screens](../../sdk7/media/video-playing.md#show-the-same-video-on-several-screens).
{% endhint %}

## Media Sources

A segmented control at the top of the video section lets you switch between three media sources. The currently active source is indicated by a pill label. Switching tabs only shows the settings for that source, it does not interrupt what's currently playing until you click **Activate**.

- **Video URL**: Play a video from a URL. Paste a video URL into the field and click **Activate**. The video will start playing on the selected screen for all players. You can also stop, pause, restart, and adjust the volume. **Restart** plays the video again from the start, and keeps the screen's other settings, such as its volume and loop.

  <img src="../../images/editor/admin/video-from-url.webp" alt="Scene name" width="300"/>

  {% hint style="warning" %}
  **📔 Note**: Not any video URL will work. Videos from some sites have strict policies about their content and will block access to them from Decentraland. See [Streaming from other sources](../../sdk7/media/video-playing.md#stream-from-a-url) for more information on what you can and can't play in Decentraland.
  {% endhint %}

- **DCL Cast**: Use Decentraland's free streaming web app to easily share your camera or screen with other players in the scene, no need to set up streaming software. Presentation controls (Previous, Next, Play video, Stop) are shown inline when a presentation is active.

  <img src="../../.gitbook/assets/dcl-cast.webp" alt="DCL Cast" width="300"/>

- **Stream**: Play a live stream using Decentraland's free streaming infrastructure and a streaming software like OBS or StreamYard.

  <img src="../../images/editor/admin/live-stream.webp" alt="Scene name" width="300"/>

  See [Live Streaming](../live-ops/live-streaming.md) for more information on how to set up a live stream.

Each media source section includes a **volume slider** that lets you set the volume from 0% (muted) to 100%.

![ ](../../images/editor/admin/activate.webp)

## Announcements

In the **Announcements** tab of the admin panel, admins can write messages that get seen by all players in the scene. Messages like this can only be sent by admins, so other players will perceive them as more legitimate than a message on the chat by someone claiming to be an admin.

Select the Announcements tab of the admin panel. Write a message and click **Share**. The message can be up to 90 characters long. The input field clears automatically after sending, so you can type a new message right away.

![ ](../../images/editor/admin/announcement.webp)

## Ban players

You can ban players from your scene by selecting the **Permissions** tab of the admin panel, writing the name or wallet address of the player you want to ban and clicking the **Ban** button.

![ ](../../images/editor/admin/moderation-tools.webp)

{% hint style="info" %}
**💡 Tip**: To obtain a player's wallet address, click on their avatar to open up their profile, then click on the **Copy to clipboard** button next to the wallet address.
{% endhint %}

Banned players will be unable to load your scene or interact with any of its content. Other players will not see them in the scene, or read any of their chat messages.

{% hint style="warning" %}
**📔 Note**: The effects of your ban are immediate and permanent. Once a player is banned, they will remain banned until the ban is lifted. While banned, a player can't see or interact with your scene, can't chat in the Nearby channel while in it, and other players in the scene can't see them.

If a player steps outside your scene's bounds, they are no longer affected by your scene's ban rules and will see banned players once more.
{% endhint %}

Click **View Ban List** to see the list of currently banned players. From this list you can also **Unban** players.

## Trigger smart items

To Trigger an action from any smart item in the scene:

- Add a smart item to your scene
- Open the settings for the **Admin Tools** Smart Item in the Creator Hub and expand the **Smart Items Control** group
- Under **Smart Items**, click **Add**, pick the item in the **Entity** field (it only lists items that have actions), give it a **Custom Name**, and choose its **Default Action** from the dropdown

Once the above is configured, admins can trigger the action by opening the **Smart Items** tab of the admin panel and selecting an item from the dropdown list. They can then pick one of the item's actions from the **Actions** dropdown and click **Play Action** to trigger it. There's also a button to **Hide/Show** the selected item.

<img src="../../images/editor/admin/smart-item-actions.webp" alt="Scene name" width="300"/>

You can also show or hide any smart item in this list, even if it doesn't include an action to do that.

## Customize the admin panel

The Admin Tools smart item comes with two files, which the Creator Hub copies into your scene when you add the item:

- `AdminTools.ts`: the script that reads the settings you make in the Creator Hub and starts the panel.
- `AdminPanel.tsx`: the layout of the in-world admin panel, written with [React ECS](../../sdk7/2d-ui/onscreen-ui.md).

Edit `AdminPanel.tsx` to make the panel your own: add a tab, rearrange the header, add link buttons, or change its branding. The contents of each tab (video, announcements, smart items, moderation) and the services behind them come from the `@dcl/asset-packs` library, so you only edit the frame around them.

{% hint style="info" %}
**📔 Note**: An Admin Tools item placed in a scene before it became a script keeps working as it was, with its original settings panel. To get the editable panel, delete it and add Admin Tools again, then set it up from scratch.
{% endhint %}
