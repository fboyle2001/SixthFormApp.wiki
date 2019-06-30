In order to query the API the client must first be logged in. Look at the 'The Login Process' first. To make use of the query functionality, it is important that certain files are included:

```javascript
<script src="jquery-3.2.1.min.js"></script>
<script src="js.cookie.js"></script>
<script src="query.js"></script>
```

It is essential that they are included in this order as the dependencies depend on each other. These will be automatically included with the __template.html file.

The main function to make use of is `query(url, postData, callback, fatal)` this will allow you to query the API easily.

Parameter | Description | Example
----------|-------------|--------
url | This is the API endpoint to query | "/accounts/create/" (refer to End Point Documentation)
postData | The POST data to send to the endpoint | {"username": "NewAccount", "admin": true, "year": 12}
callback | A function called when the query completes | (see below)
fatal | A function called if the query fails | (see below)

A worked example of this is below:

```javascript
// Wait until the page has loaded to be sure that the cookies exist
$(document).ready(function () {
        // Query the announcements listing with a limit of 10 announcements
	query("/fetch/announcements/list/", {"limit": 10}, function(data) {
                // On success, run the loadAnnouncements function with the returned data
		loadAnnouncements(data);
	}, function(data) {
                // On failure, alert the user and log the error to the console
                console.log(data);
		alert("Unable to retrieve announcements.");
	})
});

// This function will run when the announcements are loaded
function loadAnnouncements(data) {
        // Loop over each element and display it to the user
        $.each(data["content"]["records"], function(index, item){
		$("#announcements").append('<div><h1>' + item["Title"] + '</h1><p>' + item["Content"] + '</p></div>');
	});
}
```
