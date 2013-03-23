In order to allow devs to quickly and easily edit objects within the KBPlus system, the following custom tags are supported

# To edit simple scalar properties

    <g:xEditable owner="${domain_class_object}" field="field_name"/>

or

    <g:inPlaceEdit domain="${fully.qualified.domain.class.name}" 
                   pk="${instance.id}" 
                   field="propertyFromClassToSet" 
                   id="aHtmlId">${instance.propertyFromClassToSet}</g:inPlaceEdit>

