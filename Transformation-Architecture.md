## What is a Transformation?
In this context, a **transformation** refers to the process of taking output from the KBPlus application as XML and transforming it into various other machine readable formats. The XML would typically be a list of journal titles. In most cases, the 'other' formats to which we are transforming are likely to be proprietary formats that are readable by various types of resolver.

## Specification
Broadly, the requirements were:
* The transformation should be triggered by the user from within the web interface of the KB Plus Application.
* The user should be able to choose on their profile page which of the available transformations they want appear in their 'export' menu
* The transformation itself should occur outside of the KBPlus Application
* It should be easy to add new transformations
* OS will provide specifications for the actual formats needed by the resolvers

## Architecture

When the user selects an export from the menu, this triggers the KBPlus Application to create an XML version of the data that are on the user's current page. The user does not see this XML. Instead, the XML is sent via and HTTP POST to an external script. This script takes two parameters:
* **xml** The XML itself
* **path** The name of the transformation

The name of the transformation must match an XSLT stylesheet that is available to the script on its local filesystem.

The script is an extremely simple CGI script that passes on the work of the transformation to the libxslt C libraries.

The script returns the transformed text to the client, which in this case is the KBPlus app, which then delivers it back to the user. 

The script can reside on any web server that will run CGI Perl and has the XML::LibXSLT CPAN module correctly installed. However, as the XML can be several megabytes, I'd recommend that the web server is on the same subnet as the the KBPlus App. This will prevent lag in the HTTP transfer.

One advantage of this simple approach is that the transformation script does not need to concern itself with user permissions. The decision to give the user the XML needed for the transformation is in the hands of the KBPlus Application. 