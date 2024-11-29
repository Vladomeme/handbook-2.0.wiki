## Editor mode 
Editor mode is an option that gives user the ability to edit the Handbook in-game. It can be enabled in the config (disabled by default).  
All the functions described in this sub-category require the editor mode to be enabled to use (unless it's broken).  

![изображение](https://github.com/user-attachments/assets/1d8d4ee5-6882-49da-afd3-6735fa7e84e0)

****
### Category & entry editing  
Categories and entries can be added in-game using buttons at the bottom of the element lists.  
To edit a category/entry shift-click on it's name in the element list.  
List of editable fields depends on the [entry type](https://github.com/Vladomeme/handbook-2.0/wiki/Entry-types).
  
![изображение](https://github.com/user-attachments/assets/f6442efb-6e97-41e1-ac4f-f6ffe4452bde)

Button to **delete** an entry is located at bottom right corner of the display widget.

#### NPC
NPCs can't be added through the Handbook normally.  
They are added either automatically using the Scanner or manually using `/handbook add NPC <UUID>`.  
In addition to `Delete` button, NPCs with trades saved have a `Reset trades` button.
  
#### Locations
Locations can be added using a special screen, opened via a keybind (L by default).  
  
![изображение](https://github.com/user-attachments/assets/a3f40cc3-e3a7-48a4-b5ad-e8dee827b583)

****
### Area selection tool  
Area selector is used for creating `area` data for Area entries. It also allows performing a few NPC-related operations over a large area.  
Selection is started using `/handbook area select`. After that the chat will be paused and selection controls will become available.   
  
![изображение](https://github.com/user-attachments/assets/59e7fee8-d3a2-443d-8010-3a94000edfa8)

`Auto-save` finds a nearest Area entry (using positions) and suggest to save the data.
Press `Confirm` to save the data, `Retry` to update the nearest entry, `Copy` to copy area data to clipboard, `Cancel`/`Exit` to exit selection mode.  
  
![изображение](https://github.com/user-attachments/assets/0ead1e35-f242-405e-b541-b43dffb17bd9)  
  
Upon exiting selection mode all `paused` chat messages will be sent at once.

#### Available commands  
* `/handbook area npc_mass_delete` - removes all NPC's in a selected area.
* `/handbook area npc_mass_delete_and_blacklist` - removes AND blacklists all NPC's in a selected area.
* `/handbook clear_trades` - removes all trade files unassociated with any unblacklisted NPC.

****
### Scanner 
 
NPC scanning is a mechanism to automatically add entries to the Handbook. It's enabled by default and can be disabled in the config. It might have a slight effect on chunk loading speed, but generally you shouldn't have to disable it.
If scanner is enabled additionally NPC trades will be saved/updated whenever you open the vanilla trading screen for that NPC.

#### Quick trade save  
If this option is enabled, villager trades will be saved without opening the trade GUI. Useful for quickly updating a lot of trade files.  
Can be enabled through config. 

****
### File saving mechanism  
Mod only saves changed files. This is performed at resource reload (F3+T) and game shutdown.  
If a category will be reloaded, you'll see `Category <name> will be updated on reload` in the game log.  
  
On save a message `Saved handbook category <name>` will be put in log.  
For trade files - `Saved trades file <id>.txt`.  

****
### Advancement dumping  
Advancement dumping is used for saving available advancement data to a Json file. Output might not be a valid file.  
Performed via `/handbook dump_advancements <root>`, where `root` is the name of the first advancement on a page.  
Only saves the data for visible advancements.

 
