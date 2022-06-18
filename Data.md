

This page goes over all the data elements included in the application, limited to global scopes; including classes, variables and constants.


The following constants are secret variables primarily for use on **Replit**. They correspond with the admin login and are used to make accessing the API often and easier process. When utilized, entering the username and password act as a substitute for the developer id and authentication key.

```js
const username = process.env['usrname']; // Admin username.
const password = process.env['pswd']; // Admin password.
const s_devId = process.env['devID'] // Admin DevId.
const s_authKey = process.env['key'] // Admin Authentication Key.
```
 
The following constants are ANSI colors, used to output colored text on the console output.

```js
const orange = "\x1b[33m%s\x1b[0m";
const green = "\x1b[32m%s\x1b[0m";
const blue = "\x1b[34m%s\x1b[0m";
const red = "\x1b[31m%s\x1b[0m";
const purple = "\n\x1b[35m%s\x1b[0m";
const cyan = "\n\x1b[36m%s\x1b[0m"
```

The base link for all of the API endpoints.

```js
const smiteAPI = "https://api.smitegame.com/smiteapi.svc/";
```

The current platform.<br>
**Note**: Does not currently have any notable use.

```js
var platform = "PC";
```

Variables used to store developer credentials and the session ID.

```js 
var devId = null; 
var authKey = null;
var sID = null;
```