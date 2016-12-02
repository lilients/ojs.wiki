## Enabling file versioning
To enable and disable the file versioning for the journal go to journal settings and open the tab _versioning_. Disabling the file versioning at the journal settings will only hide the old versions at the frontend. The files will remain at the server.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_journal-settings.png)

The new tab _versioning_ will be used for further versioning settings later, like an info text about versioning at this journal and default settings.

## Uploading file version

Published files are attached to galleys. Each galley has only one file. The user can change the galley file attached to the galley by using the function _change file_. OJS stores all versions at the server automatically. Enabling or disabling the versioning does not change that.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_change-file.png)

Old galley file versions can be viewed at the backend at the _Editorial History_. 

## Displaying file versions at the frontend

Per default only the current version of the galley file is displayed at the article page. If the versioning is enabled for the journal the file version history will be displayed as well at the article page. 

The URL-structure is not yet final, but should work if you disable the pdfJsViewer plugin.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_article-page.png)