This page describes the purpose of the endpoints and necessary data to be submitted.

End Point | Description | Authorisation Level | Parameters
----------|-------------|---------------------|------------
/accounts/login/ | Creates an API Key enabling access to the data | None | POST: username, password 
/accounts/details/ | Checks the time remaining and authorisation level of a user | Student | None 
/accounts/create/ | Creates a new account | Admin | POST: username, year, admin 
/accounts/change/ | Change the current accounts password | Student | POST: password 
/accounts/reset/ | Resets an accounts password to Passw0rd | Admin | POST: username
/accounts/delete/ | Deletes an account | Admin | POST: username OR POST: ID 
/fetch/links/list/ | Lists all exists from the database | Student | POST (optional): validOnly
/fetch/files/newsletters/latest/ | Gets the latest newsletter data | Student | None
/fetch/files/newsletters/list/ | Lists all the newsletter data | Student | POST (optional): validOnly
/fetch/files/notices/latest/ | Gets the latest notice data | Student | None
/fetch/files/notices/list/ | Lists all the notices data | Student | POST (optional): validOnly
/fetch/announcements/list/ | Lists all the announcements | Student | POST: limit, contains (optional)