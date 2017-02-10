Through this explanation we assume that you have `using WHMCS_API;` on the begining of the file<br />
And the `API()` class initialized as `_api`<br />
If needed check the [Getting Started](https://github.com/hitmanpt/whmcs-api/wiki/Getting-Started#basic-usage) page

### Contents
* [Function Overview](#function-overview)
* [Function Details](#function-details)
* [Full Example](#full-example)

***

## Function Overview

Prototype: ` public GetClientsDomains.GetClientsDomains GetClientsDomains(int LimitStart = 0, int LimitNumber = 25, int ClientID = -1, int DomainID = -1, string Domain = "")`

**Input**:
* LimitStart: The offset for the returned log data (optional [default: 0])
* LimitNumber: The number of records to return (optional [default: 25])
* ClientID: The client id to obtain the details for (optional)
* DomainID: The specific domain id to obtain the details for (optional)
* Domain: The specific domain to obtain the details for (optional [default: false])

**Output**: `GetClientsDomains` Model

***

## Function Details

To call it just use `GetClientsDomains.GetClientsDomains clientDomains = _api.GetClientsDomains(DomainID: 1);`

This way we are searching for the domain with the corresponding ID (not passing any arguments will retrieve all the domains in the WHMCS platform)

The GetClientsDomains model is inside it's own namespace ([more info](https://github.com/hitmanpt/whmcs-api/wiki/Models-and-Enums#models))

View all details about [[GetClientsDomains Model]]

WHMCS API Reference: https://developers.whmcs.com/api-reference/getclientsdomains/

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
       
       GetClientsDomains.GetClientsDomains clientDomains = _api.GetClientsDomains(DomainID: 1);
       Console.WriteLine("The Domain: {0} Registered in {1} expires at {2}",
           clientDomains.Domains.Domain.FristOrDefault().DomainName,
           clientDomains.Domains.Domain.FristOrDefault().RegistryDate,
           clientDomains.Domains.Domain.FristOrDefault().ExpiricyDate);
    }
  }
}
```