This option will permanently remove from the system all Titles (TIs) which currently have a status of 'Deleted' on KB+. As well as removing the Titles, it will also remove any:

* TIPPs linked to the Titles
* IEs (Issue Entitlements) which are connected to the Titles
* Any links between the Titles and Organisations (Organisations themselves will not be deleted)
* The list of edits linked to the Titles (a.k.a the 'Database Title History')
* Any 'Core status' information linked to the Titles
* Any usage information linked to the Titles (e.g. usage data obtained from JUSP)

**This action cannot be reversed**, once the titles, TIPPs and IEs are deleted from the system they cannot be restored.

Before selecting this option it is **highly recommended** that the list of Titles that are to be deleted is reviewed. This can be done by using the [['Titles' option on the 'Data Managers'|Data Managers menu: Titles]] menu where you can view all Titles a status of 'Deleted'. A Title receives status of 'Deleted' is it is 'Deprecated' as part of a [[Title Merge|Admin Actions: Title Merge]] action.

When the 'Expunge Deleted Titles' option is clicked, the work to permanently delete titles will start in the background immediately. There is no further warning for the Admin user, and the Admin user can carry on with other tasks while the job runs.

The 'Expunge Deleted Titles' job can take some time (hours) to run to completion, especially if there are a large number of titles to delete. After running the job, a suitable amount of time should be left before checking if the titles have been successfully removed from the system. Until the job has run to completion, Titles will continue to show in KB+.