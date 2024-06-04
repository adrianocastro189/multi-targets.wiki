The following steps are executed when a release branch is deployed to a new addon version.

1. Checkout the [release branch](https://github.com/adrianostanley/multi-targets/wiki/Opening-a-release-branch)
1. Fetch and pull
1. Open the `README.md` file
    * Update `yyyy.mm.dd` with the release date
    * Update the documentation if necessary
1. Make sure all `.toc` files have their `## Interface:` number updated, by logging in the current versions and running `/dump MultiTargets.__.environment:getTocVersion()`
1. Push the changes
1. Open the game and check if no LUA errors are thrown
1. Merge the [release PR](https://github.com/adrianostanley/multi-targets/wiki/Opening-a-release-branch) into `main`
1. [Tag and release](https://github.com/adrianostanley/multi-targets/releases) the new version following the past releases standards
1. Download the _Source code (zip)_ to any folder (or even to your Desktop)
1. Extract its contents
    * You may have two folders called `multi-targets-x.y.z` where `x.y.z` is the current version, one inside another
    * Move the inner one outside so you have a single folder
    * Remove the following folders:
        * `.github`
        * `resources`
        * `tests`
1. Rename this folder to `MultiTargets` and zip it again to `multi-targets-x.y.z.zip`
    * You may have the following structure: `multi-targets-x.y.z.zip` > 📁 MultiTargets > addon files
1. Open the [CurseForge addon page](https://www.curseforge.com/wow/addons/multitargets/files) and click on the [**⬆️ File**] button
    * Select the `.zip` file
    * Leave the **Display name** untouched
    * Select the supported WoW versions (probably all)
    * Select `Release` as the **Release Type**
    * Select `Markdown` below the **Changelog** field
    * Paste the changelog entries, and use `#` as the markdown for the date + version title
    * Click on **Upload file**
1. Click on the [**⚙️ Manage Project**] button and the on the **Description** tab
    * Paste the full `README.md` content into the description field
    * **IMPORTANT:** Add the line before the "Support this project" section
    ```
    ![YouTube video](https://www.youtube.com/watch?v=RI3qlqTT5fo)
    ```
    * Save it
1. Upload any new screenshots if there are new highlight features