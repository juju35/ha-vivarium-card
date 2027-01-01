# Changelog

## 1.1.0 - 2027-01-01

### Features
- **`animations: false`**: stops everything that moves in one card, its animations and its transitions, and keeps its states and its buttons. In YAML and in the visual editor, for the full card and the mini card. Nothing changes without it, and the reduced motion setting of the system still stops them everywhere.

### Performance
- The JavaScript files of the release are minified: they are about a quarter smaller, so dashboards download and read them faster. Nothing else changes.

## 1.0.11 - 2026-12-27

### Fixes
- With the classic header (`illustration: false`), a page scrolled to its end no longer moves up when the card is drawn again.

## 1.0.10 - 2026-12-10

### Fixes
- Translations: a card built before its language had loaded (masonry view, a cached view, a cold start of the Home Assistant app) now switches to its language once the file is in, instead of staying in English; a language file that fails to load is fetched again a few times; the language picked in Home Assistant is fetched at once too. The visual editor's labels and options follow as well.
- Buttons (equipment controls, popup Cancel / confirm): an outline on a see-through face instead of a tinted face, the active one outlined and written in the accent color, as on the other ha-* cards; same size.

## 1.0.9 - 2026-12-10

### Fixes
- Status pill: placed again whenever the card's width changes, even by a fraction of a pixel. The width was rounded, so a card crossing a CSS breakpoint by a quarter of a pixel kept the old placement, the title cut beside the label.
- Status pill: a title or a label cut by less than a pixel is now seen — their whole widths are measured from their text (fractional), not from the whole-pixel scroll and client widths.

## 1.0.8 - 2026-12-03

### Fixes
- **Child devices** (Home Assistant 2026.12 splits multi-outlet and multi-channel devices of Matter, ZHA, HomeKit and UniFi into child devices): an entity whose child device has no area of its own takes the area of its parent device in the area discovery, so it no longer drops out of its room.

## 1.0.7 - 2026-11-27

### Fixes
- Idle states use the theme's secondary text colour (`--secondary-text-color`), like every ha-* card.
- Tiles have the 10 px corner radius shared by the ha-* cards.

## 1.0.6 - 2026-11-24

### Maintenance
- The card source is split into ES modules: `src/` (entry `src/index.js`), cut at its sections, with the translations in one file per language (`i18n/<lang>.js`). `scripts/bundle.mjs` concatenates them back, in their original order, into the same single file and per-language files as before; the tests evaluate that bundle.

## 1.0.5 - 2026-11-22

### Performance
- Card picker: the previews are back (`preview: true`), and light. Each card's preview is drawn only once it scrolls into view of Home Assistant's card picker, which otherwise builds the preview of every card at once: until then it holds Home Assistant's state (no render, no history request, no animation). On a dashboard or in the card editor the card is drawn as before.

## 1.0.4 - 2026-11-22

### Performance
- Card picker: the cards no longer ask Home Assistant for a live preview (`preview: false` in `window.customCards`). The picker drew every card at once (history requests, animations), which made the list slow to open; it now shows each card's description instead.

## 1.0.3 - 2026-11-20

### Fixes
- Illustrated header: the status pill sits on the title's row, right after the title, as on the other ha-* cards (it was in the top right corner with the detail button); when the whole title and the pill's whole label do not fit side by side, it takes its own line under the subtitle, or shows its dot alone (measured, in every language, also once Home Assistant's card has rendered).
- Detection: `led`, `prime` and `hydra` are recognized as light words only as whole words — a switch named "… enabled", "… scheduled" or "… primed" is no longer taken for the light.
- Auto mode no longer throws when Home Assistant gives no entity registry.

### Performance
- Cards set by `area`: the entities of the area are gathered once per registry change, not on every state change of Home Assistant (the whole entity registry was scanned each time).

## 1.0.2 - 2026-11-18

### Fixes
- Editor: the `auto` illustration theme label no longer mentions the sun.

## 1.0.1 - 2026-11-18

### Fixes
- Illustrated header: `auto` now follows the Home Assistant theme alone — a light theme keeps the day picture after sunset, a dark theme still shows the night one.

## 1.0.0 - 2026-11-17

### Features
- First release: **Vivarium Card** (`custom:vivarium-card`) and **Vivarium Mini Card** (`custom:vivarium-mini-card`) for a reef or freshwater aquarium, a terrarium or a turtle tank (`kind`).
- Animated tank as the illustrated header (90 px on its substrate strip): reef fish and corals or a planted freshwater tank, following the light (night when off, moonlight when dimmed, fluorescent corals in a reef), the filter and air pump (bubbles, drift), CO₂, the heater, the wave pump and the feeder (falling flakes); still fish and clouded water when the tank is in trouble.
- Terrariums: air, hot spot, cool side, humidity and UV index gauges with the ideal ranges of each animal; basking lamp, UVB lamp, heat mat and mister as tiles and buttons; 11 animated habitats (desert with a bearded dragon, rainforest with dart frogs, leopard gecko, panther chameleon, ball python, tarantula, stick insects and mantises, crested gecko, paludarium, hermit crabs, Hermann's tortoise) where the basking spot, the UVB tube, the mist and the heat mat follow the equipment.
- Turtle tanks (red-eared sliders, musk turtle) with their water and basking spot, and the axolotl's cold freshwater tank.
- Detailed animals that move: fish beat their tail and flutter their fins, lizards, tarantula, crabs and tortoises walk, the chameleon creeps and shoots its tongue, frogs hop, the python breathes.
- 18 themed aquarium scenes besides the reef and the planted tank (`scene`): iwagumi, Amazon blackwater, Lake Malawi, Lake Tanganyika, shrimp, betta, goldfish, brackish mangrove, garden pond, SPS reef, soft corals, nano reef, seahorses, jellyfish, predator lagoon, wreck and treasure, abyss and arctic ice, chosen in the options or from the name of the tank.
- Entities discovered from an area, from devices or from the aquarium integrations (EHEIM Digital, Red Sea ReefBeat, Neptune Apex, Chihiros, Seneye, Reef-Pi, Juwel HeliaLux, Mobius, ESPHome…), whatever their language; each one can be set in the options.
- Equipment tiles, water quality gauges with reef and freshwater ideal ranges (units converted), advice, feed / light / filter / CO₂ / air pump buttons with a confirmation before stopping the filter, collapsible sections, detail button on the mini card, visual editor and 22 languages.
