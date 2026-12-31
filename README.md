# ha-renault-picture

<!-- ha-marketplace:exclude-start -->
[![Marketplace](https://img.shields.io/badge/Marketplace-Custom-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/)
[![HACS Validation](https://github.com/juju35/ha-renault-picture/actions/workflows/hacs.yml/badge.svg)](https://github.com/juju35/ha-renault-picture/actions/workflows/hacs.yml)
[![Validate](https://github.com/juju35/ha-renault-picture/actions/workflows/validate.yml/badge.svg)](https://github.com/juju35/ha-renault-picture/actions/workflows/validate.yml)
[![Lint](https://github.com/juju35/ha-renault-picture/actions/workflows/lint.yml/badge.svg)](https://github.com/juju35/ha-renault-picture/actions/workflows/lint.yml)
[![Release](https://img.shields.io/github/v/release/juju35/ha-renault-picture)](https://github.com/juju35/ha-renault-picture/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/juju35/ha-renault-picture/blob/main/LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/julienstep9)
<!-- ha-marketplace:exclude-end -->

<p align="center"><img src="https://raw.githubusercontent.com/juju35/ha-renault-picture/main/custom_components/renault_picture/brand/icon.png" alt="Renault Picture" width="120"></p>

<p align="center">💛 <b>Free and open source.</b> Support my work with a coffee or a <a href="https://github.com/juju35/ha-renault-picture">star on GitHub ⭐</a><br>
<a href="https://buymeacoffee.com/julienstep9"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="36"></a></p>

<p align="center">
  <a href="https://www.renault.com/"><img src="https://raw.githubusercontent.com/juju35/ha-renault-picture/main/images/renault.png" alt="Renault" width="48"></a>
</p>

Home Assistant integration that exposes the **official MyRenault vehicle picture**
as an image entity and a sensor, for every car handled by the core [`renault`](https://www.home-assistant.io/integrations/renault/) integration.

The picture URL already lives in the data the `renault` integration loads from
Kamereon (each vehicle's `PICTURE` asset). This integration only reads it and
publishes it, so it needs **no credentials** and makes **no API calls** of its own (only the image entity downloads the picture file itself).

[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=juju35&repository=ha-renault-picture&category=integration)

## Features

- One `sensor.<vehicle>_picture` per vehicle, attached to the existing Renault device
- The official picture URL as `entity_picture` (shown as the entity thumbnail) and in attributes
- One `image.<vehicle>_picture` per vehicle that serves the picture through Home Assistant
- No credentials, no extra API calls: the data comes from the `renault` integration already running
- Diagnostics with the VIN, account details, tokens and picture URL keys redacted
- English, French, German, Spanish, Serbian (Cyrillic and Latin), Italian, Dutch, Portuguese (European and Brazilian), Polish, Romanian, Danish, Swedish, Bulgarian, Russian, Ukrainian, Hungarian, Slovak, Czech, Slovenian, Latvian and Greek

## Screenshots

The official MyRenault photo of the car, shown by [Vehicle Card](https://github.com/juju35/ha-vehicle-card) in its header and above the tiles.

| Light | Dark |
|---|---|
| <img src="https://raw.githubusercontent.com/juju35/ha-vehicle-card/main/screenshots/espace.png" alt="Renault Espace with its MyRenault photo in Vehicle Card" width="400"> | <img src="https://raw.githubusercontent.com/juju35/ha-vehicle-card/main/screenshots/espace-dark.png" alt="Renault Espace with its MyRenault photo in Vehicle Card, dark theme" width="400"> |

## Supported integrations

| Integration | What it reads |
|---|---|
| <img src="https://raw.githubusercontent.com/juju35/ha-renault-picture/main/images/renault.png" alt="" width="16"> [Renault](https://www.home-assistant.io/integrations/renault/) (built in) | The vehicle details the integration already fetched (no extra API calls, no credentials), to expose the official MyRenault picture of each vehicle |

The picture is shown by [Vehicle Card](https://github.com/juju35/ha-vehicle-card), see [Use with ha-vehicle-card](#use-with-ha-vehicle-card).

## Prerequisites

- Home Assistant 2025.8 or later
- The core [`renault`](https://www.home-assistant.io/integrations/renault/) integration configured and loaded

<!-- ha-marketplace:exclude-start -->
## Installation

### Via the Marketplace (recommended)

Click the button below to add the repository directly:

[![Add to the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=juju35&repository=ha-renault-picture&category=integration)

Then click **Install** and restart Home Assistant.

Or manually:

1. Open **Settings → Marketplace → Add from link** (top right; this needs a GitHub account connected)
2. Add `https://github.com/juju35/ha-renault-picture` — Type: **Integration**
3. Open **Renault Picture** and click **Install**
4. Restart Home Assistant

### Manual

Copy `custom_components/renault_picture/` to `/config/custom_components/renault_picture/`, then restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Configuration

[![Add integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=renault_picture)

**Settings → Devices & services → Add integration → Renault Picture**. There is nothing to fill in; it finds the vehicles from the Renault integration.

### Entities

Two entities per vehicle, attached to the existing Renault device. Both become unavailable while the Renault integration is not loaded (disabled, reloading), so they never show stale data.

#### Sensor

| | |
|---|---|
| `state` | `available` / `no_picture` (kept short; a picture URL is too long for a state, and `no_picture` stays distinguishable from Home Assistant's own `unavailable`) |
| `entity_picture` | the large picture URL — shown as the entity thumbnail |
| attribute `picture_large` | large render URL |
| attribute `picture_small` | thumbnail render URL |
| attribute `available_renditions` | raw Kamereon assets, for troubleshooting |
| attribute `vin` | the vehicle VIN (not recorded in the history) |

The sensor's URLs (and the VIN) are part of its state, which every user of the frontend can read: they are kept for
[ha-vehicle-card](#use-with-ha-vehicle-card), which reads `picture_large`. Where the Renault URL should not reach the
browser, use the image entity below, served through Home Assistant's proxy.

#### Image

`image.<vehicle>_picture` serves the large picture from Home Assistant (`/api/image_proxy/...`): Home Assistant downloads it once and the browser never loads the Renault URL itself. Use it in any card that takes an image entity:

```yaml
type: picture-entity
entity: image.espace_picture
show_state: false
```

It is unavailable when the vehicle exposes no picture.

## Use with ha-vehicle-card

[ha-vehicle-card](https://github.com/juju35/ha-vehicle-card) (formerly ha-renault-card) picks the picture up automatically: it finds this integration's sensor on the vehicle's device and uses its `picture_large` URL. Leave the card's `image` option empty; set it only to override the MyRenault photo with a plain URL (the option does not render templates):

```yaml
type: custom:vehicle-card
image: /local/renault/clio.png
```

## How it works

The core `renault` integration loads each vehicle's details from Kamereon, which
include a `PICTURE` asset with `ONE_MYRENAULT_LARGE` and `ONE_MYRENAULT_SMALL`
renditions. This integration reads those straight from the loaded data
(`entry.runtime_data`), so it adds no API calls and needs no credentials. If a
future change of the Home Assistant `renault` integration moves the picture
assets, the sensor reports `no_picture` instead of breaking, and
`available_renditions` shows what the car actually exposes. While no `renault`
entry is loaded with vehicles (startup, reauth, integration removed), the entry
shows **Retrying setup** and Home Assistant retries it on its own.

To report a problem, download the diagnostics from **Settings → Devices & services → Renault Picture → ⋮ → Download diagnostics** and attach them to the issue. The VIN, account details, tokens and the query strings of picture URLs are redacted; host and path stay readable.

To debug:

```yaml
logger:
  logs:
    custom_components.renault_picture: debug
```

## Development

```bash
pip install -r requirements_test.txt && pytest
```

### Releasing

1. Bump the version in `custom_components/renault_picture/manifest.json`
2. Add a `## <version>` section at the top of [CHANGELOG.md](https://github.com/juju35/ha-renault-picture/blob/main/CHANGELOG.md)
3. Merge to `main`, then run the **Release** workflow by hand (`gh workflow run release.yml`): it creates the tag and the GitHub release with the changelog section as notes

## Translations

The integration follows the language of Home Assistant. Currently supported:

| Language | Code |
|---|---|
| English | `en` |
| Français | `fr` |
| Deutsch | `de` |
| Español | `es` |
| Српски | `sr` |
| Srpski (latinica) | `sr-Latn` |
| Italiano | `it` |
| Nederlands | `nl` |
| Português | `pt` |
| Português (Brasil) | `pt-BR` |
| Polski | `pl` |
| Română | `ro` |
| Dansk | `da` |
| Svenska | `sv` |
| Български | `bg` |
| Русский | `ru` |
| Українська | `uk` |
| Magyar | `hu` |
| Slovenčina | `sk` |
| Čeština | `cs` |
| Slovenščina | `sl` |
| Latviešu | `lv` |
| Ελληνικά | `el` |

## License

[MIT](https://github.com/juju35/ha-renault-picture/blob/main/LICENSE)

Not affiliated with Renault.

## Support

If you find this project useful, you can support its development:

<a href="https://buymeacoffee.com/julienstep9"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="50"></a>
