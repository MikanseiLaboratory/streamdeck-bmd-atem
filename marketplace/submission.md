# Marketplace submission kit

Requirements map: <https://docs.elgato.com/guidelines/stream-deck/plugins/> and
<https://docs.elgato.com/guidelines/products/>.

`node tools/marketplace/check-marketplace.mjs` re-checks the machine-verifiable rows.

## Compatibility

| Field | Value |
| --- | --- |
| Stream Deck | 7.1 or later |
| Windows | 10 or 11, 64-bit |
| macOS | 13 Ventura or later (x86_64 build, Rosetta on Apple Silicon) |
| ATEM | any switcher reachable over the network |

## Package

`package.yml` builds the Windows and macOS binaries, the property inspector, runs
`streamdeck validate` and packs `dist/streamdeck-atem-plugin`. DRM is applied when Maker Console
processes the upload, not when packing, so the uploaded file is plain. After uploading, open
**Versions** → the new version → download the DRM-protected build and install it once on both
platforms before publishing.

## Listing media

| Slot | File |
| --- | --- |
| App icon 288×288 | `marketplace/app-icon-288.png` |
| Thumbnail 1920×960 | `marketplace/thumbnail-1920x960.png` |
| Gallery 1 | `marketplace/gallery-1-tally-1920x960.png` |
| Gallery 2 | `marketplace/gallery-2-dials-1920x960.png` |
| Gallery 3 | `marketplace/gallery-3-functions-1920x960.png` |

## Fields

- Name — `ATEM Remote`
- Price — free, or one that matches any other storefront
- Tags — Stream Deck, Windows, macOS, Stream Deck XL, Stream Deck +, video, live production
- Additional links — repository and issue tracker

## Open items

- The macOS build is x86_64 only. Adding `aarch64-apple-darwin` and a `lipo` step to
  `package.yml` would ship a universal binary, like the vMix, OBS and HyperDeck plugins.
- A demo video may be requested because the plugin depends on external hardware.
