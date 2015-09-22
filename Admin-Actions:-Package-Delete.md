This option allows you to delete Packages, as long as they are not connected to any live Subscriptions (i.e. Subscriptions that do not have the status of 'Deleted'). When a Package is deleted the following are also deleted:

* TIPPs within the Package
* IEs that are linked to TIPPs within the Package (because the Package can only be deleted if any linked Subscriptions already have a Deleted status, this will never delete IEs that are in use)

