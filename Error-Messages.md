

While using the application, the following error messages may occur:

`ERROR: Invalid option selected.`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when invalid input was entered on a menu, specifically one with a set of pre-selected options.<br>

`ERROR: Player profile set to private.`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when player privacy flag is set.<br>

`ERROR: Invalid information (God Name / Player Name / Match ID).`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when provided credentials do not return data from API.

`ERROR: Unable to fetch information.`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when the application is unable to retrieve information from the link created for the API for any reason.<br>

`ERROR: Unable to create file.`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when the application is unable to save a local file with the retrieved API data. May be caused by an invalid save path.<br>

`ERROR: Method does not exists. Please contact the developer.`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when a switch statement containing all method names defaults to none.<br>

`ERROR: Invalid credential names.`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when updating login credentials and providing credentials that cannot be saved to save_data.json.<br>

`ERROR: Unable to update save data.`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when the API is unable to reach save_data.json.<br>

`ERROR: API unresponsive.`<br>
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when API does not respond on login. This usually happens because of issues with the API and _not_ credentials errors.

```
ERROR: Unable to access API properly.
ERROR: <message>.
Please report this bug to the developer.
```
&nbsp;&nbsp;&nbsp;&nbsp;Occurs when there is an unexpected error caught during a method call.

