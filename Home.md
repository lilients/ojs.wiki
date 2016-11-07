# File versioning in OJS

## Enabling file versioning
To enable and disable the versioning globally set versioning=on at the general section.

`; Versioning`

`versioning = On`

Then there will be a new tab "versioning" at the journal settings, where the versioning can be enabled per journal.
The new tab "versioning" can be used for further versioning settings later, like an info text about versioning at this journal and default settings.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_journal-settings.png)

## Uploading file revisions

To upload a new version, the user can simply overwrite the galley file. 

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_change-file.png)

## Displaying older versions at the frontend

The old versions will be displayed at the article page (not the table of content) below the current file.
The URL-structure is not yet final, but should work if you disable the pdfJsViewer plugin.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_article-page.png)