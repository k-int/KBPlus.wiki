This option allows an admin user to view, create and delete 'Custom Properties' which have been added to KB+. Currently (as of v5.0) Custom Properties are only used in relation to Licences, but they may be extended to other areas (e.g. Finance and Subscriptions) in the future.

The page lists all existing Custom Properties and how many Licences (and Subscriptions) they currently apply to. For example:

![Screenshot of Custom Properties screen](https://knowledgebaseplus.files.wordpress.com/2015/09/screen-shot-2015-09-24-at-10-41-57.png)

This display includes the following columns:

* Name - the property name
* Description - a textual description of the property (if one was entered when the property was created)
* Type - whether the property can have a text value (class java.lang.String), a numeric value (class java.lang.Integer) or is picked from a list (class com.k_int.kbplus.RefdataValue)
* Category - only where the 'Type' is 'class com.k_int.kbplus.RefdataValue' the category indicates what list of values is available for the property
* Number of License CPs - the number of licences where the custom property is being used
* Number of Sub CPs - the number of subscriptions where the custom property is being used (should always be zero currently as it is not currently possible to add a custom property to a subscription)
* Actions - enables you to Delete a property

To Delete a property you can click the 'Delete' option in the Action column. This will *permanently delete* the custom property and *all occurrences of the custom property in the system*. This action cannot be undone. A warning will appear before the Delete action is completed and at this point you will have the chance to Cancel the Delete or continue with the Delete by clicking 'OK'.

This screen also allows an admin user to add a new Custom Property. This option is at the top of the screen above the list of existing Custom Properties:

![Screenshot of Create new Custom Property](https://knowledgebaseplus.files.wordpress.com/2015/09/screen-shot-2015-09-24-at-10-50-54.png)

To create a new custom property, fill out the:

* Name - the name you want to use for the property
* Type - the type of property the options are:
  * Number - a whole number (integer) value
  * Text - a textual value
  * Refdata - a limited list of values
  * Decimal - a decimal number
* Refdata Category - only appears if you choose the 'Refdata' Type. Allows you to specify the list of values that are valid for the property. The most common ones are 'YN' (Yes/No) and 'YNO' (Yes/No/Other). Valid values will start to appear as you type into the box. To see the full list of valid value type '%' into the Refdata Category box
* Description - a description of the property

Once you have filled out the relevant details click 'Create Property' to create the new Custom Property.