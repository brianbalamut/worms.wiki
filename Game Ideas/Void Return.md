
VOID RETURN (endless tactics)
03/22/2019


# Overview
Linearizing the tactical fights (your squad vs one pod) into a conveyor belt of meat. mobs just keep getting added. move/atk or die.
Not about exploration, or mgmt (between 'runs' maybe), much more about trying to get into 'flow' state in a TBS game.

Frantic/frenetic, more so than plodding/thoughtful. focus on quick decisions. every battle is a crazy chase sequence / escape from exploding building level of intensity.
Feel: xcom + tetris   XTRIS


# Possible Mechanics
* pressures: time-pressure, movement/momentum pressure, voidfire, player needs to keep moving forward
  * xcom (meld) hinted toward this, encouraging aggressive exploration to combat against the overwatch-turtles.
  * tetris / endless runners - they force this, by explicitly dictating the pace of 'challenges' (placing each piece)
  * could be achieved by 'destroying' territory, and forcing player to advance (wall of rot, fire, etc)

* jumping - movement around a decaying void world needs a lot of jumping between islands; allows for jump-distance tuning var (1-5 tiles).

* player/enemy created 'voidfire', which also affects the spread-sim, early-burning parts of the level.

* infinite battle - make it even more like canabalt/tetris, with 'levels' that progress in difficulty endlessly, just a constant stream of bodies, making it more of a score attack thing.

* WOD manipulation. Consumables/Actions that stop/pause the spread of voidfire. Or ones that start it, in new places. Or speed its spread rate (like gasoline soaked tiles).


### fixed vs scrolling env:
* Environment could be fixed - allows 'bunkering', while you survive against an onslaught of foes (waves of attackers, tower defense, etc).
* Or env could scroll (ie player moves 'thru' env/enemies), much more about forward progress, player is assaulting.
* Both are viable, and could be included (pacing/variety?); both support the concept of encounter design being linear list of enemy waves.
  However they differ greatly in their theming - who is attacker/defender will drive the feel of the game.
  Attacking is better for power fantasy (prly), and fits the frenetic pace, player wants to mow thru enemies.


## Wall of Death
Very strong mechanic - unique to genre, intuitive, easy to derive gameplay from this.
Player can lose units by not moving quickly, by getting stunned/knocked back, mobility becomes survival.
Enemies can be damaged/destroyed by it too, meaning position control (swaps, teleports, stuns, fears) can be extra powerful.
Rescuing people - good opportunity for a side goal of saving ppl before the fire gets them.
Unit Sacrifice - grapple an opponent to lock them in place, while the fire subsumes them both.

WOD pushes players forward, but what keeps them from outpacing it entirely? We want the players to be at the fire's edge the whole time, ie it shouldnt be something you can outrun early and then just ignore the rest of the time. Balancing encounters should be the main soft-gate, players stay in the ideal zone bc of fight difficulty tuning; but in low difficulty (high playerskill) scenarios we may want a hard-limit to how far 'ahead' of the voidfire you can get.

Some characters/abilities could increase in strength when in close proximity to voidfire, which helps encourage that knife's edge risk v reward gameplay, and stay near the WOD.


### WOD Theming
* Fire
* Tsunami
* Wave of zombies
* Orbital laser
* Decaying world, returning to the void (bastion tile appearance)
  * Void Return / Return to the Void
* Computer Simulation, being destroyed by 'virus' - ref: Tron, darwinia
* No theme - pure mechanic, falling 'offscreen' kills like mario


### Story
void return - ancient worlds are falling apart, void stone blah blah, player must rescue the 'knowledge' of each world, grab some totem and then escape as the world falls apart due to its absence. Works with 'computer simulation' as well, might be better theme than ancient worlds, tho i'm not a fan of tron scifi aesthetics. Bastion aesthetics are prly my fave pick for emulating.

Civilizations carved into existence out of the void. Magic totem part of this; which is what we rescue. Shapers - void shaping, manipulators of aether. Threadbare existence, and even that has long since moved on. Malevolent void-energy beings wanting to destroy everything, and they've got a head start already. Any people still left in the far reaches are very tough, stubborn survivors; but even they need rescuing when the void wave comes.

Voidstones were used to found these frontier worlds, but now they're needed to reinforce the wards protecting the last city from the onslaught of Void creatures. Voidstones are like the stone plinths in the city centers of all thai cities.

Meta strategy game of taking these void-stones, rescuing them, battle for which side gets more. Victory condition resource. Used to power a 'base', last bastion of civilization.

If the voidstones are housed in some magic apparatus that holds back the Void, then it's conceivable that the player could place the voidstone in an empty/abandoned holder along the way out as a means of 'pausing' the spread, and earning a break. This prly fights against the frenetic escape pacing goal however, but could be useful on really large maps.

Note: "Void" is sort of a placeholder concept/keyword, and obviously used too much. But the ideas represented by voidstone, voidfire, voidmonster etc have a fairly defined role. Just need to theme it and name everything so it's not obnoxious.


## Input Timers
Each unit (or each 'turn') could have its own shot-clock, to help enforce the frentic feel of the game. Easy to scale with difficulty, including disabling it. Themed by when the WOD advances, as something out of control of the player. Each unit could have a timer (pause when switching units), or more likely one shared turn timer. Might not be necessary, would need lot of playtesting.


# Presentation
Square vs Isometric - doesn't work quite as well, since the cardinal axes are diagonal on screen, and the WOD mechanic wants to be screen aligned. Could be done if the WOD mechanic isnt aligned, but is 'spreading', and can follow along a path thru the environment (more flexible level design) - spreads like falling dominoes, can split/rejoin.

Left to Right vs Bottom top Top - instinct was fire at the bottom of the screen, new enemies appear at the top, sort of like guitar hero (or tetris). LTR could work too (canabalt, homm3) but doesn't seem quite right, seems to give equal weight to atk vs def when the player's side matters more. In 3d, it wouldn't matter too much, and camera could be rotated, but there's still a default perspective. Guitar hero perspective (vertical) is good at showing what's coming next, more so than LTR.


# Level Design
Keywords: 2d tile based isometric.
Levels should have explicit start / end points - start at the voidstone, pick it up, trigger the 'void spread' that you must then outrun, escaping at an end point.
The spreading voidfire is the main mechanic to consider in level design - the path it takes, the way the available navigation areas disappear, that forms the 'puzzle' aspect of the gameplay.


# Scenario/gamemode type - Football
Take the voidstone (football) to the exit (endzone). Make it explicitly serve as the main gameplay goal, and derive a lot of game rules/mechanics out of it.

* Victory requires taking the Voidstone to an escape portal; Defeat occurs if the Voidstone falls into the void.
* The Voidstone can be carried by characters.
* The Voidstone can be thrown, based on character throw strength (tiles). [No forward/backward throw football style restrictions]
* Characters holding the Voidstone have some sort of penalty: no 2h actions (pistols, but no rifles) or slower moverate (and/or jump dist), or weird things like magic/psych resistance mods.
* Characters drop the Voidstone if they are killed or made unconscious.
* The Voidstone cannot be teleported - characters holding it will drop it if they're teleported.
* Enemies can pickup the Voidstone and jump off the world with it.
* Voidstone could serve as an explicit aggro token, ie the monsters will attack its holder if at all possible.

Lot of emergent gameplay can be derived from this ruleset. Some examples:
* Enemy takes the stone. Player moves into/near the voidfire, teleport swap the enemy, they drop the stone and end up roasted on turn end.
* Throw the stone to a path you can't reach due to penalty, then jump to it, grab it again.
* Throws can be chained, A throws to B who throws to C, etc. Resulting in a lot of progress at the expense of no attacks -- perhaps done between enemy waves.
* Throwing can have more of a significance (beyond just throwing grenades/items), making it a more significant stat than it normally seems like.
* Catching might have a success pct chance to it; making it more of a risky endeavor when near enemies. Or when near edges, if we're really harsh, and let the player throw it into the void accidentally.
* Maybe the stone has some buff in addition to its penalties (ie magic/psych dmg boost, since it's a magic totem); throw it to your wizard ish unit, let em nuke, then throw it back to the runner to advance it.
* Traits/Items can mitigate the voidstone debuffs (or magnify its buffs), letting players build out 'runners', or other specs.
* "Classes" / unit archetypes are easy to identify from these rules, esp when viewed thru the football lens. Runners, throwers (kickers?), linemen/tanks. This is mixed with / layered ontop of their combat archetypes - snipers (range), explosives (aoe), support, assault, etc.
* Abilities like a warrior charge melee attack become extra useful when holding the voidstone, as it also progresses it forward quickly (at the risk of being exposed nearer to enemies).
* Mechanics could be added that force throwing / prevent 'ball hogging', ie move speed debuff stacks each turn making it impossible to advance.
* Aggro rule creates an incentive to hold the stone on your defensive units for absorbing damage, however these are likely tankier/slower which makes them inferior for moving it. Resulting in a strategy of tanking when enemies are strong, then giving it to the dps to nuke the enemies down, and then runner/support roles to advance it quickly between fights.
* Stealth enemies (or players, but less useful) could 'pickpocket' the voidstone, although it'd be unfair to allow them to do so and jump into void on the same turn.


Other potential rules:
Voidfire could spread 'towards' the voidstone, wherever it is, if that ever makes more sense than just spreading adjacently every turn.

Each Voidstone could have its own 'quirks', like gamemode mutators. This city's stone was a healing fountain (regen while held), this one was in a wizard enclave (magic dps+), etc.  Just a little lite story theming around some unique gameplay mods that add a little strategic variety to the gameplay.

If throws are common, they probably need to not conflict against primary actions (attack). Could be units have Move + 2nd + Main actions each turn, where throw/reload/item/buff are secondary and attacks are primary. Primary actions (normally) end the units turn, ie move then shoot but not shoot then move.
Also cannot shoot then throw, which prevents a rather devious strategy of nuking while holding the voidstone, and throw chaining that to all units for buffed attacks. Attacking while holding the stone means you'll (probably) end the turn holding it, and after face that aggro risk, which is a fair risk/reward tradeoff.
