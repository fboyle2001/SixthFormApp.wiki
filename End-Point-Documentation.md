# Creating Endpoints
## Security
### Validate the User
There a few essential thinks when creating new API endpoints. **You must ensure that the code is verifying that the sender can access the content it is requesting.** Not doing so is a major security issue for the app and must be avoided. However, this is easy to do by simply using the __default.php template as it will handle this checking for you. 

```php
include($_SERVER["DOCUMENT_ROOT"] . "/sixthserver/api/api_util.php");

  if(!validate(AccessLevel::student)) {
    $status = ReplyStatus::withData(403, "Unauthorised access is restricted");
    $reply = Reply::withStatus($status);
    die($reply->toJson());
  }
```

This will ensure that only user's with a minimum level of Student can access the content. 

Then, put any PHP code after this if statement to ensure that it is kept secure. If you are not opting to use functions (as they are not always necessary for the endpoints) to prevent any further execution of the code on the page use the `die(content)` function ([more information here](https://www.php.net/manual/en/function.die.php).

### Avoid GET requests
GET is simple to use but is less secure than using POST requests because the data to be sent is included in the URL. It also could cause issues when sending the data as POST data will certainly be encoded but URL GET data could be manipulated. GET should be used as a last resort. For example, it is used in the /view/file/ endpoint.

Handling POST data is made simple however on the server side by the api_util.php file. For example, if I was POSTing an id and a keyword to the server I would do it like so:

```php
include($_SERVER["DOCUMENT_ROOT"] . "/sixthserver/api/api_util.php");

//Validate the user
if(!validate(AccessLevel::student)) {
  $status = ReplyStatus::withData(403, "Unauthorised access is restricted");
  $reply = Reply::withStatus($status);
  die($reply->toJson());
}

$id = post("id");
$keyword = post("keyword")

if($id == null) {
  //handle this
  die(...); //prevents any further execution
}

if($keyword == null) {
  //handle this
  die(...); //prevents any further execution
}

// Can now use the $id and $keyword variables knowing that they have data
```

## Responses and JSON

# Existing Endpoints

End Point | Description | Authorisation Level | Parameters
----------|-------------|---------------------|------------
/accounts/login/ | Creates an API Key enabling access to the data | None | POST: username, password 
/accounts/details/ | Checks the time remaining and authorisation level of a user | Student | None 
/accounts/change/ | Change the current accounts password | Student | POST: password 
/fetch/links/list/ | Lists all exists from the database | Student | POST (optional): validOnly
/fetch/files/newsletters/latest/ | Gets the latest newsletter data | Student | None
/fetch/files/newsletters/list/ | Lists all the newsletter data | Student | POST (optional): validOnly
/fetch/files/notices/latest/ | Gets the latest notice data | Student | None
/fetch/files/notices/list/ | Lists all the notices data | Student | POST (optional): validOnly
/fetch/announcements/list/ | Lists all the announcements | Student | POST: limit, contains (optional)