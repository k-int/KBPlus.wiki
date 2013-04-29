In order to allow devs to quickly and easily edit objects within the KBPlus system, the following custom tags are supported

# For live editing database values
## To edit simple scalar properties

    <g:xEditable owner="${domain_class_object}" field="field_name"/>

Optionally, type="date" as an attribute for date pickers
Additional optional properties
* dataController - Allows the dev to select a different controller to resolve the query
* dataAction - Allows the dev to select a different controller action to resolve the query

## To edit refdata (rdv tables) properties with attached icons, the following special case taglib is available:

    <g:xEditableRefData owner="${object}" field="propname" config='refdata_search_config_in_ajax_controller'/>

Example:

    <g:xEditableRefData owner="${license}" field="isPublic" config='YN'/>

## To edit refdata values (Many to one) (Proposed)

    <g:xEditableManyToOne owner="${domain_class_object}" 
                          field="field_name" 
                          refdataConfig="<<See AJAX controller>>"
    />

# For local hidden values

Sometimes you need a click to edit to store a reference to a database object, or just a value that you can use later as a part of a traditional form submission. For example, date click to edits on  the batch edit section of subscription details. These tags are for setting form elements with values and database references.

## Hidden form input controls referencing objects in the DB:

Firstly, for example, in the packageDetails/show.gsp page. At the bottom of the page is a form allowing the user to create anew TIPP by specifying a title and a platform (Package is implied by the page being viewed). This page uses the simpleReferenceTypedown to allow the user to select a title and store an OID referencing that title in a hidden input field that is subsequently submitted:

    <g:simpleReferenceTypedown class="input-xxlarge" name="title" baseClass="com.k_int.kbplus.TitleInstance"/> 

## Hidden controls with refdata values

    <g:simpleHiddenRefdata name="hidden_field_name" refdataCategory="ConfigName"/>

