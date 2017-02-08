Through this explanation we assume that you have `using WHMCS_API;` on the begining of the file<br />
And the `API()` class initialized as `_api`<br />
If needed check the [Getting Started](https://github.com/hitmanpt/whmcs-api/wiki/Getting-Started#basic-usage) page

Jump to the [full example](https://github.com/hitmanpt/whmcs-api/wiki/GetClientsDetails()#full-example)


***

## Function Overview

Prototype: `public GetClientsDetails.GetClientsDetails GetClientDetails(int ClientID = -1, string ClientEmail = "", bool Stats = false)`

**Input**:
* ClientID: Filter Details for a specific Client ID (optional)
* ClientEmail: Filter Details for a specific Client Email (optional)
* Stats: Gets stats for the specified user (optional [default: false])

_**Input Note: ClientID or ClientEmail required**_

**Output**: GetClientsDetails Model with API Call Result, Client details `.Client` and Client Stats `.Stats`

**Exception**: "An API Error has Ocurred" witch contains an inner exception with further explanation of the error

***