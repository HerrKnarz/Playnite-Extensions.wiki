## Why are the names of developer/publisher/people different for games that are from the same developer/publisher/people?
Since Wikipedia is a community driven encyclopedia where everyone can write and edit articles, there always will be differences, because one writer thinks the first name can be abbreviated, while the next one doesn't etc. Unfortunately there's nothing I can do about that. You could help unify data like that by editing wikipedia articles yourself. An other option would be to use the [Library Management](https://playnite.link/addons.html#playnite-librarymanagement-plugin) addon for Playnite to rename and merge different data in tags, features, companies etc. For companies there's also my own extension [Company Companion](https://playnite.link/addons.html#CompanyCompanion_b76edaec-1aa8-48ef-83a4-2a49ab031029) to help with that.

## Why are some fetched links named like the game/not named after the website their linking to?
The addon renames the links using a list of names, because there's no reliable way of parsing them from wikipedia itself, and I only added some often used ones. You can open an issue to suggest more website names. Another option is to use the rename function of my [Link Utilities](https://playnite.link/addons.html#LinkUtilties_f692b4bb-238d-4080-ae76-4aaefde6f7a1) addon.

## When a game has more than one video game infobox or critic score box only the first will be recognized.
This happens rarely for games that have remastered versions or where the reception is split between contemporary and reviews at release for older games. It's a known issue that I maybe fix in the future.

## Examples of known games with errors I won't fix
### [Monkey Island 2: LeChuck's Revenge](https://en.wikipedia.org/wiki/Monkey_Island_2:_LeChuck%27s_Revenge)
The game has its platforms and release dates split between "original version" and "special edition". Unfortunately instead of proper list templates the page uses a mix of <br> tags and commas. Since commas can also be part of a name, I only split values by comma, if they aren't already split by <br> or newline characters. Cases like that can only be fixed by editing the wiki page itself.