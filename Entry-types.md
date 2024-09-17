Handbook contains categories of entries, loaded from JSON files located in your installation's `/config/handbook` directory. Every category should have a type, a title, and a list of entries.  

**Base entry properties** available to every entry type are:
* **Title**  
   Displayed name of the category/entry. Allows using Minecraft's text formatting with the `§` symbol.
* **Text**  
   Text shown on the entry's page. Will be auto-split to fit on screen but respects existing `\n`.
* **Image**  
   Name of an image to display from `/handbook/textures`. Will be scaled automatically to fit on the screen. Shouldn't be filled/should be empty if the entry doesn't have an image.  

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
   Special type of entry used to form Waypoint paths.  
   If used in `/handbook`:  
   * 
   If used in `/handbook/waypoints`:  
   * 
6. **Mark**

excluded categories