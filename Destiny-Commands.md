## Destiny Commands
These commands interface with the Destiny 2 API.
- `~power  <class_name:optional> <steam_name: optional> <platform: optional>` Returns a report on the guardian requested showing their highest power item in each slot.  
- `~level <class_name:optional> <steam_name: optional> <platform: optional>` Returns the same report as `~power` plus recommendations on how to level up.  
- `~optimize <class_name:optional>` Returns top 5 armor combinations with highest tiers of stats based on user input.  
- `~cleanse <class_name:optional> <n:optional>` Returns n (default 15) items with lowest adjusted stats based on user input of stat prioritization and power cap.
- `~authenticate` Used to authenticate with the bot.  It will send you a link in a DM to sign into Bungie.net.
<br/><br/>

Class_name options: Hunter/Warlock/Titan/"", non-case sensitive, if "" is specified the bot will prompt for the desired category<br/>
steam_name: name used on the platform, will be steam unless platform is specified. Steam_name (or platform name if you specify a different platform) is needed if you have not authenticated with the bot.<br/>
Platform options: 1 - xbox, 2 - PSN: 2, 3 - Steam<br/>
Optional arguments cannot be skipped to include a later optional argument<br/>
