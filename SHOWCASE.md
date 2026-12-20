# Workspace

## Your window, saved for every task

Save how your window is set up for a task and bring it back in one click: panes, tabs and sidebars, from the Workspace panel, the footer or the layout manager.

![A saved layout restored: a journey board, a task table and meeting notes side by side, with the list of saved layouts in groups](gallery/dark/layouts.png)

## One click back to a task

Click a layout in the Workspace panel and Valley restores its split panes, open and pinned tabs, and sidebar widths. The layout you loaded is marked **Active** and named in the footer, and the save icon beside it stores later changes to the same layout. Plugin panels come back in their place without restoring their internal content.

## Save exactly what you want

![Saving the current layout with a name, a group and the right sidebar and footer included](gallery/dark/save.png)

Name the layout under **Save current layout**, pick a **Group (optional)** and click **Save**; when the name already exists, the button reads **Replace**. Under **Also save**, select **Right sidebar**, **Icon Rail** or **Footer** to include those parts, so one layout changes only your panes and another your whole window. All three parts start off, and each layout can change them later from its **Includes** menu.

## Keep layouts in order

![The layout manager: saved layouts by group with their age, panes, tabs and included parts](gallery/dark/manager.png)

**Manage workspace layouts** lists every layout by group with when it was last modified, its panes and tabs, and icons for the parts it includes. Use the arrow keys to move through the list, Enter to load and Backspace or Delete to delete. Open it from the active layout's name in the footer or from **Plugins → Workspace → Manage Layouts…** in the menu bar.

![A layout's menu with the parts it includes: right sidebar, Icon Rail and footer](gallery/dark/menu.png)

Each layout's **More actions** menu, also on right-click, offers **Rename**, **Move to Group**, **Replace with current workspace**, **Duplicate**, **Includes** and **Delete**. Drag a layout onto a group to move it, double-click a group's name to rename it, and use **Search layouts & groups** to find one by name.

## Your layouts

- **One file.** Layouts and groups are stored together in `.valley/plugins/data/workspace/workspaces.json` in your realm.
- **Your defaults stay.** The Icon Rail, footer and right sidebar arrangement in Settings stays the default; loading a layout never overwrites it. **Deselect** or deleting the active layout brings the defaults back and keeps your main tabs.
- **Missing plugins.** When a layout refers to a plugin that is not available, Workspace says so under **Plugins unavailable** and removes the references only after **Continue**.
- **Files that move.** Layouts follow files you rename or move inside Valley.
- **Automation.** Workflow blocks and the `valley workspace` command line save, load, rename and delete layouts and groups.
- **Local by design.** Layouts stay in your realm; Workspace makes no network requests.

[repository]: https://github.com/valley-app/valley-plugin-workspace
