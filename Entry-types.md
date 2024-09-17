## Entry types
Handbook contains categories of entries, loaded from JSON files located in your installation's `/config/handbook` directory. **Every category should have a type, a title, and a list of entries.**  
  
**Base entry properties** available to every entry type are:
* **Title**  
   Displayed name of the category/entry. Allows using Minecraft's text formatting with the `§` symbol. Must be not empty. Additionally, categories with a title `EXCLUDE` will not be shown.
* **Text**  
   Text shown on the entry's page. Will be auto-split to fit on screen but respects existing `\n`.
* **Image**  
   Name of an image to display from `/handbook/textures`. Will be scaled automatically to fit on the screen. Shouldn't be included/should be empty if the entry doesn't have an image.   

### Available types:
1. **Normal**  
   Only has base entry properties. Included example: `enchantments.json`.
2. **Positioned**  
   Additionally has properties `shard` and `position`. Shard is the Monumenta's shard that this entry belongs to. Position is an array with entry's coordinates. Included example: `locations.json`.  
3. **Area**  
   Extends Positioned entry's properties. Additionally has a field `area` which is an array with two sets of coordinates representing area's corners in a format `[x1, y1, z1, x2, y2, z2]`. Included example: `poi_valley.json`.
4. **Trader**  
   Extends Positioned entry's properties. Additionally has a field `id` which is used to distinguish existing entries and to connect the entry to it's trade file stored in `/handbook/trades`. Included example: `npcs.json`.
5. **Waypoint**  
   Type of entries used to form Waypoint paths.  
   If used in `/handbook`:  
   * Describes a category of waypoint paths.  
   * Allows using `id` field to link the entry to a waypoint file.  

   Included example: `quest_paths.json`.
  
   If used in `/handbook/waypoints`:  
   * Name of the file should be `<id>.json`.
   * Only needs to contain the list of waypoint entries.
   * `title` is the name of the waypoint.
   * Message in the `text` field will be shown to the player upon reaching the waypoint.
   * `pause` determines if the path should be manually continued after reaching the waypoint. If the value is not set it defaults to `false`.
   * `waypoint` is a set of coordinates for that entry.  
  
   Included example: `staff2.json`.  
6. **Mark**  
   Special type used in `favourite.json` which contains the user's favourite entries. Don't worry about it.
   
** **  
Example files mentioned here could be found in the mod's files under `/assets/minecraft/handbook_default/`. 

