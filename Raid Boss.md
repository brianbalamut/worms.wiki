
RAID BOSS
03/15/2019


# Overview
Game focused on 'being' a raid boss, and fighting off a swarm of 'heroes' trying to take you down. Reversal of normal circumstances, provides a familiar but fresh take on that specific set of MMO mechanics.
An MMO raid battle where you're the boss.


## Gameplay
The player controls an evil MMO style boss creature and fights off parties of heroes. All the major elements of boss fights need to be represented, though many of course will need tweaking/remixing due to the role reversal. Most importantly, the main goal in this game is forcing a total wipe of the party.


### Player as Composer
In a normal MMO boss fight, all the bosses actions and abilities are scripted, with some limited randomness driving it. They go thru phases (different ability sets/scripting), that generally escalate in difficulty. Success in a boss fight generally comes from understanding each 'attack/ability/mechanic' in isolation (how each class best responds), and then learning the patterns behind those attacks (warnings/tells, sequences, etc).

In this game the player needs to take control over that 'scripting'. The attacks/abilities/environment hazards/mechanics normally associated with a boss fight become the players toolbox, and they decide when to deploy each of them. The player should function more as a composer or director, orchestrating how the action in the boss fight plays out, and trying to maximize their impact on the heroes using devestating combos.


### Inputs
* Action Bar - probably the main input. Familiar to MMO players. Can be the inner loop of gameplay, just like MMOs, executing on a series of attack combos.
* Arena/Spatial Abilities - positioning line attacks, aoe circles, positioning/activating environment hazards, etc.  The Arena should be almost as important as the action bar - inputs done here should be less frequent than AB but be more interesting (more analog in selecting positions and timing).
* No Direct Movement - no WASD, no click to move -- boss positioning and primary-target selection is all automatic. Some control over position is indirectly given via certain actions (ie drop attack aoe circle, but then retarget tank and move to atk).


### Aggro
I think an interesting design constraint could be requiring the 'boss' to respect normal MMO rules about aggro: always attack the top of the table. The AI heroes will try to follow best practices, but sometimes DPS could pull aggro - this would present a good opportunity for the player to unload on a weaker unit to take them out.

This constraint may need to be loosened or dropped however. It's obviously part of the player fantasy to 'be' the big scary powerful boss, which works better with direct control. It could be we 'lock' the player down when the tank has aggro and is nearby; but perhaps you can knockback/kill/escape that lock and run rampant until they get aggro again. At a basic level, either a tank has aggro solidly, or things are chaotic/wild (even tho mechanically 'someone' is always top of aggro table, if its not the main tank it might as well be chaos). This would remix the normal aggro mechanic into something familiar but better suited to this style of game; where it becomes a thing you're fighting against.


### Analysis of Wipes
In most MMO boss fights, wipes occur when things get overwhelming. The players meet the 'requirements' for success (classes, levels, gear quality, etc) and just fail to execute. Things usually settle into a steady state (dmg in, heal, dmg out) but then something happens that sets off a failure cascade:
* dmg spike, not enough heal, tank dies, chomp chomp wipe.
* dps pulls aggro, healers switch focus, dps dies and/or tank gets it back, healers lag / lose rhythm, then tank dies, chaos, wipe.
* dps/heal mess up a mechanic, get hurt/killed, steady state breaks down, wipe.

This concept of steady state vs chaos is interesting, the hero team's panic/chaos/confidence level could be monitored and codified into an actual game mechanic. Perhaps it feeds into the hero 'effectiveness' rating (along with 'player/team skill'?), and drive things like response time and their ability selection. This changes the players goal a bit, it's not just dmg/kill/wipe players, it's about creating chaos and fear in order to do the killing more easily.


### Revives
Battle rez is an important boss fight feature, and in our case we could represent it explicitly (5 hearts/feathers/souls in the UI). Good way to judge progress, and scale difficulty. Also allows forcing a wipe while they still have brez left, if the player does some devastating combos.


---

### Features
* AI 'characters' attacking the boss.
* Lot of inside jokes, references, satirical humor.
* Simple environments.
* Compose abilities from particular atomic parts (ex: blackhole style attractor, followed by aoe explosion).
* Rematch - team wipes, fight resets, but then they do 2nd attempt with potions/buffs, aka 'hard mode'.


### Presentation
Gameplay variety probably dictates some sort of escalation of player abilities, ie they need to take control over different bosses, in addition to facing off against different heroes.

Need a lot of fantasy spell vfx, but simple characters and animations. Environments would be large mostly open areas, boss arenas.

Camera doesnt need to be over-the-shoulder behind the boss - for one thing they're probably very large, but also the fight is as much about the arena as it is their role. Movement isn't direct, so that doesn't factor in. It'd also be cool to try for a more dynamic + cinematic presentation (focusing on heroes sometimes, arena, boss close ups, etc).


### Progression
Could be a family of dragons, where the player controls a little baby, then a small dragon, medium, etc progressing up to world eater size. Gameplay would progress from 3v1, 5v1, 15, up to 40 man raid or larger. The player needs to 'survive' attacks, however story wise we might present it as some super deadly leet guild coming thru and killing each dragon you play as, before switching to the next bigger family member.

Alternatively, we could have a series of 'human' teams to fight against, various clans/pugs/guilds of different prestige levels. Probably some combo, play as different 'bosses', and also fight off a series of teams.


### Chat
* warning for upcoming abilities
* flavor text
* general indicator of success level (frustrated vs happy players)
* end a 'wipe' with a lot of gquits -- 'you guys suck im out'


### Naming
* Be your own Boss
* Bad Bosses
* [Dragon Family Name]
  * Illar Draconis
  * Draken Valaar
* World First

Box Quote:
5 races, 8 classes, 40 heroes, and they're all dinner.


### Reference
* Fantasy MMO bosses (WoW, ff14, etc)
* Dungeons 3
