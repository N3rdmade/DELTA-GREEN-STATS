# Delta Green Tabletop Simulator Character Sheets

Published by **Hellhorde**  
Release date: **2026-09-30**

Free to use, modify, and share provided the Hellhorde credit header remains intact in the Lua files.

## Files

- `Handler.lua` — Handler dashboard, physical dice roller, inventory/funds management, Home Time tools, equipment assignment, and Agent synchronization.
- `Agent_Red.lua`
- `Agent_Blue.lua`
- `Agent_Green.lua`
- `Agent_Purple.lua`
- `Agent_Pink.lua`
- `Agent_White.lua`

The Agent scripts are the same feature set with sheet-specific color, nameplate, and dice-tower GUID configuration.

### r74 equipment / session updates
- Failed-skill advancement is labeled as an **End Session** action; all marked failed skills improve by 1D4 and clear their marks.
- Weapon attack chat output no longer repeats ammo, fire mode, or modifier bookkeeping.
- Equipment rows include **REMOVE** and **REPLACE** controls. Removing a firearm leaves shared reserve ammunition in the Agent's caliber pool.
- Replacing an item opens the existing equipment browser filtered to its replacement class.
- Firearms browse as **Light / Medium / Heavy Pistols**, **Light / Heavy / Very Heavy Rifles**, **SMGs**, and **Shotguns**.

## Current versions

- Agent sheets: **r89**
- Handler dashboard: **v3.12**

## r89 dice and skill edits

Use Dice in the sidebar for single rolls and dice pools. Skill checks stay beside the relevant skill. The dice page loads on first use and follows the Handler’s dice refresh.

Completing a manual skill change announces the editor, skill, agent and old and new percentages in table chat. Empty entries restore the original value. Automatic improvements and rolls keep their existing messages.

## r88 sidebar

The header shows the agent name, HP, WP, SAN and BP. Settings contains theme colors and Clear Sheet. The sidebar separates Personnel, Skills, Equipment, Psychology and Disorders from Session and Home Time.

- Session shows checked skills and session totals. End Session requires confirmation from the same seat. Cancel or navigate away to dismiss it. The existing physical improvement rolls run before cleanup.
- Home Time manages personal pursuits independently. Ending a session leaves an active pursuit open.
- Session and Home Time reuse the Psychology page helper and saved subtab names. No additional objects or tags are needed.

## Updates

The existing [updater](../Updater.lua) checks main on game load. Each Agent needs one matching role tag from DG_AGENT_RED, DG_AGENT_BLUE, DG_AGENT_GREEN, DG_AGENT_PURPLE, DG_AGENT_PINK or DG_AGENT_WHITE. To retry, right-click the updater and select **Check DG Updates Now**.

## Notes

These are Tabletop Simulator object scripts. Attach the matching Agent script to each character sheet object and `Handler.lua` to the Handler dashboard object.

The scripts use shared dice storage and sheet-specific dice towers/GUIDs already configured in each file.

### r74 fixes
- Firearm replacement classes now classify pistols primarily by cartridge/profile instead of damage die. FN Five-seveN and 9mm compact pistols such as the SIG P365 are Medium Pistols.
- Fixed duplicated reserve labels such as `9x19mm RESERVE RESERVE`.
- Replace mode is locked to the original item's replacement class; backing out cancels Replace instead of exposing unrelated categories.


### r76 equipment catalog cleanup
- Selected-item details render as one field per line instead of a wrapped text blob.
- TTS equipment browsing uses Delta Green-facing top-level sections: Firearms, Melee Weapons, Heavy Weapons, Less-Lethal Weapons, Body Armor, and Other Gear.
- Other Gear uses the Agent's Handbook subsections represented by the catalog: Restraints, Communications and Computers, Surveillance, Lighting and Vision, Breaking and Entering, and Emergency and Survival Gear.
- Reusable capacity-fed weapons use loaded ammo/reserve controls; quantity is reserved for disposable/single-use weapons and munitions.
- The firearm catalog has no unmapped entries across the current base catalog plus firearm expansion.

- Body Armor now includes an **Armor Rating** filter dropdown in both Agent and Handler equipment browsers.
