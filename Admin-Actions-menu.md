#Manage Affiliation Requests
Access a screen where requests from users to become affiliated with institutions can be granted or denied

#System Settings
Access a screen where system wide settings can be changed. There is currently only one system wide setting which is:

##AutoApproveMemberships
When a user logs into KB+ for the first time if possible KB+ will detect the most likely ‘home’ institution for the user based on their login.

The ‘AutoApproveMemberships’ option is intended can be set to ‘true’ or ‘false’. The behaviour is:

* If set to ‘true’, where KB+ successfully detects a ‘home’ institution for the user based on the login it will automatically create and approve an affiliation to this institution for the user.
* If set to ‘false’, KB+ will not create and approve affiliation to an institution for a new user.

N.B. The ‘AutoApproveMemberships’ setting does not affect any manually created affiliation requests create by the user explicitly requesting affiliation via the Profile page.

#Manage Organisations
Access a searchable list of all organisations in KB+. By clicking an organisation name in the list the administrator can edit some aspects of the organisations information - specifically they can change the ‘Org Type’ (to set if an organisation is a consortium) and to add Organisation Identifiers (e.g. the JUSP ID

#Start ES Index Update
The ElasticSearch Index (which is used for the Package, Title and sitewide ‘Spotlight’ searches) is automatically updated with changes from the KB+ database every 10 minutes.

The ‘Start ES Index Update’ option triggers an update of the ElasticSearch Index with any changes from the KB+ database immediately, so can be used when a change needs to appear on the system immediately.

#Show Affiliations
Displays a list of all users on the system with the institutions they are affiliated to.
This is generally superceded by the ‘User Details’ option which shows a searchable list of users and allows you to click on a user name to see the affiliations for that user.

#All Notes
Does not currently work

#Run Data Cleaning (Nominal Platforms)
When packages are loaded into KB+ they are assigned a ‘Nominal Platform’ based on the most common platform for the TIPPs in the package.

The ‘Run Data Cleaning (Nominal Platforms)’ option re-calculates the nominal platforms for each package in KB+. This may be necessary if the TIPPs in the Package move platforms and it is necessary to re-calculate the Nominal Platform for the package.

#Run Data Cleaning (Title Augment)
The ‘Run Data Cleaning (Title Augment)’ option attempts to look up each KB+ Title on SUNCAT and add a SUNCAT Identifier to the KB+ Title. Where this is successful a ‘link to SUNCAT’ option can be added to any Issue Entitlement pages linked to the Title.

#Run Full ES Index Reset
This option drops the existing ElasticSearch index (which is used for the Package, Title and sitewide ‘Spotlight’ searches) and completely re-indexes KB+. This process is relatively quick (a few minutes) but while it is occurring searches which use the ElasticSearch index will be either empty or incomplete in terms of the results returned.

This option is a complete reset of the search index which should only be used where there are issues with the current ElasticSearch index (e.g. missing entries) which cannot be resolved through other means.

#User Details
This option shows a searchable list of all KB+ Users with their KB+ Username, KB+ Display Name, and the Institution they belong to based on information provided by their Shibboleth IdP.

N.B. The ‘Institution’ listed here is not a reflection of their Institutional Affiliations which can be viewed by clicking on their user name from this screen.

#Run Forum Sync
KB+ creates and posts messages to Forums on Zendesk. KB+ regularly checks that all the relevant forums exist on Zendesk so that messages can be posted to the correct forum.

The ‘Run Forum Sync’ option allows this check to be run manually. Generally this should not be required.

#Run JUSP Sync
KB+ downloads usage data from JUSP on a regular basis (the 2nd of each Month, as JUSP is only updated once a month).

The ‘Run JUSP Sync’ option allows this download to be run manually. This should not generally be necessary, and should be used with caution as running this job can affect the performance of KB+ generally and may impact on user experience if run during working hours.

N.B. this job does not match new titles or organisations between KB+ and JUSP, but only downloads usage data where this match has already been made.

#Manage Content Items
‘Content Items’ are pieces of text that display in various places throughout KB+. The ‘Manage Content Items’ option lists these texts and allows you to edit existing content items or add new content items.

#Send Pending Notifications
When changes are made to packages in KB+ ‘notifications’ are created describing the changes and posted to the KB+ Dashboard as ‘Announcements’ and also to Zendesk Forums.

Notifications are not sent immediately to avoid a series of small changes to the same package appearing as individual announcements, but are generally sent once a day (at 02:05 each day).

The ‘Send Pending Notifications’ option sends notifications for any changes that have been carried out which have not yet been sent to the KB+ Announcements and Zendesk Forums. It should not generally be necessary to do this.

N.B. This does not affect ‘To Do’ messages which appear immediately a change is made to a Package or Licence.

#Title Merge
This option allows two KB+ Titles to be merged. To do this you are asked to specify a Title ID to deprecate and the Title ID for the “Correct” title (the one you wish to keep).

In this process all TIPPs connected to the ‘Deprecated’ title are moved to the ‘Correct’ title, and the status of the ‘Deprecated’ title is changed to to ‘Deleted’

#User Merge
Where there is a change to authentication (e.g. an Institution changes it’s Shibboleth IdP) this can result in a new user account being created on KB+ for an existing user.

The ‘User Merge’ option allows you to specify a User to Keep and a User to Merge based on Display Name. In all cases the new user account should be selected as the ‘User to Keep’ and the old user account should be selected as the ‘User to Merge’.

All permissions and institutional affiliations will be copied from the old user account to the new user account.

#Start Global Data Sync
KB+ can be setup to obtain data about titles and packages from external sources, known as ‘Global Sources’. Any compatible external data source could be used, although in practice this currently means a GOKb instance.

The ‘Start Global Data Sync’ option will retrieve the latest data from any Global Sources that have been configured.

#Manage Global Sources
KB+ can be setup to obtain data about titles and packages from external sources, known as ‘Global Sources’. Any compatible external data source could be used, although in practice this currently means a GOKb instance.

The ‘Manage Global Sources’ option will display a screen where you can add and edit Global Sources.

#Bulk Export Organisations
This option exports a list of all the Organisations currently in KB+ in a comma separated value (csv) file with the following columns:

* org.name = Organisation name
* Sector = the sector to which the organisation belongs (currently the only sector used is ‘Higher Education’
* consortia = the consortia to which the organisation belongs. Only a single consortia is listed here although an organisation can belong to multiple consortia, so this information should be treated as incomplete
* id.jusplogin = the JUSP Login ID for an institution (this is used by JUSP to identify institutions using JUSP)
* id.JC = the Jisc Collections identifier for an institution
* id.Ringold = the Ringold identifier for an institution
* id.UKAMF = the UK Access Management Federation identifier for an institution
* iprange = the IP range for an institution

#Bulk Load Organisations
This option allows you to import a list of new organisations from a comma separated value (csv) file. This is the only supported mechanism for creating new organisations in KB+ (with the exception of organisations that are created automatically through Package import).

The format for the csv file is described on the Bulk Load Organisations page accessed through this option. Currently the column headings supported are:

* name = Organisation name
* sector = the sector to which the organisation belongs (currently the only sector used is ‘Higher Education’
* org.consortium = a consortia to which the organisation belongs - should be an existing KB+ Organisation
* id.jusplogin = the JUSP Login ID for an institution (this is used by JUSP to identify institutions using JUSP)
* id.JC = the Jisc Collections identifier for an institution
* id.Ringold = the Ringold identifier for an institution
* id.UKAMF = the UK Access Management Federation identifier for an institution
* iprange = the IP range for an institution

#Statistics
Provides summary statistics for the use of KB+. For each institution using KB+ it lists:

* Affiliated Users = number of users who are affiliated with the institution in KB+
* Total Subscriptions = total number of subscriptions (including deleted subscriptions) related to the institution
* Current Subscriptions = number of subscriptions (excluding deleted subscriptions) related to the institution (n.b. this is ‘current’ as in ‘not deleted’ rather than a date-based calculation)
* Total Licenses = total number of licences (including deleted licences) related to the institution
* Current Licenses = number of licences (excluding deleted licences) related to the institution (n.b. this is ‘current’ as in ‘not deleted’ rather than a date-based calculation)

Where any of these figures are ‘zero’ the relevant cell in the statistics table is left blank.

#Upload Report Definitions
The Reports in KB+ accessed via the Data Managers->Reports menu are created using software called ‘Jasper Reports’. New reports can be added to the system by using the free ‘Jaspersoft Studio’  software (http://community.jaspersoft.com/project/jaspersoft-studio). For further details see documentation on [Jasper Reports](https://github.com/k-int/KBPlus/wiki/Jasper-Reports).

#Trigger Housekeeping
This option ran two reports and emailed the results to a nominated user. Both reports have been DEPRECATED in favour of reports accessed via the Data Manager->Reports menu option.

#Initiate Core Migration
This option is to convert the original KB+ ‘Core’ title information to the new Core mechanism implemented in KB+ 4.5 (May 2015).