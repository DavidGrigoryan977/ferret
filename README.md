# Ferret

A lightweight, WebStorm-style code editor for macOS 13+ for reviewing code and git changes. This repository hosts release downloads only.

## Install

```bash
curl -fsSL https://github.com/DavidGrigoryan977/ferret/releases/latest/download/install.sh | bash
```

Or download a disk image and drag Ferret to Applications:

- Apple Silicon (M1 and later): [Ferret-arm64.dmg](https://github.com/DavidGrigoryan977/ferret/releases/latest/download/Ferret-arm64.dmg)
- Intel: [Ferret-x64.dmg](https://github.com/DavidGrigoryan977/ferret/releases/latest/download/Ferret-x64.dmg)

The app is signed with Developer ID and notarized by Apple. Node.js is bundled; git comes from the Xcode Command Line Tools (`xcode-select --install`). Ferret checks for updates once a day (Ferret → Check for Updates…).
