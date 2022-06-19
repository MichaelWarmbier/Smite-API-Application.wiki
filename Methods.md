

Below is a list of all the API methods that can be accessed via this application, their descriptions and any special considerations. You can view examples of these methods and what they specifically return in the './ExampleOutput' folder.

---

`getPlayer()`: Returns all basic information about a specific player.<br>
**Note**: Returns a null data set if player profile is set to private. In lieu of this, the program will return an error messaging stating such instead to avoid user troubleshooting.<br>
**Menu Option Equivalent**: 'Get Player Data'.<br>

`getHirezServerStatus()`: Returns the status of every edition of Smite. Including the PC, PS4, Xbox, Switch and PC Play Test Server.<br>
**Menu Option Equivalent**: 'Get Server Status'.<br>

`getDataUsed()`: Returns the statistics of the developer accessing the API. Allows user to observe how close they are to reaching the timely limits of the API. Returns the session key for comparison.<br>
**Menu Option Equivalent**: 'Get Data Used'.<br>

`getPatchInfo()`: Returns the current patch.<br>
**Menu Option Equivalent**: 'Get Patch Info'.<br>

`getMOTD()`: Returns information about the twenty most recent 'Mode/Matches of The Day'.<br>
**Menu Option Equivalent**: 'Get MOTD Data'.<br>

`getFriends()`: Returns all information about a specific players friends _and_ blocked users. Seems to return an empty strings for names of players who have since been permanently banned.<br>
**Note**: Like with `getPlayer()`, will return an error message if the targeted player's profile is set to private.<br>
**Menu Option Equivalent**: 'Get Friend/Blocked Data'.<br>

`getGodSkins()`: Returns all information on skins for a specific in-game character.<br>
**Menu Option Equivalent**: 'Get God Skin Data'.<br>

`getMatchHistory()`: Returns information and 'high level' statistics from a players most recent fifty matches.<br>
**Note**: Like with `getPlayer()`, will return an error message if the targeted player's profile is set to private.<br>
**Menu Option Equivalent**: 'Get Player Match History'.<br>

`getMatchDetails()`: Returns information and 'high level' statistics for a specific match provided the match id.<br>
**Note**: This method is _very slow_, and will take up to ten seconds to actually return information, even if the match id is incorrect. The link potentially provided may also be this slow.<br>
**Menu Option Equivalent**: 'Get Match Details'.<br>

`getGodLeaderBoard()`: Returns the top hundred players of a specific god in one of the ranked game modes (selected by the user) and their stats with that god.<br>
**Game Mode Choices**: Ranked Conquest, Ranked Joust, Ranked Duel.<br>
**Menu Option Equivalent**: 'Get God Leaderboard Data'.<br>

