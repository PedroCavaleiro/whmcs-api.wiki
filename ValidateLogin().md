Through this explanation we assume that you have `using WHMCS_API;` on the begining of the file<br />
And the `API()` class initialized as `_api`<br />
If needed check the [Getting Started](https://github.com/hitmanpt/whmcs-api/wiki/Getting-Started#basic-usage) page

### Contents
* [Function Overview](#function-overview)
* [Function Details](#function-details)
* [Full Example](#full-example)

***

## Function Overview

**Prototype**: `public ValidateLogin.ValidateLogin ValidateLogin(string Email, string Password)`

**Input**:
* Email: The email of the user to validate (required)
* Password: The password of the user to validate **in plaintext** (required)

**Output**: `ValidateLogin` Model

**Exception**: "An API Error has Ocurred" witch contains an inner exception with further explanation of the error

***

## Function Details

To call it just use `ValidateLogin.ValidateLogin login = _api.ValidateLogin("useremail@example.com", "plaintextpassword");`

The GetClientDetails model is inside it's own namespace ([more info](https://github.com/hitmanpt/whmcs-api/wiki/Models-and-Enums#models))

You can store the UserID and PasswordHash in the Session `Session["uid"]` and ``Session["upw"]`

The status `dwhi.Status` it's the registration status: available or unavailable

The whois `dwhi.WhoIs` is only returned if the domain is unavailable. The whois may or may not be an json string (when I tested it wasn't therefore there is no model built for it.

View all details about [[ValidateLogin Model]]

WHMCS API Reference: https://developers.whmcs.com/api-reference/validatelogin/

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
       ValidateLogin.ValidateLogin login = _api.ValidateLogin("useremail@example.com", "plaintextpassword");
       //Let's keep the user logged in
       Session["uid"] = login.UserID;
       Session["upw"] = login.PasswordHash;
       Console.WriteLine("UserID: {0}", login.UserID);
    }
  }
}
```