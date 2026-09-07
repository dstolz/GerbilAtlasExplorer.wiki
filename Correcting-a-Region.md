# Correcting a Region

Sometimes the atlas draws a structure and this app draws it wrongly — the outline stops
short, the area is far off its mirror on the other hemisphere, or a region the plate
clearly prints has no area at all. The **fixer** is how you say so, by marking the plate
rather than by describing it in words.

You do not need a clone, a login, or any knowledge of the pipeline. You do need to be
looking at a plate and to be able to say what is wrong with it.

> **What a correction corrects.** Nothing in the app is drawn by hand. Every region is cut
> from three inputs: the **tracing** of the printed drawing, the **seeds** (the printed
> abbreviations, and the ends of the lines the atlas draws from them), and the **section
> outline**. A wrong region is one of those three being wrong. Your marks say where the
> truth is on the plate; the session that applies them works out which input is at fault
> and fixes that one. See [Data Files](Data-Files) for what each input is.

---

## Opening it

**In a browser, with nothing installed** —
[open the fixer](https://dstolz.github.io/GerbilAtlasExplorer/fixer.html). It reads the
same published data the Explorer does. **Pick** works; **Inspect**, **Recut** and **QC
image** are off, because those run the extraction itself and there is no Python behind a
static page. **Commit** works through the GitHub API with a token you supply.

**From a clone**, which is the full tool:

```
pip install -r tools/requirements.txt
python3 tools/atlasfix.py 19 --abbr S1DZ      # the plate, and the region in question
python3 tools/atlasfix.py --draft FILE        # back to a saved draft
```

It serves the page on `127.0.0.1` and opens a browser on it. Nothing leaves the machine
until you press **Commit**.

**From a phone**, with the repository on some machine on the same network:

```
python3 tools/atlasfix.py 19 --host 0.0.0.0
```

It prints the address to open. The URL carries a key minted for that run, because bound
past loopback the port is reachable by anything on the network and this writes files and
pushes branches. On a network you would not hand a shell to, tunnel instead:
`ssh -L 8770:127.0.0.1:8770 the-machine`.

**In MATLAB** — `matlab/AtlasRegionFix.m` does the same job and writes the same file.

---

## The screen

```
┌───────────────────────────────────────────────────────────────┐
│  ◀ [plate] ▶  drawing│nissl│myelin│mri     Guide   Commit     │  header
├──────────────────────┬────────────────────────────────────────┤
│  The region          │                                        │
│   [find a structure] │                                        │
│                      │                                        │
│  Mark what is wrong  │              the plate,                │
│   Pick Seed+ Seed−   │        with the tracing over it        │
│   Boundary  Extent   │                                        │
│                      │                                        │
│  The correction      │                                        │
│   [what is wrong]    │                                        │
│   Undo Clear Save    ├────────────────────────────────────────┤
│                      │  −1.85, 4.20 mm   in S1DZ    tracing ☑ │  status
│  Against the pipeline│                               extents ☑ │
│   Inspect Recut QC   │                                        │
└──────────────────────┴────────────────────────────────────────┘
```

The plate comes up in the frame the tracings are in, with the tracing over it (dashed where
the atlas prints it dashed), every region's outline as it stands, the printed labels with
the line and tip where the atlas draws one, and the section outline. A click acts, a drag
pans, the wheel or two fingers zoom, and the status bar reads the pointer in millimetres.
The checkboxes at the bottom turn the tracing and the extents off when they are in the way.

On a phone the panel becomes a sheet with one bar left up, so the plate keeps the screen.

---

## The five tools

Press **1**–**5**, or click them.

| | What it is for |
| --- | --- |
| **Pick** | Read what is there. Which face the point falls in, how big it is, which printed labels seed that face, which region holds the point today, and how far the nearest traced ink is. Start here — it usually tells you which of the four causes you are looking at. |
| **Seed +** | A point that **is** inside the region. Without a box named beside it this is a seed of its own; naming one makes it stand in for that printed box, whose own seed then withdraws. |
| **Seed −** | A point that is **not** inside it. |
| **Boundary** | A run of boundary the tracing missed, solid or dashed as the atlas prints it. Click the vertices, **Enter** or double-click to finish. Draw its ends onto the traced ink — the pipeline only bridges a 20 px gap. |
| **Extent** | The outline the region should have. Its own ring comes up as a polygon to pull into shape — drag a vertex, click an edge to add one, alt-click to delete one — or click a fresh one. |

An **Extent** is evidence, not an input: only the runs of it that lie off ink already traced
get traced, and the extents are re-cut from that. You are not drawing the answer, you are
showing where the answer is.

Write a sentence or two in **the correction** box saying what is wrong. That is what the
session applying it reads first, and it matters more than the number of marks.

**Undo** (or **Z** / **Backspace**) drops the last mark. **Save** writes the draft to a
file and **Open** reads one back, so a correction can be left half-finished.

---

## The four things that go wrong

Every correction so far has been one of these. **Pick** is how you tell them apart.

| Cause | How it looks |
| --- | --- |
| **A run of tracing is missing** | Two regions the atlas separates are one face, so one name has both and the other has a scrap — or a strip is walled off from the label that names it. The boundary's ends sit on ink. → **Boundary** |
| **A seed lands in the wrong face** | The label is printed outside its region and the line from it was misread, or the word sits on a boundary and got pulled into the neighbour. Pick puts the region's own box in a face another name letters. → **Seed +** |
| **A label was never read** | The plate prints the name and nothing seeds the face. → say so in the box; it is a label fix, not a mark |
| **An island was culled** | A structure drawn clear of the section — free of the outline — can never be named, so it has no area at all. → say so in the box |

---

## Checking it before you send

From a clone, three buttons run the real thing against your draft:

- **Inspect** — where each mark lands today, in the same sentences the applying session
  will read.
- **Recut** — applies the draft to a scratch copy and cuts the plate again, then draws the
  outlines that come back. **These are the outlines the pipeline would write.** About ten
  seconds, and it touches nothing in your working tree.
- **QC image** — writes `qc/chk_corr_<id>.png` beside the plate.

On the published page these are off and say why. You can still send a correction without
them; the session that applies it runs them and reports what it found.

---

## Sending it

**Commit** validates the draft and writes `corrections/<id>.json` on a branch of its own,
`correction/<id>`. It shows you the file first, and **dry run** there writes it under
`build/corrections/` and stops — which is the way to look at what would be sent.

From a clone it builds the branch in a temporary git worktree cut from `origin/main`, so
the checkout you are reading the plate from is untouched and the branch carries one commit.

From the published page there is no git, so it goes through the GitHub API and needs a
**fine-grained personal access token** with *Contents: read and write* on the repository.
The token is kept in your browser's local storage and never leaves it; **Forget the token**
in the panel clears it.

## What happens after you send it

Pushing that branch starts the **Apply correction** workflow. A Claude Code session reads
your file, works out which of the four inputs is at fault, fixes **that input and nothing
downstream**, rebuilds the extents and everything cut from them — the meshes, the label
volume, the tables, the pages — runs every check, writes the CHANGELOG and METHODS entries,
and opens a pull request against `main` saying what moved and by how much. Once CI is green
the pull request merges, and because GitHub Pages serves `main`, the site updates.

So the thing to get right is the marks and the sentence. You are not expected to know which
input was wrong, and you should not try to fix the drawing yourself.

---

## Where to go next

- What the region outlines are and are not: [Accuracy and Caveats](Accuracy-and-Caveats)
- The files the pipeline reads and writes: [Data Files](Data-Files)
- Something else looks wrong: [Troubleshooting](Troubleshooting)
