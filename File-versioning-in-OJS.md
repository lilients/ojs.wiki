## Enabling file versioning
To enable and disable the file versioning globally set versioning=on at the general section.

`; Versioning`

`versioning = On`

When file versioning is enabled in the config there will be a new tab _versioning_ at the journal settings, where the file versioning can be enabled per journal.
The new tab _versioning_ will be used for further versioning settings later, like an info text about versioning at this journal and default settings.
Disabling the file versioning at the journal settings or in the config will hide the old versions at the frontend. The files will remain at the server.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_journal-settings.png)

## Uploading file version

To upload a file version, the user can simply overwrite the current galley file. 

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_change-file.png)

Old file versions can be viewed at the backend at the _Editorial History_.

## Displaying older versions at the frontend

The old versions will be displayed at the article page (not the table of content) below the current file.
The URL-structure is not yet final, but should work if you disable the pdfJsViewer plugin.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_article-page.png)