The 'Show Affiliations' option on the Admin Actions menu displays a list of all users on the system with the institutions they are affiliated to, or have requested an affiliation (a.k.a. membership) to.

This is generally superceded by the [[User Details|Admin Actions: User Details]] option which shows a searchable list of users and allows you to click on a user name to see the affiliations for that user.

![Illustration of Show Affiliations screen](https://knowledgebaseplus.files.wordpress.com/2015/06/screen-shot-2015-06-22-at-16-47-18.png)

The users are listed in the order their accounts were created on KB+. The 'Username' column shows:

* The users 'Display Name'
* The users Login ID as set by their Shibboleth IdP

The "Affiliations" column shows the institutions to which the user is affiliated (or has made an affiliation request for). The information for each affiliation is show on a single line such as:

"JISC_Collections:1:INST_ADM"

This line contains the following information

* The KB+ 'Shortcode' - an internal code for the organisation in KB+ (in the example above this is 'JISC_Collections')
* A numeric code indicating the status of the affiliation request (in the example above '1'). Valid values and their meanings are:
  * 0=Pending
  * 1=Approved
  * 2=Rejected
  * 3=Auto Approved
* The type of role/affiliation (in the example above 'INST_ADM'). The values here can include information released by the users Shibboleth IdP, so there is not a limited list of values. However the ones that have specific functions in the KB+ context are:
  * INST_USER = Read-only user
  * INST_ADMIN = Editor user