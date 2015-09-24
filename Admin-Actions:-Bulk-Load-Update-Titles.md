This option allows you to add new, or update existing, journal titles in KB+ using a comma separated value (csv) file.

Each line in the csv represents a single journal title. The columns supported in the csv file are:

* title.id [Optional. The existing KB+ ID for the title]
* title.title [Optional. The journal title]
* title.id.namespace [Can be repeated. Replace 'namespace' with the identifier type]

The outcome of loading a file will depend on the contents of the file:

* If a title can be uniquely matched using any/all of the identifiers then any missing identifiers will be added
* If multiple identifiers match different titles no update will be made
* If the identifiers do not match any existing titles, and the file includes a 'title.title' column, a new journal title record is created.

N.B. The 'namespace' used in the column headings must be exactly the same as the namespace already used in the system for identifiers to match successfully. This is case-sensitive.

An example header for the csv file would be:
```
"title.id","title.title","title.id.Ingenta",'title.id.ISSN','title.id.eISSN','title.id.jusp','title.id.zdb'
```

For example to add 'zdb' IDs to existing journals in the system the upload might look like:
```
title.id.ISSN,title.id.zdb
1672-9145,21752564
1755-0637,24188347
```
OR
```
title.title,title.id.eISSN,title.id.zdb
Acta Biochimica et Biophysica Sinica,1745-7270,21752564
Adaptation,1755-0645,24188347
```

Either of these would work. However in the first case if a line failed to match an existing title it would be ignored. In the second case (because of the 'title.title' column) if the line failed to match an existing title it would be added as a new title.

There is currently no error reporting from this file upload. Once a file has been uploaded the only way of checking for success to to check the relevant titles to see if they have been created/updated. If checking for new titles via the 'All Titles' search, it may take 10 minutes for the titles to appear in this search.