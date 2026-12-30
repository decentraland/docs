---
description: >-
  Recommended workflow for creating a Decentraland scene with the Creator Hub,
  from ideation through testing and publishing.
---

# From Idea to Launch

This document outlines the steps recommended for developing a scene for Decentraland, from ideation to publishing and beyond.

## How do I create a Decentraland scene?

1. **Install the [Creator Hub](https://decentraland.org/download/creator-hub)**, the official desktop app for creating, previewing, and publishing scenes. It's the recommended tool for creators of all skill levels.
2. **If you use an AI coding assistant** (like Claude Code, ChatGPT, Cursor, or Copilot), install the official [Decentraland SDK Skills](vibe-coding.md) so it knows verified SDK7 patterns: `npx skills add decentraland/sdk-skills`
3. **The [CLI](using-the-cli.md)** is an alternative for advanced users and automated workflows.

The sections below expand on each stage of that workflow.

## Install the Creator Hub

Make sure you have the Decentraland Creator Hub installed.

* [Installation Guide](../../scene-editor/get-started/editor-installation.md)

If you intend to work with code, also make sure you install [Visual Studio Code](https://code.visualstudio.com/) or [Cursor AI](https://www.cursor.com/).

{% hint style="info" %}
**💡 Tip**: You can also use AI assistants to generate scene code from plain language descriptions. See [Vibe Coding with AI](vibe-coding.md) for how to get started with AI-assisted development.
{% endhint %}

## Design your experience

A little planning before you build saves a lot of rework. The Creator Hub's [AI Assistant](vibe-coding.md#ai-assistant) can plan with you:

1. Open your scene in the Creator Hub and start a new chat with the AI Assistant.
2. Click **Plan Game**, one of the quick actions under the message box. It fills the message box with questions about your game: the idea, what the player does most of the time, the goal, whether they play solo or with others, the feeling you want, and who it's for.
3. Answer what you can and send it. The assistant asks about what's missing, one question at a time, without building anything yet.

The result is a game design document, saved as `design/gdd.md` in your project. Come back to it as your game grows: ask the assistant to update it, to question your idea, or to help you cut the first version down to size.

This works through two game design skills:

* `dcl-gdd` helps you find the core of your game, think about your audience, and write the plan down.
* `dcl-prototype` builds small playable tests, to find out if an idea is fun before you make all of it. For example, ask: "Make a quick prototype to test if the jumping feels good".

The Creator Hub installs these skills in your scene for you. To use them in another AI tool, see [Vibe Coding with AI](vibe-coding.md#install-skills-for-any-ai-agent).

Think also about how much space you need to take up, what kind of distribution, what kinds of mechanics you want players to be able to carry out, etc. The following documents can serve as a guide:

* [UX & UI Guide](../design-experience/ux-ui-guide.md)
* [Design constraints for games](../design-experience/design-games.md)
* [Scene MVP guidelines](../design-experience/mvp-guidelines.md)

## Where to publish

In Decentraland, content is published to adjacent plots of land in a finite amount of space. Players can freely walk from one to the other. Each scene is its own contained little world, items from one scene can't extend out into another scene, and the code for each scene is sandboxed from all others.

Permission to publish to each of these is controlled via tokens. You don't need land to develop a scene, but you will need access to land once you're ready to publish.

Alternatively, you have the option to publish to Decentraland [Worlds](../projects/kinds-of-project.md#decentraland-worlds), which are self-contained and isolated scenes.

See [LAND or World](../projects/kinds-of-project.md) for the ways to rent, buy or borrow LAND, or to get a World.

## Templates and examples

When creating a new scene, choose amongst several base template scenes that include some basic code and 3d models. Use these to get started faster.

* [Example scenes](../../tutorials/examples.md): here you can find a curated collection of working scenes and repositories, each showcasing mechanics that you can reuse or reference.
* [Helper libraries](https://studios.decentraland.org/resources?sdk_version=SDK7\&resource_type=Library): these can simplify many common tasks.

## Art assets

If you're an experienced artist or you have access to someone who is, you can create custom `.gltf` or `.glb` models for your scene. See [3D model essentials](../../3d-modeling/3d-models.md) for tips on how to create 3D models for Decentraland.

You don't need to create your own assets, though. See [Useful Resources](useful-resources.md) for asset libraries and generative AI tools you can use to source 3D models, as well as other tools that can speed up your workflow.

## Run a local preview

To run a preview of your scene, open it in the Creator Hub and click the **Play** button. Alternatively, if you're working from the command line, run `npm run start` on your project's root folder.

* [Preview your scene](preview-scene.md) for more details.
* Check the [Debug a scene](../debugging/debug-in-preview.md) for tips on how to debug any issues.
* The Desktop Explorer previews your 3D models as optimized asset bundles, converted on your machine, so the preview runs smoother and shows the models exactly as they'll look once published. See [Preview with optimized assets](preview-scene.md#preview-with-optimized-assets).

{% hint style="info" %}
**💡 Tip**: When using the Creator Hub, every time you make a change on your scene, the preview is automatically updated. Even while running.
{% endhint %}

## Publish to Decentraland

Once you're happy with your scene, it's time to publish to Decentraland. For this, you need to own LAND, a Decentraland NAME, or an ETH ENS name, or have permissions given by someone that does.

See [Publish your scene](../../scene-editor/publish/publish-scene.md) for instructions on how to do that.

Alternatively, you can publish to [Worlds](../projects/kinds-of-project.md#decentraland-worlds), a personal 3D space that doesn't require LAND.

## Promote

Now that your scene is out there, spread the word! The AI Assistant can help you write the posts:

1. Start a new chat with the [AI Assistant](vibe-coding.md#ai-assistant) and click **Promote Game** under the message box.
2. Fill in who your game is for and where they hang out online, games or films it's like, whether it's published already, any event you're planning, and what to keep secret, like the ending.
3. Send it. The assistant uses the `promote-scene` skill to work out your audience, and writes posts for places like X, Instagram, Reddit and YouTube Shorts, each in its own style. It asks you before it makes images or video.

The result is a page in your project, `promote/index.html`, with everything ready to review and copy. The assistant doesn't post anything for you. If you have a game design document, it uses that too, so you have fewer questions to answer.

You don't need to wait until you publish: use it to announce that your scene is coming soon. And if you change your scene later, ask the assistant to update the posts.

Here are more ways to bring players in:

* Share it on social media (#DCL)
* Announce it on [Discord](https://dcl.gg/discord)
* Submit it to be featured on [events.decentraland.org](https://events.decentraland.org/)
* Organize an event in your scene
* Add a spawn point on a high-traffic area that links to your scene

See [Get discovered](../publishing/make-discoverable.md) for more, including how to be featured in the mobile app.

## Iterate

Once your scene has been live for a while and you've gotten feedback from players, you're in a great position to iterate on it!

Update your content with improvements and new features, deploying new versions of your scene to the same coordinates.

## Giving back

If you create a scene, game, or application that you're proud of, consider making it open source! That way others can learn from your code and build on your work. You can also share the whole project in [Awesome Repository](https://github.com/decentraland-scenes/Awesome-Repository).

If you build a reusable piece of functionality, you may want to make it into a library that others can import into their projects.
