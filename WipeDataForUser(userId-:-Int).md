<p>Wipes all the data stored for the player with the specified userId on the server and by extension the stored data because the next time data is stored data for this player will all show up as nil. Right before the actual data is wiped the wipingData event fires.</p>
<p>This is automatically called whenever a player leaves the server.</p>
<dl>
<h3>Parameters</h3>
<dt>userId : Int</dt> <dd>The userId of the player who's data should be wiped</dd>
</dl>