Through this explanation we assume that you have `using WHMCS_API;` on the begining of the file<br />
And the `API()` class initialized as `_api`<br />
If needed check the [Getting Started](https://github.com/hitmanpt/whmcs-api/wiki/Getting-Started#basic-usage) page

### Contents
* [Function Overview](#function-overview)
* [Function Details](#function-details)
* [Full Example](#full-example)

***

## Function Overview

Prototype: `public GetInvoice.GetInvoice GetInvoice(int InvoiceID)`

**Input**:
* InvoiceID: The ID of the invoice to retrieve (required)

**Output**: GetInvoice Model

***

## Function Details

To call it just use `GetInvoice.GetInvoice i = _api.GetInvoice(1);`

The GetTransactions model is inside it's own namespace ([more info](https://github.com/hitmanpt/whmcs-api/wiki/Models-and-Enums#models))

View all details about [[GetInvoice Model]]

https://developers.whmcs.com/api-reference/getinvoice/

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
       GetInvoice.GetInvoice i = _api.GetInvoice(1);  
       Console.WriteLine("UserID: {0} Invoice total: {1}", i.UserID, i.Total);
    }
  }
}
```