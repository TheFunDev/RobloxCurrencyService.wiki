<h5>Welcome to a quick tutorial on using Currency Service</h5>
<p>The first thing to do is to open the window. This can be done by opening the PLUGINS tab in Roblox Studio and clicking the "Open Window" button. This will open the window which has everything you need to get started with using Currency Service.</p>
<p>There are a few different things that show up in the window.</p> 
<p>The first one is Datastores; when this is on, data is automatically saved and the data is automatically retrieved whenever a player joins.</p> 
<p>The second one is Leaderstats; when this is on, the leaderboard/player list in the top right will show the amount each player has of each currency.<br>
<span style = "Font-size: 60%">Please Note: If Datastores is turned off or none of the players on the server have save data for a currency leaderstats will not show up until a player gains any amount of that currency</span></p>
<p>The next one is Auto Save Interval. This is the interval (in seconds) between each auto save of currency data for all the players on a server. The recommended interval is 30 seconds</p>
<p>Below that is the "Import Module" button. Click on it to import a folder into ServerScriptService. The folder contains a few scripts to run Currency Service in your game and a module. The scripts use the module to manage currencies and such. You can also you the module's functions and events for scripting.</p>
<p>The next two elements are buttons to create currency parts and currency labels, to learn more about them check out their documentation<br> <a href = "CurrencyPart">Currency Part</a> <br> <a href = "CurrencyLabel">Currency Label</a></p>
<p>To use this plugin for scripting simply require the module script that should be in the "CurrencyPlugin" folder in ServerStorage. It has functions and events for scripting using the plugin</p>
<code><pre>--Use functions like this
local serverStorage = game:GetService("ServerStorage")
local currencyService = require(serverStorage:WaitForChild("CurrencyPlugin"):WaitForChild("CurrencyService"))
local currencyName = "Coin"
local userId = 00000000
local aPlayersAccount = currencyService.CheckAccount(currencyNamer, userId)</pre></code>
<p>This is the end of the tutorial; you are now ready to start using Currency Service for your own currencies.</p>