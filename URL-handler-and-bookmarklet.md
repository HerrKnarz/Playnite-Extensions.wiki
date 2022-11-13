## URL handler

Link Utilities adds a new url handler to playnite that enables you to send a link from the web browser directly to Playnite. The link has to be formatted like this:

playnite://linkutilities/AddLink/Title/URL

Replace "URL" with the actual URL to the website (has to be URL encoded) and "Title" with the title of the site like this:

playnite://linkutilities/AddLink/Test/https%3A%2F%2Fxyz.de

When clicking on that link, Playnite will add that link to the game(s) that are selected at the moment. When a link with that title is already present, you are able to change the title of the new link. Using link name patterns with wildcards, that can be added in the addon settings, you can change the given title to the one you want.

## Bookmarklet

To enable this feature to virtually any website, you just have to use the bookmarklet from [this website](http://code.verg.es/sharebookmarklet.html?author=%3Ca%20href%3D%22https%3A%2F%2Fgithub.com%2FHerrKnarz%2FPlaynite-Extension-LinkUtilities%22%3EHerrKnarz%3C%2Fa%3E&description=%3Cp%3EThis%20is%20a%20bookmarklet%20to%20use%20in%20the%20game%20launcher%20%3Ca%20href%3D%22https%3A%2F%2Fplaynite.link%22%3EPlaynite%3C%2Fa%3E%20using%20the%20addon%20Link%20Utilities.%20Add%20the%20bookmarklet%20to%20your%20browser%20bookmarks.%20Whenever%20you%20click%20that%20bookmark%2C%20it%20will%20send%20the%20active%20website%20to%20Playnite%20and%20add%20it%20as%20a%20link%20to%20the%20selected%20game(s).%3C%2Fp%3E&title=Add%20to%20Playnite&code=window.location.href%20%3D%20%22playnite%3A%2F%2FLinkUtilities%2FAddLink%2F%22%20%2B%20encodeURIComponent(document.title)%20%2B%20%22%2F%22%20%2B%20encodeURIComponent(document.URL)%20%2B%20%22%22%3B%20). Add it to your browser bookmarks. Whenever you click that bookmark, the bookmarklet will send the active website to Playnite.

## Requirements

To use this feature you'll have to hava at least Playnite 10.4 and Link Utilities 1.1 installed. It doesn't work with earlier versions!