# App
The app is what is downloaded by people from the app stores.

To add a new page to the app, copy and paste the __template.html in the www directory (paste it in the www directory). 

Change the name of this to be a meaningful name to help others know what the page is about. Aim to keep the name concise but descriptive. 

This template contains the default code for each page in the app. 

## Helpful Links
### Content Security Policy: 
Purpose of a CSP: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP 

Cordova Whitelist Plugin: https://cordova.apache.org/docs/en/latest/reference/cordova-plugin-whitelist/

### jQuery:
The Basics: http://jqfundamentals.com/chapter/jquery-basics

Another tutorial: https://www.w3schools.com/jquery/

Official Documentation: https://api.jquery.com/

### js.cookie.js:
The Open Source Repository: https://github.com/js-cookie/js-cookie

Official Documentation + Tutorial: https://github.com/js-cookie/js-cookie/blob/master/README.md (really all you need for this)

### PhoneGap and Cordova:
PhoneGap is a framework to make cross-platform apps by using HTML, JS and CSS instead of native languages. Cordova is the engine that PhoneGap is built on, they are virtually the same thing at this time. PhoneGap simply provides a way to build the code so that you can put it on the app store easily.

PhoneGap Website: https://phonegap.com/

PhoneGap Build Website: https://build.phonegap.com/

PhoneGap Installation Guide: https://phonegap.com/getstarted/

PhoneGap Documentation: http://docs.phonegap.com/

Cordova Website: https://cordova.apache.org/

Cordova Documentation: https://cordova.apache.org/docs/en/latest/

### settings_loader.js
This is a custom JavaScript file that we wrote. It's purpose is to load the user's settings such as their theme (includes injecting the CSS, handling dark mode, icons, images and the status bar), scalability, username remembering and the user's push notification ID. It is unlikely you will need to change much in here as it is designed to handle changes to CSS on its own. It is partially documented in the code.

### query.js
This is an essential JavaScript file that allows the project to function. Since we have essential created a website here but it is being served by the client rather than the server we need some way to contact the server's database, download content and do anything associated with the server. This file handles this. More information about using this can be found [on the query.js wiki page](https://github.com/fboyle2001/SixthFormApp/wiki/Using-query.js).

# Admin Website
This is used by the teachers to allow them to post new stuff to the app. It can be accessed [from here](https://mcasixthfrom.000webhostapp.com/sixthadmin/accounts/login.php) (we are aware of the typo!)

Your student logins will not work for this website because your account is required to be an admin account. To read more about this go to the (add wiki link to the admin page stuff)

To help the user experience, we have a directory for each page. The code for the page is then put in the index.php file inside this directory. This means that when you navigate to the directory, you do not have to specify a file to access instead the user is simply served the index.php. (Note: This only works with index.html, index.htm, index.php files etc.)

To add a new page, navigate to the /resources/php/ folder inside the sixthadmin directory. Copy and paste the file named '__default.php' into the directory that you want the new page to be served from. You will need to adjust the line that says `require("../shared.php");` as this is a relative link. The shared.php file is located at the base of the sixthadmin directory. For example, consider the page located in /announcements/groups/edit/index.php the require shared line in here is `require("../../../shared.php");` because it is 3 directories above the base directory. 

For information about accessing the database, please [view the Database wiki page.](https://github.com/fboyle2001/SixthFormApp/wiki/Database-Design)

# Server API Endpoint
Before adding new endpoints, it is important to look at the [End Point Documentation ](https://github.com/fboyle2001/SixthFormApp/wiki/End-Point-Documentation) page to understand the flow of application.

To add a new endpoint, create a directory and copy and paste the __default.php which is located in the base of the sixthserver directory in here. Rename it to index.php (this follows the same idea from the admin page).

Make sure to remove the line that says `die("403");` at the top. This is intended to prevent users from accessing this page when it is on the live server. (e.g. [try clicking here](https://mcasixthfrom.000webhostapp.com/sixthserver/api/_default.php))