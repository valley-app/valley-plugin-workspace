# Workspace

Workspace saves and restores named layouts: panes, tabs, sidebar widths and, on request, the right sidebar, Icon Rail and Footer Rail.

## Decisions

- A layout saves the exact main pane tree, tabs and both sidebar widths. Right sidebar, Icon Rail and Footer Rail ("Also save") are optional parts, off by default, included only after an explicit selection; the saved choices are kept when a layout is replaced.
- Appearance settings stay the default arrangement: workspace overrides stay local, omitted parts and deselection use the defaults, and applying a layout never overwrites global settings. Preserve file-tree, Data Hub, New Tab and Properties settings.
- Plugin panels are remembered without restoring their internal content (such as playlists). Before removing unavailable plugin references from a saved workspace, show an informational Continue modal.
- Layouts and groups are stored in `workspaces.json` in the plugin data folder, never in SQL datasets.
- With no active workspace the footer shows only Save; clicking it opens the naming field.
- Several layouts created for a user must differ substantively in pane trees, tabs and supporting surfaces; different names or one changed sidebar tab do not count.
- When save defaults change, check the development realm's existing Workspace preferences and verify the live save form: a rebuilt or staged plugin does not override saved `true` values or prove that the UI updated.
