# Alarmo Pro Card

**Install. Add Card. Done.** A standalone community dashboard card for [Alarmo](https://github.com/nielsfaber/alarmo) in Home Assistant. Not an official Alarmo or Home Assistant product.

> v0.1.0 is a development preview. Browser tests use a simulated Alarmo backend. Do not rely on this card for security-critical operation until you have tested your own Alarmo setup. The original Alarmo panel remains available.

[Offline interactive demo](demo.html) (simulation only).

## Install

1. Install and configure Alarmo first.
2. In Marketplace (or HACS on older installations), add `https://github.com/menokemo/alarmo-pro-card` as a custom repository, category **Dashboard**. Install Alarmo Pro Card.
3. Refresh the browser / app frontend. In a storage-mode dashboard, Marketplace automatically registers the resource. YAML-managed dashboard resources are an exception; follow the installation dialog.
4. Open **Edit dashboard → Add card → Alarmo Pro Card**. With one Alarmo entity it is selected automatically. With several, choose the desired alarm area in the visual editor. Save.

No helpers, automations, extra frontend dependencies or YAML are required for the normal installation. A public catalog listing requires separate approval; this development package is not yet listed in the default catalog.

Optional YAML (not needed in the visual editor):

```yaml
type: custom:alarmo-pro-card
entity: alarm_control_panel.alarmo
language: auto
theme: original
```

## Features

- Automatically discovers Alarmo entities from `alarmo/entities`, not from a guessed entity name.
- Renders supported arming modes from the entity feature flags. Supports Away, Home, Night, Vacation and custom bypass when available.
- Uses actual Home Assistant state for the status; never locally pretends an arm command succeeded.
- Uses `alarmo/countdown` for entry and exit timers. A missing countdown is shown as a dash.
- Uses Alarmo arm/disarm services without force, skip-delay, skip-code or sensor bypass options. PIN/password is entered on demand and is not stored in configuration or browser storage.
- Displays configured sensors and active/unavailable sensor warnings, scoped to the selected area and mode where applicable. These warnings are informational and not identical to Alarmo's readiness logic. For the original design, disarmed sensor count shows a dash, but the list remains accessible. Battery warnings are not implemented.
- Shows recent state changes from up to seven days of recorder history plus live updates, up to 20 entries. If recorder history is unavailable, the detail view says so. This is not a full audit log.
- English, Dutch and Arabic with RTL, light/dark/follow HA appearance, optional animation and expandable panels.
- Visual editor, native card-picker registration, responsive layout.

## Development

The card is written in native JavaScript web components and scoped CSS, with no external runtime dependencies. The distributable source is `dist/alarmo-pro-card.js`. Open `demo.html` for a simulated alarm (demo PIN: `1234`). No real Home Assistant instance has been tested. Test all modes, PIN requirements, single/multi-area setups, non-admin users and HACS installation before relying on the card.

## Publishing checklist

- Confirm distribution rights for the reference design, select an open-source license and add its `LICENSE` file before public release. No license has been assigned by this development package on your behalf.
- Check the name for collisions and add repository description/topics.
- Verify HACS validation and test installation using the custom repository. Create tag `v0.1.0` for a pre-release; attach `dist/alarmo-pro-card.js` to the release. A pre-release might need explicit selection in HACS; use a stable release after live testing.
- After sufficient testing and a stable release, apply for inclusion in the Marketplace/HACS catalog following the current catalog rules. Approval is not automatic.

## References

- [Home Assistant card editor and picker](https://contributors.home-assistant.io/frontend/custom-ui/card-editor/)
- [Marketplace dashboard publishing guide](https://contributors.home-assistant.io/marketplace/guides/dashboard/)
- [HACS Dashboard plugin publishing](https://hacs.dev/docs/publish/plugin/)
- [Alarmo upstream integration](https://github.com/nielsfaber/alarmo)
- [Alarmo upstream websocket interface](https://github.com/nielsfaber/alarmo/blob/main/custom_components/alarmo/websockets.py)
- [Original Alarmo card](https://github.com/nielsfaber/alarmo-card) — API reference only; independent UI implementation.