
POTION CRAFTER
11/19/2020


# OVERVIEW

First person. Physics based like surgeon simulator but less wacky presentation. Almost all diegetic UI. Recipe books and such. Fulfill orders. Experiment. Find ingredients on shelf and drawer and such. Measure it out using equipment. Mix and process and smash and chop, etc.

High end graphics and presentation value. Possible VR mode. Definitely FPS and high frame rate important. Heavy on VFX. Very immersive ambience and such.

Whole idea is driven by the aesthetic and tactile feel of the space. Scanning a bookshelf for a tome, picking it up, flicking thru the pages, scanning for the formula needed.


## Misc
Hand animation is key, and also an opportunity for cosmetic MTX. Gloves, rings, skins, etc. Wands!
- Probably default character to female witch hands, for classic potion maker feel.
Summoning circle. Portals. Demons. Candle and torch light.
Hut customization. Acquire and layout various workstations (cauldron, smn circle, bookshelf, etc). Progression to larger houses.
End game is tough. If it's just crafting, eventually the progression treadmill runs out, max-resources state isnt as interesting. NewGame+ instead? Demonic contract guiding the MSQ, with ever tightening progression requirements?
Quill and blood ink, signing infernal contracts.
Cauldron size as a multiplier on quantity (perhaps with some efficient scaling on ingredients, eg 10% extra output for same inputs)
Cauldrons and smelting pots stack on top of fire pits. So they're interchangeable. Different size fires to host diff equipment tiers.


## References
Mechanics:
* The Room
* Stories Untold
* Surgeon Simulator
* Papers Please

Content, GatherCraft, Customization:
* Animal Crossing

Tone, Theme:
* Cultist Simulator
* wiki: Chemistry and Alchemy

FPS crafting and building:
* No Man's Sky
* The Long Dark
* Rust, Ark, etc

Ref demonic pact and dark cultist, to maybe combine with? Franchise?


# DESIGN
## Story
TBD. D&D-esque fantasy setting.

The Ascension. Work for a demon, crafting ever more devious draughts, until ascending into demon hood.
Gold miser. Fulfill orders from local townsfolk, love potions and the like, and gradually acquire wealth.
The Seeker. Gain ever more knowledge and focus on discovering potions and climbing the tech tree.
Meta stories interwoven thru the 'reQUESTS' received to fulfill. Love potion gone bad kind of things. Maybe some lite branching.


## Crafting System
High Level design of the crafting is fairly standard, in the abstract. Most of the novelty comes from the presentation.

Gathering resources from within a hut is interesting. Maybe we expand a little and have a small garden area, perhaps some chickens to sacrifice and such (maybe a bit gruesome).

Mini-farming sim, with high end resources gradually acquired after time-sinks via 'crop' maturation and auto-combining spells.


## Potion Discovery
Per ingredient experience level.
Per recipe and/or genre experience level (mastery).
Proc per completed potion, based on experience levels, genre, and difficulty rating.
Desired behavior should be that making many potions repeatedly gains mastery in doing that specific thing, and that discovered recipes are "similar" to what's being crafted.
Recipes also have their own discoverability conditions and proc chance.
Probably a global cooldown / bias factor, such that procs dont repeat often and dry spells are also avoided.
Would be nice to have a wide range of recipes, possibly procedurally generated and also randomized per user to avoid wiki-discovery.
Discovery via explicit ingredient addition is also a possibility, but only if wiki lookup isnt an issue.


## Workbench
Non-brewing crafting jobs. Preparation for potions, basically.
Themed actions: Mortar and Pestle. Cutting mandrake roots. Measuring liquids. Metal shaping. Smelting.
Tool repair and upgrades.
Transmutation, Transmogrification, modifying ingredients, splitting/combining. Raw to processed steps.


## Design Notes
Plate spinning gameplay. Manage multiple cauldrons or other processing steps. Manage CP / Mana pool across multiple brews.

Order of operations puzzle. When to add ingredient, in what order, when to mix in some incantations to boost things.

Immersive sim. Mental storage and habits from repeated brewing. Going off book when prepping intermediates that are easy, doing many steps by memory and with well timed execution.

Collecting tomes from various sources. Difficult to find all. Knowledge spread around, some books yield a lot some only redundant info, depending on what's been found already.

Rhythm game esque sections, for realtime skill based gameplay.


## Non-crafting gameplay
Crafting can be the main focus of the game, but if that's all there is then it may feel lacking. It's tempting to do more to ground the character in the world and feature-creep out from just crafting. Absolutely cannot go too far from the core, or everything added will start to feel inferior to the competition where every open world game with crafting is better at the rest.

Having a day / night cycle and a small world (village, field, island, mountain top, etc) outside the hut. Opportunity for gathering/farming/shopping pairs well with crafting. Very basic npc interactions. Definitely no combat. And pretty light on farming -- crafting is primary, gather/farming is barely secondary.



# BREWING
## Mini game summary
Definitely ref ff14 crafting mini game. Balancing resources and filling meters and variable success rate. Durability consumed by actions that yield progress and or quality. Risk reward via stochastic ability results.


## Theming game mechanics
Re-theme the FF14 mechanics for potions and magic.

Meters:
* Progress => Progress? Quantity, Magic, Potion-ness?
* Quality => Potency. Strength. (HQ %)
* Durability => Resources. Toxicity (inverted durability).
* CP => Time (boiling or brewing duration), difficulty. Action chances. Mana. Energy.

Abilities:
* Add ingredients
* Incantations - verbal spell like phrases
* Wand stuff?
* Extra / special ingredient additives


## Mechanics
Increasing strength and progress is done via incantations (abilities) and by addition of ingredients.

Maybe progress isn't 100% or fail. Maybe it's quantity, and can reach 200% or more for multi potions.

The order which ingredients are added should also make a difference. There's a rich table of status effects and ingredient attributes that can add design depth. Adding the same two ingredients in different order could yield either a bonus or severe penalty.

Ingredient quality also effects the amounts that meters change by. Brewing HQ intermediates makes it easier to HQ the potion.


## Real-time vs lockstep
There's something appealing and immersive about making the brewing real time. This could make quality rating a bit more skill based, and less scripted and robotic. The steps could still be somewhat discrete, with each stage lasting a certain duration and not applying analog state. However the pure mechanical design aspect is easiest when thought of discretely. Overall the whole thing could be lockstep but with a total timer that drives difficulty and forces decisions to be real-time. Also certain steps could lock the cauldron as busy to make it even trickier.

Status effects as real time events is appealing. Proc a very favorable short duration status then nail a powerful incantation, for great effect. Likewise short negative effects require paying attention and not spamming out a recipe.


## Misc brew ideas
Critical failures result in equipment breaking (repair), poison clouds spreading (toxicity fail) and harming crops, and loss of some ingredients. Variable failure strengths. Mitigate via progression.

Diegetic status effects. Learn via books the descriptions of various status effects the cauldron could have, and deduce it via senses. Leans into the presentation pillar rather than being purely mechanical.

Multi pot cauldrons. Two to four active pots a boiling, spreading ingredients around, AoE incantations, maybe a bit complex.

Cauldron stats. Witch levels. Other equipment with stats. Progression!

Pin a recipe from the cook book to the brewing work area. Magically update it like a checklist when adding ingredients. Maybe prep ingredients area first before starting.

Don't be constrained by recipe list. Brew with any ingredient, and the potion just had to match what's included, maybe allowing for extra stats only ingredients. Additives are just stats heavy ingredients not necessarily in the recipe.



# Magicraft
### Game Loops
Inner loop of prep and brew potions is solid. Second to second gameplay within the brew of adding ingredients and performing incantations can be satisfying - maybe not on the headshot level, but akin to causal candy crush style game feel.

Medium loops are generally progression based. Gaining new recipes. Upgrading equipment. Cashing in the results of the crafts somehow.

Higher level loop is more ambiguous. The demonic pact / AC house payment thing is appealing, in that it sets a monetary goal and justifies crafting for profit. MP sharing and show offs is potentially valid. Customization is difficult to design for, and not the focus.

Basically if you’re making a thing it’s for a reason, for someone to use it, but if the game only really cares about the making part, what then? If the crafted items aren’t used, why make them? Perhaps they’re only used in story - written requests and descriptive deliveries, followed by overheard results. That however makes it a story game first and not a mechanics / systems game.


### Big Questions
> Why? Why make these potions, and what do you do with them?

Selling for gold, to buy more stuff to make more potions in a pointless loop.

For challenge. Filling arbitrary requests that scale in difficulty and serve mainly as themed challenges. Star ratings and such.


> Immersion vs stats theory crafting - what’s the balance?

AAA high quality authored content is appealing but not easily achieved. Going high end might entice more players but it might also make the core gameplay harder to manage. Giving a lot of player freedom in layout and building things might work better in simpler style. Depends on if we focus on aesthetics over systems.


### Demonology
For whatever reason, I like demons. Hell stuff. Satanism. Dark rituals and sacrificial altars and summoning circles. Reference DOOM but less heavy metal and more Cthulhu/ Amnesia like.

One studio goal is to build out a universe and IP where demons and magic are commonplace, or at least present enough to feed gameplay. This can help define the studio while allowing for some variety in game design.

Needs to explore these motifs and find an angle and treatment that can scale up and reach a wide audience. Not just hardcore mature like Doom, but not kiddie style like Disgaea. In between those, leaning mature.


### Multiplayer
Quantum style engine. No mans sky esque multiplayer. Only possible if we go more towards base building and world exploration, otherwise those huts are gonna get cramped.

Depending on the direction the game goes, this is either doubled down on or cut entirely. Do not want to tack it on.

Easiest way to scale is to model after MMO like ff14 and have multiple crafting roles and players must specialize. Then trading and gifting makes a lot more sense.

In that style or game combat is probably necessary. Party based gameplay where perhaps each crafting role is also a dps, tank, or healer, or those are also selected. FPS combat with simple enemies, and very low expectations. More like NMS than destiny. Minecraft quality.

Would be neat if dungeons are entered via portal door in the house. Then each player can go back to their house while in dungeon, thru a shimmery cloud doorway.
