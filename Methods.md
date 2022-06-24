

Below is a list of all the API methods that can be accessed via this application, their descriptions and any special considerations. You can view examples of these methods and what they specifically return in the './ExampleOutput' folder.

**NOTE**: At the moment, player privacy notifications are being re-implemented and will NOT appear.<br>

---

### Player Methods

`getPlayer()`: Returns all basic information about a specific player.<br>
**Note**: Returns a null data set if player profile is set to private. In lieu of this, the program will return an error messaging stating such instead to avoid user troubleshooting.<br>
**Menu Option Equivalent**: 'Get Player Data'.<br>

`getFriends()`: Returns all information about a specific players friends _and_ blocked users. Seems to return an empty strings for names of players who have since been permanently banned.<br>
**Note**: Like with `getPlayer()`, will return an error message if the targeted player's profile is set to private.<br>
**Menu Option Equivalent**: 'Get Friend/Blocked Data'.<br>

`getMatchHistory()`: Returns information and 'high level' statistics from a players most recent fifty matches.<br>
**Note**: Like with `getPlayer()`, will return an error message if the targeted player's profile is set to private.<br>
**Menu Option Equivalent**: 'Get Player Match History'.<br>

`getPlayerStatus()`: Returns the status of a player.<br>
**Menu Option Equivalent**: 'Get Player Status'.<br>
**Note**: Outputs status as a string, does not return file or link.<br>

`getGodRanks()`: Returns the rank of each God for a specific player.<br>
**Menu Option Equivalent**: 'Get God Ranks'.<br>
**Note**: Like with `getPlayer()`, will return an error message if the targeted player's profile is set to private.<br>

`getPlayerAchievements()`: Returns statistical accolades of a specific player.<br>
**Menu Option Equivalent**: 'Get Player Achievements'.<br>

`getQueueStats()`: Returns statistics by God for a specific game mode.<br>
**Menu Option Equivalent**: 'Get Player Game Mode Stats'<br>

### God and Item Methods

`getInfo('gods')`: Returns information for all Gods in the game.<br>
**Menu Option Equivalent**: 'Get God Data'.<br>

`getInfo('items')`: Returns information for all items in the game.<br>
**Menu Option Equivalent**: 'Get Item Data'.<br>

`getGodSkins()`: Returns all information on skins for a specific in-game character.<br>
**Menu Option Equivalent**: 'Get God Skin Data'.<br>

`getGodLeaderBoard()`: Returns the top hundred players of a specific god in one of the ranked game modes (selected by the user) and their stats with that god.<br>
**Game Mode Choices**: Ranked Conquest, Ranked Joust, Ranked Duel.<br>
**Menu Option Equivalent**: 'Get God Leaderboard Data'.<br>

`getGodRecommendedItems()`: Returns the items recommended to a player for a specific God.<br>
**Menu Option Equivalent**: 'Get God Recommended Items'.<br>

### Match Methods

`getMOTD()`: Returns information about the twenty most recent 'Mode/Matches of The Day'.<br>
**Menu Option Equivalent**: 'Get MOTD Data'.<br>

`getMatchDetails()`: Returns information and 'high level' statistics for a specific match provided the match id.<br>
**Note**: This method is _very slow_, and will take up to ten seconds to actually return information, even if the match id is incorrect. The link potentially provided may also be this slow.<br>
**Menu Option Equivalent**: 'Get Match Details'.<br>

`getTopMatches()`: Returns current fifty most watched matches.<br>
**Menu Option Equivalent**: 'Get Recent Top Matches'<br>

### Other Methods

`getHirezServerStatus()`: Returns the status of every edition of Smite. Including the PC, PS4, Xbox, Switch and PC Play Test Server.<br>
**Menu Option Equivalent**: 'Get Server Status'.<br>

`getPatchInfo()`: Returns the current patch.<br>
**Menu Option Equivalent**: 'Get Patch Info'.<br>

`getDataUsed()`: Returns the statistics of the developer accessing the API. Allows user to observe how close they are to reaching the timely limits of the API. Returns the session key for comparison.<br>
**Menu Option Equivalent**: 'Get Data Used'.<br>

