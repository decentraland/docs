---
description: >-
  Bring a scene from the Web Editor, a code-only project, or an SDK6 scene into
  the Creator Hub.
---

# Move an Older Project

Which project do you have?

* A scene made in the Web Editor: [export it and import it](#migrate-from-web-editor) into the Creator Hub.
* An SDK7 scene written only in code: [import it](#migrate-a-code-only-project), and optionally make its content editable in the Scene Editor.
* An SDK6 scene: [migrate it to SDK7](#migrate-from-sdk6) with an AI assistant.

To tell SDK6 and SDK7 apart, look at the project's `package.json`: SDK7 scenes use the `@dcl/sdk` package, SDK6 scenes use `decentraland-ecs`.

## Migrate from Web Editor

To edit the code in a scene created with the Web Editor, you must export the scene to your machine and open it with the Creator Hub.

{% hint style="warning" %}
**📔 Note**: If you don't have the Creator Hub installed, follow the steps in the following page before you start.

[Install Creator Hub](editor-installation.md)
{% endhint %}

1. Click the **Download icon** on the top menu of the Web Editor while editing the scene.

![](../../images/editor/export.webp)

2. This will download a _.zip_ file, extract it.
3. Open the **Creator Hub**, go into the **Scenes** section.
4. Click the **Import Scene** button and select the path to your exported project folder.

![The Import Scene button](../../images/editor/import-scene.webp)

Once you're done, you can keep working on your project inside the Creator Hub, with a visual interface that looks a lot like the Web Editor, but much more polished.

You can also edit the files under the `/src` folder to add behavior with code to your scene. See [Combine with code](../code/overview.md) for how to edit the code of your scene.

## Migrate a code-only project

You can import any code-only project into the Creator Hub. To do this,

1. Open the Creator Hub, go into the **Scenes** section.
2. Click the **Import Scene** button and select the path to your exported project folder.

![The Import Scene button](../../images/editor/import-scene.webp)

Once done, you can start working on your project inside the Creator Hub, this doesn't prevent you from still using your favorite code editor to edit the code of your scene, or use the command line to run or deploy your scene.

After importing your project, any content that is created via code will not be visible or editable on the Creator Hub canvas, which can make it challenging to place and align new items. You will initially see your scene as an empty grid.

![The Scene Editor open on a scene without any items, with the scene settings on the right.](../../images/editor/empty-project.webp)

Instead of manually adding your content to the canvas from scratch, you can run a command to automatically add it for you. To do this, make sure you have the latest version of the SDK installed and run the following command in your terminal:

```
npx sdk-commands code-to-composite
```

{% hint style="danger" %}
**❗Warning**: Make sure you have a backup of your project before running this command.

This command will overwrite the `main.composite` file with the new snapshot. It will also comment out all the code in the `.ts` files in the `src` folder. You will need to uncomment the code to make it run again.
{% endhint %}

This command runs your scene and takes a snapshot of the content that is created via code on the first frame. This snapshot is saved in the `main.composite` file, which the Creator Hub uses to display the content of your scene. The code in your scene is commented out, to avoid having duplicates of all entities.

Note that this command only captures entities and the components that can be represented on the Creator Hub UI. It does not replicate custom components, or reproduce code that carries out logic, or UI elements that are created via code. To add back any behavior that was commented out, you will need to edit the code in the `.ts` files in the `src` folder and uncomment the lines you need.

You may also want to rewrite part of the code so that instead of creating new entities, it references existing entities by name or by tags to give them behavior. See [Combine with code](../code/overview.md) for how to fetch these entities from your code.

## Migrate from SDK6

If you have an old SDK6 scene that you'd like to bring up to date, you can migrate it to SDK7 automatically with the help of an AI assistant. The [Decentraland SDK Skills](../../sdk7/getting-started/vibe-coding.md#install-skills-for-any-ai-agent) include a dedicated migration workflow that the AI follows step by step, so you don't have to translate code by hand.

### 1. Create a new empty SDK7 scene

Start with a fresh, empty SDK7 project. The AI will move your legacy code and assets into this clean structure.

**Option A — Creator Hub**

1. Open the Creator Hub.
2. Select the **Scenes** tab and click **New Scene**.
3. Pick the **Empty Scene** template.

**Option B — Command line**

Run the following on an empty folder:

```bash
npx @dcl/sdk-commands init
```

This populates the folder with the default files of an SDK7 project.

### 2. Install the SDK Skills

The SDK Skills teach your AI agent how to work with the Decentraland SDK7, including how to perform a proper SDK6 → SDK7 migration.

You can install them in two ways.

**Option A — Ask the AI to install them**

Open your AI assistant in the scene folder and simply say:

> Install the Decentraland SDK skills.

The AI knows the command and will install them for you.

**Option B — Install from the command line**

```bash
npx skills add decentraland/sdk-skills --all
```

The `--all` flag installs all of the available skills. If you leave it out, an interactive picker opens for you to choose which skills to install.

For more details on what skills are available and how they work, see [Vibe Coding with AI](../../sdk7/getting-started/vibe-coding.md#install-skills-for-any-ai-agent).

### 3. Ask the AI to migrate the scene

Place your legacy SDK6 project files somewhere the AI can read them — for example in a separate folder on your machine, or in a public GitHub repo.

Then prompt the AI:

> Migrate this SDK6 scene to SDK7.

The skills include the full migration playbook, so the AI will:

- Identify the entry point and components used in the SDK6 scene.
- Translate entities, components, and systems to their SDK7 equivalents.
- Move 3D models, audio, and other assets into the new project.
- Update `scene.json` and project configuration.
- Replace deprecated APIs with their current SDK7 counterparts.

### 4. Test and iterate

Once the migration pass finishes, preview the scene and play through it.

- In the Creator Hub, click **Play**.
- From the command line, run `npm run start`.

As you test, look for:

- Visual issues — missing models, wrong positions or scales, broken materials.
- Interaction issues — clicks that don't fire, triggers that don't activate, dialogs that don't appear.
- Multiplayer or networking issues, if your scene used them.
- Console errors in the preview window.

When you find a bug, describe it to the AI in plain language:

> The red button on the table doesn't open the door anymore. It used to play a sound and rotate the door 90 degrees.

The AI can use the surrounding skills (interactivity, animations, audio, etc.) to fix issues one by one. Iterate until the scene behaves like the original.

{% hint style="info" %}
**💡 Tip**: Fix one bug at a time and preview after each change. It's much easier to catch regressions when changes are small.
{% endhint %}

If something doesn't work, see [Report a bug](../../sdk7/debugging/report-bug.md).

## Next steps

- [Vibe Coding with AI](../../sdk7/getting-started/vibe-coding.md): work with AI assistants and the SDK Skills.
- [Make your first scene](../../sdk7/getting-started/sdk-101.md): learn SDK7 fundamentals, so you can review and refine the migrated code.
- [Example scenes](../../tutorials/examples.md): find scenes written with SDK7.
