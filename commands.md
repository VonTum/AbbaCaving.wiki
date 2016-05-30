## Commands
Arguments in `[]` are optional.  
Arguments in `<>` are required.  
Arguments in *cursive* can be any string.  

## Player Commands
### Join/Leave
/abba join [*game*]  
/abba leave

Joins/Leaves a game. 

### Info
/abba info [*game*]

Displays info about a game.

### List
/abba list

Lists the current games.

## Admin Commands
### Create
/abba create <*game*>

Create a new game, with the spawn set at the current location. 

### Remove
/abba remove <*game*> [force]

Removes a game. Must be confirmed using `/abba confirm`. 
To skip the confirmation, simply add `force`

### Open/Close
/abba open [*game*]  
/abba close [*game*]

Opens/Closes a game. 

### Config
/abba config <*game*> ...

Configures a game

Options: 
* /abba config <*game*> timer <int>  
Sets timer for the match. 
* /abba config <*game*> playerCap <int>  
Sets playercap

### Reload
/abba reload

Reloads plugin