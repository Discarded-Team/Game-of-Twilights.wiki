# Free thoughts
### Minor ideas and unnecessary notes that may come at any time from everywhere

* The purpose of the `master` branch is to keep the main actual and stable code version while the actual development proceeds on secondary branches (e.g. `develop` or `feature` tree). However, at the stage of the early development when the application does not have all parts existing and working properly, the `master` branch could also be an indicator of coding activity.

* Let us suppose that there is a `Player` object and a `Faction` object, and this player controls this faction. And let us think about a `System` tile or, to be more precise, a `Planet` in that system as an object that can have an owner (so the `Planet` object has an attribute named `owner`). At some point, the player performs the invasion, lands his units, and takes control over tha planet.  
    Who is the planet owner now?

    The `Faction` object.  
    It would not be a good idea to set the `Player` as the `Planet` owner directly by a set of reasons:
    1. From the point of game environment, that is not a player who took over that planet but the faction he just plays for. The low level game environment even does not care about which player controls this faction (and what the "player" actually is).
    2. The `Player` object just plays the role of intermediary between real and game worlds. It can interact with GUI or network interface and send commands to the lower level, but it always communicates with the core game components on behalf of its `Faction`.
    3. Although it is not provided by current rules, there is a chance of appearing some kind of neutral factions that do not belong to any player but would be able to own planets along with standard factions.