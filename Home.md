Thank you for using SubSer. Use this API to develop a script that utilizes this module.

# Documentation

### type: function module.new (Time, Scope)
This function will create a Sub (otherwise known as a subscription). The parameter Time determines when the subcription will expire. It requires an int to work. The parameter "Scope" determines the name of the Sub. It requires a string to work.

### type: function module:Activate (Player, Scope)
This function will activate a subscription for a player. The parameter "Player" determines which player the subscription is being activated for. The parameter "Scope" is used to find the desired subscription.

### type: function module.ResetData (Player, Scope)
This function will completely wipe the data for a player for a specific subscription. The parameter "Player" determines which player will have their data wiped. The parameter "Scope" determines which subscription the player's data will be wiped from.

### type: function module:ManualCheck (Player, Scope)
This function will check if the player's subscription is still active. The parameter "Player" will determine what Player will be checked. The parameter "Scope" determines which subscription the script is checking for.

### type: function module:AutoCheck (Toggle, Scope, Player, Callback)
This function will automatically check every few frames if the desired player's subscription is active. The parameter "Toggle" determines if the auto check is disabled or enabled. The parameter "Scope" determines which subscription the script will check for. The parameter "Player" determines which player the script will automatically check. The parameter "Callback" is the path to a function. This function will fire once the subscription is no longer active.
