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
$keyword = post("keyword");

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
Communicating between the server and client requires a standardised protocol that they both can understand. And to allow them to communicate you need to use a data-interchange format. This is not a programming language but rather a way of talking between computers. It's a pre-agreed format for sending the data. This project makes use of JSON (Java Script Object Notation).

A great website to experiment with JSON is [this online editor](https://jsoneditoronline.org/).

For further information check out the [official website](https://www.json.org/) or this [W3Schools tutorial](https://www.w3schools.com/js/js_json_intro.asp) for JavaScript. Whilst it is called JavaScript Object Notation it is actually independent of the programming language and almost all programming languages have parsers and serialisers for it (this includes PHP which we will make use of).

The server will send responses to the client in JSON and the client will then deserialise this into an object that can be used just like any other JavaScript object.

### Our Protocol
The protocol we decided on is a very simple one:

```json
{
  "status": {
    "code": 200,
    "description": "Success"
  },
  "content": {
    
  }
}
```

The status block lets you know if the request was a success or not. Check out [the status code page for descriptions of each](https://github.com/fboyle2001/SixthFormApp/wiki/HTTP-Status-Codes) they are just standard HTTP status codes.

The content block is where you return any data you wish. It is simply a key-value mapping of any data you want to send to the client. Try to ensure you only send the data that is needed in order to reduce data usage.

### Sending JSON Responses from the Server
To make it simple to send responses, we made 2 classes to handle this. These are automatically included with the __default.php template. The ReplyStatus class represents the status block from above and the Reply class handles everything else.

An example of its use in an object-orientated approach is like so:
```php
$reply = new Reply();

if(!validate(AccessLevel::student)) {
  $status = ReplyStatus::withData(403, "Unauthorised access is restricted");
  // 403 is the code for Forbidden
  $reply->setStatus($status);
  // Set the status
  die($reply->toJson());
  // Convert to JSON, display it and prevent any further execution
}

$id = post("id");

if($id == null) {
  $status = ReplyStatus::withData(400, "Bad request, missing id");
  // 400 is the HTTP status code for Bad Request
  $reply->setStatus($status);
  die($reply->toJson());
}

// ... some more code ... (assume variables $found and $results exist here)

$reply->setStatus(ReplyStatus::withData(200, "Success"));
// Use the static constructor instead to create a ReplyStatus instance
$reply->setValue("found", $found);
$reply->setValue("results", $results);
// Set values in the content section

die($reply->toJson());
// Display and end
```

The Reply.php and ReplyStatus.php files have some documentation in them to help you understand their methods.

### Using JSON Responses with the Client
The query.js file will automatically handle converting the JSON into an actual JavaScript object for you to use. More information about this can be found on [the query page](https://github.com/fboyle2001/SixthFormApp/wiki/Using-query.js).

To parse JSON in JavaScript it is as simple as:

```javascript
var jsonResponse = '{"content": {"first": 1, "second": true, "third": "Hello World!"}}';
var jsonResponseObject = JSON.parse(jsonResponse);
console.log(jsonResponseObject["content"]["first"]);
console.log(jsonResponseObject["content"]["second"]);
console.log(jsonResponseObject["content"]["third"]);
```

This will produce an output of:

```javascript
1
true
Hello World!
```

A good place to start for any further information is [at W3Schools](https://www.w3schools.com/js/js_json_parse.asp).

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