# Release notes

## 0.5.2.0

- The listing media is drawn by the repository's own build script: the background is an SVG gradient and every deck, key and label comes from the plugin's rendering code.
- The description in the manifest no longer carries the artwork note and now matches the Marketplace listing text.

## 0.5.1.0

- Marketplace compliance: the action list is now 30 entries (the guideline ceiling); hidden entries stay registered and keep their UUIDs.
- The property inspector title uses the current product name.


## 0.5.0.0

- First Marketplace release: named **ATEM Remote**, DRM protection enabled (`SDKVersion: 3`),
  requires Stream Deck 7.1 or later and macOS 13 on Mac.
- New icon set: 256/512 plugin icon, 28/56 monochrome category icon, and a 20/40 monochrome icon
  for every action instead of one shared image, plus 144 px SVG key faces.
- Behaviour, settings and action IDs are unchanged.
