# Österreichische Post Parcel Tracker

<!-- ha-marketplace:exclude-start -->
[![Release](https://img.shields.io/github/v/release/ha-parcel-integrations/ha-oesterreichische-post.svg)](https://github.com/ha-parcel-integrations/ha-oesterreichische-post/releases)
[![Downloads](https://img.shields.io/github/downloads/ha-parcel-integrations/ha-oesterreichische-post/total.svg)](https://github.com/ha-parcel-integrations/ha-oesterreichische-post/releases)
[![Marketplace](https://img.shields.io/badge/Marketplace-Default-41BDF5.svg)](https://hacs.xyz)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
<!-- ha-marketplace:exclude-end -->

> 📦 Part of [**ha-parcel-integrations**](https://ha-parcel-integrations.github.io/), a family of package-tracking integrations for Home Assistant that all publish the same parcel format, statuses and events, so they plug into cross-carrier automations and the optional [Parcel Aggregator](https://github.com/ha-parcel-integrations/ha-parcel-aggregator). Browse the other carriers on the website.
>
> 💬 Questions or feedback? Join the discussion on the [Home Assistant community](https://community.home-assistant.io/t/packages-postnl-dhl-nl-dpd-and-gls-parcel-integration/112433/).

A custom Home Assistant integration that tracks your [Österreichische Post](https://www.post.at) (Austrian Post) parcels. No account and no API key are needed — you enter the tracking number yourself, just like on the Post website.

> ⚠️ **Pre-1.0 release.** Real Austrian parcels have now been tracked, but two
> things are still open:
>
> - whether weight is in **kilograms** and dimensions in **centimetres** (both
>   assumed);
> - whether `ALLES_POST` and `NOTIFIED` land in the right canonical status.
>
> Each of those logs a one-shot warning with a ready-made issue link the first
> time a real parcel hits it, and an unmapped status reports **`unknown`**
> rather than a wrong one. If you see one,
> [please report it](https://github.com/ha-parcel-integrations/ha-oesterreichische-post/issues/new?template=unrecognised_status.yml)
> — that is what finishes this integration.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Options](#options)
- [Dynamic polling](#dynamic-polling)
- [Removal](#removal)
- [Sensors](#sensors)
- [Parcel status reference](#parcel-status-reference)
- [Events](#events)
- [Services](#services)
- [Examples](#examples)
- [Debugging](#debugging)
- [Troubleshooting](#troubleshooting)
- [Related integrations](#related-integrations)
- [Disclaimer](#disclaimer)
- [Contributing](#contributing)
- [License](#license)

## Features

- Track any number of Österreichische Post parcels by tracking number — no account needed
- Per-parcel sensor with the canonical status (`registered` / `in_transit` / `out_for_delivery` / `delivered` / …), the carrier's own status text, the expected delivery window and a tracking deep-link
- Summary sensors: incoming parcels, next delivery, recently delivered parcels
- Read-only **Deliveries** calendar with the expected delivery windows
- `oesterreichische_post.track_parcel` / `oesterreichische_post.untrack_parcel` services, so a dashboard button can add a parcel, and `oesterreichische_post.update_contents` to note what is in one
- Events + device triggers for no-code automations (parcel registered, status changed, delivered, delivery time changed)
- Opt-in per-parcel status history
- Manual refresh button and a diagnostic last-update sensor

## Requirements

- An Österreichische Post parcel and its tracking number (from the shipping
  confirmation email, the parcel label or the missed-delivery card) — no account
  needed. Both Post's own numbers and international UPU codes (`RR123456789AT`)
  work.

<!-- ha-marketplace:exclude-start -->
## Installation

### Marketplace (recommended)

1. Open the Marketplace and search for **Österreichische Post**.
2. Install it and restart Home Assistant if it asks you to.

Or click the button below to open it directly in the Marketplace:

[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ha-parcel-integrations&repository=ha-oesterreichische-post&category=integration)

### Manual

Copy `custom_components/oesterreichische_post` into your `config/custom_components/` folder and restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=oesterreichische_post)

Or set it up by hand: add the integration via **Settings → Devices & Services → Add Integration → Österreichische Post**. There is nothing to fill in: the hub is created immediately (Österreichische Post tracking needs no account).

Then add parcels via the integration's **Configure** dialog, the [`oesterreichische_post.track_parcel`](#services) service, or a [dashboard button](examples/dashboards/add_parcel_card.yaml). The tracking number is on your shipping confirmation email, the parcel label or the missed-delivery card. It is checked with Post as you add it, so a typo is caught right away — but a number Post does not know *yet* is accepted, because that is simply a parcel nobody has scanned so far.

## Options

Open **Configure** on the integration entry:

| Section | Option | Default | Description |
|---|---|---|---|
| Parcels | Add / remove | — | Manage the tracked tracking codes. Changes apply immediately, no restart. |
| Delivered parcels | Filter by / amount | last 7 days | How long delivered parcels stay visible on the delivered sensor. |
| Parcel history | Include status history | off | Adds a `history` attribute per parcel with each status update. |

## Dynamic polling

Instead of polling Österreichische Post at the same rate around the clock,
the integration adjusts its own cadence to what your tracked parcels are
actually doing:

- **Quiet hours** — no polling between 00:00–06:00 local time, aside from one
  catch-up check at each end of that window (around midnight and around 6
  AM).
- **Hot (every 15 minutes)** — as soon as a tracked parcel is
  `out_for_delivery`, starting an hour before its expected delivery time (or
  immediately if no time is known).
- **Mid (every 45 minutes)** — any other in-progress parcel.
- **Fully stopped** — nothing is tracked, or every tracked parcel has been
  delivered. Adding a parcel back (via the options dialog, the
  `oesterreichische_post.track_parcel` service, or a dashboard button)
  resumes polling immediately.
- A small, fixed per-hub offset is added on top, so not every Österreichische
  Post hub out there polls at exactly the same second.

This is not user-configurable — it is the only polling behaviour this
integration has.

## Removal

Standard HA removal applies: **Settings → Devices & Services → Österreichische Post → ⋮ → Delete**. Nothing is stored on Österreichische Post's side.

## Sensors

| Entity | Description |
|---|---|
| `sensor.osterreichische_post_incoming_parcels` | Number of active tracked parcels, full list under the `parcels` attribute |
| `sensor.osterreichische_post_parcel_<code>` | One per tracked parcel; state is the canonical status, attributes carry the full normalised parcel |
| `sensor.osterreichische_post_next_delivery` | Earliest expected delivery moment across all active parcels |
| `sensor.osterreichische_post_en_route_to_pickup_point` | Incoming parcels that are heading for a pickup point and have not arrived yet |
| `sensor.osterreichische_post_awaiting_pickup` | Incoming parcels that are ready to collect at a pickup point |
| `sensor.osterreichische_post_delivered_parcels` | Recently delivered parcels (see the retention option) |
| `calendar.osterreichische_post_deliveries` | Read-only calendar of expected deliveries, no extra API calls |
| `sensor.osterreichische_post_last_successful_update` | Diagnostic: when Österreichische Post was last polled successfully |

A delivered parcel moves from its per-parcel sensor to the delivered sensor automatically.

## Parcel status reference

The `status` field is the carrier-agnostic enum shared by the whole integration family:

| Status | Meaning |
|---|---|
| `registered` | Announced, label printed, or not yet scanned |
| `in_transit` | In the sorting network, customs included |
| `out_for_delivery` | With the courier today |
| `at_pickup_point` | Waiting for you at a branch, post partner, pickup station or locker |
| `delivered` | Delivered, including left at your agreed *Wunschplatz* |
| `returning` | Going back to the sender |
| `problem` | Post reports a delay, an interruption or that you could not be reached |
| `unknown` | A status we have not mapped yet — please report it |

Post's own human-readable text is always available as `raw_status`.

## Events

The integration fires these on the event bus (also available as device triggers on the Österreichische Post device):

| Event | When |
|---|---|
| `oesterreichische_post_parcel_registered` | A new parcel appears in the active list |
| `oesterreichische_post_parcel_status_changed` | A parcel's canonical status changes (`old_status` / `new_status` in the payload), except the final hop to delivered |
| `oesterreichische_post_parcel_delivered` | A parcel is delivered |
| `oesterreichische_post_parcel_delivery_time_changed` | The expected delivery window changes |

Every payload is the full normalised parcel plus the hub's `device_id`. Events are suppressed on the first refresh after start-up.

## Services

| Service | Fields | Description |
|---|---|---|
| `oesterreichische_post.track_parcel` | `tracking_code`, `contents` (optional) | Start tracking a parcel |
| `oesterreichische_post.untrack_parcel` | `tracking_code` | Stop tracking a parcel |
| `oesterreichische_post.update_contents` | `tracking_code`, `contents` | Set, replace or clear (empty text) a note on what is in a parcel |

The `contents` text is stored locally, never sent to Post, and fills the parcel's `contents` field; it titles the parcel's calendar event and shows on the next-delivery sensor.

## Examples

Ready-to-paste automations and dashboard snippets live in [`examples/`](examples/), including tracking a new parcel straight from a dashboard.

### Community Lovelace cards

Third-party cards that work with this integration's sensors:

- [jonisnet/ha-parcel-card](https://github.com/jonisnet/ha-parcel-card)
- [klaptafel/ha-package-tracker-card](https://github.com/klaptafel/ha-package-tracker-card)

## Debugging

```yaml
logger:
  logs:
    custom_components.oesterreichische_post: debug
```

## Troubleshooting

- **A parcel sits on `registered` with no details** — Post has not scanned it yet (the endpoint reports the number as empty until the first scan). It fills in automatically once the parcel enters the network.
- **A parcel shows `unknown`** — Post reported a status this integration does not map yet. The log line names it; please report it (below) and it will be mapped.
- **A warning about a status, a field or a unit** — that is this integration asking for the confirmation it still needs (see the early-release note above). Please [open an issue](https://github.com/ha-parcel-integrations/ha-oesterreichische-post/issues/new?template=unrecognised_status.yml) with the logged line.
- **A pickup parcel shows a code instead of a branch name** — `pickup_point` currently passes Post's raw branch key through; resolving it to the branch's name needs a second call and is not made yet.

## Related integrations

This integration is part of [**ha-parcel-integrations**](https://ha-parcel-integrations.github.io/) — a family of
parcel-carrier integrations that all publish the same canonical parcel format,
statuses and events.

- [**Parcel Aggregator**](https://github.com/ha-parcel-integrations/ha-parcel-aggregator) rolls every installed carrier
  up into one set of sensors.
- Browse [the organisation](https://ha-parcel-integrations.github.io/) for the current list of supported carriers.

## Disclaimer

This is an independent, community-built project. It is not affiliated with, endorsed by, sponsored by, or supported by Österreichische Post, Home Assistant, or any other third party referenced in this project. Please don't contact Österreichische Post for support with this integration.

All third-party trademarks, trade names, product names, logos, and other brand assets are the property of their respective owners. References to them are solely to identify the relevant carrier or service and do not imply affiliation, sponsorship, or endorsement. Nothing in this project grants or implies any licence or right to use third-party brand assets.

This integration may rely on public, unofficial, or undocumented carrier interfaces, accessed with your own account or API key where required. These may change or be withdrawn without notice and may be subject to Österreichische Post's terms. Data is sent only to Österreichische Post's own services or those of its group; this project operates no servers of its own. You are responsible for ensuring that your use complies with applicable law and those terms. Use is at your own risk; see the [licence](LICENSE) for warranty limitations.

This integration uses the same public, keyless tracking endpoint as the Österreichische Post consumer website and app.

## Contributing

Pull requests and issues are welcome. Please open an issue before
submitting a large change.

## License

[MIT](LICENSE)
