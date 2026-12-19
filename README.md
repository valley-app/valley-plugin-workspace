<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Workspace</h1>

<p align="center">
  Save how your window is set up for a task and bring it back in one click: panes, tabs and sidebars, from the Workspace panel, the footer or the layout manager.
</p>

<p align="center">
  <a href="https://github.com/valley-app"><img src="https://img.shields.io/badge/Valley-core%20plugin-4163e4" alt="Valley core plugin"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fvalley-app%2Fvalley-plugin-workspace%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/valley-app/valley-plugin-workspace?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/valley-app"><img src="https://github.com/valley-app.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A plugin for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/valley-app">valley</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/layouts.png">
  <img src="gallery/light/layouts.png" alt="A saved layout restored: a journey board, a task table and meeting notes side by side, with the list of saved layouts in groups">
</picture>

## One click back to a task

Click a layout in the Workspace panel and Valley restores its split panes, open and pinned tabs, and sidebar widths. The layout you loaded is marked **Active** and named in the footer, and the save icon beside it stores later changes to the same layout. Plugin panels come back in their place without restoring their internal content.

## Save exactly what you want

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/save.png">
  <img src="gallery/light/save.png" alt="Saving the current layout with a name, a group and the right sidebar and footer included">
</picture>

Name the layout under **Save current layout**, pick a **Group (optional)** and click **Save**; when the name already exists, the button reads **Replace**. Under **Also save**, select **Right sidebar**, **Icon Rail** or **Footer** to include those parts, so one layout changes only your panes and another your whole window. All three parts start off, and each layout can change them later from its **Includes** menu.

## Keep layouts in order

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/manager.png">
  <img src="gallery/light/manager.png" alt="The layout manager: saved layouts by group with their age, panes, tabs and included parts">
</picture>

**Manage workspace layouts** lists every layout by group with when it was last modified, its panes and tabs, and icons for the parts it includes. Use the arrow keys to move through the list, Enter to load and Backspace or Delete to delete. Open it from the active layout's name in the footer or from **Plugins → Workspace → Manage Layouts…** in the menu bar.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/menu.png">
  <img src="gallery/light/menu.png" alt="A layout's menu with the parts it includes: right sidebar, Icon Rail and footer">
</picture>

Each layout's **More actions** menu, also on right-click, offers **Rename**, **Move to Group**, **Replace with current workspace**, **Duplicate**, **Includes** and **Delete**. Drag a layout onto a group to move it, double-click a group's name to rename it, and use **Search layouts & groups** to find one by name.

## Your layouts

- **One file.** Layouts and groups are stored together in `.valley/plugins/data/workspace/workspaces.json` in your realm.
- **Your defaults stay.** The Icon Rail, footer and right sidebar arrangement in Settings stays the default; loading a layout never overwrites it. **Deselect** or deleting the active layout brings the defaults back and keeps your main tabs.
- **Missing plugins.** When a layout refers to a plugin that is not available, Workspace says so under **Plugins unavailable** and removes the references only after **Continue**.
- **Files that move.** Layouts follow files you rename or move inside Valley.
- **Automation.** Workflow blocks and the `valley workspace` command line save, load, rename and delete layouts and groups.
- **Local by design.** Layouts stay in your realm; Workspace makes no network requests.

## Settings

Settings → Workspace. These choose which parts a new layout includes; each layout can still change them while saving or from its **Includes** menu.

| Setting | What it does | Default |
| --- | --- | --- |
| **Include right sidebar in new layouts** | Saves the right sidebar's visibility, width, panels, splits and selected tab. Plugin content such as playlists stays independent. | Off |
| **Include Icon Rail in new layouts** | Saves Icon Rail visibility, panel order and hidden items. | Off |
| **Include footer in new layouts** | Saves footer visibility and the left, right and hidden item arrangement. | Off |

## Commands

| Command | Shortcut | What it does |
| --- | --- | --- |
| **Workspace: Save current layout** | — | Saves changes to the active layout; with no active layout, opens the layout manager at its name field. Also **Plugins → Workspace → Save Layout**. |
| **Workspace: Manage workspace layouts** | — | Opens the layout manager. Also **Plugins → Workspace → Manage Layouts…**. |
| **Workspace: Deselect active layout** | — | Leaves the active layout and restores the default arrangement, keeping the main tabs. Also **Plugins → Workspace → Deselect Layout**. |

With no active layout, the footer shows only the save icon, which opens the name field.

---

## About this repository

Save and restore named workspace layouts, including panes, tabs, sidebar widths, Icon Rail, and Footer Rail. Plugin panels are remembered without restoring their internal content.

This repository owns the plugin’s interface, behavior, dependencies, schemas, tests, translations, and compiled releases. It uses Valley manifest API 5 and the injected SDK 8.1.

Valley ships this core plugin as a verified release artifact in its application resources and installs that package with its locale files into the realm's `.valley/plugins/packages/core/workspace/`. Core and external installations run with the same sandbox, permissions, and SDK/IPC contract. Ordinary realm documents and saved plugin data (`.valley/plugins/data/workspace/`) keep their existing locations.

## Installation

Workspace is a core plugin: it ships with Valley and is on in every realm. You can turn it off under Settings → **Plugins**, but not remove it.

## Package

- `manifest.json`: readable English identity, version, and paired `author` / `authorUrl` arrays.
- `config.json`: runtime entry points, permissions, contributions, and storage declarations.
- `src/`: plugin interface.
- `locales/`: English, German, Spanish, French, and Simplified Chinese catalogs.
- `tests/`: package-owned checks using the portable SDK testkit; `tests/showcase/shots.json` describes the gallery pictures.
- `runtime/`: compiled installation artifact, including the package’s locale catalogs.
- `vendor/`: pinned SDK, testkit, and build-tool archives for independent development.
- `gallery/`: README and website pictures in dark and light, and the icon tile.

The package’s `manifest.name` and `manifest.description` catalog entries translate its identity, including while disabled. Missing translations fall back to this package’s English catalog. A plugin never falls back to Valley’s catalog or another plugin’s catalog.

## Development and releases

Use Node 24.19.0 and npm 11.17.0. From this repository, run:

```sh
npm ci
npm run check
```

The check validates types and package boundaries, runs the package tests, and rebuilds `runtime/`. It requires no Valley source checkout. Keep the rebuilt runtime, locale files, dependency lock, and vendored tools with each release. Increment the package and manifest versions together.

Valley release maintainers explicitly import the compiled artifact into the application’s `plugins.lock.json`; building Valley does not build or read this repository. All privileged work uses declared SDK capabilities, authenticated IPC, and explicit grants. Disabling or unloading the plugin releases its subscriptions and resources.

## Workflow integration

Explicit Workflow blocks reuse this package’s published owner commands through the authenticated SDK command bridge: save the current layout under a name, load, rename or delete a saved layout, list saved layouts, and create, rename, delete or list layout groups. Configure the application window and required targets before running. Schemas and owner identities are pinned; contract changes require reloading the integration. Writes retain existing grants, revision checks, undo behavior and authoritative receipts. Preview and block insertion perform no commands.

The same commands are available from the command line as `valley workspace <command>`, for example `valley workspace save "<name>" [--group "<group>"] [--right-sidebar] [--icon-rail] [--footer]`.

## License

MIT — see [LICENSE](LICENSE).
