# DEMONIC PACT
03/02/2020

Inspired by NMS crafting of high end tech, but re-envisioned with focus on the assembly tech tree and resource pipelines. Fantasy themed. Wizards and elementals.


### Likes
* Choosing to harvest immediately or setup extractor on a resource for short vs long term trade off.
* Resource conversions and combinations and various refinery tricks. Resource expansion (1A + 1B = 2A). Down converting good into bad, at a cost but useful in cases.
* Map exploration and exploitation. Ley lines. Hidden, tier-unlocked layers of information.
* Random map generation with various resource types, quality, quantities and the search for one or more bases that are strong.
* Demon theme, devils and imps and such, succubi; also elementals

Recipe discovery processes - purchase, reward, progression unlock, discovery random chance - while crafting or via dumping resources somewhere. Many many recipes. Some basics craft able anytime but maybe some require discovery first to unlock (can’t wiki all). In game docs that avoid need for external docs mostly. Considerate unlocking important for on boarding and tutorializing, as well as serving as a big reward when unlocking a big resource or mechanic with a lot of new recipes.

Perhaps recipe discovery progress is stored at the account / profile level, and kept available between games.


### Misc
* Planar travel to infinite worlds.
* Infernal contracts with demonic money lenders.
* Drawing from the four elements + aether theme, as the source for a variety of crafted items, raw ingredients, etc
* Tiers (quality) and variants of main items and resources (ie raw fire, pure fire, encased fire, living flame, Ragnaros Piss, etc)
* Pct based quality scores, purity ratings, analog non-discrete qualities associated with items and resources.
* wizards tower is part of an abandoned village, which the player upgrades and builds out over time; this village is 'teleported' with the tower to new areas as needed. MAGIC! Doing so destroys the area left behind, draining its ley energy, scorched earth etc.
* Recruiting and Outfitting of adventurer parties, to send out on missions (multi-hour realtime expeditions, entirely UI driven, good 'item sink' for crafted goods besides the market).
* Item/Money sinks: market (sell for $), demon (pay back debt, purchase upgrades, progression), trading (goods for goods), adventurer's guild
* Acquire artisans, painters, master blacksmith, etc other unit types, that enable crafting higher end items
* Reverse calculation of requisite raw ingredients that need to be fed into a production setup to create the ultimate output of that production. Unroll intermediate steps up to raw inputs.

Like the idea of setting up pipelines and connections, automatic crafters, assembly line type stuff. Check out factorio ? Pulling and pushing connections. Greedily Pull out resources and use to craft, then push out intermediate products.

Re theme with fantasy magic setting, use icon packs, try to make simplest game jam version with ui focus.

Imagining hex grid map, top down, art as 3D pieces. Fog of war and discovery. Scrying.

No AI villagers or npcs running around, if possible. Maybe need some sort of monster threat but perhaps that’s abstracted. Enemy outposts that can be discovered and eliminated to provide safety.


### Inventory
Managing inventory is a large part of this kind of game. This requires limits (to create mental challenge), and good UX for manipulation and organization of items.

Can stack adjacent buildings like supply depots, to create a large merged scrollable inventory grid. More buildings means more slots, like OneBag in wow. Each slot is associated with a building for handling cases where the bldg is removed for example.

The input/output of nodes probably needs some buffers, for queued up inputs. This would help visualize production bottlenecks.


### Crafting buildings / Factories
Need to see how ref games handle this. Imagining a variety of combiner nodes, perhaps of various tier and slot size (ie hardest items require an expensive 5 ingredient tier3 factory to automate production). Production pipelines that go from raw resource to end tree premiere items require a lot of raw processing nodes and intermediate assemblers all culminating in the big finisher factory putting it together.


### Failure / opposition mechanic
Combat is the obvious choice. But that leads to units and fighting and rts or rpg like elements. Perhaps better to avoid , like mars trading co does.

What if it’s purely economic. Lean into that infernal demon contract, and make it so your soul is on the line if you go bankrupt, or just fail to payback loans with interest in time. All about that gold.

Failing to pay back the devil seems like a good motivation and fail condition.

Demon deal is all about immortality and the pursuit of magical knowledge - this wizard wants to master his craft, become wealthy and powerful, and perhaps in the sequel he sets out to take over the domain of his former demon lender.

Opening of the game is animated slide-show cinematic, wizard making 'deal with the devil' type thing, worst loan-shark imaginable. Perhaps you can pay him interest against your soul by giving him others.

Could be mission based perhaps? With each level having a certain target value to reach. Prefer more open and unending tho, perhaps a final freedom purchase that’s extremely expensive but attainable in time, like the galactic core thing.

Another option is 'rival' company/wizard, also in their wizard tower trying to amass resources, and they must be destroyed. Perhaps not as directly as in rts, but via territory competition, resource race, or something.

Victory could be measured as years (more like centuries) survived, with each challenge / debt repayment issued by the demon escalating in difficulty.


## World vs factory grids
Would be nice to just have the world grid, do all the building and such out there. But the idea of crafting pipelines doesn't really fit the scale of world-tiles quite right. Perhaps there are 'factory' buildings that each have their own internal grid (of various patterns/sizes), where crafting 'puzzles' can be done. Use the world map to feed raw resources in, then place some icons and link connections for processing those inputs into some output(s).

Ref spacechem, later levels with elements feeding into molecules then combining.

Main goal of the game is to focus on creating these assembly lines and automated processes, more so than manually gathering and UI-crafting items. The end result should be an environment map that's been explored and 'colonized' with various buildings and pipelines, along with a variety of processing-plant factories automatically turning out a variety of widgets at a certain rate, ultimately just gold/resources per minute. It'd be nice to wrap this in a meta layer of exploring different maps, and setting up a network of bases each outputting different high end resources, and growing your overall 'campaign' business's earnings rate, up to that soul buyback level.


## Units
Helper 'imps' or familiars, that can pop in and out of existence, teleporting around to do your bidding. Perhaps not even visible, but just an abstract resource to limit the amount of environmental altering you can do simultaneously. Or maybe no-limit is ok too? But nice to theme it, which lets it be described and explained, and justify upgrades to the cap, etc.

Imps and other demons are 'on loan' from your demonic patron, along with a mix of summoned creatures (water elementals / golems, etc), these carry out the work you order. Ideally just via text and portait icons, no skeletal units, just UI stuff.

Early missions to capture water and fire elementals, to run certain buildings. Water ele also volunteers on weekends as a lifeguard at the community pool.

Like having imps as generic, slow / ineffecient workers that can do most jobs poorly. Pair this up with dedicated units, specialized for each task, and you have a nice system where you want to recruit and assign things like smelters, transporters, builders etc but can use the small pool of imps as a buffer until if/when those units are available.


### misc thoughts on crafting, resources, mechanics etc
Current main game idea is a mix of 'processing grid' puzzles (micro) and environment exploration, resource discovery, building structures, and terraforming/colonization of a world map (macro). Themed with high fantasy, wizards and demons, gold and monsters. Finish the game by buying your soul with 1 billion gold.

Micro grid mechanics - can ref spacechem and opus-magnum most easily, ie taking some number of input elements and assembling them via a complex series of timed instructions (grab, move, rotate, etc). That works and it's possible to explore more thoroughly, but it's also a fairly high bar of complexity and entry barrier.

Could simplify to grids and perhaps sliding-tile type mechanics, pushing icon-boxes around and then combining.

Perhaps it's like ue4 blueprints, visual scripting, with nodes that can test or query properties of the inputs (ie switch-box based on 3 input types coming in at diff pct, or single is/not type check, with two outputs); chain together these nodes and connections and ultimately output a transformed thing, or dump into discard. Nodes used, wiring, etc all inform cost and throughput etc. Runic magic programming language.

Quality in / quality out. Each item has a pct quality rating, rounded down and quantitized when stored (s rank, a b c ranks). Staying within pipeline defers this rounding. Perhaps quality loops can be created with an up-rating node (fed w energy) followed by a rating check and loopback connection on fail. Really low rating stuff can just be sold or dusted as a sink.

Tetris inventory works too, as far as placing the crafting building blocks and drawing paths and such to connect them (without line crossing?)

Like the idea of each raw resource generator on the map having a certain output rate, capacity, power rating etc and then all the consumers draw against that, such that overdraw results in only a portion of the needed inputs arriving, and the whole 'ecosystem' of pipelines and such becomes a balancing act and about seeking efficiency.

Something more magical themed would be good too, at least for the manufacturing that can be magic related. What if each step / input is paired with a magical rune or processing command, so it’s not just the item as ingredient but a specific building or verb or just configuration. Smelt vs forge vs inscribe etc. Go deep on these, sometimes associate with building or artisan unit or whatever, but also sometimes just vary for flavor.

Perhaps authoring the commands requires magic ink (various tiers) and is themed like writing magic scrolls. Try to work in some magic related concepts like geometrical patterns and special numbers.

Buildings like forge requiring adjacent thing, fire pit or whatever, to get super hot and fulfill requirement for top tier item creation.


### Efficiency of combined productions
It might be neat to allow for more efficient complex all in one productions, if we want to encourage complex setups. One way to do this is to create waste when not doing things this way - perhaps waste in the form of time, or resource waste, or something. Items take time or extra power to enter/exit a pipeline, which means many small ones in series is less efficient than combined. This needs consideration as it may not reinforce what we want.

Perhaps there’s a factory overhead - large processing plants that require a big energy kickstart to begin, which makes ideal usage to batch process a lot at once. To insert buffers and extra storage so that variable outputs can be smoothed out. This makes it a bit like code optimization, which is interesting. Add a lot of analog variance to things like raw resource extraction and proc based creation steps, and things start to get interesting. Stopping an assembly line is very costly just like automobile manufacturing. Making inputs and outputs require multiple entries of the same item, so each creation step is a bit meatier than just convert 1:1, might help add fun complexity and efficiency. Particularly if doing less is possible (half batch) but it still requires a full load of the lesser ingredients, ie more waste. Energy per processing step could be common to all nodes, so a productions total cost can be easily measured.


### Blueprint scripting
Sort of imagining something like node based visual scripting. With input pins and outputs, not just for ingredients but for logic triggers too like start stop production, overdrive, etc.
Could have factory ignition resources wired up, then trigger it to start and burn thru those and only then start production. Which means output logic could include on ignition and on item output etc. Cool to make complex systems from these simple building blocks.


### Machine / role types
* identifying / categorizing raw resources, perhaps sorting by quality or shape, and then outputting different types. Splitters. Decomposing.
* merging two or more pieces together. Combiners. Crafting.
* modifying inputs into similar, but slightly changed (quantity, quality) outputs. Processors / Mutators. Resource expansion. Upgrading.
* dumping or storing, or 'using' the inputs in some way (conversion to gold, energy, etc)

Raw resources have pools per rating tier. Can choose to focus on quality or quantity when extracting.

Inputs can filter for quality threshold, for picky factories. Quality has some randomness but can be controlled for. High end crafters can make HQ from low quality inputs, via tech / skill / rpg progression stats.


### Game Time
resource push/ pull and crafting operates on a 1 sec tick rate, with resource production displays measured as gold per min (60 ticks), or metal, wood, fire, water per min, etc. This let's things simulate in discrete chunks but appear more or less realtime to the player.


### Moments
Or interesting player experiences we want to create.

* Adjusting a production setup to draw from new resources after the initial ones are exhausted. Tendrils growing out seeking resources from the initial build area.
* Meticulously growing and tweaking a complex interconnected production setup, resulting in automatically creating top tier items.
* Flexible setups that can be logic switched to different outputs using in game logic switches. Go from outputting high end spear, sword, bows etc from combined factory, then turn it off when done.
* Smart sharing of raw resources. Many intermediate and output items will be built from ultimately the same raw resources, and thus there’s a balancing act to how much to allot to each potential part vs how much to store etc. End tier items would need combinations of intermediates that all share from all raw resources. Like NMS stasis/fusion items.


Expeditions yield rare items. Ultra rare legendary items craft able from multiple dungeon rewards of a set, and complex high tier craft recipe. End game.


### Disenchant
Can dust any item, but most only yield basic magic reagents. Some special magically imbued items will yield rarer special magic ingredients, and these items are labelled as such. Perhaps in addition to their quality CBAS rating, items could have a magical CBAS score, related to dusting.

Since disenchanting destroys items, perhaps it's useful to preview what they're likely to disenchant into (ie loot table top 3, with pcts), or maybe resolve it exactly via some cooldown/spell type thing, to 'preview' before destroy. Perhaps this preview operates on an inventory grid, or horadric cube, so multiple items can be inspected at once, if seeking efficiency.

