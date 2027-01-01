## 2.1.4 - Settings Checkbox Fix

- Fixed an error that could occur when opening the settings on Retail and WoW Forever.

## 2.1.3 - Translation Update

- Added missing translations for the pending combat and key conflict messages in German, Spanish, Italian, Portuguese, Russian, Korean, and Chinese.

## 2.1.2 - Current Classic Patch Compatibility

- Updated compatibility for Classic Era 1.15.9, Burning Crusade Classic 2.5.6 and Titan Reforged 3.80.2.

## 2.1.1 - WoW 12.1.7 Compatibility

- Updated compatibility for WoW 12.1.7.

## 2.1.0 - WoW 12.1.5 Compatibility

- Updated compatibility for WoW 12.1.5.

## 2.0.9-beta.1 - Experimental WoW Forever Support
- Added experimental WoW Forever support.


All notable changes to PVPTabTarget will be documented in this file.
- Experimental beta; in-game validation is pending.

## 2.0.8 - Retail and Classic Downloads

- The CurseForge release is now listed for every supported game version, including WoW 12.0.7, 12.1, and the Classic flavors.

## 2.0.7 - Official Classic Support

- Added support for Mists of Pandaria Classic and Titan Reforged.
- Added support for Burning Crusade Classic Anniversary, Classic Era, Hardcore, and Season of Discovery.

## 2.0.6 - WoW 12.1 Compatibility
- Confirmed compatibility with WoW patch 12.1.
- Added Interface 120100 support.

## [2.0.5] 
- Update addon for 12.0.7

## [2.0.4] - 2026-04-20

- Update addon for 12.0.5

## [2.0.3]

- Enhance keybinding functionality and settings normalization for PVPTabTarget
- Add pending combat messages and handle keybind conflicts in PVPTabTarget

## [2.0.2] - New Logo

- Update PVPTabTargetLogo.tga with new logo design

## [2.0.1] - Minor Changes

- Update interface version and increment addon version to 2.0.1

## [2.0.0] - Major Refactor

### Added

- **Ace3 Framework Integration**: Full rewrite using AceAddon-3.0, AceEvent-3.0, AceConsole-3.0, AceTimer-3.0, AceDB-3.0, AceDBOptions-3.0, AceLocale-3.0
- **Profile System**: Per-character or shared profiles with copy, reset, and delete support via AceDB/AceDBOptions
- **Localization**: Full translations for 10 languages - English, French, German, Spanish, Portuguese (BR), Russian, Korean, Chinese Simplified, Chinese Traditional, Italian
- **Tabbed Settings UI**: Reorganized settings into Targeting, Keybinds, Appearance, and Profiles tabs
- **Automatic Migration**: Existing settings from v1.x are automatically imported into the new profile system

### Changed

- Replaced manual event frame with AceEvent-3.0 for cleaner event handling
- Replaced manual slash commands with AceConsole-3.0
- Replaced raw `C_Timer.After` with AceTimer-3.0 `ScheduleTimer`
- Replaced flat SavedVariables with AceDB-3.0 profile database
- Improved UI/UX with better organization, descriptions, and color coding
- Settings panel now refreshes live status display

### Removed

- XML-based event frame (`PVPTabTargetFrame`) - no longer needed with AceAddon lifecycle

## [1.2.0]

### Added

- CurseForge project integration (ID: 1442795)
- Addon icon (PVPTabTargetLogo)

### Changed

- Simplified .toc file by removing redundant localized category entries

## [1.1.0]

### Added

- Minimap button with LibDBIcon support
- Option to hide/show minimap button in settings
- Settings panel accessible via minimap button click

### Changed

- Improved settings UI organization

## [1.0.0]

### Added

- Initial release
- Smart TAB targeting based on zone type
- Automatic switching between player-only targeting (PvP) and all enemies (PvE)
- Zone detection for battlegrounds, arenas, and world PvP areas
- Manual override options in settings
