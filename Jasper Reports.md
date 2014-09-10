Every report parameter that should be taken into account when parsing a jrxml, should have the 'Is for Prompting' attribute checked. Parameters without this attribute are ignored.

###Adding a report description message
Every report should have a parameter called 'report_description'. This should contain the text that describes the purpose/use of this report. Report description text is visible when a report is selected in the Reports screen, and it is displayed above the table with report parameters.

### Adding a date selector
For parameters that require a date input, the parameter name should contain 'date'(e.g 'start_date') and also have a class of 'java.sql.Date'. This allows the JasperReportsController to parse dates correctly. 

### Creating Select2 searchbox
Parameters that need a select2 search box, for providing an ID number, need to contain 'search' string in the parameter name. Also, the parameter class should be the class that select2 will be searching for. For example, to create add a parameter that will be rendered as a select2 search box for picking a Package ID, we need to name the parameter like 'search_pkg_id' and also set the parameter class to 'com.k_int.kbplus.Package'.

### Create a select box
To create a select box, the parameter name must contain the word 'select' at the beginning. Next, a '&' symbol must be placed before each option for the select box. For example 'select&OptionA&OptionB'. In case there are several select boxes are required, text can be inserted before the first '&' to create unique names. For example 'searchboxA&OptionA&OptionB'.