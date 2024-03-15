# Overview
The Metadata Editor is the heart of the addon and probably the part you will spend most of your time with. It is designed make managing your metadata more convenient and add features the default library manager is missing. At the moment it's limited to categories, features, genres, series and tags, though, because in my experience those are the ones in need of management the most and often overlap quite a bit, since different metadata providers use very different names for their features, genres, tags etc. and also often mix stuff around. The Metadata Editor gives you the tools to clean up that mess and keep it clean.

## The UI
The editor is composed of three main parts. On the left you find the filter you can use to find the metadata you are looking for. In the middle is the grid with the actual metadata and on the right you find the games, that have the selected metadata item assigned.

### Filter
- Search box: here you can search for metadata names. Everything that contains the entered text are found. At the moment no options like AND or OR are supported.
- Prefix combobox: You'll only see this one, if you have defined prefixes in the addon settings. It contains all your prefixes and shows only items with the selected prefix then.
- type check boxes: If you only want to see specific types of metadata, you can unselect the ones you want to hide here.
- Hide unused items: Does what it says. Every item with a game count of 0 will be hidden.
- Group matching items: This one will add grouping to the metadata grid and also hide all items, that don't have any matches. Items will be grouped, if they have the same name with whitespaces, special characters and prefixes removed. That way you can easily find duplicates like Genre: Indie and Tag: Indie etc.
