# Create new article version

New article metadata versions can be created at the metadata tab of the submission. The checkbox is only displayed if the article has been published and if versioning is enabled for the journal (see also https://github.com/lilients/ojs/wiki/File-versioning-in-OJS). 

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_saveAsNew.png )

Old versions are displayed in a dropdown. They can not be edited again. 

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_dropdown.png )

## Versioned metadata
The following metadata can be changed at a new version: prefix, title, subtitle, abstract, contributors.
TODO: date_published, cover image 
Extended submission metadata will not be considered.

# Display of versions at the frontend

Only the current version is linked at the toc of the issue. Old versions of the article are displayed at the article page.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_versionHistory.png )

Old article versions display the article with the according metadata of this version. At the top of the page there is a hint with a link to the current version.

![versioning](https://raw.githubusercontent.com/lilients/img/master/versioning_oldArticle.png )

## URL structure
The (not yet final) url structure looks like this:
* current version: .../article/view/[articleId]
* old versions: .../article/version/[articleId]/[version]
