The Data tab holds **data tables** — fixed lists of byte values (0-255 each) that your game logic can read from at runtime. A data table is read-only from inside your blocks: you set its values up front here on the Data tab, and your game reads them back by index, but never writes to them.

<img alt="Desktop 2026-10-03 5-10-54 PM-104" src="https://github.com/user-attachments/assets/7329e7ae-4571-42ab-88f3-e6555c8b493e" />

Data tables are useful for anything that's really a lookup table: level layouts, dialogue sequences, enemy spawn patterns, animation timing, or packing several true/false flags into a single byte.

Click the **+** button in the bottom-right corner to add a new table.

## Table basics

Every table has:

- **Table name** — shown in the "Data table" dropdown wherever you read from it in your blocks.
- **ID** (the badge in the card's top-left) — a permanent number, separate from the table's name or its position in the list. Use this with the "Data table ID" block (see below) when you want to choose which table to read from at runtime instead of picking a fixed one at edit time.
- **Columns** — purely a display setting for this tab, controlling how many value fields are shown per row before wrapping to the next one. It doesn't affect your compiled game at all.
- **Notes** — a free-text box between the name/columns row and the values, for reminders about the table (what each index means, which level it belongs to, and so on). Like Columns, it's only for you: it never reaches your compiled game or changes what the table does. Notes are included in the table's undo/redo history and are copied when you duplicate the table, but not by the copy/paste buttons (see below), which only carry the values, columns and value formats.

Click the chevron in the top-left corner to collapse a table down to just its name/columns row (the Notes and values are hidden until you expand it again), useful once you have several tables and want to see more of them at once. Drag the strip at the top of a card to reorder tables in the list.

## Values
<img width="892" height="209" alt="image" src="images/0d6c2d7c-97eb-4a3e-9d2d-93db3960dd5b.png" />

Each table can hold up to 256 values, shown 0-255 each. Two buttons below the grid manage them:

- **Add value** — appends a new value (0) to the end of the table.
- **Subtract value** — removes whichever value cell you last clicked into, or the table's last value if you haven't clicked into one yet.

Drag a value's index label to reorder it within its table.

### Value entry formats

Click the icon button next to a value to cycle through how that one cell is entered and displayed. This only changes how you *type* the value — the underlying byte stored in the table is always the same plain 0-255 number either way. The formats are:

1. **Decimal** (default) — a plain number field.
2. **Binary** — an 8-digit 0/1 field.
3. **Hex** — a 2-digit field.
4. **Color** — a color swatch picker, for a value that's meant to be a TIA color byte.
5. **Background** — a dropdown of every background in your project, storing whichever one you pick's ID.
6. **Player 0 animation** — a dropdown of the Sprites tab's shared animation pool, storing the position Player 0's "Animation" block would use.
7. **Player 1 animation** — the same shared animation pool, storing the position Player 1's "Animation" block would use.
8. **Sound effect** — a dropdown of your Sound tab entries.
9. **Music** — a dropdown of your Music tab's songs.
10. **Text** — a dropdown of your Text tab's entries.

These dropdown formats are a convenience for building tables that reference other parts of your project (e.g. "which background to show at each level") without having to look up and type an ID by hand.

## Card toolbar

Each table card has a row of icon buttons:

- **Undo** / **Redo** — steps back and forward through this table's edit history (name, columns, notes, values, and value formats). Each table keeps a separate undo/redo history from every other table.
- **Duplicate this table** — creates a brand new table with a copy of this one's values, columns, value formats and notes.
- **Copy this table's contents** — copies this table's values, columns, and value formats.
- **Paste copied contents onto this table** — overwrites *this* table's values/columns/formats with whatever was last copied.
- **Export to .CSV** — downloads this table's values as a single comma-separated row.
- **Import from .CSV** — replaces this table's values with numbers read from a CSV file (comma or whitespace separated). A cell that isn't a valid number becomes 0 rather than stopping the import.
- **Delete this table** — asks for confirmation, then removes the table. Only shown when there's more than one table in the project (you can't delete your last remaining table).

## Using data tables from your blocks

On the Actions tab, the Data category has blocks for reading values back out:

- **Data table [name] at index** — reads one value, picking the table by name from a dropdown.
- **Data table ID [n] at index** — same, but the table is chosen by typing its ID number instead of picking a name — useful when you want to compute which table to read from at runtime rather than hardcoding one.
- **Data table [name] bit [0-7] at index** — reads a single true/false bit out of a value, letting one byte pack up to 8 flags. Also available with the ID-based table lookup.

All of these are plain read-only lookups: nothing in your game logic can write back into a data table.

See the [Actions tab's Data category](Actions#data) for every Data block: reading a value, or a single bit of a value, out of a table - picked by name or by typing its ID.
