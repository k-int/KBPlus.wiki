This option will permanently remove from the system all TIPPs which currently have a status of 'Deleted' on KB+ *unless the TIPP is linked to a current Issue Entitlement (IE)*. As well as removing the TIPPs, it will also remove any:

* IEs (Issue Entitlements) with a status of Deleted which are connected to the TIPPs

**This action cannot be reversed**, once the TIPPs and IEs are deleted from the system they cannot be restored.

TIPPs can be set to Deleted status by KB+ Data Managers:
* through the "Advanced" Package view. The property, which appears for each TIPP, is labelled 'Record Status' in this view
* from the TIPP details screen. The property is labelled simply 'Status' in this view

Where it is desired to permanently delete a TIPP that is linked to a current IE, this can only be achieved by:
* Deleting any linked IEs using the 'Delete' action from the Subscription Details screen (if the IE should be deleted)
* Transferring the IE to a different TIPP (if the IE should be linked to an alternative TIPP - e.g. where a duplicate TIPP was created in error, and one is to be deleted and the other maintained). This can be done using the [[IE Transfer|Admin Actions: IE Transfer]] option.

When the 'Expunge Deleted TIPPs' option is clicked, a message will appear indicating that this will only delete TIPPs with a status of Deleted which are not linked to current Issue Entitlements. The Admin user can click 'OK' to continue or 'Cancel' to cancel the Expunge Deleted TIPPs job.

If the Admin user clicks OK the work to permanently delete TIPPs will start in the background immediately. There is no further warning for the Admin user, and the Admin user can carry on with other tasks while the job runs.

The 'Expunge Deleted TIPPs' job can take some time (hours) to run to completion, especially if there are a large number of TIPPs to delete. After running the job, a suitable amount of time should be left before checking if the TIPPs have been successfully removed from the system. Until the job has run to completion, TIPPs will continue to show in KB+.