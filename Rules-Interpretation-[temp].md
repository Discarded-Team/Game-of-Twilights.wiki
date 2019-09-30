# General
The purpose of this document is to re-tell the core game rules in terms of how it’s likely to look for the game’s core logic. The aims are: a) to prepare clearer base to design the core game mechanics realization; b) to have clearer view of how numerous ‘card mechanics’  should be introduced into the core ones.

# Key Terms
Units divide into 3 types:
-	Ships (7 kinds in total)
-	Ground forces (Infantry)
-	Structures (PDS and Space Docks)

Reserves limit the number of command tokens and each unit kind available excluding fighters and infantry (they are unlimited). 
Each system consist of space and can contain one or more planets. Each planet can be controlled by a player and has its planet card, which is owned by a controlled player.

# Setup

The number of participating players is determined. This number alters some game concepts, and the number determines once for the whole game and never changes anymore, even if some players became eliminated, so there are fewer players remain.  
One player is randomly chosen to be the speaker. Each player has their ‘seat’, determining their place in the ‘circle’. This position never changes and is used for acting order, when no initiative values are in play.  
Then’ players choose or are randomly dealt their factions.    
Each player has diverse components that they possess, such as:  
*	Faction sheet, including faction abilities, units list and setup instructions.
*	Component reserve, limiting some of player’s components, such as order tokens and most of the unit types. All the ‘countable’ units (all but infantry and fighters) can be either in player’s reserve, or on the board.
*	Cards of different types: technologies, action cards, promissory notes, secret objective cards and so on. As the game passes, players can also possess some agenda cards. 
 
The game board is set according the template. Instead, players may choose to form it by themselves, or to launch a gameboard-generating algorithm. The board consists of system tiles which are ‘cells’ of in-game space. Each system consists of a space area and can contain one or more planets and different anomalies. System’s space area and each of its planets are independent ‘locations’ with different kinds of objects able to locate in. Players’ command tokens can locate in the systems’ space areas; planets can be controlled by players.  
 Each player, on their turn, is dealt two secret objective cards; player chooses one, another is returned to the deck, and the deck is shuffled.  
Then, players choose to use 10- or 14-point victory track.

# Strategic Phase
Each player chooses one strategic card from the list of available. Right to choose the card passes clockwise, starting with the speaker. Then, if the number of players is 3 or 4, they repeat choosing cards once again.

# Action Phase
Active player is given a choice:
* Tactical action
* Strategic action (if the strategic card is not exhausted yet)
* Component actions (a menu of all component actions available to the player)
* Pass (only appears if all the player’s strategic cards are exhausted)

#### *Rules Reference: Timing*
If several players want to apply their abilities, sharing the same timing window…
- in the Action phase they apply them in the initiative order, starting with the active player
- in the Strategic and Agenda phases they apply them in the clockwise order, starting with the speaker

A player who passed is skipped in the order of turns; his turns do not appear since he passed. However, he still can use other players’ strategic card abilities, play action cards and so on. The last opportunity to negotiate transactions (as an active player) or to apply effects “at the start of your turn” is the turn when player decides to pass.

IMPORTANT: If a component action is denied, it does not spend the player’s action. Generally, any effect that is denied does not spend nor resources nor timing window that it was meant to.

# Status Phase
A player can score one public and one secret objective. Objectives which requirements are met are highlighted and can be selected (no more than 1 of each category). Objectives requiring to spend some resources are always available; however, player who selects them sees a menu for spending resources. If a player can’t or don’t want to pay (he presses ‘Cancel’ button), he gets back and can choose another objective until he either scores one or chooses to skip the step.  
Public objectives are revealed consecutively, one in a turn.  
All command tokens from the board return back to players’ reserves. Each player gets 1 action card. Each player gets 2 command tokens. Then, he has option to redistribute command tokens on his sheet.  
All exhausted cards ready. All damaged units repair. All strategic cards return to the common area.

# Tactical action
To choose this option, a player should have at least one command token in his tactical reserve.
Ships can only be moved from systems that have not been already activated by the player (more generally, do not contain this player’s command tokens). Movement is legitimate if the ship:
*	Ends its movement in the active system
*	Does not exceed its maximal speed
*	Do not pass through systems, containing movement ban sources of any kind (such as, for example, presence of another player’s ships)

If a ship with unused capacity passes a system, locating fighters or ground forces, the player will be offered to load them onboard. If he agrees, he will see a loading menu.   
• It’s possible to pick those units up even in the active system – for example, to lift ground forces from planets into the space area.  
• Units onboard cannot disembark while passing a system. Units marked to upload in one system are treated fixated for other systems’ loading menus, until their loading is cancelled.  
>As ground forces can only be dropped through the Invasion, not Movement step, it’s easier to say, that no units can be dropped through the Movement step; they can be only uploaded into carriers.  

IMPORTANT: transported units remain assigned to their carrier until it reaches the active system; thus, they are connected for purposes of all effects, applying on passage (such as Gravity Rift, for example). However, as soon as the carrier reaches its destination, they are not connected anymore, they just co-exist in the system’s space area. This means, that these units can survive, if their carrier is shot by a space cannon, and they can even be assigned these hits instead of the carrier.  
Nevertheless, space cannon applies at the end of Movement step, before any combat begins, so, given that it destroys a carrier, ground forces and fighters in the space area also can be destroyed, if they exceed total capacity in the active system.  
•All ships move simultaneously; the player must announce al his ships moves before any of them moves.

Players are offered to apply their ‘space cannons’.  
An order of applying is described in Rules Reference TIMING: Players are given right to use their ‘space cannons’ in initiative order, starting with the active player.

•In all combats of his turn active player is the attacker. A player, participating in a combat on another player’s turn is the defender. These players are opponents to each other.  
Space combat is mandatory. Anti-fighter barrage is optional, once a combat, at the beginning of the 1st combat round. Each combat round, before combat rolls step, players have opportunity to announce retreat by  all or some of their forces.  
(!) Requirement to move ground forces into the space area in order to take them away during retreat is **cancelled**: retreat is a movement, and, as any movement do, it allows to pick fighters and ground forces freely.

Invasion is optional.  
Bombardment occurs optionally, 1 time at the beginning of invasion step. If system contains several planets, player must choose what ships target each of them.   
Attacker chooses ground forces to commit on (each) planet.   
PDSs apply as defender wish, only against ground forces, committed to their (PDSs) planet.  
Ground combat after the drop is mandatory, and lasts until one side is destroyed.   
Attacker takes control over a planet, only if he has at least one unit on it after the end of Invasion.

Production is limited by two factors: combined ‘production’ value that player has in the system, and an amount of resources available. It requires its own menu.  
IMPORTANT: each planet can contain no more than 2 PDSs and 1 Space Dock.

## Additional rules
Each player may have up to 7 action cards.  
A player can have trade goods and commodities. An amount of commodities is limited by his faction’s value. 

## Neighborhood and agreements
Players are considered neighbors if they have their units or planets they control in adjacent systems. Such players can make ~~deals~~ transactions.  
This is expressed in the fact that they can transfer goods or commodities to each other, which immediately turn into trade goods, as well as promissory notes. Either giving or receiving player must be an active player.  
IMPORTANT: During one transaction, only 1 promissory note can be given by each player. This means that 1 player can transfer 1 to another player only 1 promissory note during 1 turn of the action phase.  
•During one turn, the active player can conclude a deal only 1 time with each player; this rule will remain at the mercy of the players themselves, as to insert it, we have to create a deal registration interface first.
  
**_Adjacent_**  
... The system is not considered neighboring to itself; a planet is adjacent to all systems adjacent to its system, *as well as to its own system* (this means, in particular, that one of the planets of the system is considered adjacent to its other planets).  
IMPORTANT: Third-party effects use regular adjacency concepts unless otherwise stated; if such an effect is applied against a player who considers systems that are not adjacent by default, being adjacent, this does not give the effect an ability to consider these systems as adjacent.

# Technologies
When a player researches a technology, he chooses one of the technologies available to him to research. Availability is determined by the compliance of the player’s technology set with the research requirements.  
The player can choose a technology that is not available to him in terms of these requirements. Then he should see a menu of planets, where he will be asked to exhaust one or more of his planets with technological specialization.  
Unit upgrades are also referred as technologies, which means they should be considered as such by all game effects. (This means that their acquisition should not only change the characteristics of units, but also somehow appear in the list of technologies researched!)

# Unit abilities
_Planetary shield_ – a planet where this unit locates cannot be chosen as a target for Bombardment (passive)  
_Sustain damage_  - the unit consumes 1 hit, but instead of being destroyed becomes damaged. Damaged unit cannot use ‘sustain damage’ ability and is destroyed if being assigned a hit. Units can exist in two conditions: intact and damaged. (active; see below for more detailed description).  
_Production_ – affects the entire system. Presence of this ability in the system leads to offer resolve Production step after all previous steps are resolved (conventionally passive)  
_Space cannon, Anti-fighter barrage, Bombardment_ – allow to resolve matching attacks on certain steps of the turn. They provide ‘shooting’ with their own combat values, while not counting as ‘combat rolls’ for purposes of all game effects (active).

IMPORTANT: numerous game effects distinguish dice rolled by different ships, or hits produced by different ships. This means, that all dice should track for which unit they are rolled until being converted into hits, and all hits should track by which ship they are produced until being assigned.

!!! A whole range of situations make players’ actions irreversible: for example, any time when somebody plays an action card. Furthermore, each hit is produced and assigned independently, one by one, with its own time windows. *Possibly*, players might have access to some ‘planning mode’ when they just mark changes they want to do, but do not apply them and can discard them at any time. Then, those changes are set to apply step by step.


# Galactic council
If a custodians token is on Mekatol Rex, the player will be offered to spend 6 points of influence before the landing phase. In case of refusal, landing is not possible (the player will not be offered to land ground forces).  
If the custodians token is on Mekatol Rex, the Agenda phase is skipped. Otherwise, a vote is cast on 2 agenda cards. In this phase, players are free to conduct transactions, i.e. each player can exchange commodities, trade goods and promissory notes with any other player at any time.  
• However, on each agenda a player can only make 1 deal with each other player.  
Voting takes place in a circle, starting with the player to the left of the speaker.  
Each player in his turn of voting is invited to spend the influence of their planets and choose the option for which he votes. Available voting options are determined by the agenda card. If a player has not spent a single point of influence, he cannot choose a voting option and is considered abstaining. The decision of each player must be taken into account until the end of the consideration of the agenda, as well as the number of votes gained by various options.  
• If the card requires choosing a planet, players can vote only for planets controlled by players, unless otherwise stated.  
After consideration of the 2nd agenda, the planets are readied.  
<mark>Looks like planets are being readied twice per round: it means, that each player will be able to use all his influence for voting, with no dependence of how he used his planets previously</mark>

# From Rules Reference:

## TIMING
1.12 If the timing of an ability uses the word “before” or “after,” the
ability’s effect occurs immediately before or after the described
timing event, respectively.
* For example, if an ability is resolved “after a ship is
destroyed,” the ability must be resolved as soon as the ship
is destroyed and not later during that turn or round.
* After the last round of a combat, abilities that occur “after
a round of combat” and “after combat ends” occur during
the same timing window. Likewise, at the start of the first
round of combat, abilities that occur “at the start of combat”
and “at the start of a round of combat” occur during the
same timing window. The order of resolution for these
abilities follows the rules established in the timing section.  
1.13 If the timing of an ability uses the word “when,” the ability’s
effect occurs at the moment of the described timing event.
* Such an ability typically modifies or replaces the timing
event in some way.  
1.14 Effects that occur “when” an event happens take priority over
effects that occur “after” an event happens.  
1.15 If an ability uses the word “then,” a player must resolve the
effect that occurs before the word “then” or he cannot resolve
the effect that occurs after the word “then”.  
1.16 Each ability can be resolved once for each occurrence of that
ability’s timing event. For example, if an ability is resolved “At
the start of combat,” it can be resolved at the start of each combat.

## Action Cards
…Players cannot play two cards with the same name in the same timing window to affect single unit ore game effect. Cards being denied are not considered being played.

## Agenda Phase
... If game effects allow the player to cast additional votes, they can only be cast for the option for which he voted. If game effects prohibit a player from voting, he cannot cast votes using any game effects.
>This means: The player is invited to exhaust any of his planets in order to use their votes; after that, he must choose the option for which he is voting. In this case, it is recorded that the player voted for this option, and for the option the total votes for it are recorded. Any effects that add votes that the player applies automatically add votes to his chosen option.  
If a player has not cast a single vote, he cannot choose an option to vote and is considered abstaining. Any effects that add votes are not available for abstaining players.  

The speaker chooses the outcome if there is a tie for options with the maximum amount of votes, or if no votes were cast for any option.  
If the effects require the player to predict the voting outcome, the prediction should be made after the opening of the agenda, but before any of the players cast votes.
>Perhaps this means that after the opening of the agenda, there must be some timing window allowing to play a card that puts the player in the predictor mode? (see cards)  
In any case, the mechanics should provide an option in which the player predicts the outcome of the agenda, rather than voting.

## Anomalies
Gravity Rift: for a ship leaving a gravity rift, a die is thrown right before it leaves the system. In accordance with the current version of the rules, the term “removed from the board” instead of “destroyed” is applied to the ship absorbed by the rift and the units transported by it.

## Unit Abilities
*__Anti-firing barrage__* occurs in the corresponding phase of the 1st round of combat. Its roll is called the “anti-fighter barrage roll” and is performed simultaneously by both sides. Effects modifying the results of a combat roll do not affect it. Damage is assigned only to fighters in the active system.  
*__Bombardment__* - applies at the bombardment step the Invasion. Damage is received only by the ground forces of the defender.  
*__Planetary shield__* prohibits the use of bombardment against the planet on which it is located; it does not protect against effects of other kind affecting the planet. If units with a planetary shield “are considered to have no planetary shield” (for example, due to the presence of the War Sun), effects associated with the planetary shield, such as “Magen Defense Grid”, cannot be applied.  
*__Space cannon:__* a player capable of using a space cannon in an active system can do this at the end of a move step, regardless of whether any ships were moved into the system. Application begins with the active player and then in the initiative order. A player who is not active is required to select ships of the active player as his target.  
*__Sustain Damage:__* Using this ability is not considered to be taking damage; damage is canceled at the cost of the unit becoming damaged. A player can use "sustain damage" ability of their units before starting to assign hits. A unit can use the ability to cancel a hit assigned directly to it. A unit can use the ability to cancel hits made by a roll or effect of any kind, provided that the hit can be assigned to it.

## Attach
If the card is attached to a planet card, it remains with this card and passes between the players zones along with the planet card. In those cases, the attached card keeps its readied/exhausted state.
>Planet cards must exist as certain objects, and attached cards accompany them. When a planet card enters the player’s game zone, the player’s game zone receives a link to the planet card object, giving him access to it, as well as reflecting belonging in the interface. A planet as an object has a link to its planet card.

## Attributes
*__Capacity:__* combined capacity of all player’s ships in the system’s space area limits the number of fighters/ground forces that can exist there. Exceeding this value leads to instant destruction of excessing units according to the players decision at any moment, excluding during combat.  
*__Combat:__* standard record of this attribute should have form X(Y), where omission of Y is treated as Y=1.


## Command Tokens
If a player should gain a command token, but has no command tokens in his reserve, he cannot gain this token. If a player is instructed to place a command token from his reserve into a system, but he has no command tokens in his reserve, he has to take this token from one of his command pools, *unless the target system already contains his command token*. If a player is instructed to place a command token into a system already containing his command token, this token is placed into reserve instead, but all the effects of placing a command token into a system still trigger.

## Commodities and Trade Goods
Players can trade their commodities before applying an effect causing its replenishment.
>It means, that, while an effect allows a player some sort of interface, inviting to approve its application, this interface does not prevent the player from making transactions.  

In any situation, causing commodities to pass prom one player to another, with no regard to the reason, those commodities turn into trade goods.  
Trade goods can be used at any times:
*	Instead of 1 resources
*	Instead of 1 influence (excluding agenda phase)
*	For any purposes, requiring pay by trade goods

## Components Limitation
Number of control tokens, fighters and infantry available for players is considered infinite..  
If a card deck is depleted, discard pile shuffles and forms a new deck.
>Obviously, the game should have some ‘discard’ area, where cards can locate as well as in decks and on hands. Discarded and used cards move there, not being deleted from the game.

## Control
A player loses his control over a planet, when it contains none of his units and at least one unit of another player. In this case, a player who placed his unit on the planet gains control over it.  
During the tactical action sequence control is determined between Invasion and Production steps.

## Custodians token
A player who has removed the custodians token from Mekatol Rex is required to land at least 1 ground forces unit on it. A player who is unable to land at least 1 unit cannot remove the custodians token from Mekatol Rex.
>The player who activated Mekatol-Rex, after the move step, is invited to remove the custodians token only if at least 1 unit of his ground forces is in the system. If this is done, the landing menu will open, which cannot be cancelled, while 1 ground forces unit will be ‘freeze’ as a landing. This should be framed as an intervention of the Mecatol-Rex rule into standard commiting mechanics.

## Deals and Transactions
Players can make deals at any time regardless of being neighbors. Only *transactions*, that can be parts of these deals, are restricted by the rules. 

## ELIMINATION
A player who is eliminated is no longer part of the game. 
31.1 A player is eliminated when he meets __all__ of the following three
conditions:
* The player has no ground forces on the game board.
* The player has no unit that has “Production.”
* The player does not control any planets.  
31.2 When a player becomes eliminated, all of the units, command
tokens, control tokens, promissory notes, technologies,
command sheets, as well as the faction sheet that matches his
faction or color are returned to the game box, including those in
his reinforcements.  
31.3 When a player becomes eliminated, all agenda cards he owns
are discarded.  
31.4 When a player becomes eliminated, each promissory note he
has that matches another player’s faction or color is returned to
that player.  
* Promissory notes that match the eliminated player are
returned to the game box, even if another player has them.  
31.5 When a player becomes eliminated, all action cards in his hand
are discarded.  
31.6 When a player becomes eliminated, his strategy cards are
returned to the common play area whether they have been
exhausted or not.  
31.7 When a player becomes eliminated, his secret objectives are
shuffled back into the secret objective deck whether they have
been completed or not.  
31.8 If the speaker becomes eliminated, the speaker token passes to
the player to his left.  
31.9 If a game that started with five or more players becomes a game
with four or fewer players due to elimination, the players continue
to select only one strategy card during the strategy phase.  
31.10 When players are eliminated, faction-specific tokens interact
with the game as follows:
* If a player becomes eliminated and the Nekro Virus’
assimilator “X” or assimilator “Y” token is placed on one of
his faction technologies, that technology remains in play.
* If the Ghost of Creuss player becomes eliminated, his
wormhole tokens remain on the game board for the
remainder of the game.
* If the Naalu player becomes eliminated while another player
has the Naalu player’s “0” token, that token remains with its
current player until the end of the status phase, and then it is
removed from play.

## Fleet Pool
In accordance with the basic rules: the number of tokens in the fleet reserve limits the number of ships in orbit, except for fighters.
>The fact that improved fighters can occupy fleet points, as well as their ability to exist out of storage, is considered as a modification of the basic rules.

Ships passing through the system do not count against fleet points.
>Probably, they don’t need to “register” in this system at all: only mark their passage to be able to load fighters/ground forces, or interact with the effects of the systems.

## Modifier
Described as a category of effects: they contain a numerical value that changes a value of the attribute or result of a roll, depending on what it is applied to. Open with the word “Apply”.

## Movement
A ship cannot leave a previously activated system, but can exit the system that is currently active and return to it if its speed allows.  
The player announces which ships are moving before any of the ships moves. Ships arrive in the active system at the same time.
• If the unit is moved by a certain ability, and not in the order of tactical action, the players are completely guided by the text of this ability. Any effect leading to the movement of the ship allows it to select and transport units, as in the Movement step of a tactical action.

## Neighbors
A player is a neighbor to the ghosts of Creuss if their ability makes different wormholes adjacent from the point of view of the ghosts of Creuss.  
IMPORTANT: In general, the status of “neighbors” is always mutual: If the abilities and effects of one player allow him to consider certain systems as adjacent, making the second player his “neighbor”, he is also a neighbor for this player, even if for the second player these systems are not adjacent, as long as the effect allowing to the first player to consider the system adjacent is valid.

## Objectives
A player can score any number of objectives during the action phase, however, he can only score one objective during or after each battle.  
If the task requires to “destroy” the unit of another player, this can be done by producing hits, or using any ability that uses the term “destroy” (abilities and rules that use the terms “remove from the board” or “move to reserve” do not provide such opportunities) .

## Opponent
During any combat - another player with units involved in the combat at its beginning. A player who does not have such units at the beginning of the combat is not an opponent.

## Promissory Notes
Promissory notes that are placed into the player’s zone cannot be traded.

## REROLLS
Some game effects instruct a player to reroll dice.  
63.1 When a die is rerolled, its new result is used instead of its
previous result.  
63.2 The same ability cannot be used to reroll the same die multiple
times, but multiple abilities can be used to reroll a single die.  
63.3 Die rerolls must occur immediately after rolling the dice, before
other abilities or dice rolls are resolved.

## Space Combat
__STEP 2—ANNOUNCE RETREATS:__ Each player may
announce a retreat, beginning with the defender.
* A retreat does not occur immediately; the units retreat
during the “Retreat” step.
* If the defender announces a retreat, the attacker cannot
announce a retreat during that combat round.
* A player cannot announce a retreat if there is not at least
one eligible system to retreat to.
* If a player wishes to retreat with any of his ground forces
that are on planets he controls in the active system, he may
place those units in the space area of the active system
during this step.  
67.5 STEP 3—ROLL DICE: Each player rolls one die for each ship
he has in the active system; this is called a combat roll. If a
unit’s combat roll produces a result that is equal to or greater
than that unit’s combat value, that result produces a hit.
* If a unit’s combat value contains two or more burst icons,
the player rolls one die for each burst icon instead.
* If a player has ships that have different combat values in the
active system, he rolls these dice separately.
-- First, he should roll all dice for his units with a combat
value of “1.” Then, he should roll all dice for his units with
combat value of “2,” and then “3,” continuing in numerical
order until he has rolled dice for each of his ships.
-- A player keeps track of the number of hits his combat
rolls produce. The total number of hits he produces will
destroy units during the “Assign Hits” step.
-- If a player has an ability that rerolls a die or affects a die
after it is rolled, he must resolve that ability immediately
after rolling the die. For example, if the player made a
combat roll for his dreadnoughts, he must decide if he
wants to use an ability to reroll those dice before making
a combat roll for his destroyers.
-- The attacker makes all of his combat rolls during this
step before the defender. This procedure is important for
abilities that allow a player to reroll an opponent’s die.  
67.6 STEP 4—ASSIGN HITS: Each player must choose and destroy
one of his ships in the active system for each hit his opponent
produced.
* Before assigning hits, players may use their units’ “Sustain
Damage” abilities to cancel hits.
*  When a unit is destroyed, the player who controls that
unit removes it from the board and places it in his
reinforcements.  
67.7 STEP 5—RETREAT: If a player announced a retreat during the
first step of a combat, and there is still an eligible system for his
units to retreat to, he must retreat.
* If a player announced a retreat during the “Announce Retreats”
step, but his opponent has no ships remaining in the system,
the combat immediately ends and the retreat does not occur.
* To retreat, a player takes all of his ships in the combat that have
a move value and moves them to an adjacent system. That
player’s fighters and ground forces in the space area of the active
system that are unable to move or be transported are destroyed.
* The system that a player’s units retreat to must contain
one or more of his units, a planet he controls, or both.
Additionally, the system cannot contain ships controlled by
another player.
* If any units successfully retreat and are moved into an
adjacent system, the player must place a command token
from his reinforcements in the system to which he retreated.
If that system already contains one of his command tokens,
he does not place an additional token there. If the player has
no command tokens in his reinforcements, he must use one
from his command sheet instead.  
67.8 After the “Retreat” step, if both players still have ships in the
active system, they resolve another round of space combat
beginning with the “Announce Retreats” step.  
67.9 Space combat ends when only one player—or neither player—
has a ship in the space area of the active system.
* “End of combat” and “end of combat round” effects occur
during the same timing window.  
67.10 After a combat ends, the player with one or more ships
remaining in the system is the winner of the combat; the other
player is the loser of the combat. If neither player has a ship
remaining, the combat ends in a draw and there is no winner.
* If the winner of the combat has fighters or ground forces in
space that exceed his ships’ capacity in the active system, he
must destroy the excess units of his choice.

## Technologies
__79.16 VALEFAR ASSIMILATOR__  
The Nekro Virus faction can use its faction abilities in combination
with its two “Valefar Assimilator” faction technologies to gain
faction technologies that have been researched by other players,
including unit upgrades.  
79.17 Basic units printed on faction sheets are not technologies and
are not eligible targets for “Valefar Assimilator.”  
79.18 If a player becomes eliminated while one of his technologies has
a Valefar Assimilator token on it, the Nekro Virus player places
that technology in his play area; it is not removed from the game.  
79.19 If a Valefar Assimilator token is removed from the Saar “Floating
Factory” unit upgrade, each of the Nekro Virus’ space docks must
be placed on an eligible planet he controls in that space dock’s
system, or the space dock is returned to his reinforcements.  
79.20 If a Valefar Assimilator token is removed from a war sun unit
upgrade and the Nekro Virus does not have the standard war sun
unit upgrade, each of Nekro Virus’ war suns are returned to his
reinforcements.  
79.21 The Nekro Virus may upgrade his units with units of the same
type (e.g., “dreadnought” or “infantry”) even if their names do not
match. If the Nekro Virus gains a unit upgrade technology of the
same unit type as a unit upgrade technology he already has, the
previous upgrade is removed, and he must use the same Valefar
Assimilator token that was used to copy the previous upgrade.  
79.22 When a Valefar Assimilator token is on a technology, that

## Strategic Cards
*__Trade:__* Players chosen by the active player to use this card’s secondary ability without paying for must do it. Afterwards, other players are allowed to use this ability, paying for it with a command token.


# FAQ
__Q:__ *Can a card (such as a promissory note) with a specified timing
of a certain window that is acquired from a transaction during that
window be played immediately?*  
__A:__ Yes. For example, a promissory note with “At the start of your
turn:” timing may be immediately played if the transaction occurred
within the “start of turn” timing window.

>Timing Windows are one of the key concepts that need to be implemented in game mechanics. This means that each of these windows has a finite, non-instant, duration, starting after a certain event and continuing up to the other of them. This is necessary so that players have time to play cards related to certain timing windows. The sequence of "windows", obviously, should be non-linear, because various windows and window chains can be included into it by applying various effects.  
 Each step must have a certain minimum duration, before the expiration of which it is impossible to go to the next one, so that a non-active player has the opportunity to play a card, even if the active player does not want it. Or, perhaps, the players may have “leverage” to delay a certain phase, which they can secretly press before this phase begins. Only with the onset of this phase will it become known that player N holds phase X, not allowing it to proceed to the next.  
 Perhaps both mechanics have the right to coexist.

>Rules Modules: the "modularity" of rules is one of the characteristic features of, perhaps, all games made by FFG, and for the natural construction of the program and adaptability to possible add-ons, it must be supported. Some basic mechanics are defined, which are quite simple, visible and understandable by themselves: these mechanics are formalized into fundamental modules. The basic rules consist of several fundamental modules responsible for various fundamental aspects of the gameplay. Advanced rules contain effects, designed as modules, which in certain situations are added to the basic rules and modify them. In addition, the game has a huge number of rules represented by cards, and, by definition, having priority, higher than the rules from the Rules Reference.  
General principle: the most basic rule modules are used by default. Upon the occurrence of certain conditions (as a rule, due to the presence of certain cards or their combinations), or by the will of the player, modules that modify the basic rules or add/cancel some sequence of effects can be “docked” to them. The appearance of these modules may open the possibility for docking new additional rules to them. Each such effect adds a new time window (or a whole sequence of windows) to the time sequence, primarily related to the application of this effect. Adding modules should support complex multi-layer constructions and their subsequent “decryption” (application), be flexible and reversible: some cards work instantly, canceling any other rule.

>Wording Issues: “wording” is another key feature of the FFG card system that is directly related to the module language. All phases and actions have specific names, cards - their own name and some categories, all the effects of the rules are described in some terms, which are "keywords". In addition to the fact that words describe the logic of what is happening, they serve as “gateways” through which the rule modules are joined to each other, since the basis for attaching a rule is the presence of an effect or situation described in certain terms.  
Will the keywords in the cards be written in words or in the form of certain codes, they must be presented in any case, otherwise the logic will not be able to independently find links to determine applicability and applicate.
