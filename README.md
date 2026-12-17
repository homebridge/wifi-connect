# Homebridge Wifi Connect

This is the WiFi setup portal for the Homebridge Raspberry Pi Image.

This is a fork of [hoobs-org/portal](https://github.com/hoobs-org/portal) and credits go to HOOBS / Michael J Kellsy for this project.

## What it does

It runs once at every boot, as `root`, and then ends.

1. It waits up to 20 seconds for a network connection (a cable or WiFi).
   - If there is a connection, it ends. Nothing else happens.
2. If a WiFi network is already saved on the device, it ends.
   - NetworkManager keeps trying a saved network by itself. Example: after a power cut the router
     may start later than the Pi. The Pi joins the network when the router is back.
3. Only when there is no connection **and** no saved WiFi network, it starts the setup hotspot:
   - a WiFi network called `Homebridge WiFi Setup (XXXX)`,
   - a web page where you pick your WiFi network and type its password.
4. When the device has joined your WiFi network, the hotspot stops and the program ends.
5. If nobody uses the setup page for 5 minutes, the hotspot stops and the check starts again at step 1.

A WiFi network that could not be joined (for example a wrong password) is not kept as saved, so the
hotspot comes back and you can try again.

## What it needs

- Node.js 20.19 or newer.
- NetworkManager (`nmcli`), `ip`, `hostapd` and `dnsmasq`, in the normal system folders.
  - `hostapd` and `dnsmasq` must not be enabled as system services. This program starts its own
    copies with its own config files while the hotspot is on, and stops them again.

```sh
sudo apt install network-manager dnsmasq hostapd
sudo systemctl disable --now dnsmasq hostapd
```

## Usage

```sh
wifi-connect [options] [start]

  -v, --version      output the current version
  -d, --debug        turn on debug level logging
  -p, --port <port>  change the port the portal runs on (default 80)
  -h, --help         display this help
```

## How it is built

- `main.js` reads the options and starts the supervisor.
- `server/supervisor.js` holds the rules from "What it does".
- `server/` is the small web server (express) behind the setup page.
- `network/` talks to the system. It runs `nmcli`, `ip`, `hostapd` and `dnsmasq`.
  - Every program is started with a list of arguments. No shell is used.
  - WiFi names, passwords and interface names are checked before they are used.
- `source/` is the setup page (Vue). `npm run build` builds it into `interface/`.

## Development

```sh
npm ci --ignore-scripts
npm run lint
npm test          # uses fake nmcli, ip, hostapd and dnsmasq programs; needs no network and no root
npm run build     # builds the setup page into ./interface
```

Every dependency has an exact version. Runtime dependencies are bundled into the published package,
so an install always gets the versions that were tested.

## Release

Releases are published to npm by the `Release` workflow (`.github/workflows/release.yml`), with npm
trusted publishing and provenance. Nobody publishes from their own machine.

- **Beta or alpha:** push to a branch named `beta-X.Y.Z` or `alpha-X.Y.Z`. Each push publishes
  `X.Y.Z-beta.N` (or `-alpha.N`) under the npm tag `beta` (or `alpha`), and makes a GitHub pre-release.
- **Stable:** set the version in `package.json` on `latest` (`npm version <version> --no-git-tag-version`),
  then publish a GitHub release with the tag `vX.Y.Z`. The workflow stops if the tag and `package.json`
  do not match. This moves the npm `latest` tag.

After a stable release, set the same version for `@homebridge/wifi-connect` in `stable/package.json` of
[homebridge-raspbian-image](https://github.com/homebridge/homebridge-raspbian-image).

The npm package must list this repository and `release.yml` as a trusted publisher (npmjs.com →
package settings), or the publish step fails.

## Legal

HOOBS and the HOOBS logo are registered trademarks of HOOBS Inc. Copyright (C) 2021 HOOBS Inc. All rights reserved.
