This option allows you to upload an ISSN to ISSN-L mapping file. The ISSN to ISSN-L mapping file can be downloaded from the [ISSN Registry](http://www.issn.org/services/online-services/access-to-issn-l-table/). You will need to register to download the file. The download from the ISSN Registry contains two files, the one used for this upload is the "ISSN to ISSN-L" file, and *not* the "ISSN-L to ISSN" file.

Each upload will replace the previously uploaded ISSN to ISSN-L mapping completely.

The file should be a tab separated file with the following columns:

* ISSN
* ISSN-L

The first column can contain an ISSN (of any type - pISSN or eISSN etc.) and the second column should contain the relevant ISSN-L for that ISSN. For example:

```
ISSN	ISSN-L
1548-5943	1548-5943
1548-5951	1548-5943
```

Once uploaded the mapping will be used to ensure that when new Packages are uploaded, titles in the package are more accurately matched to existing titles in KB+. In particular it should ensure that when a title is already in KB+ with an ISSN and an uploaded package only contains the eISSN (or vice versa) the title will still be correctly matched to the existing title.