
This page is for developers and those interested in the back-end of the application to get a more detailed explanation of how everything is intended to work.

##### Something To Note

Internally (within the API) the following identifiers may be translated into more well understood terms:<br>
`League` may be interpreted as **rank**.<br>
`Queue` may be interpreted as **game mode**.<br>

## Data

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

## Primary Wrapper

There is only one wrapper that can handle all the methods intended to be passed. The structure is as follows (heavily simplified):

```js

async function retrieveAPIData(methodName, selection, queue, targetName) {

    // initialize variables

    createSignature()
    displayCall()

    switch (methodName)
      // handle unique cases where ids are required

    determineLinkFormat();
    fetchData();

    handleData();

}

```

## Utility Functions

These functions are used throughout the program to retrieve specific and important information:

`createSession()`: Creates session for app runtime using login credentials. Only intended to be used once.<br>
`getTimeStamp()`: returns the current time in yyyyMMddhhmmss format.<br>

## Readability Methods

```js
createSignature(methodName);
```
**Description**: Creates `methodName` specific signature and returns it.<br>
**Parameters**: methodName:String(_any_)<br>
**Returns**: String<br>
**Handled Errors**: None<br>


```js
displayCall(methodName);
```
**Description**: Logs the current method name for user in console.<br>
**Parameters**: methodName:String(_any_)<br>
**Returns**: Void<br>
**Handled Errors**: None<br>


```js
createLink(methodName, args);
```
**Description**: Creates links given methodName and a set of arguments.<br>
**Parameters**: methodName:String(_any_), args:Any[](_any_)<br>
**Returns**: String<br>
**Handled Errors**: None<br>

```js
fetchData(link);
```
**Description**: Utilizes link to fetch and retrieve data from Smite API.<br>
**Parameters**: link:String(_any_)<br>
**Returns**: object<br>
**Handled Errors**: `Player profile set to private.`, `Invalid information (God Name / Player Name / Match ID)`, `Unable to fetch inforamation.`<br>

```js
handleData(data, selection, link, methodName, specifics);
```
**Description**: Determines what to do with data after it is retrieve from the API.<br>
**Parameters**: data:object(_any_), selection:int(1, 2, 3), methodName:String(_any_), specifics:String(_any_)<br>
**Returns**: Void<br>
**Handled Errors**: `Unable to create file`<br>

```js
determineLinkFormat(methodName, targetName, signature, queue);
```
**Description**: Determines what arguments should be passed to createLink() based on provided methodName.<br>
**Parameters**: methodName:String(_any_), targetName:String(_any_), signature:String(_any_), queue:int(_any_)<br>
**Returns**: String<br>
**Handled Errors**: `Method does not exist. Please contact the developer`<br>

```js
retrieveGodID(godName);
```
**Description**: Recursively calls wrapper to retrieve God data and sift for a specific Gods ID.<br>
**Parameters**: godName:String(_any_)<br>
**Returns**: int<br>
**Handled Errors**: None<br>

```js
retrieveGodID(playerName);
```
**Description**: Recursively calls wrapper to retrieve specific player data and return their ID.<br>
**Parameters**: playerName:String(_any_)<br>
**Returns**: int<br>
**Handled Errors**: None<br>

## Main Function

The entry and potential exit point to the application. Loops until user manually exists and prompts the user before finally passing responses as parameters in the primary wrapper. Functions as follows (heavily simplified):

```js

main() {
  // initialize variables
  displayLaunchInformation();
  do {
    promptLogin();
    checkOwnership();
    verifyLogin();A
  while (!validInput);
  
  displayLoginInformation();

  do {
    pingServer();
    promptMainMenu();
    swutch(main_menu_input) {
       primaryPrompt();
    }
    // store first_menu_input 

    secondaryPrompt()
    // store second_menu_input

    if (input_warrants_third_input)
    tertiaryPrompt();
    // store third_menu_input

    if (input_warrants_fourth_input)
      quaternaryPrompt();
      // store fourth_menu_input
    
    if (input_warrants_fifth_input)
      quinaryPrompt();
      // store fifth_menu_input

    handleInputAndCall();
  } while (true)
}

```