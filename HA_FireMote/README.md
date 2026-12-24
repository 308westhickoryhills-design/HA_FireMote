# Firemote Card (ADB mDNS)

Unofficial derivative of [PRProd/HA-Firemote](https://github.com/PRProd/HA-Firemote), v4.1.9,
commit `534986765b052095be6b6169d5fd6c96a7d524be`. GPL-3.0; see LICENSE and
UPSTREAM-README.md. Adapted for ADB mDNS by the repository owner. Version
4.1.9-mdns.2 combines the companion modules into a self-contained JavaScript
module for easy deployment. No functional changes from the preceding v4.1.9-mdns.1
trial other than bundling and the displayed version. The prior trial passed
51 local mocked browser checks; this repackaging has only been syntax-checked
and checked for zero external imports. Not yet verified on a live TV.

## Requirements

- Home Assistant with [ADB mDNS](https://github.com/stevene1919/adb_mdns) (trial
  developed against 1.0.4) installed and paired to your Android/Google TV.
- No other ADB integration is required for this card's built-in Android commands.

## Install via Home Assistant Marketplace (recommended)

1. Upload **all** files and folders from the supplied repository ZIP to this public
   GitHub repository, keeping them in the root (not nested in another folder).
2. Remove the invalid GitHub webpage resource you previously added to Home Assistant.
   Keep any original Firemote resources.
3. Home Assistant → Settings → Marketplace → Add from link.
   Paste `https://github.com/308westhickoryhills-design/HA_FireMote`, select
   Dashboard / plugin if it asks for a type, then Add and Install.
   Connect GitHub if Home Assistant prompts. The Marketplace installs the bundle and
   registers its resource itself. Refresh the dashboard after installation.
4. Add the new card named **Firemote Card (ADB mDNS)**. Choose a TV's
   ADB mDNS media_player, its family, and its model.

If installing manually instead, use the single bundled file at a local
`/local/HA-Firemote-mdns.js` resource (type JavaScript module). You can also
host it using GitHub Pages or a trusted JS CDN with the correct JavaScript
MIME type. Do not use a GitHub `/blob/` webpage or raw link that returns
plain text. Pin a release tag/commit for remote resources rather than
loading changing main-branch code into your authenticated HA browser.

## Example card YAML

```yaml
type: custom:firemote-mdns-card
entity: media_player.YOUR_MDNS_TV
device_family: chromecast
device_type: chromecast-4k
compatibility_mode: default
app_launch_1: youtube
app_launch_2: netflix
```

Copy an existing Firemote card's YAML and change its type and entity for
mDNS, removing an old android_tv_remote_entity association. The new card
and old card have distinct registrations. User-authored custom actions
that call androidtv.adb_command still need changing explicitly to
adb_mdns.adb_command with the new entity. Test regular buttons and
reconnection after debugging reappears. Do not delete legacy ADB
integrations until automations and all TV sticks have been migrated.

## Build

The root HA-Firemote-mdns.js is a generated bundle. Edit the corresponding
source/ modules first, then from this repository root run:

```sh
npm install
npm run build
```

Commit the updated source AND generated root bundle together. The checked-in
esbuild version is pinned. The vendored upstream Lit module and its source map,
all upstream launcher SVG definitions, translations and supported-device
definitions are available in source/. Upstream references and license are
retained. Do not remove the license or corresponding source when publishing.

For releases, update the version in source/HA-Firemote-mdns.js, package.json
(and build banner), rebuild the bundle, then publish the commit and a tagged
GitHub release. Marketplace can manage updates from this repository.
See [Marketplace repository layout](https://contributors.home-assistant.io/marketplace/reference/repository-structure/).
