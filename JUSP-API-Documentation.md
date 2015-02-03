# JUSP API Documentation

##### Contents
[jusp - titleInfo](#titleInfo)

[jusp - titleInstitutionProvider](#titleInstitutionProvider)

[jusp - changeIsCoreStatus](#changeIsCoreStatus)

[jusp - titleInstProvCoreStatus](#titleInstProvCoreStatus)

[jusp - addCoreAssertionDates](#addCoreAssertionDates)

[jusp - coreTitles](#coreTitles)


<a name="titleInfo"/>
##jusp/titleInfo

_Description_:
* Returns an OrgTitleInstance object, which holds references to an Org and a TitleInstance, with a boolean isCore attribute set to true or false. If no entry exists for given jusp_ti and jusp_inst, a new will be created with isCore:false, and returned.

_Parameters_:
* jusp_ti: jusp title identifier 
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

    <g:form name="kb_core_form" action="changeIsCoreStatus" contoller = "${controller}">
    	<input type='hidden' name='orgtiID' value="${orgtitle?.id}"/>
    	<input type='hidden' name='jusp_ti' value="${params.jusp_ti}"/>
    	<input type='hidden' name='jusp_inst' value="${params.jusp_inst}"/>
    	<g:if test="${orgtitle}">
        <span id="kb_core_status" >Core Status: <g:select id="kb_core_select" name="core" from="${['Yes','No']}"  value="${orgtitle?.isCore == true ? 'Yes' : 'No'}"/> </span>
        <input type="submit" name="kb_core_submit" value="Change status"/>
        </g:if>
        <g:else>
        	<span id="kb_core_error"> Jusp Identifiers ${wrongIDs} don't match KB+ records.</span>
        </g:else>
    </g:form>

<a name="titleInstitutionProvider"/>
## jusp/titleInstitutionProvider

_Description_:
* Given a jusp title identifier, a jusp institution identifier and optionally a jusp provider id, it returns a list maps of TitleInstitutionProvider json objects as keys, with a list of core dates as values.

_Parameters_:
* jusp_ti: jusp title identifier
* jusp_inst: jusp institution identifier
* (optional)jusp_prov: jusp content provider id
* format: response format, json/html

_Example_:

`jusp/TitleInstitutionProvider?jusp_ti=5430&jusp_inst=abd&format=json `

_Returns_:

**JSON**

    {
      "data": {
        "com.k_int.kbplus.TitleInstitutionProvider : 2": [{
          "class": "com.k_int.kbplus.CoreAssertion",
          "id": 2,
          "endDate": "2013-12-31T23:59:59Z",
          "startDate": "2013-01-01T00:00:00Z",
          "tiinp": {
            "class": "com.k_int.kbplus.TitleInstitutionProvider",
            "id": 2
          }
        }]
      },
      "status": "ok",
      "count": 1
    }

**HTML**

    <table id="kb_tip_table">
        <thead>
          <tr>
            <td>TIP ID</td>
            <td>Core Date ID</td>
            <td>Start Date</td>
            <td>End Date</td>
          </tr>
        </thead>
        <tbody>
          <g:each in="${listOfTip}" var="tipmap">
          	<g:each in="${tipmap.value}" var="coreDate">
            <tr>
              <td>${coreDate.tiinp.id}</td>
              <td>${coreDate.id}</td>
              <td><g:formatDate format="yyyy-MM-dd" date="${coreDate.startDate}"/></td>
              <td><g:formatDate format="yyyy-MM-dd" date="${coreDate.endDate}"/></td>
            </tr>
            </g:each>
          </g:each>
        </tbody>
      </table>

<a name="changeIsCoreStatus"/>
## jusp/changeIsCoreStatus

 **This function is used by titleInfo html form, and shouldn't be accessed directly**

_Description:_

This function is used by the 'kb_core_form' returned by [jusp/titleInfo](#titleInfo). It will change the current OrgTitleInstance isCore status,to the selected value.


_Parameters:_
* orgtiID: The OrgTitleInstance id that will be edited
* core: The new isCore value. If 'Yes' will be set to `true`, `false` otherwise

_Returns:_

Redirects to titleInfo page. If changed the updated isCore value should be visible.


<a name="titleInstProvCoreStatus"/>
## jusp/titleInstProvCoreStatus

_Description:_

Given the details for a TitleInstitutionProvider entry, it will evaluate CoreStatus for a given lookupDate, or today if none provided, and return `true` or `false`. The evaluation looks for the lookup date to be in range of one of the CoreAssertion dates of the given TIP.

_Parameters:_

* jusp_ti: Jusp title identifier
* jusp_inst: Jusp institution identifier
* (optional)jusp_prov: Jusp content provider
* (optional) lookupDate: The date to use for CoreStatus evaluation.Expected in `yyyy-MM-dd` format


_Example:_

`jusp/titleInstProvCoreStatus?jusp_ti=5430&jusp_inst=abd&lookupDate=2014-10-15`

_Returns:_

    {
      "data": false,
      "status": "ok"
    }

_Errors:_

Will return `status:ERROR` when something is wrong, and also an error message.

    {
       "data": "Please provide all the required parameters, jusp_ti, jusp_inst.",
       "status": "error"
    }

<a name="coreTitles"/>
## jusp/coreTitles

_Description:_

Return all available jusp title identifiers, for the given institution and the given core date range.

_Parameters:_

* jusp_inst: Jusp institution identifier
* core_start: The earliest core start date for results
* core_end: The latest core end date for results

_Example:_

`/jusp/coreTitles?jusp_inst=abd&core_start=2013-2-1&core_end=2013-6-1`

_Returns:_

    {
      "data": ["5424", "5430"],
      "status": "ok",
      "count": 2
    }

<a name="addCoreAssertionDates"/>
## jusp/addCoreAssertionDates

_Description:_

Given the details for a TitleInstitutionProvider, a `core_start` and optionally a `core_end` date, it will try to either extend current CoreAssertion dates if possible, else it will create a new one to represent this range. If no `core_end` date is provided, the CoreAssertion date will be null. Dates need to be in `yyyy-MM-dd` format.

_Parameters:_

* jusp_ti: Jusp title identifier
* jusp_inst: Jusp institution identifier
* (optional) jusp_prov: Jusp content provider
* core_start: The start date for the CoreAssertion
* (optional) core_end: The end date for CoreAssertion.

_Example:_

`jusp/addCoreAssertionDates?jusp_ti=5430&jusp_inst=abd&core_start=1991-1-1&core_end=1992-2-2`

_Returns:_

    {
      "coreStatus": true,
      "status": "OK"
    }

_Errors:_

Will return `status:ERROR` when something is wrong, and also an error message.

    {
       "error": "Please provide all the required parameters, jusp_ti, jusp_inst, core_start, core_end.",
       "status": "ERROR"
    }
