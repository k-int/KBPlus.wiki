In order to allow devs to quickly and easily edit objects within the KBPlus system, the following custom tags are supported

# To edit simple scalar properties

    <g:xEditable owner="${domain_class_object}" field="field_name"/>

or (Deprecated)

    <g:inPlaceEdit domain="${fully.qualified.domain.class.name}" 
                   pk="${instance.id}" 
                   field="propertyFromClassToSet" 
                   id="aHtmlId">${instance.propertyFromClassToSet}</g:inPlaceEdit>

# To edit refdata (rdv tables) properties with attached icons, the following special case taglib is available:

    <g:xEditableRefData owner="${object}" field="propname" config='refdata_search_config_in_ajax_controller'/>

Example:

    <g:xEditableRefData owner="${license}" field="isPublic" config='YN'/>

# To edit refdata values (Many to one) (Proposed)

    <g:xEditableManyToOne owner="${domain_class_object}" 
                          field="field_name" 
                          refdataConfig="<<See AJAX controller>>"
                          renderTemplate=""/>