# JUSP API Documentation

##### Contents
[jusp - titleInfo](#titleInfo)

[jusp - titleInstitutionProvider](#titleInstitutionProvider)

[jusp - changeIsCoreStatus](#changeIsCoreStatus)

<a name="titleInfo"/>
##jusp/titleInfo

_Description_:
* Returns an OrgTitleInstance object, which holds references to an Org and a TitleInstance, with a boolean isCore attribute set to true or false. If no entry exists for given jusp_ti and jusp_inst, a new will be created with isCore:false, and returned.

_Parameters_:
* jusp_ti: jusp title id 
* jusp_inst: jusp institution identifier
* format: response format, json/html

_Example_:

`jusp/titleInfo?jusp_ti=5430&jusp_inst=abd&format=json `

_Returns_:

**JSON**

      {
        "orgtitle": {
          "class": "com.k_int.kbplus.OrgTitleInstance",
          "id": 2,
          "isCore": false,
          "org": {
            "class": "Org",
            "id": 486
          },
          "title": {
            "class": "TitleInstance",
            "id": 4790
          }
        }
      }

**HTML**

        <form action="/demo/jusp/changeStatus" method="post" name="isCoreForm" id="isCoreForm" >
          <input type='hidden' name='orgtiID' value="2"/>
          <input type='hidden' name='jusp_ti' value="5430"/>
          <input type='hidden' name='jusp_org' value=""/>
          
            Core Status: <select name="core" id="core" >
        <option value="Yes" >Yes</option>
        <option value="No" selected="selected" >No</option>
        </select>
            <br></br><input type="submit" value="Change status"/>
            
        </form>


<a name="titleInstitutionProvider"/>
## jusp/titleInstitutionProvider

_Description_:
* Given a jusp title id, a jusp institution identifier and optionally a jusp provider id, it returns a list maps of TitleInstitutionProvider json objects as keys, with a list of core dates as values.

_Parameters_:
* jusp_ti: jusp title id 
* jusp_inst: jusp institution identifier
* (optional)jusp_prov: jusp content provider id
* format: response format, json/html

_Example_:

`jusp/TitleInstitutionProvider?jusp_ti=5430&jusp_inst=abd&format=json `

_Returns_:

**JSON**

        {
          "listOfTip": {
            "com.k_int.kbplus.TitleInstitutionProvider : 1": [{
              "class": "com.k_int.kbplus.CoreAssertion",
              "id": 1,
              "endDate": "2013-12-31T23:59:59Z",
              "startDate": "2013-01-01T00:00:00Z",
              "tiinp": {
                "class": "TitleInstitutionProvider",
                "id": 1
              }
            }]
          }
        }

**HTML**


<a name="changeIsCoreStatus"/>
## jusp/changeIsCoreStatus

 **This function is used by titleInfo html form, and shouldn't be accessed directly**

_Description:_

This function is used by the 'isCoreForm' returned by [jusp/titleInfo](#titleInfo). It will change the current OrgTitleInstance isCore status,to the selected value.


_Parameters:_
* orgtiID: The OrgTitleInstance id that will be changed
* core: The new isCore value. If 'Yes' will be set to `true`, `false` otherwise

_Returns:_

Redirects to titleInfo page. If changed the updated isCore value should be visible.
