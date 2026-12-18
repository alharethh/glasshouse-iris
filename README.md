# Iris

[![Downloads](https://img.shields.io/github/downloads/alharethh/glasshouse-iris/total?label=downloads&color=2ea043)](https://github.com/alharethh/glasshouse-iris/releases)

A home screen for LG TVs, for [Glasshouse](https://github.com/rorygallagher2024/glasshouse).

**[▶ Try it live in your browser](https://alharethh.github.io/glasshouse-iris/)** — the real thing, with example apps. Arrow keys move, Enter opens, Esc goes back.

| | | |
|---|---|---|
| ![Iris on YouTube: the eye glows red](docs/still-1.jpg) | ![Iris on Spotify: the eye glows green](docs/still-2.jpg) | ![Iris opening Spotify: the eye closes behind the logo](docs/still-3.jpg) |
| On YouTube | On Spotify | Opening Spotify |

An anime eye that glows in the colours of the app you're on. Petals drift past in the same colour, and now and then the eye blinks. Open an app and the eye closes while its logo comes forward.

It shows the apps on your own TV, in the order you set in Glasshouse, and works out each logo and its colours by itself, so there is nothing to set up. Most app icons are a logo on a coloured square: Iris takes the square away and keeps the logo, in the app's own colour.

## Try it first

[Open it in your browser](https://alharethh.github.io/glasshouse-iris/), or open `index.html` from the repo. It shows well-known streaming apps as an example. Arrow keys move, Enter opens, Esc goes back. On a TV, it shows only the apps that TV has.

## Install

In Glasshouse's dashboard, **Home → Custom → Community launchers**, or upload the release's `iris.zip` under **Home → Custom → Upload a launcher** (this needs **Install app from a URL or file** switched on, on the Apps tab).

## Using it

| | |
|---|---|
| Left / Right | move between apps |
| OK | open |
| Down | inputs, and LG's own Home |
| Home | back to the first app |

Left alone for a minute, the apps fade away, which is kind to OLED screens. The clock moves a few pixels every two minutes for the same reason.

## What it uses

- **Glasshouse's `window.Glasshouse` calls**, for the apps, inputs and opening them.
- **The TV's own app launcher (`PalmServiceBridge`)**, only to open an app without LG's loading screen, so the logo stays on screen until the app is ready. Where the TV refuses, it opens the app through Glasshouse instead.
- Pictures of the eye, with the glow laid on in each app's colour on the TV. Plain 2D drawing, so it runs on every TV Glasshouse does.

Nothing is downloaded and nothing is sent anywhere: one HTML file with its font inside, and the eye's pictures. ES5 throughout, for the older TVs' browsers.

Made on an LG C1 (webOS 6). From the same author: [Dots](https://github.com/alharethh/glasshouse-dots), [Silk](https://github.com/alharethh/glasshouse-silk), [Ink](https://github.com/alharethh/glasshouse-ink), [Horizon](https://github.com/alharethh/glasshouse-horizon), [Capsule](https://github.com/alharethh/glasshouse-capsule).

## Credits

- **Artwork: "Red Anime Eye" by Eyes Of Power, used with permission.** The eye pictures are not covered by the MIT licence, which applies to the code only; see [ARTWORK.txt](ARTWORK.txt).
- Font: [Outfit](https://github.com/Outfitio/Outfit-Fonts), SIL Open Font Licence 1.1.
- Example logos, shown only in a computer's browser: [Simple Icons](https://simpleicons.org) (CC0) and Wikimedia Commons (public domain). App names and logos are trademarks of their owners, who have no part in Iris.
