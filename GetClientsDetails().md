Through this explanation we assume that you have `using WHMCS_API;` on the begining of the file<br />
And the `API()` class initialized as `_api`<br />
If needed check the [Getting Started](https://github.com/hitmanpt/whmcs-api/wiki/Getting-Started#basic-usage) page

### Contents
* [Function Overview](#function-overview)
* [Function Details](#function-details)
* [Full Example](#full-example)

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

## Function Details

To call it just use `GetClientsDetails.GetClientsDetails clientDetails = _api.GetClientsDetails(1, Stats: true);`

The GetClientDetails model is inside it's own namespace ([more info](https://github.com/hitmanpt/whmcs-api/wiki/Models-and-Enums#models))

The result will be stored in clientInfo variable with the result of the call (it should allways be success) with all the info of the client

View all details about [[GetClientsDetails Model]]

WHMCS API Reference: https://developers.whmcs.com/api-reference/getclientsdetails/

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=A3JFH2WA6U9YU)

***

## Full example
```
using WHMCS_API;

namespace YourApp
{
  class YourClass
  {
    public void YourFunction()
    {
       API _api = new API("username", "password", "accesskey", "url");
       try
       {
          GetClientsDetails.GetClientsDetails clientInfo = _api.ClientsDetails(1);
          Console.WriteLine("Firstname: {0} Email: {1}", clientInfo.Firstname, clientInfo.Email);
       }
       catch (Exception ex)
          Console.WriteLine("API Error: {0}", ex.InnerException.Message);
    }
  }
}
```