---
description: >-
  Publish your scene with the command line: to LAND, to a World, to a custom
  server, or automatically from GitHub.
---

# Publish from the CLI

Use the command line to publish if you work outside the Creator Hub, or if you want to automate your deployments. To publish with a few clicks instead, see [Publish your scene](../../scene-editor/publish/publish-scene.md).

Before you start, go through the same [checklist](../../scene-editor/publish/publish-scene.md#before-you-begin) as for publishing from the Creator Hub.

## Check scene data

When deploying, the CLI reads information from the _scene.json_ file to determine where to deploy your scene.

Open your scene's _scene.json_ file and complete the following data:

- **title**: The title is displayed on the UI under the mini-map, whenever players enter your scene. It also shows on the teleport popup.
- **description**: A description of what players will find in your scene. This is displayed on the teleport popup.
- **navmapThumbnail**: An image that represents your scene. This is displayed on the teleport popup. The image should be a _.png_ or _.jpg_ image with a 16:9 aspect ratio, of a recommended size of _1920x1080_ pixels. Keep anything essential inside the central _1080x1080_ square, as some parts of the platform display a square crop of it. See [scene thumbnail](../projects/scene-metadata.md#scene-thumbnail).
- **Parcels**: The coordinates of the parcels that will be occupied by your scene
- **Base**: The coordinates of the parcel that will be considered the \[0,0] coordinate of the scene. If your scene has multiple parcels, it should be the bottom-left (South-West) parcel.
- **spawnPoints**: A set of coordinates inside the scene (relative to the scene's base parcel) where players spawn. By default players spawn at the _0,0,0_ location of the scene (bottom-left corner). Use this to start players in a specific location, or set a region to prevent players from overlapping with each other when they first appear.
- **tags**: A set of tags that describe your scene. These help players explore Decentraland by making it easier to find content they're interested in. [See the list of available categories](../projects/scene-metadata.md#categories).
- **rating**: This is used to classify the content of your scene. Decentraland is an 18+ platform, so the value to set is `A` for Adults. See [Age Rating](../projects/scene-metadata.md#age-rating).

{% hint style="warning" %}
**📔 Note**: See [scene metadata](../projects/scene-metadata.md) for more details on how to set these parameters.
{% endhint %}

## Publish to LAND

1. Log into your Metamask account with the same public address associated with your parcels in Decentraland.
2. Run `npm run deploy` from the scene's folder.

{% hint style="info" %}
**💡 Tip**: If there are files in your project folder that you don't want to deploy, list them in the _.dclignore_ file before deploying.
{% endhint %}

3. A browser tab will open, showing what parcels you're deploying to. Click **Sign and Deploy**.
4. Metamask opens, notifying you that your signature is requested. Click **Sign** to confirm this action.

{% hint style="info" %}
**💡 Tip**: If you're implementing a continuous integration flow, where changes to your scene are deployed automatically, then you can set the `export DCL_PRIVATE_KEY` environment variable to the private key of an account that has deploy permissions.
{% endhint %}

{% hint style="info" %}
**💡 Tip**: `npm run deploy` runs a `npm run build`, which checks the scene for type errors more strictly than running `npm run start`. If these errors can't be avoided (eg: they happen in an external library) and they don't impact the scene, you can use `npm run deploy -- --skip-build` to skip the `npm run build` step and deploy the scene as it is.
{% endhint %}

## Publishing to Worlds

To publish your scene to a Decentraland World, you need to own a Decentraland NAME or ENS domain. See [How to get a World](../projects/kinds-of-project.md#how-to-get-a-world).

### Configure scene.json

You need to specify under what **name** your deployment is to be made. Add the following section in your `scene.json`:

```json
{
	"worldConfiguration": {
		"name": "my-name.dcl.eth"
	}
}
```

The **name** specified in the `scene.json` can be either a Decentraland NAME or an ENS Domain. It must be owned by the wallet signing the deployment, or by any wallet that has been given permission via Access Control Lists (ACL).

Keep the following in mind:

- The wallet signing the deployment must own the NAME specified in the `scene.json` file
- You don't need to own the parcels, but the scene can be at most 100x100 parcels, like any scene
- All Worlds are automatically listed on the Places page unless you opt out as detailed below

### Deploy to a World

Use the following command:

```bash
npm run deploy -- --target-content https://worlds-content-server.decentraland.org
```

Once you run the command, you will be prompted to sign the deployment with your wallet and a set of validations will be executed to allow or reject the scene.

{% hint style="warning" %}
**📔 Note**: When your `scene.json` has a `worldConfiguration` section, `npm run deploy` needs the `--target-content` flag (or `--target`). Without either, the command stops with the error `DEPLOY_MISSING_TARGET_CONTENT`.
{% endhint %}

### World metadata

A World has its own name, description, and thumbnail, separate from the metadata of the scenes published to it. When you publish to an empty World, or to a World that contains a single scene, the World's metadata is updated to match the scene's metadata on every publish. If the World contains more than one scene, its metadata is independent: publishing a scene doesn't change it, and it can only be edited in the **Manage** section of the Creator Hub. See [World metadata vs scene metadata](../../scene-editor/publish/publish-scene.md#world-metadata-vs-scene-metadata).

### Worlds storage budget

Scenes in Worlds count against a storage budget shared by all the Worlds your wallet owns. See [World storage budget](../../scene-editor/publish/manage-lands-and-worlds.md#world-storage-budget).

### Multi-scene worlds

By default, when deploying to a world via the CLI your scene will be treated as a single-scene world. If your world already contains a scene, deploying a new scene will overwrite that older scene, even if the coordinates are different.

To deploy as a multi-scene world, add the parameter `--multi-scene` to the deploy command:

`npm run deploy -- --multi-scene --target-content https://worlds-content-server.decentraland.org`

When using this parameter, if the scene you're publishing has different coordinates from existing scenes in that world, these scenes will all exist together.

{% hint style="warning" %} **📔 Note**: If you have operator rights to a world you don't own, and are given rights only on specific parcels of that world, then you will only be able to publish to those parcels and won't be able to affect content on other parcels of the world.
{% endhint %}

### Opt-out from Places listing

If you wish to opt-out from your Worlds being indexed in Places, you can add the following section in your `scene.json`:

```json
{
	"worldConfiguration": {
		"name": "my-name.dcl.eth",
		"placesConfig": {
			"optOut": true
		}
	}
}
```

### Accessing a World

Once a scene is uploaded to the Worlds server, you can access it using the Decentraland Explorer with the following URL: `decentraland://?realm=NAME.dcl.eth`, where `NAME` should be replaced with the Decentraland NAME or ENS Domain you deployed to.

With Decentraland already open, you can also jump to a world by typing the `/goto NAME.dcl.eth` command in the chatbox.

See [Make discoverable](make-discoverable.md) for more information on how to make your World discoverable.

### Migrating a World to Genesis City

If you are a LAND owner and wish to deploy a World scene to Genesis City, you can do so by re-deploying your scene to the decentralized Catalyst network, which is the content server for Genesis City.

Things to remember:

- Remove the `worldConfiguration` section from `scene.json`
- The size limitation for Worlds (dynamic based on holdings) is different from that for LAND parcels (15MB per parcel), so make sure your scene is sized correctly for deployments to Genesis City!

## Publish large scenes

Large scenes upload in batches, so you can publish scenes bigger than about 200 MB, to Genesis City or to a World. This needs `@dcl/sdk` 7.31.0 or later in your project. The Creator Hub publishes with the SDK installed in your project, so the same applies when you publish from the Creator Hub.

How the upload works:

- **Under 50 MiB** (about 52 MB) of files in total: the scene uploads in a single request, as before.
- **50 MiB or more**: the files upload in batches of 32 MiB, three batches at a time. A file is never split between batches. If one file is larger than 32 MiB, the batches grow to fit it.
- After each batch, the CLI prints a progress line like `Uploaded 96.0 MB of 268.8 MB (batch 3/9)`.

Batching doesn't change the size limits. Each file must still be under 50 MB, and the whole scene must fit the [total file size limit](../optimizing/scene-limitations.md) of its parcels or your [Worlds storage budget](#worlds-storage-budget).

{% hint style="warning" %}
**📔 Note**: If the server you deploy to doesn't support batched uploads, as can happen with a [custom server](#publish-to-a-custom-server), the CLI checks which files the server is missing. If those add up to 200 MB or less, it shows the warning `The target server does not support batched uploads, uploading in a single request.` and uploads them in one request. If they add up to more, the deployment fails with the error `DEPLOY_PARTIAL_NOT_SUPPORTED`. A single request can't be larger than 200 MB because the infrastructure in front of the content servers times it out.
{% endhint %}

### Cancel a deployment

The browser tab that opens when you run `npm run deploy` shows the upload progress, with a **Cancel** button. Cancelling stops the upload. If the server already published the scene by the time the cancel arrives, the deployment ends as published.

{% hint style="danger" %}
**❗Warning**: When you publish to a World without `--multi-scene`, and the World has scenes on other parcels, the CLI removes those scenes before it uploads yours (see [Multi-scene worlds](#multi-scene-worlds)). If you cancel after they were removed, the World can be left empty, and the CLI ends with the error `DEPLOY_CANCELLED_AFTER_UNDEPLOY`. Deploy again to publish the scene.
{% endhint %}

If the CLI can't confirm whether the server published the scene, it ends with the error `DEPLOY_CANCEL_OUTCOME_UNCERTAIN`. Check the scene before you deploy again.

Tools that run the deploy without the browser tab can cancel it through the deploy API, with a token. The CLI creates a random token on each run. To set your own, pass `--deploy-token` with a value of at least 16 characters:

```bash
npm run deploy -- --deploy-token my-own-deploy-token-0001
```

With `--programmatic`, the result of the command includes this token as `deployToken`. Run `npx sdk-commands deploy --help` to see the deploy API routes.

### Deploy error codes

| Error code | What it means |
| --- | --- |
| `DEPLOY_PARTIAL_NOT_SUPPORTED` | The server doesn't support batched uploads, and the files it's missing are over 200 MB. |
| `DEPLOY_CONTENT_CHECK_FAILED` | The CLI couldn't check which files the server already has. It only runs this check when the server doesn't support batched uploads and the scene is over 200 MB. |
| `DEPLOY_CANCELLED` | The deployment was cancelled, and the scene wasn't published. |
| `DEPLOY_CANCELLED_AFTER_UNDEPLOY` | The deployment was cancelled after the World's previous scenes were removed. |
| `DEPLOY_CANCEL_OUTCOME_UNCERTAIN` | The deployment was cancelled, but the CLI couldn't confirm whether the server published it. |
| `DEPLOY_MISSING_TARGET_CONTENT` | The scene has a `worldConfiguration` but the command has no `--target-content` or `--target`. |

## Publish to a custom server

You can deploy content to a [custom server](../../scene-editor/publish/publish-scene.md#custom-servers) that doesn't belong to the official network of catalyst servers. See the [catalyst-owner repository](https://github.com/decentraland/catalyst-owner) for what you can do with your own server and how to set it up.

To deploy to a custom server, run:

`npm run deploy -- --target <CUSTOM SERVER DOMAIN>`

The URL to enter your deployed scene on your custom server will depend on the domain where it's being hosted.

## Verify deployment success

Once you deployed your scene, these changes can take a few minutes to be propagated throughout the various content servers in the network. If you enter Decentraland right after deploying, you might briefly still see the previous version of your content.

If using the CLI to deploy, the signing dapp will start displaying confirmations that the new version of your content has been propagated throughout all of the servers in the network.

You'll see a list of each of the servers that make up Decentraland's content network. For each server, it specifies the timestamp of the last uploaded change on that parcel. Each server refers to a different realm. You can see how these server names map to realm names in the [catalyst monitor screen](https://decentraland.github.io/catalyst-monitor/).

Propagation is only part of the picture: after the upload, the scene's 3D models are converted into optimized asset bundles for each platform (Windows and Mac). Until that conversion finishes, players are deliberately served the last fully-working version of your scene. This usually only takes a few seconds, but can take longer for very large scenes or when the servers are busy. You can query the conversion progress directly, see [Check the conversion status](../../scene-editor/publish/publish-scene.md#check-the-conversion-status).

You can also obtain the propagation information at any time by running the following command on the command line console:

`npx @dcl/opscli pointer-consistency --pointer 0,0`

{% hint style="warning" %}
**📔 Note**: Use the coordinates of your scene instead of `0,0`. If your scene has multiple parcels, any one of its parcels will produce the same output. If the coordinates start with a negative number, add a `\` at the start of the coordinates to prevent the `-` character from being misinterpreted by the command line.
{% endhint %}

## Automatic deployments

If you regularly make changes to your scene's content and want to implement a streamlined publication pipeline, you can automate the deployment of your scene via a GitHub action.

For this, you must first store your scene in a GitHub project. You can then set a [GitHub action](https://docs.github.com/en/actions) with the following script, which runs every time there's a merge to the `main` branch. The script installs any dependencies, builds the project and then deploys it to Decentraland.

```yaml
name: Deploy to DCL PROD

on:
  push:
    branches:
      - main

env:
  DCL_PRIVATE_KEY: ${{ secrets.DCL_PRIVATE_KEY }}

jobs:
  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Install npm packages
        run: |
          npm install
      - name: Build scene
        run: |
          npm run build
      - name: Deploy scene
        run: |
          npm run deploy
```

> Important: For this process to run, you must set a wallet's private key as an environment variable in GitHub, which is used to sign the deployment. As always, be very careful with keeping private keys secure. Do NOT use the private key of the account that actually owns the land tokens, as that would pose significant security risks. Instead, delegate operator rights to a disposable wallet that owns no valuable tokens. If this private key is ever leaked, you can easily revoke those operator rights from the account and set up a new wallet.

## What are the content servers

The content servers are a network of community-owned servers with a filesystem that's content-addressed, meaning that each file is identified by its contents, not by an arbitrary file name.

We use the content servers to host and distribute all scene content in a similar way to BitTorrent, keeping the Decentraland network distributed.

1. The content servers store and distribute all of the assets required to render your scenes.
2. The `npm run deploy` command links these assets to the LAND parcel specified in your **scene.json** file. Whenever you redeploy your scene, the content servers update their records to point the parcels to the most recent content. Deploying doesn't involve any blockchain transaction, you only sign the new scene entity with your wallet to prove ownership.

The information on each copy of the server is verifiable, as each scene is signed by the LAND owner's hash. This means that someone hosting a copy of the server won't be able to tamper with the content to display something illegitimate. The community can also vote to approve or remove any of these servers using the DAO.
