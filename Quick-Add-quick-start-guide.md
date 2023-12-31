## How to use the add-on?

To use the Quick Add extension, you first need to set up, which categories, features or tags you want to show up in the menus. This can be done in the add-on settings.

![quick add settings](https://github.com/HerrKnarz/Playnite-Extensions/blob/master/screenshots/QuickAddSettings.png?raw=true)

<img align="left" src="https://github.com/HerrKnarz/Playnite-Extensions/blob/master/screenshots/QuickAddContextMenu.png">
Afterwards you'll find them in the game context menu. A checkbox next to the menu item indicates that all selected games already have this value. A checkbox with a circle around it indicates that some of the selected games have this value.

## How to customize menu entries?
If you want to have some of the values under custom menu entries, you can do that by defining the "Custom menu path" in the add-on settings window (see above). You can use | to add a subfolder and add placeholders {type} and {action} in the path. For example the custom menu path "special {type}|{action}" will add a feature under the menu entry "special Feature" with the submenu "Add", "Remove" and/or "Toggle", depending on what checkboxes are ticked for that feature.
