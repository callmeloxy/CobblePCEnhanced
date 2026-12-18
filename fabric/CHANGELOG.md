# Changelog

## 1.8.0

### Summary

This update brings CobblePCEnhanced to NeoForge. The Fabric and NeoForge versions now share the same code and have the same features, except the Trinkets belt slot, which stays Fabric only.

### Added

- Added a NeoForge version for Minecraft 1.21.1 (NeoForge 21.1.x)

### Changed

- Reorganized the mod internally so the Fabric and NeoForge versions share the same code

- Renamed the downloaded files to cobblepcenhanced-fabric-1.21.1-<version>.jar and cobblepcenhanced-neoforge-1.21.1-<version>.jar</version></version>

### Notes

- No change to features, box layout, sorting, or saved data on Fabric

- The mod ID is unchanged, so existing worlds keep their PC data

- On NeoForge, the Remote PC works when held in the main hand or off hand (Trinkets is Fabric only)

- Supported Cobblemon versions: 1.6.1 to 1.8.4

- Minecraft: 1.21.1

- Mod loaders: Fabric and NeoForge

- Full Radiant integration compatibility with Cobblemon 1.8.x has not yet been validated

Changelog

## 1.7.6

### Summary

This update adds compatibility with Cobblemon 1.8.2, 1.8.3, and 1.8.4 and makes Ctrl + Auto Type keep manually selected wallpapers on special boxes.

### Fixed

Fixed Ctrl + Auto Type resetting manually selected wallpapers on Alpha, Shiny, Radiant, and Free boxes to the default wallpaper

### Added

Added compatibility with Cobblemon 1.8.2, 1.8.3, and 1.8.4

### Changed

Changed Ctrl + Auto Type so it only applies type wallpapers to type boxes and keeps manual wallpapers on Alpha, Shiny, Radiant, and Free boxes
Updated the accepted Cobblemon version range

### Notes

No change to box layout, sorting, or saved data
Supported Cobblemon versions: 1.6.1 to 1.8.4
Minecraft: 1.21.1
Mod loader: Fabric
Full Radiant integration compatibility with Cobblemon 1.8.x has not yet been validated

## 1.7.5

### Summary

This update adds compatibility with Cobblemon 1.8.0 and 1.8.1, adapts CobblePCEnhanced to changes in the newer Cobblemon versions, and improves Pokémon storage safety when reducing the number of PC boxes.

### Added

- Added compatibility with Cobblemon 1.8.0 and 1.8.1
- Added storage checks before reducing the number of PC boxes
- Added information showing which boxes must be emptied and how many Pokémon they contain before storage can be reduced

### Changed

- Updated CobblePCEnhanced to support changes introduced in newer Cobblemon versions
- Updated Cobblemon dependencies and accepted version ranges
- Preserved compatibility with previously supported Cobblemon versions

### Improved

- Improved storage management when reducing the number of PC boxes
- Improved Pokémon safety by checking whether boxes that would be removed still contain Pokémon
- Improved storage reduction feedback so players can identify and recover Pokémon from affected boxes

### Notes

The following existing CobblePCEnhanced features have been successfully tested with Cobblemon 1.8.0 and 1.8.1:

- PC opening and interface display
- Box navigation and storage management
- Pokémon transfers between the party and PC
- PC upgrades up to the maximum tier
- Automatic sorting with `/cpe sort now`
- Pokémon organization in specialized boxes, including type, Shiny, and Alpha boxes
- Pokémon search and box renaming
- Applying and preserving custom wallpapers
- Remote PC access and Pokémon transfers for non-OP players
- Pokémon and customization persistence after closing the PC and reloading the world

Additional compatibility information:

- These features already existed in CobblePCEnhanced and were tested again for the newer Cobblemon versions
- Optional Alpha and Radiant mod integrations depend on their compatibility with the installed Cobblemon version
- Full Radiant integration compatibility with Cobblemon 1.8.0 and 1.8.1 has not yet been validated
- Supported Cobblemon versions: **1.6.1 to 1.8.1**
- Minecraft: **1.21.1**
- Mod loader: **Fabric**

## 1.7.4

### Summary

This hotfix fixes excessive background dimming on the wallpaper selection screen with Cobblemon 1.7.3 and improves rendering consistency between supported Cobblemon versions.

### Fixed

- Fixed excessive background dimming on the wallpaper selection screen with Cobblemon 1.7.3

### Improved

- Improved wallpaper selection screen rendering consistency between Cobblemon 1.6.1 and Cobblemon 1.7.3

### Notes

- Wallpaper selection, box-wide wallpaper application, and wallpaper saving remain unchanged and have been tested on both supported Cobblemon versions

## 1.7.3

### Summary

This update adds Radiant box support and improves compatibility with both Cobblemon 1.6.1 and Cobblemon 1.7.3.

### Fixed

- Fixed the Upgrade button overlapping Cobblemon 1.7.3 native PC UI elements
- Fixed Radiant Pokémon not having a dedicated special box category
- Fixed Radiant Pokémon being sorted into non-Radiant categories
- Fixed UI alignment issues caused by the updated Cobblemon 1.7.3 PC interface

### Added

- Added dedicated Radiant boxes
- Added Radiant support to the PC box mapping system
- Added Radiant support to automatic Pokémon sorting
- Added Radiant support to `/cpe sort now`
- Added Cobblemon version detection to better adapt CPE behavior depending on the installed Cobblemon version

### Changed

- Changed the box layout to include Radiant boxes after Shiny boxes and before Free boxes
- Changed automatic sort priority to support Radiant Pokémon correctly
- Changed the Upgrade button placement for Cobblemon 1.7.3 to avoid overlapping the native Cobblemon PC search and rename UI
- Changed the Upgrade button icon to a cleaner and more readable compact arrow icon

### Improved

- Improved compatibility with Cobblemon 1.7.3
- Improved compatibility while keeping support for Cobblemon 1.6.1
- Improved PC UI integration with the newer Cobblemon PC interface
- Improved box mapping, naming, and search behavior with the new Radiant box category
- Improved wallpaper and Auto Type behavior around special box categories
- Improved persistence checks for names, wallpapers, box layout, and sorting behavior

### Notes

- CobblePCEnhanced 1.7.3 has been tested with Cobblemon 1.6.1 and Cobblemon 1.7.3
- Radiant sorting requires Pokémon to have the `radiant` aspect
- A small wallpaper polish is planned for a future hotfix: Auto Type should preserve manual wallpapers on Alpha, Shiny, Radiant, and Free boxes

## 1.7.2

### Summary

This hotfix fixes Remote PC transfers for non-OP players when using the CobblePCEnhanced Remote PC.

### Fixed

- Fixed an issue where non-OP players could open the PC with the Remote PC but could not move Pokémon between their party and PC
- Fixed remote PC access keeping a permission-gated Cobblemon PC link after opening
- Fixed remote access behavior so it now preserves Cobblemon’s normal PC opening flow while still allowing valid non-OP players to manage their own PC correctly

### Notes

- This update does not change normal PC behavior
- This update only affects Remote PC access

## 1.7.1

### Summary

Small bug-fix update focused on the Remote PC item and remote PC access for non-OP players.

### Fixed

- Fixed remote PC opening with the Remote PC item for non-OP players
- Fixed behavior where remote opening could depend on the `/pc` command, causing an unknown or incomplete command error for players without permission
- Fixed the denial flow when the player does not have a valid Remote PC equipped or in hand
- Fixed the denial flow when the required PC tier is not reached

### Improved

- Improved remote PC opening so it now goes through CobblePCEnhanced internal checks before opening the PC
- Improved Remote PC usability so players no longer need to be OP if all required conditions are met
- Improved denial messages so they are now clean and explicit:
  - no valid Remote PC equipped or held
  - insufficient PC tier
  - access allowed when the required tier is reached

### Notes

- This version does not grant access to `/pc` for non-OP players
- Access remains controlled by the Remote PC item and the required PC tier

## 1.7.0

### Summary

This update makes PC upgrades and the Remote PC much more configurable on the server side.

### Added

- Added server configuration support to choose which tier is required before the Remote PC can be used
- Added separate options to enable or disable:
  - Remote PC item use in hand
  - Remote PC opening through the keybind
  - Remote PC opening through Trinkets
- Added support for changing the required item for each upgrade
- Added support for changing the required amount for each upgrade
- Added support for changing the displayed names of upgrade tiers

### Improved

- Improved Remote PC progression so it can now be reserved for a specific tier such as Nether Star
- Improved server flexibility by allowing Remote PC unlock difficulty to be adjusted without modifying the mod code
- Improved upgrade cost customization for different server economies
- Improved tier display customization by allowing displayed names to be changed without affecting internal tier identifiers

### Notes

- Internal tier IDs should not be modified in the config
- Recommended config values to customize are:
  - `displayName`
  - `cost.item`
  - `cost.count`
  - `remotePc.requiredTier`
  - `remotePc.enabled`
  - `remotePc.allowItemUse`
  - `remotePc.allowKeybind`
  - `remotePc.allowTrinket`
- By default, the Remote PC is configured to unlock at the Nether Star tier

## 1.6.0

### Summary

This update adds dedicated Alpha and Shiny boxes, while stabilizing the number of free boxes across all upgrade tiers.

### Fixed

- Fixed several wallpaper translations in French and English
- Fixed the missing direct `/cpe reload` command

### Added

- Added dedicated boxes for Alpha Pokémon
- Added dedicated boxes for Shiny Pokémon
- Added prioritized automatic sorting for Alpha and Shiny Pokémon
- Added 16 fixed free boxes for all upgrade tiers
- Added `/cpe reload`

### Improved

- Improved automatic sorting so Alpha Pokémon are now sent to Alpha boxes
- Improved automatic sorting so Shiny Pokémon are now sent to Shiny boxes
- Improved priority handling so Alpha Shiny Pokémon are sorted into Alpha boxes first
- Improved automatic mapping so Alpha, Shiny, and Free boxes are now shown more clearly
- Improved `/cpe sort preview` and `/cpe sort now` so they now include Alpha and Shiny boxes
- Improved the config reload message so it now includes the `[CPE]` prefix for clearer mod identification
- Improved free box stability so the number of free boxes now stays consistent across all upgrade tiers

### Notes

- The Nether Star tier now contains 276 boxes in total:
  - 252 type boxes
  - 4 Alpha boxes
  - 4 Shiny boxes
  - 16 Free boxes
- Alpha and Shiny boxes are intentionally not split by type in order to keep the PC readable and stable

## 1.5.0

### Summary

This update improves PC box stability and completes missing translation coverage.

### Fixed

- Fixed the PC sometimes reopening on Box 2 instead of the expected box
- Fixed unstable box return behavior after closing the box rename screen
- Fixed unstable box return behavior after closing the wallpaper picker
- Fixed unstable box return behavior after closing the Box Navigator
- Fixed Box Navigator returning to the wrong box after closing
- Fixed box return behavior when using `Go to box` from the Box Navigator
- Fixed the Remote PC keybind displaying a raw translation key
- Fixed missing keybind category translation
- Fixed missing Box Navigator help tooltip translation
- Fixed missing Remote PC requirement message translation

### Improved

- Improved first PC open behavior so it now opens on Box 1 after joining
- Improved PC reopen behavior so it now returns to the last used box during the same session
- Improved box return behavior after rename, wallpaper selection, or box navigation so it now preserves the intended box
- Improved PC behavior without requiring MCT to be installed
- Improved return flow by reducing the visible delay before restoring the correct box
- Improved French and English translation coverage
- Improved polish in the controls menu and in-game messages

## 1.4.0

### Summary

This update adds support for custom PC box wallpapers through resource packs.

### Added

- Added support for custom wallpapers loaded from resource packs
- Added automatic detection of `.png` files placed in `assets/cobblepcenhanced/textures/gui/pc/wallpapers/custom/`
- Added custom resource pack wallpapers to the wallpaper picker
- Added save support for custom wallpapers selected per box

### Improved

- Improved wallpaper customization so custom wallpapers can now be added without modifying or rebuilding the mod
- Improved separation between custom wallpapers and the public mod jar
- Improved compatibility of custom wallpapers with renamed boxes and Free boxes
- Improved wallpaper customization workflow for private packs, server packs, and personal use

### Notes

- Recommended wallpaper size: `208x189`
- Badly cropped or overly detailed images may not display cleanly behind the PC grid

## 1.3.0

### Summary

This update improves the PC interface with new wallpapers for free boxes, a box navigator, and a built-in box renaming system directly integrated into the UI.

### Fixed

- Fixed raw translation text that could appear in the wallpaper picker
- Fixed raw translation text in the renaming UI
- Fixed the Rename button in the box navigator showing a raw translation key
- Fixed box name reset behavior so it now restores the logical mapped name instead of reverting to the vanilla `Box X` name
- Fixed several compilation issues related to the wallpaper picker and box navigator during integration

### Added

- Added new wallpapers for Free boxes
- Added a box navigation button in the PC interface
- Added a small box search UI
- Added box search by number, name, type, or custom name
- Added previous / next buttons to navigate through search results
- Added a button to jump directly to the selected box
- Added box renaming from the box navigator
- Added a dedicated button to rename the currently opened box directly
- Added a reset button for box names
- Added a nametag-style icon for the rename button
- Added a help tooltip for the box navigator

### Improved

- Improved custom box name saving
- Improved custom box name persistence after closing and reopening the PC
- Improved custom box name persistence after disconnecting and reconnecting
- Improved box name reset behavior so it now restores the logical mapped name such as `Steel 2` or `Free 4` instead of reverting to the vanilla `Box X` name
- Improved the box navigator so it works without affecting the existing Pokémon search
- Improved compatibility with the existing sort buttons
- Improved the visual polish of the renaming UI
- Improved FR / EN translations for the box navigator and renaming UI

### Notes

- This update keeps the existing sorting logic intact
- Renamed boxes remain compatible with wallpapers
- Wallpapers, box navigation, and renaming were validated after closing and reopening the PC and after disconnecting and reconnecting

## 1.2.0

### Summary

This update improves Remote PC usability by adding Trinkets integration and a configurable keybind to open the PC without having to hold the item in hand.

### Added

- Added a dedicated Trinkets slot for the Remote PC
- Added a discreet icon for the remote slot
- Added a configurable keybind to open the PC while the Remote PC is equipped
- Added a clean feedback message when the player tries to use the keybind without having the Remote PC equipped

### Improved

- Improved Remote PC usability by allowing it to be used directly from its dedicated Trinkets slot
- Improved keybind safety by leaving the PC open key unbound by default to avoid conflicts with existing controls
- Improved consistency by keeping right-click behavior unchanged when using the Remote PC normally
- Improved visual polish by removing the visual cooldown after using the Remote PC

### Notes

- The wallpapers added in 1.1.0 were not modified
- The dedicated Trinkets slot is separate from other mod slots such as Academy

## 1.1.0

### Summary

This update adds a complete wallpaper system for Cobblemon PC boxes, with custom type-based textures, persistent saving, and clean integration into the PC interface.

### Added

- Added custom wallpapers for Cobblemon PC boxes
- Added textures for all main Pokémon types:
  - Fire
  - Water
  - Grass
  - Electric
  - Ground
  - Poison
  - Steel
  - Ghost
  - Fairy
  - Dark
  - Psychic
  - Ice
  - Dragon
  - Bug
  - Rock
  - Normal
  - Fighting
  - Flying
- Added wallpaper previews in the selection UI
- Added per-box wallpaper saving

### Improved

- Improved wallpaper integration in the Cobblemon PC interface
- Improved rendering of the frame around the PC box grid
- Improved wallpaper sizing to avoid UI overflow
- Improved slot border readability to keep the grid clear
- Improved wallpaper persistence when switching boxes
- Improved wallpaper persistence after closing and reopening the PC
- Improved wallpaper persistence after disconnecting and reconnecting
- Improved compatibility with the PC sorting buttons
- Improved compatibility with CobblePCEnhanced global sorting

### Notes

- This update focuses only on PC wallpapers
- The next planned update is focused on Trinkets integration for the remote item, with a quick-open keybind

## 1.0.0

### Summary

Initial release of CobblePCEnhanced, adding PC upgrades, automatic type-based organization, and core storage quality-of-life features for Cobblemon.

### Added

- Added the CobblePCEnhanced PC upgrade system
- Added multiple PC upgrade tiers
- Added increased Pokémon storage capacity through upgrades
- Added automatic Pokémon sorting by primary type
- Added type-based box mapping
- Added automatic box naming based on Pokémon type and box index
- Added support for keeping type boxes organized across upgraded PC tiers
- Added per-player PC organization support
- Added manual sorting controls
- Added search and sorting quality-of-life tools
- Added safer handling for Pokémon movement between boxes
- Added core configuration support
- Added commands for managing and debugging PC behavior
- Added English and French translation support

### Improved

- Improved the Cobblemon PC workflow for large Pokémon collections
- Improved readability of organized boxes
- Improved long-term storage management for players who collect many Pokémon
- Kept the UI close to the original Cobblemon PC style

### Notes

- This is the first stable release of CobblePCEnhanced
- The mod is designed to be installed on both client and server
- Cobblemon is required
