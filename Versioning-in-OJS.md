To allow the publication of a new version of a published article, the project [OJS-de.net](http://www.ojs-de.net/) contributes code to the OJS core. 

The versioning can be used for published articles and their files. 

Creating a file version does not update the metadata of the article. Therefore users should be encouraged to create a new article version for each change at the files as well. 

Changes at the recently published version are allowed. Older versions are read only.

Features:
* enable/disable versioning at journal setting (see [File versioning in OJS](https://github.com/lilients/ojs/wiki/File-versioning-in-OJS))
* display of file versions at the frontend (see [File versioning in OJS](https://github.com/lilients/ojs/wiki/File-versioning-in-OJS))
* possiblity to save article versions as new article metadata versions at the backend (see [Article versioning in OJS](https://github.com/lilients/ojs/wiki/Article-versioning-in-OJS))
* read only view of old article metadata versions at the backend (see [Article versioning in OJS](https://github.com/lilients/ojs/wiki/Article-versioning-in-OJS))
* link to previous and current article versions at the article page (see [Article versioning in OJS](https://github.com/lilients/ojs/wiki/Article-versioning-in-OJS))
* only the current version is linked at the table of content of the issue (see [Article versioning in OJS](https://github.com/lilients/ojs/wiki/Article-versioning-in-OJS))
* extension of the url structure for articles and files to display old versions at the frontend (see [Article versioning in OJS](https://github.com/lilients/ojs/wiki/Article-versioning-in-OJS))

[Open tasks](https://github.com/lilients/ojs/projects/1)
* connecting file versions with article metadata versions (tab view presented at [this issue](https://github.com/pkp/pkp-lib/issues/2072))
* DOIs
* finalize URL structure
* upate plugins and interfaces that use metadata 

Possible future features:
* display diffs (compare changes on text level)
* mark major and minor versions (versions could be handled differently e.g. display at home page)