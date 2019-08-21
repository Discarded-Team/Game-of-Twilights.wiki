# Developments: technical notes

## Backend architecture
* The architecture of the code implementing core game logic must be as clean as possible and flexible enough for extensions.
* The basic game rules are a good source of ideas for core game logic.
* We can consider rule exceptions, faction features and technologies as good examples of game logic extensions.
* The way must exist for any extension to be expressed in terms of the core game logic, and it cannot affect the core logic itself.

## Interaction of objects 
* The features of any game object are provided by itself. Rule exceptions are features of the exception source object, not the rule.
* Other objects should not be aware of the sources of effects impacting them unless that is stated by the effect conditions, and they should not exploit this information.
* The mechanism of signals and events is the fine way for interacting.