# Changelog

## 0.1.0-beta5 (8 December 2026)

- Match the RA Dark Theme header with 24 px buttons and 12 px icons.

## 0.1.0-beta4 (22 November 2026)

- Fixed Joomla asset URLs being rendered with `//media/`, which prevented the effects and controls from loading. Use absolute site URLs for both root and subdirectory installations.
- The corrected package and effects were confirmed working on Joomla 5.4.10. Joomla 6 installation, updates and removal still need integration testing.

## 0.1.0-beta3 (22 November 2026)

- Added a configurable annual fireworks start date and a duration of 1–24 hours from local midnight. The defaults cover all of 1 January.
- Added five public URL presets and a documentation test page for snow, the sleigh, fireworks and drone displays.
- Changed the default snow season end to 30 December UTC and aligned the sleigh with Google Santa Tracker's published 25-hour flight window.

## 0.1.0-beta2 (22 November 2026)

- Extended fireworks and the alternating drone display to all 24 hours of New Year’s Day in the visitor’s time zone.
- Added checks for 02:00, noon, the final second of 1 January and the midnight cutoff in Nepal.


## 0.1.0-beta1 (21 November 2026)

- Ported Prodockit Christmas snow, global sleigh route, New Year fireworks and
  drone displays to Joomla's Web Asset Manager and script options.
- Added seasonal settings, saved visitor preferences, reduced-motion handling
  and sound that starts muted.
- Replaced sleigh presents with walking boots tied with red and gold bows.
- Positioned accessible on/off and pause/play icons above Our Next Walks,
  with a fixed corner fallback and optional alternative positions.
- Reduced control glyphs to 18 pixels and made their colours follow the page
  palette, including theme changes while animation is paused.
- Fixed Christmas preview route progression when its diagnostic panel is hidden.
- Added local website mirroring, JavaScript and PHP behaviour checks, and
  documentation of the beta and its remaining Joomla integration checks.

- Documented RA Dark Theme as a recommended prerequisite and added beta download instructions.

## 0.1.0-dev (21 November 2026)

- Initialised the Joomla system plugin, manifest-based packaging and CI.
- Added Zensical documentation with Prodockit formatting and managed assets.
