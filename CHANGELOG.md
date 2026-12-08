# Changelog

All notable changes to the **AltTabs** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.0] - 2026-12-08

Merged into the Windhawk catalog in [windhawk-mods#8445](https://github.com/ramensoftware/windhawk-mods/pull/8445).

### Added
- **Hotkey Modifier**: New "Hotkey modifier" setting to use Ctrl instead of Alt ([windhawk-mods#8440](https://github.com/ramensoftware/windhawk-mods/issues/8440)).
- **Hotkey Keys**: New "Hotkey keys" setting to pick which keys open the list. Letters, digits and `` ` `` work. The default is still Q and `` ` ``.
- **Switch on Release**: New "Switch on release" setting. When it's on, letting go of the modifier switches to the selected tab, like Alt+Tab. It's off by default, because typing to filter doesn't work with it on ([windhawk-mods#8439](https://github.com/ramensoftware/windhawk-mods/issues/8439)).

### Fixed
- **Browser Menu Highlight**: Releasing Alt after opening the list no longer highlights the browser's menu button.

## [1.4.0] - 2026-12-06

### Added
- **Font Settings**: The list's font can be changed in the mod settings, and tab titles are now regular weight by default. Turn on "Bold tab titles" for the old semibold look ([windhawk-mods#8382](https://github.com/ramensoftware/windhawk-mods/issues/8382)).

## [1.3.0] - 2026-12-04

### Added
- **Tab Icons**: Each tab in the list shows its site's favicon, copied from the browser's tab strip.

### Fixed
- **Memory Usage in Titles**: When the browser adds a tab's memory use to its name (e.g. `Facebook - Memory usage - 496 MB`), it's removed, so the title and site label are right.

## [1.2.0] - 2026-11-24

### Changed
- **Mod ID**: The Windhawk mod ID is now `alttabs`, since the mod no longer adds tabs to Alt+Tab. If you installed an earlier version as a local mod, remove it after installing this one, so that both don't run.
- **Native Tab Strip Only**: Tabs are read from the browser's tab strip with a search that skips web page content. Previously, tab widgets inside web pages could show up as extra entries (e.g. 14 entries for a 5-tab window).
- **Browser-Only Hotkeys**: `Alt + Q` and ``Alt + ` `` are only taken over while an enabled browser is focused. `AltGr` (Ctrl+Alt) combinations are left alone, so e.g. `AltGr + Q` still types `@` on German layouts.
- **Site Labels**: The label next to a tab is the site name from the end of its title (e.g. `YouTube`), instead of a guessed `.com` domain.
- **Mod Settings**: "Group tabs by site" now works. Removed the Vivaldi setting, since its tab bar is a web page.

### Added
- Scrolling with the selection, `Page Up` / `Page Down`, the mouse wheel, and a scroll bar.
- `Shift + Alt + Q` cycles backwards, `Ctrl + Backspace` clears the filter.
- Multi-word filtering, a match count, and a marker for the current tab.
- The switcher opens with the tab after the current one selected, so `Alt + Q`, `Enter` switches to another tab.
- DPI scaling, and keeping the switcher inside the browser's monitor.
- Touchpad scrolling.

### Fixed
- The keyboard hook runs on its own thread, so UI Automation calls can no longer delay keyboard input system-wide.
- The switcher takes the focus reliably. If Windows still refuses, it closes instead of staying on top without focus.
- Windows without a tab strip, such as app windows, open right away instead of after retries, and a browser that stops responding is given up on after 2 seconds.
- `Alt + F2` no longer opens the switcher, and `Alt + \` isn't taken over anymore.
- Clicking a row in the lower part of the list selected the wrong tab.
- Clicking another app while the switcher was open tried to pull the focus back to the browser.
- `Alt + F4` destroyed the switcher window, after which the hotkeys stopped working.
- Titles containing `&` were drawn with an underlined letter.
- UI Automation objects were released after COM was uninitialized on exit.

## [1.1.1] - 2026-11-04

### Added
- **Dual Universal Shortcuts**: Support for both `Alt + Q` (universal on all physical keyboards without Shift) and `Alt + ` ` / `Alt + ~`.
- **Fallback Browser Card**: Added automatic window title fallback to ensure HUD always displays even before Chromium builds the accessibility tree.
- **Activation Guard**: Added 400ms dismissal protection against premature keyup / Alt-release focus transitions.
- **Comprehensive Documentation**: Complete overhaul of README, installation guides, architecture diagrams, and security policy.

### Fixed
- **Keyboard Hook Registration**: Replaced `GetModuleHandleW(nullptr)` with DLL module handle `HINST_THISCOMPONENT` (`&__ImageBase`), resolving hook installation rejections on Windows.
- **COM Initialization**: Initialized COM Apartment (`CoInitializeEx`) on dedicated Win32 worker thread, resolving `CO_E_NOTINITIALIZED` (`0x800401F0`) errors.
- **Hook Blocking**: Replaced synchronous UI calls in the low-level keyboard hook callback with non-blocking `PostMessageW`.

## [1.1.0] - 2026-11-04

### Added
- **Floating Tab Switcher HUD**: Dedicated Win32 dark-mode HUD window with Windows 11 rounded corners.
- **Real-Time Fuzzy Search**: Filter open tabs as you type.
- **Domain Tagging**: Automatic extraction and tagging of root website domains.
- **Direct Tab Activation**: Multi-tier pattern activation via `IUIAutomationSelectionItemPattern` and MSAA fallbacks.

## [1.0.0] - 2026-11-03

### Initial Release
- Proof of concept for Chromium tab switching in Windows.

