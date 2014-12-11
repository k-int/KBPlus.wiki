# JUSP API Documentation

[jusp - titleInfo](#jusp/titleInfo)
[jusp - titleInstitutionProvider](#jusp/titleInstitutionProvider)



##jusp/titleInfo

Description:
* Returns an OrgTitleInstance object, which holds references to an Org and a TitleInstance, with a boolean isCore attribute set to true or false. If no entry exists for given jusp_ti and jusp_inst, a new will be created with isCore:false, and returned.

params:
* jusp_ti: jusp title id 
* jusp_inst: jusp institution identifier
* format: response format, json/html

example:
http://localhost:8080/demo/jusp/titleInfo?jusp_ti=5430&jusp_inst=abd&format=json 

returns:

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


## jusp/titleInstitutionProvider
