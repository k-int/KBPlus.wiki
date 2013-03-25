In order to allow devs to quickly and easily edit objects within the KBPlus system, the following custom tags are supported

# To edit simple scalar properties

    <g:xEditable owner="${domain_class_object}" field="field_name"/>

or (Deprecated)

    <g:inPlaceEdit domain="${fully.qualified.domain.class.name}" 
                   pk="${instance.id}" 
                   field="propertyFromClassToSet" 
                   id="aHtmlId">${instance.propertyFromClassToSet}</g:inPlaceEdit>

# To edit refdata values (Many to one) (Proposed)

    <g:xEditableManyToOne owner="${domain_class_object}" 
                          field="field_name" 
                          refdataConfig="<<See AJAX controller>>"
                          renderTemplate=""/>