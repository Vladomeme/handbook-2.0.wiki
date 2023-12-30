**Thank you for contributing to Handbook 2.0!**  
Below you can read about generating entries for different handbook categories.

If you with to contribute, make sure you extracted the attached zip file into your `config` folder.  
When time comes **I'll ask you to send the files back** with all the new added data.

**!! After adding entries to any category, hit F3+T to reload the handbook.**

## NPC (and Traders)
Entries for all nearby NPCs will be automatically added to handbook **if you have Scanner enabled in the config**.  
Only villager NPCs are added by Scanner. For other mobs you can use `/handbook add NPC <NPC UUID>`

Trade entries are added to the corresponding NPCs when you open their trading menus.

## Locations
Locations - non-POI areas of varying importance.
Locations are added using `/handbook add location <location name>`  
Location name could be encased with quotes if it consists of several words: `/handbook add location "Infusion Station (R2)"`

Location could be any place you might want to share with other people: Fred Cave Entrance, Boat to Plots, etc etc..

Location is created using coordinates you're currently on, so try to stand at the entrance of your location, or somewhere player would go  
near to trigger automatic waypoint deletion.

## Other
You can add custom categories to the handbook folder, using one of several category types:  
1. Normal  
Has fields `title, text, image`. Example from zip file on discord: `enchantments.json`.  
Title - title of the entry.  
Text - text to display on entry's page.  
Image - image to display on entry's page.  
2. Positioned  
Has fields `title, text, image, shard, position`. Example: `poi_ring.json`.  
Shard - the shard entry is in. Formatted as `Shard: <name>` (without shard number)  
Position - entry coordinates. Formatted as `Position: <x>, <y>, <z>`  
3. Trader  
Has fields `title, text, image, shard, position, id`. Example: `npcs.json`.  
Id - trader's unique (hopefully) ID. Used to link NPC to it's trades file. Consists of NPC's name and sum of its coordinates.  
## Advancement Dumping
You can dump server's advancements into a semi-valid json file using `/handbook dump advancements <root advancement>`.  
Root advancement - name of the root advancement you want to dump all info for.  
For example: `/handbook dump advancements "King's Valley Exploration"`.  
You will need to clear out all the garbage info out of resulting file and make sure the formatting is correct.