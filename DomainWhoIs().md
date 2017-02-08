Through this explanation we assume that you have `using WHMCS_API;` on the begining of the file<br />
And the `API()` class initialized as `_api`<br />
If needed check the [Getting Started](https://github.com/hitmanpt/whmcs-api/wiki/Getting-Started#basic-usage) page

### Contents
* [Function Overview](#function-overview)
* [Function Details](#function-details)
* [Full Example](#full-example)

***

## Function Overview

**Prototype**: `public DomainWhoIs DomainWhoIs(string Domain)`

**Input**:
* Domain: The domain to be checked (required)

**Output**: DomainWhoIs model witch contains the API Call Result, Status (available or unavailable) and WhoIs

**Exception**: "An API Error has Ocurred" witch contains an inner exception with further explanation of the error

***

## Function Details

To call it just use `DomainWhoIs dwhi = _api.DomainWhoIs("example.com");`

The DomainWhoIs model does not have it's own namespace!

The result will be stored in dwhi variable with the result of the call (it should allways be success) the domain status and whois

The status `dwhi.Status` it's the registration status: available or unavailable

The whois `dwhi.WhoIs` is only returned if the domain is unavailable. The whois may or may not be an json string (when I tested it wasn't therefore there is no model built for it.

View all details about [[DomainWhoIs Model]]

WHMCS API Reference: https://developers.whmcs.com/api-reference/domainwhois/

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=A3JFH2WA6U9YU)

***

### Full example

```
using WHMCS_API;

namespace YourApp
{
  class YourClass
  {
    public void YourFunction()
    {
       API _api = new API("username", "password", "accesskey", "url");
       DomainWhoIs dwhi = _api.DomainWhoIs("example.com");
       Console.WriteLine("Domain Status: {0}", dwhi.Status);
    }
  }
}
```