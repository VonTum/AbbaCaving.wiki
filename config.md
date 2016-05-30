# Config

## Contraband
Adding items to this list will disallow players from joining a game with these. 

Example:

    Contraband:
    - GOLDEN_APPLE(0)
    - POTION
    - type: NETHER_STAR
      display: 
        Name: "Star of 2OP4U"

Simple items can be denoted using the internal material name, followed by an optional damage between brackets. 
For more complex items such as the nether star in the example, the long-hand item structure has to be used.

This list also automatically includes all entries from the ItemValues list. 

## ItemValues
This list denotes the value of each item collected. 

In terms of structure it is very similar to the `Contraband` list. 
For the short-hand notation, an equals sign is added with the value after it. 
For the long-hand notation, an extra `value` tag must be added. 

Example: 

    ItemValues:
    - IRON_ORE=1
    - GOLDEN_APPLE(1)=10
    - type: DIAMOND_SWORD
      value: 3

## Other values
* `Duration`: sets the length of a game in seconds
* `PlayerCap`: sets the maximum amount of players per game. Use -1 to allow unlimited. 
* `ScanContraband`: Enables Contraband Scanning.