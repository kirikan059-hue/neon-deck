# Neon Deck

A violet-black theme for the Steam desktop client, built on [Millennium](https://steambrew.app).
Animated aurora canvas, glass chrome, glowing focus rings, springy game cards, and a
gamepad-inspired layout for the library.

![Neon Deck](banner.jpg)

## Features

- **Animated canvas** — a slow (52 s) violet aurora drifts behind every tab; web content
  views are tinted on the frame layer, so the store, community and library share one palette.
- **Cards that feel physical** — spring easing on hover, a rotating masked conic frame,
  artwork sheen, and a readable caption gradient over bright capsule art.
- **Sidebar rows with the same language** — the game list shifts, glows and pulses on hover.
- **Chrome** — violet gradient top/bottom bars with a travelling light line, accent underline
  on the active nav tab, glass sidebar.
- **Typography** — shelf headers use an animated gradient text fill (`background-clip: text`).
- **Store & community** — tinted page backgrounds, glass capsules and cards, accent links
  and buttons.
- **Big Picture** — palette, glass backdrop and focus ring are themed for gamepad mode.
- **Respectful motion** — every animation is disabled under `prefers-reduced-motion: reduce`.

## Install

1. Install [Millennium](https://steambrew.app) for your platform.
2. Put this folder where Millennium looks for themes:
   - Windows: `%STEAM%/millennium/themes/neon-deck`
   - Linux: `~/.steam/steam/steamui/skins/neon-deck`
3. Restart Steam, open **Millennium → Themes**, pick **Neon Deck**.

Millennium reads theme CSS at client start-up, so a restart is required after editing files.

## Customize

All colours, radii and easings live in the `:root` block at the top of `webkit.css`:

| Variable | Meaning |
| --- | --- |
| `--nd-bg`, `--nd-bg-soft` | page background stops |
| `--nd-surface*`, `--nd-sidebar*` | panel and sidebar gradients |
| `--nd-accent`, `--nd-accent-soft`, `--nd-accent-tint` | violet ramp |
| `--nd-r-card`, `--nd-r-panel`, `--nd-r-control` | radii |
| `--nd-spring`, `--nd-ease` | motion curves |

Change the two aurora keyframes (`nd-drift`, `nd-veil`) to retune the animation speed.

## Structure

```
neon-deck/
├── skin.json          # Millennium manifest
├── webkit.css         # the whole theme, sectioned and commented
├── banner.jpg         # banner artwork
├── README.md
└── LICENSE
```

## Compatibility

Built and checked against Steam client build `1794536281` (Windows, Russian UI).
Steam ships hashed class names that change between builds; the theme targets the stable
semantic ones (`LibraryItemBox`, `PortraitImage`, `ShowcaseHeader`, `TopBar`,
`GameListHomeAndSearch`, `ReactVirtualized__Grid__innerScrollContainer > .Panel`, …).
If an update renames something, the corresponding section simply stops matching — patch the
selector list in `webkit.css`, nothing else depends on it.

Known limits:

- The frost/veil is painted with a fixed pseudo-element, so it sits above dialogs; it is
  transparent to input (`pointer-events: none`), but a modal opened over it will be tinted.
- Big Picture is themed conservatively — that UI is a separate frontend and not every
  surface is exposed to CSS.
- The banner (`banner.jpg`) is generated artwork, not a screenshot. Add your own screenshots if you publish the theme.

## License

MIT — see [LICENSE](LICENSE).
