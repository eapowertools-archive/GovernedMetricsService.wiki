# Governed Metrics Service (GMS) REST API

The following endpoints are available for use with the Governed Metrics Service.  All endpoints are prefaced with masterlib.

To test and explore the API, you can use the free tool [Postman](https://www.getpostman.com/)

You can import a collection and environment from the folder where Governed Metrics Service is installed.

The default location is: %Program Files%\Qlik\Sense\EAPowerTools\GovernedMetricsService\postman

To learn more about Postman collections look [here](https://www.getpostman.com/docs/collections)

To learn more about Postman environment look [here](http://blog.getpostman.com/2014/02/20/using-variables-inside-postman-and-collection-runner/)

---

## GET /

Returns the hypercube definition for the data to be returned to the Governed Metrics Service for population in master libraries across apps.

### Response

* Status: 200

Returns the json definition of the hypercube used to populate master library items.

---

## GET /testpage

Navigates to the test page used for running the Governed Metrics Service in push button fashion.

### Response

* Status: 200

Rendered testpage.

---

## GET /getdocid

Returns the GUID ID for the metrics library app name designated in the `config.js` file.

### Response

* Status: 200

The guid for the metrics library app.

---

### POST /getdocid

Returns the guid for the application name supplied.

* Content-Type: application/json

### Body

```
{
    "appname":"Operations Monitor"
}
```
### Response

Returns the guid for the application name supplied.


---
##/add/all
> Calls the update/all method
>###POST
>>####Request
    https://senseHostname:gmsPort/masterlib/add/all
>>####Headers
    null
>>####Body
    null
>>####Response

---
##/update/all
> Updates applications with the ManagedMasterItems custom property applied with the master library dimensions and measures corresponding to applied values.
>###POST
>>####Request
    https://senseHostname:gmsPort/masterlib/update/all
>>####Headers
    null
>>####Body
    null
>>####Response

---
##/delete/fromapp
> Deletes all of the master library items applied by GMS for the supplied application name.
>###POST
>>####Request
    https://senseHostname:gmsPort/masterlib/delete/fromapp
>>####Headers
    Content-Type: application/json
>>####Body
    {
        "appname":"Operations Monitor"
    }
>>####Response

---
##/reload
> Triggers a refresh of the data contained in the Metrics Library Qlik application that stores dimension and measure metadata for use with the GMS.
>###POST
>>####Request
    https://senseHostname:gmsPort/masterlib/reload
>>####Headers
    null
>>####Body
    null
>>####Response

---
##/version
> Returns the Governed Metrics Service version.
>###GET
>>####Request
    https://senseHostname:gmsPort/masterlib/version
>>####Response
>> The example below shows version of Governed Metrics Service.
>>####
    "1.0.0"

---
##/getAllMDI
> An endpoint used by the Qlik Sense REST Connector to populate master library items from an app into the Metrics Library application.
>###GET
>>####Request
    https://senseHostname:gmsPort/masterlib/getAllMDI
>>####Response
>> The response is the definitions of dimensions and measures from apps with the MasterLibrarySource custom property applied.

---
##/notifyme
> Receives messages from the QRS api telling the Governed Metrics Service to process ownership changes on master library items applied by the service.
>###GET
>>####Request
    https://senseHostname:gmsPort/masterlib/notifyme
>>####Response
>> An array of objects matching the notification criteria set by the Governed Metrics Service prompting a call to the endpoint.

---
##/deletenotifyme
> Receives messages from the QRS api telling the Governed Metrics Service that delete operations in the repository have completed for the entities listed in body.
>###POST
>>####Request
    https://senseHostname:gmsPort/masterlib/deletenotifyme
>>####Response
>> An array of objects matching the notification criteria set by the Governed Metrics Service.

---
##/getapplist
> Retrieves a list of apps to populate a drop down box in the test page.  Used for finding master library item ids to incorporate into GMS.
>###GET
>>####Request
    https://senseHostname:gmsPort/masterlib/getapplist
>>####Response
>> JSON object with the id and name of each app in the Qlik Sense site GMS is installed.

---
##/getappobjects/:id
> Retrieves a list of dimensions and measures from the app selected in the drop down list of apps on the GMS test page.
>>####Request
    https://senseHostname:gmsPort/masterlib/getappobjects/appGuid
>>####Parameter
    id = the app guid representing the app in Qlik Sense repository.
>>####Response
>> JSON object with the ID, UID, description, type, and gms tag (where applied) for each dimension or measure.
