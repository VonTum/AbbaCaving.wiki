## Setting up your first game
Create a game by using the command `/abba create <gameName>`
This will create a new game at the location where you stand. 

### Configuring
`/abba config <gameName> ...` will allow you to configure different aspects of the game such as:
* Timer
* PlayerCap
* Spawnpoint

### Allow players to join
`/abba <open|close> [gameName]`
These commands can be used to control players joining the game.

Players can now join the game using `/abba join [gameName]`.

### Starting the game
`/abba start [gameName]`
If any of the players in the game are currently carrying [contraband](config#contraband) then the game will not start and you will receive a message telling you which players are carrying contraband. 

### Cleanup
If the option [RemoveFinished](config#RemoveFinished) is enabled, then you can skip this step, otherwise, remove it by executing `/abba remove <gameName>`. 