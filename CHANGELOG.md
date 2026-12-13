# Changelog

## 1.3.0 - 2026-12-13

### Features
- New icon, in the shared style of the ha-* integrations: a rounded tile in the colour of its family, a white pictogram that says what it does and a round badge for the detail (logo Renault + mdi:camera).

## 1.2.4 - 2026-11-22

### Maintenance
- README: a Screenshots section showing what the integration brings to Vehicle Card, light and dark (the showcase site shows them too).

## 1.2.3 - 2026-11-20

### Fixes
- A malformed Kamereon asset or rendition (not an object, renditions not a list) is skipped instead of breaking the setup.
- The debug line logged for a vehicle without picture no longer contains the full VIN or the rendition URLs.

### Maintenance
- README: links to ha-vehicle-card (formerly ha-renault-card) and `custom:vehicle-card`, and shows the Renault brand logo.
- Tests for the diagnostics URL redaction edge cases.
- Tests: `pytest-homeassistant-custom-component` pinned in requirements_test.txt (reproducible CI), raised by Dependabot (pip).
- README: the sensor's URLs and VIN are visible to every frontend user; the image entity keeps the Renault URL away from the browser.

## 1.2.2 - 2026-11-08

### Fixes
- Integration icon redrawn in the shared ha-* style (rounded yellow tile, white car glyph, camera badge), with the SVG source and `logo.png` variants added.

## 1.2.1 - 2026-11-08

### Fixes
- The setup description now mentions the image entity as well as the sensor, in every language.

## 1.2.0 - 2026-11-08

### Features
- Added an `image` entity per vehicle that serves the MyRenault picture through Home Assistant; the sensor stays.

### Fixes
- The entities now become unavailable while the Renault integration is not loaded, instead of keeping stale data.

## 1.1.0 - 2026-11-07

### Features
- Added diagnostics: the VIN, account details, tokens and the query strings of picture URLs are redacted.

## 1.0.3 - 2026-11-07

### Fixes
- The `vin` attribute is no longer written to the recorder history; it stays available in the live state.
- A sensor whose vehicle has no Renault device is now named "Renault <last 4 VIN characters> Picture" instead of showing the full VIN. Existing entity IDs are unchanged.

## 1.0.2 - 2026-11-04

### Documentation
- README: images and links use absolute URLs, so the screenshots, icons, badges and links display in HACS (relative paths broke there).

## 1.0.1 - 2026-11-04

### Features
- Added Romanian, Danish, Swedish, Bulgarian, Russian, Ukrainian, Hungarian, Slovak, Czech, Slovenian, Latvian and Greek translations.

## 1.0.0 - 2026-11-02

First stable release. No change since 0.3.5.

## 0.3.5 - 2026-11-01

### Fixes
- Home Assistant set to Brazilian Portuguese now shows the integration in Portuguese instead of English.
- Serbian: the "Available" state now agrees with the feminine entity name ("Доступна" / "Dostupna").

## 0.3.4 - 2026-11-01

### Features
- Added Italian, Dutch, European Portuguese and Polish translations.

## 0.3.3 - 2026-11-01

### Features
- Added Serbian (Cyrillic and Latin) translations.

## 0.3.2

### Fixes
- A Renault entry whose account has no vehicle (for example a second account) no longer makes the integration reload on each of its updates, again and again.

## 0.3.1

### Fixes
- The sensor name is now translated ("Espace Photo" in French, "Bild" in German, "Imagen" in Spanish) instead of always "Picture".
- When no Renault entry is loaded with vehicles (startup, reauth, Renault integration removed), the entry now shows "Retrying setup" and Home Assistant retries it, instead of showing "Loaded" with no sensor.
- The integration no longer reloads on every Renault entry update (rename, options, the first step of a reauth): only when the Renault data actually changes or the entry is removed.
- README: the sensor reports `no_picture`, not `unavailable`, when the picture data moves.

## 0.3.0

### Features
- German and Spanish translations (config flow and sensor states).

## 0.2.0

### Changes
- Minimum Home Assistant raised to 2025.8: attaching the picture sensor to the vehicle's Renault device needs it (on older versions the sensor registered without a device).
- The sensor state is now an enum, `available` / `no_picture` (translated in English and French), instead of the literal `unavailable`, which could not be told apart from Home Assistant's own unavailable state. Update automations that tested `unavailable`.
- The picture URLs are computed once and the sensor is no longer polled; `picture_large`, `picture_small` and `available_renditions` are no longer recorded in the history.
- HACS now installs the release zip instead of downloading the repository.

### Fixes
- The sensors are created even when the Renault integration is not loaded yet at startup (the platform setup is retried instead of giving up until a restart).
- The integration reloads when a Renault config entry reloads or is removed, so the sensors no longer point at a stale hub and newly added vehicles show up.
- The config flow refuses to create an entry until a Renault entry is loaded with vehicles, instead of creating one that produced no sensor.
- Debug logs now show the number of sensors and vehicles without a picture.
- README: the ha-renault-card example reflects the card's actual behaviour.

## 0.1.1

### Fixes
- The picture sensor now joins the vehicle's Renault device and is named after it ("Espace Picture"), instead of creating a separate "Renault Picture" device per vehicle. Home Assistant no longer treats device identifiers as unique across integrations, so the sensor is now linked to the Renault device directly.
- The "Renault Picture" devices created by 0.1.0 are removed at startup.
- README: the top button adds the repository to HACS (it started the config flow, which fails before the download).

## 0.1.0

### Features
- Initial release. One `sensor.<vehicle>_picture` per Renault vehicle, exposing the official MyRenault picture URL. The URL already lives in the data the core `renault` integration loads from Kamereon, so this integration reuses it: no credentials and no network calls of its own.
- The URL is published as the sensor's `entity_picture` (shown as the entity thumbnail) and in the `picture_large` / `picture_small` attributes; the state is kept short (`available` / `unavailable`) because a URL is too long for a state.
- The `available_renditions` attribute lists the raw Kamereon assets, for troubleshooting.
- English and French.
