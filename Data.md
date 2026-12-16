The Data tab holds **data tables**: fixed lists of byte values (0-255) that your blocks read by index at runtime. Tables are read-only from blocks.

<img alt="The Data tab" src="images/ui-data.png" width="800" />

Use them for lookup data such as level layouts, dialogue, spawn patterns, animation timing or packed flags.

Click the **+** button in the bottom-right corner to add a new table.

## Table basics

Every table has:

- <a id="unused-tables"></a>**Table name** — shown in the "Data table" dropdown. A table no block reads is left out of the ROM.
- **ID** (the badge in the card's top-left) — the table's number, its position in the list (1 = first), used by the "Data table ID" block. Reordering, deleting or copying renumbers tables and references follow. Beside it, the table's size in ROM: "≈N bytes", about what its values and the jump over them take in one bank that reads it (each bank that reads it has a copy), the bytes the last build measured until you change the table again, or "not in ROM" when no block uses it.
- **Columns** — how many value fields show per row; display only.
- **Notes** — a free-text box for the table, or for the selected value cell. Notes never reach the game.

Click the chevron in the top-left corner to collapse a table; drag the strip at the top to reorder tables.

## Values
<img width="892" height="209" alt="image" src="images/0d6c2d7c-97eb-4a3e-9d2d-93db3960dd5b.png" />

Each table can hold up to 256 values, shown 0-255 each. Two buttons below the grid manage them:

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/plus.svg?v=3" width="24" height="34" align="top" alt="plus icon">  
**Add value** — appends a new value (0) to the end of the table.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/minus.svg?v=3" width="24" height="34" align="top" alt="minus icon">  
**Subtract value** — removes the last-clicked value, or the last one.

Drag a value's index label to reorder it within its table.

### Value entry formats

Click the icon button next to a value to pick its entry format; the stored byte is always a plain 0-255 number. The formats are:

1. **Decimal** (default) — a plain number field.
2. **Binary** — an 8-digit 0/1 field.
3. **Hex** — a 2-digit field.
4. **Color** — a color swatch picker, for a value that's meant to be a TIA color byte.
5. **Title screen** — a dropdown of the project's title screens, storing the ID.
6. **Sprite animation** — a dropdown of the Sprites tab's animation pool, storing the position the Animation block uses.
7. **Background** — a dropdown of backgrounds, storing the ID. Dropdown formats update when IDs change.
8. **Sound effect** — a dropdown of your Sound tab entries.
9. **Song** — a dropdown of your Music tab's songs.
10. **Text string** — a dropdown of your Text tab's entries: the ones in no folder first, then each folder's under a heading with its name (a folder in a folder as "Outer / Inner").
11. **Data table** — a dropdown of tables, storing the ID so a cell can point at another table.

The dropdown formats build tables that reference other parts of the project.

## Toolbar

The toolbar acts on the selected table card and is disabled with none selected. The **Columns** switch shows cards in several columns.

The buttons are:

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/undo.svg?v=3" width="24" height="34" align="top" alt="undo icon"> <img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/redo.svg?v=3" width="24" height="34" align="top" alt="redo icon">  
**Undo** (**Ctrl+Z**) / **Redo** (**Ctrl+Y**) — steps through this table's edit history; each table has a separate history.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/export.svg?v=3" width="24" height="34" align="top" alt="export icon">  
<a id="export-csv"></a>**Export to .CSV** — downloads this table's values as a single comma-separated row.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/import.svg?v=3" width="24" height="34" align="top" alt="import icon">  
**Import from .CSV** — replaces the values with numbers from a CSV file; invalid cells become 0.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-duplicate.svg?v=3" width="24" height="34" align="top" alt="content duplicate icon">  
**Duplicate this table** — creates a copy with the same values, columns, formats and notes.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-copy.svg?v=3" width="24" height="34" align="top" alt="content copy icon">  
**Copy this table's contents** — copies this table's values, columns, and value formats.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/content-paste.svg?v=3" width="24" height="34" align="top" alt="content paste icon">  
**Paste copied contents onto this table** — overwrites values, columns and formats with the last copy.

&#8203;<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/icon-set/delete.svg?v=3" width="24" height="34" align="top" alt="delete icon">  
**Delete this table** (or select it and press **Delete**) — asks to confirm, then removes it. Hidden when only one table exists.

## Using data tables from your blocks

On the Actions tab, the **Data** category has these blocks:

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_element.png?v=3" width="408" alt="Data table name BG1 at index 0">

**Data table [name / ID] [table] at index [n]** — reads a value from a Data tab table, picked by name or (set to ID) by its ID number, which can be a variable or a calculation.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_element_by_id.png?v=2" width="372" alt="Data table ID 1 at index 0">

**Data table [ID] [n] at index [n]** — the same block set to ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_bit.png?v=3" width="509" alt="Data table name BG1 bit 0 at index 0">

**Data table [name / ID] [table] bit [0-7] at index [n]** — checks one bit of a table value.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_get_bit_by_id.png?v=2" width="473" alt="Data table ID 1 bit 0 at index 0">

**Data table [ID] [n] bit [0-7] at index [n]** — the same block set to ID.

<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_table_size.png?v=3" width="353" alt="Size of data table name BG1">  
<img src="https://raw.githubusercontent.com/wiki/NickR-Git/vcs-game-maker-absply/images/blocks/data_table_size_by_id.png?v=2" width="317" alt="Size of data table ID 1">

**Size of data table [name / ID] [table]** — number of values in the table (set to name, then to ID).
