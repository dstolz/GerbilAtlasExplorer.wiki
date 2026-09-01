# Getting Started

## Opening it

**Online** — [open the Explorer](https://dstolz.github.io/GerbilAtlasExplorer/gerbil_atlas_explorer.html).
Any modern browser. No account, no install.

**Offline** — download `gerbil_atlas_explorer.html` from the
[repository](https://github.com/dstolz/GerbilAtlasExplorer) and double-click it. The whole
atlas (all 186 plate images, the traced outlines, the skull mesh) is inside that one file,
so it works on a rig computer with no internet. It is about 20 MB, and the first load takes
a few seconds.

Nothing you do is sent anywhere. There is no server.

## The screen

Three regions:

```
┌──────────────────────────────────────────────────────────┐
│  Gerbil Atlas Explorer            Frame · Auto · About   │  header
├──────────────────┬───────────────────────────────────────┤
│  Find a structure│  Plate | Projection | 3D              │
│  At a coordinate │  Labelled | Nissl | Myelin  · Grey    │  toolbar
│  Plan a track    │  − 100% + Fit · Coords Grid Scale …   │
│                  ├───────────────────────────────────────┤
│  [search box]    │                                       │
│  system chips    │            the plate                  │  viewer
│                  │                                       │
│  result list     │                                       │
│                  ├───────────────────────────────────────┤
│  structure card  │  ← anterior  [====slider====] post. → │
└──────────────────┴───────────────────────────────────────┘
```

- **Left panel** — how you ask a question. Three modes, switched at the top:
  *Find a structure*, *At a coordinate*, *Plan a track*.
- **Right panel** — the answer, drawn. Three views, switched at the top:
  *Plate*, *Projection*, *3D*.
- **Header** — *Frame* (where zero is), the theme button (cycles **Auto** → **Light** →
  **Dark**, and remembers your choice), and *About* (the data, the method, the caveats).

On a narrow screen the two panels stack, plate first.

## The first five things to try

1. Type `MSO` in the search box and click the result. The plate opens with the medial
   superior olive circled.
2. Tick **Coords** above the plate, then move your pointer over the section. Bregma, ML and
   DV update under the plate as you go.
3. Hover one of the printed abbreviations on the drawing — it names the structure. Click it
   and the app selects it.
4. Click **Nissl**. Same level, same coordinates, the actual stained section.
5. Press **→** a few times to walk posterior, then **0** to fit the plate again.

## Where to go next

- Searching properly, including filters: [Finding Structures](Finding-Structures)
- Everything on the plate toolbar: [Reading a Plate](Reading-a-Plate)
- What the numbers mean: [Coordinates](Coordinates)
