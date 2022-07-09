<h2>CurrencyPart</h2>
<p>A CurrencyPart is a part that when touched will give the player that touched it a certain amount of a specific currency.</p>
<p>Any part with the correct attributes can be a CurrencyPart. The attributes are
<l>
<li>Cooldown: A boolean that should be set to false, it is used internally by the plugin</li>
<li>CooldownTime: A number that is the time in seconds that the CurrencyPart should be on cooldown before it can give the currency again</li>
<li>CurrencyName: A string that is the name of the currency that the CurrencyPart gives</li>
<li>Value: A number that is the amount of the currency that the CurrencyPart should give</li>
</l><br>
<p>The easiest way to create a CurrencyPart is to click the button in  the window. The button will create a part that already has all the correct attributes set at their default values ready to be filled in. However, any part that has all of these attributes can function as a CurrencyPart (But only if it inherits from BasePart). A CurrencyPart does not necessarily have to be created through the button</p>