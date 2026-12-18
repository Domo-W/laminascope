# LaminaScope

A desktop tool that measures the basal lamina in electron micrographs: thickness, continuity, gaps and
structural irregularities, in single TEM images, across folders of images, and through SBF-SEM stacks. A
side bar searches the literature for what a flagged pattern may mean.

**Research use only, not a diagnostic device.** No number has been compared with expert measurements and no
flag has been confirmed by a pathologist. Read "What has and has not been checked" before relying on it.

## Start

```
python run_laminascope.py                         # empty window
python run_laminascope.py path/to/image.nxs       # open a file (.nxs, .tif, .png)
python run_laminascope.py path/to/stack_folder    # open the slices of one stack
```

Needs Python 3.11 with numpy, scipy, pandas, h5py, Pillow, networkx, scikit-learn and Tk (PyTorch only for
the optional detector). Images and measurements never leave the computer; the literature side bar sends
only search words.

## Using the window

Three rows of buttons follow the order of use.

1. **Open** an image, a stack folder, or saved work. The pixel size is read from the file; without
   a scale nothing is measured.
2. **Mark** the lamina: use the annotation in the file, press Detect, or paint a rough band. The band only
   says where to look. Its centre line should lie inside the lamina. If you change the band after measuring,
   press Measure again to update the numbers.
3. **Measure.** The two edges of the lamina are followed on the original image. Optionally type a
   **reference thickness** first: thickening and thinning are judged against it. Left empty, they are judged
   against the image's own median, so an evenly thick or thin image raises neither.
4. **Review.**
   - Summary tab: a table of every result (metric, result, how it is defined here) in three parts: thickness,
     features, and what was measured. Features that were found are in bold; click a row to read its
     definition in full. Notes on how far to trust the numbers are underneath.
   - Click any coloured trace: the Profile tab shows the brightness across the membrane at that exact spot
     and the two edges the thickness was measured between.
   - Flags tab: click a flag to jump to it and read what it is, which rule raised it, and what else it could
     be. Accept or reject it. Unclear stretches are numerous, so they are listed only when you tick the box.
   - Tick "segmentation" to see the pixel-level mask between the measured edges.
5. **PDF report…** writes one document and opens it: the measurements with their trust notes, an overview
   picture, a count and a close-up of every flagged site (rejected ones left out, accepted ones first), what
   each flag means, the stack and pattern results if there are any, and every paper you saved in the
   literature side bar with its authors, DOI link, the matching abstract sentences and the search that found
   it. **Export all…** writes that PDF plus tables (CSV), the segmentation and band masks (PNG), an overlay
   picture, an HTML report and a findings file. **Save work…** writes the bands, your accept / reject verdicts and the settings to one
   small file; opening it later restores them and measures again. Verdicts are restored only where the
   re-measured flag is the same kind at the same place.

Flag names describe what is seen, not what it means: "Curved stretch" and "Branch point" are often normal
anatomy.

Other tabs: **Stack (3D)** follows membranes through serial sections; **Dataset** measures a whole folder and
compares organs; **Patterns (experimental)** groups stretches that look alike; **Help** explains colours and
terms. The literature side bar opens with "Show literature". Undo is Cmd/Ctrl+Z.

**Features marked with an asterisk** (Reduplication*, Multilamination*, Lamellation*, Deposit*) are
experimental. Their rules fire correctly on made-up test images but have not been confirmed on real tissue,
and they raise nothing on the nine annotated images at the default settings. Read "none found" as "not found
by this rule", not as "absent". They are on by default and can be switched off in Settings.

| Feature | What the tool looks for |
|---|---|
| Thickening / thinning | at least 1.5 x / at most 0.6 x the reference thickness over 150 nm or more |
| Continuity | intact length / (intact + gaps), as "at least" and "at most" |
| Gaps | no band visible between two traces that face each other; given per 10 and per 100 µm |
| Reduplication* | a second dark line running inside the band for 200 nm or more |
| Multilamination* | three or more marked bands in parallel within 450 nm |
| Lamellation* | marked strands that split at one branch point and rejoin within 3 µm |
| Infolding (curved stretch) | a sharp turn or wavy course; often the normal curve around a capillary |
| Deposit* | a compact, very dark mass with at least half of it inside the band |

**Settings…** has five everyday choices (how the lamina looks, how clear an edge must be, how strong a
thickening or thinning must be, the shortest unclear stretch to report, slice spacing), the switch for the
asterisked flags, and two parts that stay off until ticked: lamina rara and lamina densa reported
separately, and tilt-corrected thickness in stacks.

The remaining thresholds are in `laminascope/config.py`.

## Literature side bar (Valency)

The side bar is a small client for the Valency MCP server (`https://mcp.valency.io/`), which indexes PubMed
and preprints. Press **Sign in** once; your browser opens the Valency sign-in (free account), and the token
is stored in `~/.laminascope/valency.json`, readable only by you. Then pick a suggested search or type a
question.

Suggested searches come in six groups, chosen from a drop-down: **This image** (built from the flags, the
measured thickness and the unclear stretches of the open image; selecting a flag puts it first), **Patterns
and what they can mean**, **Diseases** (lung or kidney lists, following the Organ field), **Normal structure
and values**, **Methods and pitfalls**, and **Molecules and repair**: about 40 fixed searches plus those built from the open image. Under each
result, links narrow the same search to reviews, human tissue, electron microscopy, or 2015 onwards. The
suggestions are fixed search phrases written for this tool; what they return depends on the index.

It shows the papers the search returns: title, authors, year, journal, DOI link and the sentences of the
abstract that best match your words. "similar" and "cited by" follow up on a paper; "save for report" puts
it into the next export. It does not write answers of its own, so nothing it shows can be an invented
citation, but it also will not summarise for you.

Checked against a local stand-in server that follows the same sign-in and protocol steps the real server
announced when probed (tests in `tests/test_literature.py`, and through the real window). **Not yet run
against the real Valency server**, because that needs your account. If its search results come in a shape
the parser does not expect, the side bar shows the server's text as it is.

## Reading the numbers

- **Apparent thickness**: distance between the two edges in the section plane. Between two cell membranes it
  spans lamina rara + densa + rara. A membrane cut at a slant looks thicker.
- **Spread in this image**: how far the median moves when other stretches of the same image are sampled
  (stretches are resampled, not single points). It is not a statement about accuracy.
- **Lamina rara / densa** (experimental, off by default): only at 5.6 nm per pixel or finer, and only where
  the profile shows them.
- **Continuity**: "at least" counts every unclear stretch as a gap; "at most" counts only clear gaps. When
  the band is an annotation the upper figure says little, because annotations cover only membrane someone saw.
- **Tilt-corrected thickness** (stacks; experimental, off by default): apparent thickness x cos(tilt between
  neighbouring slices).

## What has and has not been checked

**On made-up images with known answers** (`python tests/test_synthetic.py`, 33 tests): thickness within about
8 nm for 60 to 160 nm membranes at 3 to 10 nm per pixel; same result for a narrow, wide or off-centre band;
every flag type fires where its pattern was drawn and not elsewhere; a dark body beside the band is not a
deposit; the segmentation covers the membrane and not the brush; stacks follow a tilted membrane and tell a
hole from a one-slice dropout. These pictures are far cleaner than tissue.

**On the real images, without experts** (`python -m laminascope.validate ...`, results in
`docs/validation.json`). These test whether results survive things that should not matter:

| Check | Result on the nine annotated TEM images |
|---|---|
| Band drawn 30 nm thinner, 40 or 80 nm wider | median thickness changes by at most 7 nm |
| Band shifted about 28 nm sideways | changes by at most 12 nm |
| Band shifted about 57 nm sideways | fails on 4 of 9 images (drops to 41-58 nm): the centre line has left the lamina |
| Image binned 2 x 2 (4 fine images) | changes by at most 3 nm |
| 400 nm stretches of lamina painted over | 13 of 22 reported as a gap or unclear stretch; reported length about 290 nm |

The first row was not true of the first draft: there the thickness followed the width of the annotation
(median change 26 %). The edge search was rewritten to ignore the band width, and the earlier real-image
numbers changed with it.

So thickness is stable against how the band is drawn, as long as it is drawn on the lamina. **Gap detection
is weak**: about four in ten erased stretches are missed. The likely cause: where the lamina is absent, the edge
search can follow noise or a neighbouring membrane and call it an edge. The gap drawn into the synthetic test picture is
missed for this reason. A stricter lower edge threshold (`boundary_z_low` 2.0 instead of 1.2) finds it, but
cuts the share of membrane with a thickness from 38 % to 28 % (median of the nine images), so the default was
not changed.

Current real-image results, with the file annotation as the band: a thickness on 17 to 68 % of the traced
length; medians 94 to 127 nm for the eight images at 3.4 to 5.5 nm per pixel (140 nm for the 15.6 nm image);
continuity lower figures 56 to 98 %, upper figures 89 to 100 %. The table of checks above was computed just
before a fix to how trace ends are told apart; that fix moved image medians by at most 7 nm.

**Not checked, and not checkable without more data or an expert:**

- Whether a thickness is *correct*. Stable is not the same as right.
- Any flag on real tissue. I looked at 16 flagged sites as small pictures and could confirm none. The eight
  deposit flags showed no clear dense mass and the one multilamination flag sat on a branch point, so both
  rules were tightened; the nine images now raise 16 gaps, 14 curved stretches, 3 thickenings, 5 branch
  points, 2 thinnings and 120 unclear stretches, none of them reviewed, and no asterisked flag.
- SBF-SEM. A thickness is obtained on 31 % of points. The same piece of membrane measured in neighbouring
  slices differs by a median of 25 nm on a median of 84 nm (correlation 0.35), so point-by-point thickness
  there is not reproducible; only the overall median is usable. No persistent unclear stretch was on a
  membrane clear enough to call it a gap.
- Pattern groups. With how clearly a stretch was seen in the grouping, the groups across the nine images
  followed image quality. Those inputs were removed, so groups now form on thickness, evenness, curvature,
  band darkness and profile shape only. On the nine images that now gives two groups (separation 0.42,
  stable when windows are left out): 237 ordinary stretches and 67 that are more curved and uneven. That is
  a description of geometry, not a discovery; the tab is marked experimental.
- Other organs and specimens. All data are one lung specimen; the organ comparison table has one row.

## Automatic detection

A detector trained on the nine annotated TEM images is installed in `models/detector.pt` (small U-Net, 3000
steps; trained in a separate session on a GPU). Press **Detect**, then correct the yellow band
before measuring. It is a first guess, not a finished segmentation.

How good it is, from `models/training_report.json` (4 folds, every image held out once, tissue regions kept
together):

- Raw output at 0.5: it finds 75 % of the annotated centre line within 50 nm on average (43 to 86 % per
  image), but only 20 % of what it marks lies on an annotation. On the three images I looked at it marked 13
  to 23 % of the picture, where the annotations cover about 3 %: membrane-like bands, but also blobs in the
  cytoplasm and other dark structures.
- The app therefore keeps only long, thin shapes above a confidence of 0.85. The "marking" choice next to
  Detect changes that, from "Only the surest" to "Everything it sees", with immediate effect. On four of the training images this gave 75 % of the
  centre line found and 72 % of the marked length on an annotation, with about 4 % of the picture marked.
  Those four were in the training set, so expect less on new images; there is no held-out figure for the
  filtered output because the fold models were not kept.
- The filter uses shape only. It cannot tell a basal lamina from another long thin dark structure, and the
  annotations it learnt from mark only some of the laminae in each image.

Run through the real window on one annotated image and on one image with no annotation (detect, measure,
review, export). If an image has its own annotation, Detect also reports how much of it was found.

To retrain: `python train_detector.py ../TEM_nxs_files` (add `--probe` to time it first).

## Files

```
run_laminascope.py, train_detector.py
laminascope/
  io.py  trace.py  ribbon.py  analysis.py   reading, tracing, edge following, measurements and flags
  segment.py                                pixel-level segmentation and mask comparison
  volume.py  discover.py  batch.py          stacks, pattern groups, folders and organ table
  validate.py                               the expert-free checks above
  literature.py  chat.py                    Valency client and the side bar
  explain.py  render.py  export.py  app.py  explanations, drawing, report, the window
  pdf.py                                    the PDF report and its small built-in PDF writer (no extra library)
  detect.py  synthetic.py                   detector, test images
tests/  test_synthetic.py  test_literature.py  test_pdf.py  test_valency.py
docs/validation.json
```
