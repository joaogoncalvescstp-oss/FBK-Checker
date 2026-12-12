# FBK Checker — Standing Notes & Common Requests

Notes from the owner so they don't get forgotten between sessions. Read this
first and follow it on every task in this repo.

## Standing rules (always do these)

- **Bump the fruit version badge on EVERY push.** Use a *different* fruit each
  time and increment `build`. This lets me confirm the live page isn't cached.
  - Update BOTH places in `index.html`:
    1. The static badge span (`id="fruitBadge"`) text near the top of `<body>`.
    2. The `const VERSION={fruit,name,build}` marker in the script
       (search for `VERSION MARKER`).
  - Build index (fruit + one line each). **Full narrative for every build is
    in `HISTORY.md`** — read it when you need the detail behind a build, and
    append the full entry there (not here) when you ship one.

    | Build | Fruit | What it did |
    |-------|-------|-------------|
    | 1 | 🍎 APPLE | knockdown corrections |
    | 2 | 🍌 BANANA | RCFL flow-line knockdown |
    | 3 | 🍇 GRAPE | RCFL knockdown only at points with their own curb code |
    | 4 | 🍊 ORANGE | COGO insert keeps proper FBK format (code + moved B/E) |
    | 5 | 🍓 STRAWBERRY | editable inspector: any field edit reflects to the FBK |
    | 6 | 🍒 CHERRY | inserted pt shows formatted line in review; per-line "render as NEZ" checkbox |
    | 7 | 🥝 KIWI | drag-and-drop vertex rows to set draw order in the line editor |
    | 8 | 🍑 PEACH | canvas vertex order # moved below node so it doesn't overlap the pt # |
    | 9 | 🍍 PINEAPPLE | line-code review: hover a knocked-down H/V offset to see the curb code + REF that produced it |
    | 10 | 🥭 MANGO | line-code review: rolled back the hover; added a toggle button to show curb codes (before knockdown) vs… |
    | 11 | 🍐 PEAR | moved the knockdown codes/offsets toggle into the Review/edit FBK code window (off the inspector panel) |
    | 12 | 🍉 WATERMELON | Add Point (COGO): "Pick on canvas" with basic CAD object snap (endpoint, apparent intersection of 2 lines,… |
    | 13 | 🥥 COCONUT | COGO snap now includes curb offset lines; intersection snap prompts which elevation to use (line A / line… |
    | 14 | 🍋 LEMON | Import CSV (PNEZD): comma-delimited point#, N, E, Z, description → NEZ points; standalone COGO/CSV points… |
    | 15 | 🍎 APPLE | Export CSV (↓ Export CSV): all points → comma-delimited PNEZD file, round-trips with Import CSV |
    | 16 | 🍇 GRAPE | MAP background: brighter aerial (white backing + brightness lift, α0.9) and higher resolution (4096px, 2×… |
    | 17 | 🍊 ORANGE | MAP now uses the ArcGIS JS API |
    | 18 | 🍓 STRAWBERRY | fix "no map": image now ALWAYS loads immediately; ArcGIS only takes over once its imagery layer genuinely… |
    | 19 | 🍒 CHERRY | ArcGIS MapView built in the county's custom projection (Ramsey Lambert WKT) so tiles actually render |
    | 20 | 🥝 KIWI | ArcGIS SDK disabled (county server has no CORS); MAP now a tiled 3×3 plain-<img> mosaic |
    | 21 | 🍑 PEACH | box (marquee) multi-select in SEL: drag to select many points, Shift-drag adds, bulk Delete/Restore, Del… |
    | 22 | 🍍 PINEAPPLE | fix MAP blank/no imagery: county ImageServer request used the wrong REST op (`/export`, a MapServer-only… |
    | 23 | 🥭 MANGO | fix MAP tiles misaligning relative to each other on zoom: grid cells requested a fixed *square* pixel size… |
    | 24 | 🍇 GRAPE | BC..EC linework now fits a true best-fit constant-radius arc (least-squares circle fit through all the… |
    | 25 | 🍊 ORANGE | fix build-24 arc fit silently returning a wildly wrong giant circle on real survey coords:… |
    | 26 | 🍓 STRAWBERRY | fix build-25 arc: it drew each point PROJECTED onto the single least-squares circle, so real (noisy) shots… |
    | 27 | 🍒 CHERRY | the green curb offset lane lines now curve through a BC..EC run too, instead of chording straight across it |
    | 28 | 🥝 KIWI | fix `offsetAt` corners: it offset each vertex using the AVERAGED prev→next secant direction, which pinches… |
    | 29 | 🍑 PEACH | BC..EC now understands PCC (point of compound curve) and PRC (point of reverse curve) |
    | 30 | 🍐 PEAR | Zoom window (⊕ WIN / `Z`) now works in the 3D orbit view, not just 2D |
    | 31 | 🍉 WATERMELON | inspector now shows a shot's Rod HT (prism height) and lets you correct it |
    | 32 | 🥥 COCONUT | Insert point on line (⊕ Click line to insert point) now gets the same CAD apparent-intersection snap as… |
    | 33 | 🍋 LEMON | added a Snap to line crossings checkbox (`insertSnapOn`, on by default) next to the insert-on-line button |
    | 34 | 🍇 GRAPE | fix BC..EC curve rendering a spurious "double line": `strokeFigure` was nudging every curve-sampled point… |
    | 35 | 🍊 ORANGE | fix the SAME "double line" complaint for a curve that isn't actually circular: confirmed against a real… |
    | 36 | 🍓 STRAWBERRY | owner confirmed build 35 fixed the base curve, but the green curb offset lane lines through that same… |
    | 37 | 🍒 CHERRY | added a ↻ Refresh toolbar button |
    | 38 | 🥝 KIWI | new ⊙ CTR tool: click 3 points (or a single existing CIR-coded line, using its own first 3 vertices) and… |
    | 39 | 🍑 PEACH | mobile UI pass: the top toolbar now scrolls horizontally instead of silently overflowing the page… |
    | 40 | 🍐 PEAR | fix CIR requiring a B to draw anything: a code with no `begin` anywhere was dropped entirely… |
    | 41 | 🍉 WATERMELON | line code review (`inspectFig`'s vertex row list) gets a ⌖ zoom-to-point button per row |
    | 42 | 🥥 COCONUT | fix RT ... RECT: `"CODE RT 6 RECT"` |
    | 43 | 🍋 LEMON | fix RT direction on a CHAIN of consecutive right-turn jogs: real usage repeats `"CODE RT <d>"` on many… |
    | 44 | 🍎 APPLE | fix RECT per the vendor Civil3D doc (`RT`/`X`/`RECT` reference page, pasted by the owner): the real syntax… |
    | 45 | 🍌 BANANA | fix RECT closing a plain 3-shot L with no `RT` at all: the owner's real job has `"RCED B"` / `"RCED"` /… |
    | 46 | 🍇 GRAPE | fix build 45's own closing side drawing a spurious diagonal: the owner confirmed the box now closes, but… |
    | 47 | 🍊 ORANGE | fix CIR clusters swallowed by an unclosed host run (`figures()`): the owner's Hamline file showed a real… |
    | 48 | 🍓 STRAWBERRY | fix curb offset lane lines going straight/faceted through an `OC` tangent-arc corner: the owner's… |
    | 49 | 🍒 CHERRY | fix `BC..EC` forcing ONE shared design radius across a real (unmarked) compound curve: the owner's… |
    | 50 | 🥝 KIWI | fix build 49's own local-window radius fit producing a tight self-crossing loop on a DIFFERENT curve: the… |
    | 51 | 🍑 PEACH | new 📷 Street View button |
    | 52 | 🍍 PINEAPPLE | owner asked for more than a single Street View jump |
    | 53 | 🥭 MANGO | owner supplied a real Google Maps JavaScript API key |
    | 54 | 🍐 PEAR | owner tested build 53 in a real browser (the first live confirmation this sandbox's own Google-domain… |
    | 55 | 🍉 WATERMELON | new point marker symbols on the 2D canvas, keyed off each point's own description code |
    | 56 | 🥥 COCONUT | fix CAD object snap marker mismatch: the owner asked for circle=intersection, box=endpoint, triangle=midpoint |
    | 57 | 🍎 APPLE | new OSNAP toolbox (`#snapBox`, bottom-right of the canvas): a checkbox per snap type (▢ endpoint / ○… |
    | 58 | 🍌 BANANA | added an ↗ New tab button to the Street View modal header |
    | 59 | 🍇 GRAPE | owner sent a real Google Maps JS sample URL… |
    | 60 | 🍊 ORANGE | new 🧭 UGW→CPN toolbar button (deliberately separate from ⚙ Knockdown |
    | 61 | 🍓 STRAWBERRY | fix UGW→CPN's angle convention (build 60's own worked example, finally checked against real ground truth):… |
    | 62 | 🍒 CHERRY | widen UGW→CPN's pole search from UPP-only to ULP/UPP/UGP |
    | 63 | 🥝 KIWI | new CPN/RPN connect-to-point line codes |
    | 64 | 🍑 PEACH | fix CPN/RPN rendering a detour instead of one connector line: build 63 spliced the linked point INTO the… |
    | 65 | 🍍 PINEAPPLE | fix CPN wrongly connecting an ENTIRE code's points into one line: the owner reported a real case |
    | 66 | 🥭 MANGO | fix `SO` (stop offset) drawing a spurious spike instead of a clean end-cap: the owner sent screenshots of… |
    | 67 | 🍉 WATERMELON | fix `SO` not actually disabling the offset when the next `H/V` template happens to sit on the VERY NEXT… |
    | 68 | 🥥 COCONUT | fix build 67's own continuity check killing real curve offsets that never had an `SO` anywhere near them:… |
    | 69 | 🍋 LEMON | UGW→CPN gets an editable review popup instead of applying blind |
    | 70 | 🍎 APPLE | UGW→CPN pick-on-canvas shows an animated ring at the guy wire's own origin point |
    | 71 | 🍌 BANANA | new 🏷 Labels toolbox |
    | 72 | 🍇 GRAPE | UNVERIFIED, on branch `claude/streetview-color-test` only |
    | 73 | 🍓 STRAWBERRY | STILL UNVERIFIED, same branch `claude/streetview-color-test` only |
    | 74 | 🍒 CHERRY | STILL UNVERIFIED, same branch `claude/streetview-color-test` only |
    | 75 | 🥝 KIWI | Real regression fix, same branch `claude/streetview-color-test` only |
    | 76 | 🍑 PEACH | Real color regression from build 75, fixed narrower |
    | 77 | 🍍 PINEAPPLE | 3rd real black-out trigger reported (this time on markers appearing, not orbit) |
    | 78 | 🍊 ORANGE | owner, after the billing root-cause was found and documented: "go back on the Street View branch and add a… |
    | 79 | 🍋 LEMON | owner: "it works now" (billing fix confirmed, build 78's overlay confirmed working) |
    | — | — | ROOT CAUSE FOUND |
    | 80 | 🥭 MANGO | owner: 3D orbit is hard to control on a large site (big distance between points), and asked to put the… |
    | 81 | 🍐 PEAR | new ❓ Help button (top toolbar, always enabled |
    | 82 | 🍉 WATERMELON | new ⏮ Un-Knockdown button |
    | 83 | 🍎 APPLE | 3D view point/line editing unlocked |
    | 84 | 🍇 GRAPE | REF shots get commented out on export, invisible to CAD but still usable by the app |
    | 85 | 🍋 LEMON | fix `⊕ Click line to insert point` mis-anchoring the new point's exported position |
    | 86 | 🥭 MANGO | fix Knockdown missing curb codes on a multi-coded point, and ask REF-vs-Standard when a curb code has a… |
    | 87 | 🍌 BANANA | fix the build-86 Knockdown REF-vs-Standard review modal rendering as a stack of blank lines |
    | 88 | 🍇 GRAPE | fix Knockdown "sometimes flip[ping] the offset[] in the opposite direction" |
    | 89 | 🍑 PEACH | owner still saw flipped offsets after build 88 and asked for a real fix, in their own words: "look at the… |
    | 90 | 🥝 KIWI | owner: "add funtion un-knckdown tool Left untouched...(253) part add way for the user option for… |
    | 91 | 🥭 MANGO | fix build 90's own "Delete selected" button on Un-Knockdown's "Left untouched" list |
    | 92 | 🍐 PEAR | fix a genuinely new "curb flipping" mechanism the owner found in a real COMBINED multi-site job file… |
    | 93 | 🍉 WATERMELON | fix a second real bug found on the SAME "-BUG" combined job file, using the same file rather than a fresh… |
    | 94 | 🍇 GRAPE | fix the offset lane line drawing a diagonal jog at a genuine mid-run H/V value change |
    | 95 | 🍎 APPLE | fix build 94's own fix leaving TWO real gaps |
    | 96 | 🍌 BANANA | fix build 95's own fix never actually DRAWING the disappearing lane's end-cap |
    | 97 | 🍒 CHERRY | fix builds 94-96's own "genuine value change" detection over-firing on ordinary V-only variation |
    | 98 | 🍋 LEMON | offset lane: treat H the same as V (a changing offset distance no longer breaks the lane) |
    | 99 | 🍇 GRAPE | a lane a shorter callout drops now bridges STRAIGHT to wherever it next reappears, instead of capping and… |
    | 100 | 🍊 ORANGE | fix the outermost offset lane NOT curving through a real BC..EC span on the Lexington file |
    | 101 | 🍎 APPLE | Knockdown's baked H/V must always land AFTER the line-control tokens (B/E/CLS/BC/OC/EC), and the curb DB… |
    | 102 | 🍌 BANANA | Knockdown's own RBCB/RCFL segment could leak into a totally different figure code sharing the same line |
    | 103 | 🍓 STRAWBERRY | removed the build-92 "no code anywhere for this marker |
    | 104 | 🍒 CHERRY | entering 3D orbit with a point selected now zooms to that point |
    | 105 | 🥝 KIWI | new single-point REF knockdown tool |
    | 106 | 🍑 PEACH | new automatic REF1 outermost-vertical adjustment, folded into ⚙ Knockdown |
    | 107 | 🍇 GRAPE | snap accuracy overhaul |
    | 108 | 🍊 ORANGE | fix "SNAP NOT WORKING ON OFFSET LINES" |
    | 109 | 🍋 LEMON | fix a real Civil3D 2024 import failure |
    | 110 | 🍉 WATERMELON | fix `finalLine()` silently "un-reversing" every genuine Face-2 shot's HA/ZA on export |
    | 111 | 🥭 MANGO | new ↓ Export DXF button |
    | 112 | 🍎 APPLE | added the City of Saint Paul logo to the top-left toolbar |
    | 113 | 🍌 BANANA | iPad: `.fbk` files no longer greyed out in the Load FBK picker |
    | 114 | 🍓 STRAWBERRY | Un-Knockdown now strips a REF-applied reveal off back-of-curb shots and restores the curb code |
    | 115 | 🍒 CHERRY | 🎯 REF Knockdown (1 pt) reworked |
    | 116 | 🥝 KIWI | new 📜 FBK code floating panel |
    | 117 | 🍌 BANANA | every pop-up and floating toolbox is movable |
    | 118 | 🍇 GRAPE | FBK code panel can be edited like Notepad |
    | 119 | 🍊 ORANGE | reorder a line by picking its points on the map |
    | 120 | 🍓 STRAWBERRY | fix edits disappearing around the FBK code editors |
    | 121 | 🍑 PEACH | FBK code panel: select a line and jump to it |
    | 122 | 🍌 BANANA | line editor: add a NEW point after a chosen point, in 2D or 3D, auto-numbered |
    | 123 | 🍇 GRAPE | 3D snap now reaches the curb offset lane lines |
    | 124 | 🍊 ORANGE | new 🔢 Dup # toolbar button: check and fix duplicate point numbers |
    | 125 | 🍓 STRAWBERRY | 🔢 Dup # now classifies repeats instead of flagging every one |
    | 126 | 🍑 PEACH | local browser auto-save |
    | 127 | 🍇 GRAPE | new points stay right after their "after" point in the file, and line edits ask before touching a shared point |
    | 128 | 🍊 ORANGE | view Trimble Access `.job` files |
    | 129 | 🍓 STRAWBERRY | new ⟋ TMP temp line tool (`L`) |
    | 130 | 🍑 PEACH | coding check before FBK export |
    | 131 | 🍌 BANANA | coding check now covers every number-taking code |
    | 132 | 🍇 GRAPE | coding check also catches a missing space BEFORE a code, plus a stand-alone 🔎 Check codes report |
    | 133 | 🍊 ORANGE | coding check: no space between H/V and its number |
    | 134 | 🍓 STRAWBERRY | coding check: value format for CPN/RPN, X and RT |
    | 135 | 🍑 PEACH | Check codes: checkbox to put `Deleted-` in front of every REF-only line |
    | 136 | 🍒 CHERRY | LAZ/LAS point cloud viewer, elevation adjustment prompt, and ⬠ POLY polygon select → PNEZD CSV |
    | 137 | 🥝 KIWI | point cloud lands in the right place: coordinate-system conversion + E/N shift |
    | 138 | 🍌 BANANA | new ✎ DRAW line tool (`D`) |
    | 139 | 🍇 GRAPE | ✎ DRAW snaps to the point cloud and to its own vertices |
    | 140 | 🍊 ORANGE | load many LAZ/LAS files at once, ☁ density panel, and ⫴ XSEC cross sections |
    | 141 | 🍓 STRAWBERRY | ⬠ POLY makes contours from the point cloud |
    | 142 | 🍑 PEACH | contour labels in the main ↓ Export DXF |
    | 143 | 🍒 CHERRY | ⬠ POLY makes a LandXML TIN surface from the point cloud, with noise smoothing |
    | 144 | 🍑 PEACH | colour the point cloud from the aerial photo |
    | 145 | 🍊 ORANGE | Adaptive (feature-based) TIN for the LandXML surface |
    | 146 | 🍓 STRAWBERRY | Survey ↔ point cloud fit report |
    | 147 | 🍑 PEACH | 📈 Profile view of a selected line, with the point cloud and a corridor width |
    | 148 | 🍌 BANANA | Smooth lidar ground noise checkbox (Fit report + Profile view) |
    | 149 | 🍊 ORANGE | Every lidar ground method, user picks, ⚖ compare marks the best for the topo |
    | 150 | 🍓 STRAWBERRY | Smoothing slider + 🎯 Auto-fit for the lidar ground |
    | 151 | 🍑 PEACH | Smooth ground on/off checkbox on the ☁ POINT CLOUD floating panel |
    | 152 | 🍌 BANANA | Fit report: click an outlier to zoom to it, report stays open as a side panel |
    | 153 | 🍇 GRAPE | Smooth ground now changes the drawn point cloud (3D and elevation colours) |
    | 154 | 🍊 ORANGE | Every lidar output can use the adjusted + smoothed points, and the △ surface shows in the 📈 Profile |
    | 155 | 🍓 STRAWBERRY | Edge-preserving lidar smoothing: flattens even ground, keeps curbs sharp |
    | 156 | 🍑 PEACH | Curb-aware ground smoothing (no more low-side rise), curb height setting, and 〽 road crown detection |
    | 157 | 🥝 KIWI | 3D orbit tilt is free — you can look from below the points |
    | 158 | 🍌 BANANA | ⟋ TMP temp line and ↔ INV inverse work in 3D orbit |
    | 159 | 🍇 GRAPE | ⬠ POLY: 🛰 USGS lidar download + 🌐 Google 3D view |
    | 160 | 🍊 ORANGE | ☁ point cloud snap in the OSNAP box, for every snap tool, 2D and 3D |
    | 161 | 🍓 STRAWBERRY | new 🪧 TSGN Rotation tool |
    | 162 | 🍑 PEACH | 🪧 TSGN Rotation: check each road's direction (one-way / two-way) in OpenStreetMap |
    | 163 | 🍌 BANANA | new 🏢 Building envelopes from the point cloud (⬠ POLY → 🏢 Buildings…, or 🏢 Bldg on the ☁ panel) |
    | 164 | 🍇 GRAPE | 🏢 Buildings reads a bare-earth / ground-only layer, where the building is the HOLE and not the points |
    | 165 | 🍊 ORANGE | 3D stays 3D when you pick SEL, and a new ▣ 2D button |
    | 166 | 🍓 STRAWBERRY | ✦ MOVE and ✋ PAN work in 3D too |
    | 167 | 🍑 PEACH | the City of Saint Paul 2026 code list and its CAD symbols are built in |
    | 168 | 🍒 CHERRY | new ⊛ REF3 Center tool |
  - Suggested next fruits to rotate through:
    🥝 KIWI, 🍋 LEMON,
    🍌 BANANA, 🍇 GRAPE, 🍎 APPLE.

## Knockdown behavior (⚙ button → `applyKnockdown()`, per-marker-segment + REF-vs-Standard ask build 86, per-marker-key code fallback build 88, forward-vs-nearest L/R conflict flagging build 89, REF-default + bulk-select review build 90, unknown-side ask build 92 REMOVED build 103 — see below, control-token bake ordering build 101, multi-code segment isolation build 102, single-point manual REF pick build 105, automatic REF1 outermost-vertical-only adjustment build 106)

- **REF1 — automatic outermost-vertical-only adjustment, 3ft radius** (build
  106). A DISTINCT marker from plain `REF`/`REF2`/…: a point coded exactly
  `REF1` never counts as an ordinary REF source (`findRefPoints()` excludes
  it, so it can't trigger or feed the REF-vs-Standard review above) — it
  exists solely to correct the **outermost (last-stated) V** of an
  already-baked RBCB H/V cross-section within **3 ft** (`REF1_SEARCH_RADIUS`
  — wider than the ordinary 1.4 ft REF radius, and a completely independent
  constant from it). Runs automatically every time Knockdown commits — no
  separate button, no per-point ask — via `applyRef1Adjustment()`, called at
  the tail of `commitKnockdown()` (so it fires after the direct-apply path,
  the `#kdReviewScrim` review's Apply, AND build 105's single-point tool
  alike) and also directly from `applyKnockdown()` itself when there's
  nothing fresh left to bake but a REF1 point still needs to adjust an
  already-baked point. Uses the same `v=p.Z-ref.Z` sign convention and
  baseline formula as the ordinary REF-derived reveal, but never reapplies a
  `CURB_KD` per-code offset (the original code name is gone once a segment
  is baked, so there's nothing to look one up under — a deliberate choice,
  not an oversight). Idempotent, multi-segment-safe, and RCFL segments are
  never touched (back-of-curb only, matching the RCFL rule below). See the
  build 106 entry above for the full writeup and verification.

- **Build 115 rework of 🎯 REF Knockdown (1 pt) — supersedes the build-105
  description below:** click the RBCB point, then click ANY point for the
  flow-line (FL) vertical, then a dialog (`#refKdScrim`) asks for the
  edge-of-travelway vertical (pick any point, or Skip = keep the code's
  standard gutter slope off the new FL) and lets the curb code be changed.
  Apply clears only the RBCB segment's own H/V and curb code and writes the
  new template in their place; every other token/stacked code on the point
  is left alone. No REF-shot requirement, no review modal, no REF1 pass.
- **🎯 REF Knockdown (1 pt)** (build 105) is a separate, manual sibling of
  `⚙ Knockdown` for exactly one point: click the tool, click the RBCB/RCFL
  point, then click its REF point directly on the canvas (2D or 3D) —
  `applySingleRefKnockdown(rbcbIdx,refIdx)` bakes that point using the
  manually-picked REF exactly as given, with the automatic 1.4 ft search
  radius below completely bypassed. Use it when a point's real REF sits
  outside that radius, or when more than one REF nearby means the automatic
  nearest-REF search would pick the wrong one. Shares the exact same
  own-code / bare-code-fallback / side-conflict resolution logic as the
  whole-file tool (`buildKdSegsForPointWork`, factored out of
  `applyKnockdown` for this reuse) and the same `#kdReviewScrim` review
  modal for an own-coded segment (pre-checked to REF) — see the build 105
  entry above for the full writeup.
- Knockdown processes each **RBCB\d\*/RCFL\d\* marker in a point's description
  independently** — a point can carry more than one (e.g. a corner point
  ending one run and beginning another in the same description, like
  `"RBCB3 E R606 RBCB1 B BC R624"`) — each marker's own SEGMENT (its tokens up
  to the next RBCB\d*/RCFL\d* marker, OR the next genuinely different figure
  code sharing the same line, whichever comes first — see build 102 below)
  gets its own code lookup, its own "already baked" check, and its own
  bake/ask decision. See the build
  86 entry above for the full writeup of the bug this fixes (a point-level,
  not segment-level, "last code wins" scan that silently dropped every code
  but the last one on a multi-coded point) and the multi-segment verification.
- **RBCB** (rod on back of curb) → uses the **Back-of-Curb DB** (`CURB_BOC`).
  - A segment with its own curb code AND a REF point within range (the
    search radius — **1.4 ft since build 93**, widened from the original
    1.2 ft after a real combined job file showed points landing just past
    the old cutoff despite having a genuine nearby REF; see the build 93
    entry above for the full histogram-based justification) now **asks
    the user** (build 86) — a
    `#kdReviewScrim` review modal lists every such ambiguous point/code with
    a `Standard` or `REF <id>` radio choice, computed v-value and distance
    shown for the REF option — **`REF` is pre-checked by default since build
    90** (was `Standard` in build 86). Every OTHER, unambiguous point/segment
    in the same Knockdown run still bakes automatically the moment **Apply**
    is hit, alongside whichever choice was made for the ambiguous ones.
    **Cancel** aborts the WHOLE run — nothing is written until Apply, same
    contract as the UGW→CPN review popup.
  - **Build 90 — ctrl/shift bulk-select across review rows:** each row gets
    a checkbox; a plain click toggles just that row, Shift-click selects the
    whole range from the last-clicked row to the current one. A small
    toolbar (**Select all** / **Clear** / **Set REF** / **Set Standard**)
    applies a bulk choice to every currently-selected `ambig` row at once
    (`kdReviewSetChoice`) — a selected `sideConflict` row is silently
    skipped, since REF-vs-Standard doesn't apply to a carried-forward-vs-
    nearest-declared choice. Lets a real file with dozens of ambiguous rows
    (the reported job has 70) be resolved a group at a time instead of one
    radio click per row.
  - A segment with its own code and NO REF in range still bakes that code's
    std cross-section automatically, no ask (nothing to choose between).
  - A segment with no code of its own still derives the reveal from the
    nearest **REF** point's Z difference automatically, no ask either (same
    reasoning — no "standard" exists for that segment to choose against).
    **REF is a back-of-curb-only workflow.** Which curb code's TEMPLATE
    (L-side vs. R-side — see build 88 below) that reveal gets baked into
    still has to come from somewhere, since a no-own-code segment has no
    code of its own to pick a side with.
  - **Build 88 — which code a no-own-code segment borrows now comes from its
    own run, not "whatever code was last seen anywhere in the file":** a
    no-own-code BOC segment's fallback code used to be a single global
    "last curb code seen so far, scanning the whole file in point order"
    tracker. A real job reuses the same unnumbered `RBCB` marker for dozens
    of unrelated curb runs across a site, so that scan could hand a bare
    point the L/R code of a completely different, older run — and since
    `CURB_BOC`'s L/R templates are horizontally mirrored, the wrong side's
    code doesn't just get the depth wrong, it flips the whole offset to the
    opposite side of the curb. Fixed by looking up the fallback per exact
    marker KEY (`"RBCB"` vs `"RBCB1"` vs `"RCFL2"`, ...) instead of
    globally: every point where that exact marker's own segment states an
    explicit code is indexed by point position, and a bare segment borrows
    the code from whichever indexed entry of the SAME marker key is
    NEAREST to it (searched in both directions, not just backward) —
    falling back to `R612` only if that marker key has no explicit code
    anywhere at all. See the build 88 entry above for the full root-cause
    writeup and verification against the owner's real reported job file.
  - **Build 89 — nearest-by-index alone was still a silent guess, so a
    disagreeing L/R side is now FLAGGED instead of auto-resolved:** the
    owner kept seeing flipped offsets after build 88 and asked, in their
    own words, to "look at the whole curb," "flag any conflicts," and
    treat a callout as "carried over [to the] next point until a new
    callout is introduced" — with the REF adjustment applied using
    whichever callout is active at that point. `applyKnockdown` now
    computes BOTH `forwardMarkerCode(key,pi)` (the nearest EARLIER
    explicit code for this exact marker key — the "carried forward"
    model) and `nearestMarkerCode(key,pi)` (build 88's bidirectional
    nearest) for every bare segment, and compares their SIDE (`code[0]`,
    `L`/`R`). Agreeing sides → resolves automatically exactly as build 88
    did, no interruption (the normal, well-behaved case). Disagreeing
    sides → the segment is flagged `kind:'sideConflict'` and routed into
    the SAME `#kdReviewScrim` review modal build 86/87 already use for
    REF-vs-Standard, with a `Carried forward: <code> — from pt <id>` vs
    `Nearest declared: <code> — pt <id>` radio choice per row (pre-checked
    to Nearest declared, the empirically safer of the two), same
    per-row figure/line tag (build 87) and Cancel-aborts-everything
    contract. Whichever side wins (auto-agreement, or the owner's pick)
    is what `refKdTmpl` actually bakes the REF-derived reveal with — see
    the build 89 entry above for the full writeup and real-file
    verification (3 flagged conflicts, including the exact point 3604
    build 88 got wrong when applied blind).
  - **Build 92 introduced a THIRD case, distinct from sideConflict: nothing
    declared for this marker key ANYWHERE in the file, not merely
    disagreeing** — `forwardMarkerCode`/`nearestMarkerCode` both returning
    `null`. Build 92 flagged this as `kind:'noSide'` and asked the user to
    pick **Left**/**Right**, defaulting to Right (the old silent
    behavior). **Build 103 removed this entirely, per the owner's explicit
    request.** The owner's own framing: the horizontal (L/R) side should
    already be settled by the time Knockdown runs — Knockdown's job is
    purely the vertical (REF) adjustment — so being asked to pick a side at
    all was the confusion, not which default it landed on. Shown a real
    concrete trigger (a combined job file where NOT ONE point of a 26-point
    curb run ever states an actual code name — see build 103's own entry
    above), the owner's instruction was explicit: **"if there isn't any
    code present, just skip the entire line and do not process it... the
    user will notice... it wasn't drawn... then apply the code scan and run
    it again."** So a segment with no code anywhere for its marker key
    (`!fwd&&!near`) is now simply **skipped** — left byte-identical,
    excluded from `pointWork` entirely, never baked, never part of any
    review. There's no more `kind:'noSide'`, no Left/Right radio, and no
    **Set Left**/**Set Right** bulk buttons — `segTmpl`/`segActiveCode`/
    `segLogLabel`/`renderKdReviewList` only ever see `'ambig'`,
    `'sideConflict'`, and `'resolved'` now. The visible symptom of a skip
    is simply that segment's curb offset never gets drawn (no H/V was ever
    baked into it) — the owner's own intended workflow is to notice that,
    add a real code somewhere for that marker key (on this point or any
    other sharing the same key), and re-run Knockdown, at which point it
    resolves normally via the existing forward/nearest/own-code paths.
    `sideConflict` (a genuine disagreement between two real, non-null
    candidates) is a completely different situation and is untouched by
    this — it's still flagged and asked about exactly as build 89 left it.
- **RCFL** (rod on flow line) → gets the std **Flow-Line DB** (`CURB_FL`)
  cross-section (full reveal), but **only at a segment that carries its OWN
  curb code** in the description. A flow-line segment with no code is left
  untouched — it does NOT inherit the last-seen code or a default, and is
  **never** offered the REF-vs-Standard choice even if a REF sits nearby —
  REF-derived reveals are a back-of-curb-only concept, unchanged by build 86.

## REF-hide on export — REVERTED build 109 (`REF_HIDE`, `exportFBK` step 2d, `parse()`'s `deHide()`, build 84, removed build 109)

- **Builds 84-108 commented a pure REF shot out of the export** (prefixed its
  line with `REF_HIDE`, `'-- '`) on the theory that any FBK/CAD reader only
  recognizes specific keyword lines and silently skips anything else — the
  same assumption this app's `Deleted <stamp>` archive marker for deleted
  points relies on. **Build 109 found this assumption wrong for a real
  Civil3D 2024 import** — the owner uploaded a real job file this app had
  exported (with 407 hidden REF lines in it) and a screenshot of Civil3D's
  own import dialog throwing a BLOCKING "Unrecognizable input (Improper
  number of parameters)" error, with Yes/No/Cancel to abort/ignore-one/
  ignore-all, at the exact line number of one of those `-- ` markers.
  Civil3D does NOT silently skip an unrecognized line — it stops and asks,
  once per line, which would mean 407 dialogs on this real file short of
  clicking "Cancel" on the very first one. **`REF_HIDE` is no longer written
  on export at all** — a pure REF shot now exports as a perfectly ordinary
  line, identical in shape to every other point in the file (REF points are
  once again visible to CAD, the same as every build before 84; that
  cosmetic tradeoff is accepted in exchange for an import that actually
  works). Tried to find Civil3D's own documented FBK comment-line syntax
  first, to fix the marker instead of removing the feature, but every
  Autodesk domain is blocked from this sandbox (same standing limitation as
  the RT/X/RECT vendor-doc section) and no independent source states the
  real syntax — per this project's own standing rule against guessing at
  something unconfirmed, no replacement marker was invented.
- **What's kept, and why:** `REF_HIDE` the constant, and `parse()`'s
  `deHide()` step that strips a leading `REF_HIDE` before tokenizing any
  line, are both still here — purely so a job file exported by an OLDER
  build (84-108, like the one the owner uploaded) still loads correctly.
  `deHide()` still tags the resulting point `refHidden:true` when a marker
  was found, purely so `exportFBK` can find and strip a leftover one.
  `isPureRefDesc()` is gone — deleted as dead code once both of its call
  sites (the old hide-on-write and hide-in-step-3b paths) were removed.
- **`exportFBK`'s step 2d is now a one-way self-heal, not a hide/unhide
  toggle:** for every REF point, if the line it's about to export (edited or
  raw) still starts with `REF_HIDE` — left over from an older export — the
  marker is stripped and the point is logged (`refShownIds`); nothing is
  EVER re-added. Re-exporting an already-broken (build 84-108-exported) job
  file therefore fixes it automatically, with no separate "unhide" step
  needed. The step-3b end-of-file safety-net dump for standalone/COGO REF
  points (`srcLine<0`) lost its own hide branch the same way — it's now
  always a plain `NEZ` line.
- **`finalLine(p)`** (rebuilds an edited point's line — a Rod HT correction,
  a coordinate tweak) still strips a leading `REF_HIDE` before tokenizing
  (so `t[1]==='VA'` isn't shifted off by a leftover marker token, avoiding
  the same off-by-one build 84 originally fixed) but no longer restores the
  marker afterward — consistent with never writing it again.
- Verified end-to-end against the owner's OWN real uploaded file (not a
  synthetic reproduction): parsing it directly found 439 total REF points,
  407 of them flagged `refHidden:true` on load (exactly matching an
  independent `grep -c "^-- "` count on the raw file); exporting it through
  the real `exportFBK()` pipeline (the Blob intercepted directly, not a real
  download) produced **zero** lines starting with `"-- "` anywhere in the
  7502-line output; re-parsing that exported output confirmed all 439 REF
  points survive with `refHidden:false` on every one, and the figure count
  is unchanged (618) both before and after, zero console errors. A
  synthetic test separately confirmed the forward-going (never-hidden) case:
  a fresh pure `"REF"` shot exports as a plain `F1 VA ... "REF"` line with
  no marker at all, and a multi-code REF shot (`"REF RCFL1 B"`) is
  unaffected either way, exactly as before. Re-ran the complete existing
  regression battery (Knockdown/REF1/single-point-REF/orbit-zoom/snap-
  accuracy/offset-lane suites) — every one passes unaffected, since this
  change only touches how a REF line is WRITTEN on export. `index.html`'s
  inline script still parses clean (`node --check`).
- **Open item, not yet confirmed:** whether Civil3D also throws this same
  error on this app's OTHER "assume it's silently skipped" marker,
  `Deleted <stamp>` (used to archive a deleted point on export, since way
  back). The owner's screenshot only showed the FIRST error Civil3D hit
  (a `REF_HIDE` line); it's not yet known whether later dialogs for
  `Deleted` lines also appeared. If the owner reports that they do, treat
  it as a separate, real bug of the same shape — don't assume it's fine by
  analogy to REF_HIDE now being fixed.

## Un-Knockdown (`revertKnockdown()`/`showUnKdReport()`, ⏮ button `#unkdBtn`, build 82, interactive "Left untouched" list build 90)

- The structural **inverse of Knockdown** — the owner asked for a way to
  convert a baked H/V curb offset back to its code, explicitly leaving
  anything it can't safely identify alone. Gated by the exact same
  `RBCB`/`RCFL` marker precondition `applyKnockdown` itself requires
  (`/\bRBCB\d*\b/`/`/\bRCFL\d*\b/`) — a point with neither marker is out of
  scope entirely and never even scanned, let alone reported, since a bare
  `H<v> V<v>` on some other point is a normal offset-line description-key
  feature (see the description-key codes reference), not a knockdown
  artifact.
- **Two tiers, most-precise first:**
  1. **Session restore.** Any point knocked down earlier in the CURRENT
     session still carries `p.kdInfo={code,ref,v,orig}` — set by
     `applyKnockdown` and, until now, only ever read by the build-11
     Review/edit FBK window's `⏮ Show codes (before knockdown)` toggle for
     DISPLAY purposes. Un-Knockdown reads the same field and, for these
     points, just writes `p.desc=p.kdInfo.orig` back — the literal original
     line, byte-exact, no reverse-lookup needed. This is the only path that
     can correctly restore a **REF-derived** point (an uncoded RBCB point
     whose reveal came from a nearby REF shot's own Z) — its baked V value
     is a one-off number computed from that specific REF geometry, so no
     bare code could ever reproduce it; `kdInfo.orig` (the plain, pre-bake
     description, e.g. just `"RBCB"`) is the only thing that can.
  2. **Reverse-DB-match.** Any other RBCB/RCFL point with a baked H/V run
     and no `kdInfo` (loaded from a file that was already knocked down
     before this session, or by another tool) gets its H/V run's exact text
     (whitespace-normalized) looked up against `CURB_BOC`/`CURB_FL` — but
     ONLY converts if that exact template string belongs to just ONE code.
     Checked both databases directly: `RD`/`RDPRK` share the identical
     template in `CURB_BOC` (`"H-0.5 V0.0"`) and in `CURB_FL`
     (`"H-0.5 V0"`), and `LD`/`LDPRK` share theirs the same way in both —
     these, and anything with no match at all, are deliberately left
     untouched rather than guessed at. **Build 114:** a back-of-curb run that
     doesn't match exactly is also tried by `refRevBOC` — same H steps and step
     count, every V equal except the `V-0.5` reveal slot and last V that
     REF/REF1 rewrite — so a REF-applied reveal is removed and the code restored
     even with no `kdInfo`. Each RBCB/RCFL marker segment on a point is reverted
     on its own, matching this project's standing
     rule (build 40/47/49) against guessing at what the field data itself
     doesn't disambiguate. `buildRevIndex(db)` builds this lookup by
     grouping every code by its template value and keeping only the groups
     of size 1.
- **Reporting, not silence:** `showUnKdReport(restored,converted,skipped)`
  always opens a 3-section modal (`#unkdReportScrim`) listing exactly which
  points were restored (tier 1), which were converted (tier 2, with the
  H/V text that matched and the code it became), and which were left
  untouched (with the H/V text that DIDN'T safely match) — so "left
  untouched" is something the owner can see and act on by hand if needed,
  never a silent no-op. Shown even when nothing was revertible at all, as
  long as at least one candidate point was scanned, so a run that finds
  only unrecognized/ambiguous offsets still tells you what it found.
- **Build 90 — the "Left untouched" section became an interactive list, not
  just text:** a real job file can produce a large pile here (253 points on
  the owner's reported file), and there was previously no way to act on any
  of them except hand-editing raw FBK. `showUnKdReport` now builds
  `unkdSkipCtx={rows,selected,sort,lastId}` and renders the skipped points
  as a live list (`renderUnkdSkippedList`) instead of a static table:
  - **Sort: Point #** (default, numeric-aware via a shared `numCmp` helper
    — `"50"` sorts before `"100"`, not after it) and **Sort: Code (H/V)**
    (groups identical/similar ambiguous templates together) toggle buttons.
  - Each row gets a checkbox with the same **ctrl-style independent toggle
    + Shift-click range-select** pattern the Knockdown review list uses
    (tracks `lastId`) — plus **Select all** / **Clear** conveniences.
  - **Delete selected** originally bulk-set `.deleted=true` on exactly the
    checked points. **Build 91 fix — this was wrong and the owner caught
    it:** archiving the WHOLE point as `Deleted` is a far bigger action
    than the situation calls for — the point is a perfectly real shot,
    only its baked offset text couldn't be safely identified. The button
    is now **Clear code** (`unkdSkipClearSelected`, `#unkdSkipClearBtn`):
    it re-runs the same `hvRe` regex against each selected point's CURRENT
    description, strips out just the matched H/V run, and leaves
    everything else — coordinates, marker token, any other code riding
    along — untouched; `p.deleted` is never set. The point becomes a
    plain uncoded marker, still eligible for a future Knockdown pass, same
    as any bare marker point that was never baked. Its label shows a live
    count (`Clear code (N)`).
  - `revertKnockdown`'s `skipped` entries carry a `p` reference
    (`{id,hv,p}`) so this action has a real point/description to act on.
  - **Build 91 — a second, new "Deleted points" section, added per the same
    request's side note** ("add ability to select deleted node[s], option
    to restore select[ed]"): lists every currently-deleted point in the
    file (`PTS.filter(p=>p.deleted)`, not scoped to any one delete action),
    with the identical ctrl/shift bulk-select pattern (`unkdDelCtx`) plus
    **Select all** / **Clear** / **Restore selected** — `unkdDelRestoreSelected`
    flips `.deleted=false` on exactly the checked points via the app's
    ordinary `saveState`/`logEdit`/`buildLinework`/`flagDirty` restore
    convention (same as `toggleDel`/`multiDelete`), removing them from the
    live list immediately with a live count (`Restore selected (N)`).
- Closes via the **Close** button, a backdrop click, or **Esc** (added to
  the same modal-guard pattern the Help modal (build 81) established, so
  letter-key tool shortcuts don't leak through while it's open).
- **A known, inherited limitation, not a new one:** if a point's
  description was manually retyped after Knockdown baked it (without
  re-running Knockdown), `p.kdInfo.orig` could be stale relative to the
  point's current `p.desc` — restoring it would discard that later manual
  edit. This is the exact same fragility the build-11 display toggle
  already has and has always had; Un-Knockdown doesn't introduce it, just
  inherits it by reusing the same field for a new purpose.
- Verified end-to-end through the real UI in a real headless browser with
  a synthetic file exercising all 4 cases at once: an explicit-code
  session knockdown (`RBCB B L624` → baked → Un-Knockdown → back to
  `RBCB B L624`, byte-exact); a REF-derived session knockdown (`RBCB` →
  baked with a custom reveal → Un-Knockdown → back to plain `RBCB`,
  byte-exact — the case a bare reverse-match could never handle); a point
  with no `kdInfo` carrying the exact, unambiguous `L612` template
  (converted correctly to `RBCB L612`); a point carrying the ambiguous
  `RD`/`RDPRK` shared template (stayed untouched); a point with a nonsense
  H/V run (stayed untouched). The report modal listed all 5 correctly (2
  restored / 1 converted / 2 untouched, with the right text on each row);
  Esc and a real click on Close both closed it; running Un-Knockdown a
  SECOND time on the now-reverted file was a confirmed no-op (idempotent —
  nothing left to revert). Re-verified through real toolbar-button clicks
  (not poked state, `#kdBtn` → `#unkdBtn` → `#unkdReportClose`) alongside
  the Help modal in the same session: `figures()` count came back correct
  and zero console errors throughout.

## Guy wire rotation — UGW→CPN (`computeUgwPairs`/`applyUgwReview`/`bearingFromWest`, ⚙ button `#ugwCpnBtn`, build 60, angle fixed build 61, pole codes widened build 62, editable review popup build 69)

- A **deliberately separate tool from Knockdown** (the owner asked explicitly
  to keep this out of the curb-code workflow) — it only ever touches **UGW**
  (guy wire anchor) and pole-type (`ULP`/`UPP`/`UGP`) points; it never looks
  at curb codes or cross-sections.
- For every non-deleted **UGW** point, `addUgwCpn` finds the nearest
  non-deleted point coded **ULP**, **UPP**, or **UGP** (`UGW_POLE_CODES`) by
  plain 2D distance (`Math.hypot(dE,dN)` over every candidate — same
  nearest-by-distance pattern `applyKnockdown` already uses to find the
  nearest **REF** point), computes the bearing of the vector UGW→pole, and
  appends `"<angle> CPN<pole id>"` to the UGW point's description.
  - **Build 62 — pole code set widened from UPP-only to ULP/UPP/UGP:** the
    owner's original worked example happened to use `UPP` for the pole, so
    build 60/61 only ever searched for `UPP`. The owner then asked to widen
    the search to also match `ULP` (light pole) and `UGP` (another pole/
    pedestal variant) — a guy wire can anchor to any of these pole types in
    the field, not just `UPP`. `addUgwCpn` now filters candidates against
    `UGW_POLE_CODES=['ULP','UPP','UGP']` instead of a single hardcoded
    `==='UPP'` check; the nearest-by-distance selection itself is otherwise
    unchanged — there's no priority between the three codes, purely whichever
    single point (of any of them) is physically closest wins. Verified on all
    3 real job files: `TOPO PASCAL`'s UGW points still pair with the same
    `UPP` points as build 61 with unchanged angles (179.61°/179.52° for
    11250/11251); Hamline (which has a real `UGP` point) and Dale (which has
    a real `ULP` point) both still resolve to the nearest actual pole
    regardless of its code — no regression, idempotent, zero console errors.
    A synthetic test (placing a `ULP`, and separately a `UGP`, closer to a
    `UGW` than any `UPP`) confirmed the search genuinely considers all three
    codes and picks the truly nearest one rather than silently preferring
    `UPP` when present.
- **Angle convention — 0° at WEST, MIRRORED (counterclockwise):**
  `bearingFromWest(dE,dN)` computes the standard survey azimuth
  (`(atan2(dE,dN)*180/PI+360)%360` — 0°=north, 90°=east, clockwise, the
  same base formula `headingAt` uses elsewhere), then re-zeroes it to west
  and MIRRORS the rotation direction: `(630-az)%360`. Due west → 0°, due
  **south** → 90°, due east → 180°, due **north** → 270° — the opposite
  rotation sense from standard clockwise survey azimuth.
  - **Build 60 originally shipped the CLOCKWISE version** (`(az+90)%360` —
    0°=W, 90°=N, 180°=E, 270°=S), matching the owner's own later verbal
    confirmation of the convention ("0 WEST 90 NORTH 180 EST SOUTH 270").
    But when the owner uploaded their actual job file (`TOPO PASCAL`), it
    turned out to contain the EXACT points from their original worked
    example (11250/11251/11258) — real ground truth, not a guess. Run
    through the app's real `STN 31`/`BS 30` setup chain, the clockwise
    formula produced **180.39°**/**180.48°** for points 11250/11251
    against the owner's stated **179.36°**/**179.31°** — off by a full
    ~1°/1.2°. The MIRRORED (counterclockwise) formula instead produces
    **179.61°**/**179.52°** — off by only **0.25°**/**0.21°**, a 5x
    smaller and mutually-consistent residual small enough to be ordinary
    rounding in a hand-typed reference value. Since the owner's own verbal
    description and their own real data directly conflicted, the more
    precise, verifiable signal (real ground truth from their own file)
    won over the terse verbal summary — this is a case where a quick
    written confirmation turned out to describe the convention backwards,
    caught only because real data became available to check against.
  - Re-verified on both original sample files (Hamline/Dale) after the
    fix: idempotent (byte-identical on a 2nd run), zero console errors,
    same nearest-pole pairings as build 60 — only the angle NUMBERS
    changed, not which UPP each UGW pairs with.
- **CPN** records which pole the guy wire is tied to (`CPN<pole id>`) — the
  owner's own phrasing suggested this is meant to eventually let a future
  step draw a line connecting the guy wire to its pole, but that drawing
  behavior itself was NOT part of this request and is not implemented —
  `CPN` is currently just a descriptive token, like `REF`, not a figure
  code that draws anything.
- **Idempotent:** re-running strips a previous run's trailing
  `<angle> CPN<id>` pair (`/\s+-?\d+\.?\d*\s+CPN\d+\s*$/i`) before
  appending the freshly computed one, so running it again after moving a
  point (or adding a new closer UPP) updates the pairing/angle in place
  instead of stacking duplicate tokens.
- **Build 69 — editable review popup instead of applying blind:** the owner
  asked for a way to override the automation, since nearest-by-distance
  "may not resolve all cases" (a guy wire's real anchor pole isn't always
  the physically closest pole — it could be across a street or on the far
  side of a building). `addUgwCpn` is gone; `🧭 UGW→CPN` now calls
  `openUgwCpnReview()`, which still runs the identical nearest-pole search
  (factored out as `computeUgwPairs()`) but only to PREFILL an editable
  review list (`#ugwReviewScrim`, a `.modal.wide` popup) — nothing is
  written to any point until **Apply**.
  - Each row (`renderUgwReviewList()`) is one UGW point: an editable
    **Target pt** text input (defaults to the auto pick, with an
    `auto: <id> ✓` note when the row still matches it), a **📍** pick-
    on-canvas button, and a live angle preview (`ugwRowAngle()`, recomputed
    on every keystroke) reading `skip` (blank target), `no such point`
    (unresolved target), or the real `bearingFromWest` angle — so the
    number that will actually be written is visible before committing.
  - **📍 pick-on-canvas** (`startUgwPick(rowIdx)`/`endUgwPick(id)`) reuses
    the same hide-modal → crosshair cursor → click a real point via the
    ordinary `pick()` → refill the field → reveal-modal-again pattern the
    COGO "Pick on canvas" (`startCogoPick`/`endCogoPick`) and circle-center
    tool already use elsewhere in the app — not a new interaction pattern,
    the same one. **Esc** cancels the pick and returns to the list with
    that row unchanged.
  - **Target accepts ANY resolvable point, not just pole-coded ones** —
    this is the actual point of "automation may not resolve all cases":
    if the real anchor is mis-coded, or simply isn't a `ULP`/`UPP`/`UGP`,
    the owner can still type or pick it directly.
  - Blanking a row's target means "skip this UGW" — `applyUgwReview()`
    silently skips blank AND unresolved/self-target rows, applies every
    row that DOES resolve (using the exact same strip-old-CPN-then-append
    write path `addUgwCpn` always used — `saveState`/`logEdit`/
    `buildLinework`/`flagDirty`, unchanged), and reports "applied to N of
    M pt(s)" so a partial apply is never mistaken for a full one.
  - Verified through the real UI (actual clicks/typing) on all 3 real job
    files with genuine UGW/pole data: row counts and auto-picks match
    build 60-62 exactly (Pascal's 11250/11251 still 179.61°/179.52° at
    pole 11258, the same ground-truth-checked values from build 61);
    **Cancel** leaves every UGW description completely untouched on all 3
    files; a bad typed point number live-updates to `no such point` with
    nothing applied for that row; **📍 pick** correctly hides/reveals the
    modal and fills the right field with the right id and a freshly
    computed angle; **Apply** with one row blanked leaves that UGW's
    description exactly `"UGW"` (no token added) while the other rows get
    their normal write — checked via the actual point descriptions after
    apply, not a return value; re-running Apply on the same (now-applied)
    state is **idempotent**, byte-identical both times, on all 3 files.
    Synthetic edge cases: a UGW with no pole anywhere in the file shows an
    empty/`no pole found nearby`/`skip` row (not a crash or a forced wrong
    pairing) and still accepts and correctly applies a manual override
    target typed by hand; a file with zero UGW points hud's a message and
    never opens the modal. Zero console errors in every scenario.
- **Build 70 — animated ring at the guy wire's own origin during a canvas
  pick:** the owner asked for a way to keep track of which UGW point a
  **📍** pick-on-canvas (build 69) is actually FOR while the review modal is
  hidden and the canvas is being panned/zoomed to find the right pole —
  nothing marked the origin point on screen during a pick. The app already
  had one ring-animation mechanism, `flash`/`drawFlash` (used by `⌖ Go to
  point`/`zoomToPoint`), but it's a one-shot ring that shrinks and fades out
  over a fixed 1200ms — wrong shape for this case, since finding the right
  pole can take much longer than 1200ms and the ring would vanish long
  before the owner's done looking.
  - Added a second, separate function, `drawUgwPickRing()`, that stays
    visible for the pick's ENTIRE duration instead of fading out once: it
    reads the currently-picking row's origin point straight off the
    existing `ugwPick`/`ugwReviewRows` state (both already tracked by build
    69 — no new global state needed) and draws a ring whose radius/opacity
    **loops** on a 900ms cycle (`(performance.now()%900)/900` → radius
    8→30px, fading out and restarting) via its own `requestAnimationFrame
    (draw)` chain — the same self-scheduling animation-loop pattern
    `drawFlash` already established, just repeating instead of terminating.
    It draws nothing once `ugwPick` is `null`, so the ring appears the
    instant `startUgwPick` runs (its existing trailing `draw()` call
    triggers the first frame) and disappears on its own the very next frame
    after `endUgwPick` clears `ugwPick` — on either a real target click or
    an Esc cancel — with no explicit start/stop bookkeeping added anywhere.
  - Wired into `draw2D()`/`draw3D()` immediately after the existing
    `drawFlash()` call in each, so it renders correctly in both plan view
    and 3D/orbit view like every other picking overlay in the app.
  - Verified through the real UI on the real Pascal job's 3 UGW points:
    starting a pick on UGW pt 11236 hides the modal, shows the crosshair
    cursor and hud hint, and a screenshot centered on the point shows a
    visible gold ring around it; a second screenshot ~300ms later shows the
    ring at a different radius/opacity, confirming it's genuinely animating
    frame to frame and not a static circle. Clicking a real different point
    (pt 11226) correctly completes the pick — fills that row's target
    field, reopens the modal, and the ring is gone in the next screenshot
    (`ugwPick===null`, no stray ring drawn); Escape mid-pick cancels the
    same way with the row's target left untouched. Re-ran the full
    regression sweep across all 5 real job files: figure counts unchanged
    (70/99/161/36/43), `collectSegments()`/`collectOffsetSegments()` still
    run with no error, every file's UGW review (Arundel included, which
    correctly has zero UGW points and never opens the modal) still
    opens/picks/cancels cleanly, re-applying is still idempotent, and zero
    console errors beyond the pre-existing, already-documented map-tile
    network block on any file.

## CPN / RPN — connect-to-point / recall-point-number (`parseDesc`/`buildLinework`/`figures`/`strokeFigure`, build 63, rendering fixed build 64, implicit-begin removed build 65)

- **Not the same thing as `addUgwCpn`'s `CPN` tag above** — that's a custom,
  descriptive text token the guy-wire tool invents (build 60-62), never
  parsed as linework. This section is the REAL vendor (Trimble/Carlson-
  style) line code the owner pointed out via screenshots + the vendor's own
  doc text, after asking "did we set up CPN code yet" and being told the
  real vendor meaning wasn't implemented. The owner explicitly said: leave
  `addUgwCpn` alone, build this instead. The two features share a name by
  coincidence — `addUgwCpn`'s tag is inert text; `CPN`/`RPN` below actually
  change a figure's drawn geometry.
- **Vendor semantics** (owner's pasted doc): `CPN<n>` — "connect to point
  number" — used when **beginning** a feature, connects the linework to a
  previously observed point `n` so you don't have to shoot a point on top
  of a point just for the sake of creating linework. `RPN<n>` — "recall
  point number" — the same idea, but used when **ending** a feature. In
  practice this means: draw ONE tie line from this specific point to point
  `n` — it says nothing about whether OTHER points sharing this point's
  figure code should be connected to each other at all.
- **Parsing:** `parseDesc` recognizes `CPN<n>`/`RPN<n>` (glued `CPN9124` or
  spaced `CPN 9124`, matching every other description-key token in this
  parser) and stores the referenced point NUMBER (a string, matching
  `p.id`) as `cpn`/`rpn` on that code's flags, unchanged since build 63.
- **Where the tie lives — build 65 rewrite:** `CPN`/`RPN` are tracked in a
  brand-new top-level global, `CONNECT` (declared alongside `CODES`), NOT
  inside `figures()`'s per-code run-building at all anymore. `buildLinework`
  (the same pass that already builds `CODES`) resolves every point's
  `cpn`/`rpn` target to a `PTS` index and pushes `{at,to,kind,code}` onto
  `CONNECT` — for EVERY point that carries the token, regardless of whether
  that point's own figure code ever has a `B` anywhere, ever forms a line,
  or is even in `CODES` at all. This is the key architectural change: a
  tie is now a fact about ONE point, computed completely independently of
  whether a "figure" exists for its code.
  - `figures()` is back to its exact pre-`CPN`-work shape for run-building
    (no `cpn`/`rpn` on the vertex object, no implicit-begin branch, the
    plain `if(f.begin){...}` / `if(!run)return;` gate, `buildLinework`'s
    "keep this code alive" check back to just `e.f.begin||e.f.cir`) — the
    ONLY addition is `r.links=CONNECT.filter(c=>r.verts.some(v=>v.i===
    c.at))` in the final `.map()` step: a **pure derived, read-only view**
    of the global list, scoped to whichever ties happen to originate from
    a vertex that's already part of this figure's real path (computed by
    the ordinary, unmodified begin/end rules). `r.links` is used only to
    decide what `inspectFig` displays — it plays no role in building or
    extending a run.
  - Drawing: `strokeFigure`'s own `f.links` loop (build 64, unchanged)
    still draws ties whose origin is part of a real figure. A new
    `drawConnectLinks(figs,proj)` draws every remaining `CONNECT` entry —
    the ones whose origin point ISN'T part of ANY figure (the whole point
    of this fix) — using a `Set` of every figured `PTS` index (built once
    from the SAME `figs` array `draw2D`/`draw3D` already computed for the
    `strokeFigure` loop, so `figures()` isn't recomputed a second time) to
    skip anything already drawn. Called right after the figures loop in
    both `draw2D` and `draw3D`.
  - The single-point inspector (`inspect()`) gained the same small
    **"Connect-to-point (CPN/RPN)"** section `inspectFig` already had
    (factored into a shared `connectTieHtml(i)` — a `TIE` badge, the linked
    point's own real current FBK line via `pointFbkLine`, and a **⌖** zoom
    button wired directly in `inspect()`, since `inspect()` doesn't share
    `inspectFig`'s delegated `.vb` handler) — this is now the ONLY place a
    lone tied node's connection is visible in the UI, since it never
    belongs to a figure `inspectFig` could show it under.
- **The bug this fixes — CPN's old implicit-begin swept an ENTIRE code's
  points into one line:** builds 63/64 mirrored the `CIR` implicit-begin
  precedent (build 40) — a `CPN`-flagged point with no run open for its
  code would open one right there, matching the vendor doc's framing
  ("CPN can be used when beginning a feature"). That was based on Dale's
  real `"RWLK3 CPN 5341"` case (point 5500, no `B` nearby) — but `CIR`'s
  version of this trick has a natural stopping point (it always auto-closes
  at exactly 3 vertices, since a circle is fixed-size); `CPN` has no such
  thing. Once an implicit-`CPN` run opens, NOTHING closes it except an
  explicit `E`/`CLS` — so it silently swallowed every LATER point sharing
  that same figure code, all the way to the next explicit `B` (or the end
  of the file), connecting them into one continuous line. The owner
  reported exactly this: a real figure code with **no `B` anywhere at all**
  (meant to stay individual, unconnected points/nodes — the app's own
  long-standing rule, "codes with no B stay points") where one point
  carried `CPN` to tie it to another line, and the fix wrongly connected
  ALL of that code's points into a single run instead of leaving the other
  points as plain nodes with just the one point getting its tie.
  - Fix: `CPN`'s implicit-begin is removed entirely — the whole point of
    build 65's `CONNECT`-list redesign above. A code with no `B` anywhere
    now behaves EXACTLY as it always did for every other code (stays plain
    points, `drawPt` draws each as a dot, never enters `figures()`'s output
    at all) — `CONNECT` doesn't care, and was never filtered by whether the
    code forms a figure to begin with.
  - `RPN` was never given implicit-begin/end power in the first place (no
    real job file on hand has ever used it), so this bug only ever applied
    to `CPN`.
- **Verified with a direct reproduction of the owner's report:** a
  synthetic 4-point figure code with no `B` anywhere (`600`/`601`/`602`/
  `603`, all just `"MISCL"` except `601`'s `"MISCL CPN500"` tying it to a
  separate real line) now correctly produces **zero figures** for `MISCL` —
  `figures()` returns nothing for that code at all, so all 4 points render
  as plain unconnected dots — while `CONNECT` still has exactly the one
  `601→500` tie, confirmed still rendering (via `drawConnectLinks`, since
  `601` belongs to no figure).
- **Re-verified against all 3 real job files:** Pascal unaffected (70
  figures, 0 `CONNECT` entries). Hamline's 2 real ties (Hamline's `CPN`
  usage always sits on points that ARE part of a genuine `B`-started
  `RWLK1` run) are completely unaffected — same 99 figures, same
  `RWLK1@700`/`RWLK1@825` `r.links`, drawn the same way via `strokeFigure`.
  Dale's figure count **drops from 162 back to 161** — matching the
  original, pre-any-`CPN`-work baseline — because point 5500 (the exact
  same "no `B` nearby" shape as the owner's report) no longer creates a
  phantom implicit figure; it's now correctly a lone node whose tie to
  point 5341 still renders via `drawConnectLinks` and still shows in its
  own single-point inspector. `RWLK4@597` (point 5502, which IS part of a
  real `B`-started run) is unaffected. Zero console errors on any file.
  Export safety (point 9124 still exports exactly once) and the `RPN`
  synthetic test were both re-confirmed unaffected by this change.

## BC..EC curve linework (`sampleCurve`/`sampleArcFit`/`circleFitLS`/`arcSegmentsForSpan`)

Current rules (builds 24-29, 34-36, 49-50; full build-by-build narrative in
`HISTORY.md`):

- A **BC..EC** span (`PC`/`PT` are aliases) renders as an arc that **passes
  exactly through every shot** — not an approximating spline, and not a curve
  that merely comes close. `circleFitLS` least-squares-fits one whole-span
  **design radius**, then `sampleArcFit` walks the span pair by pair:
  `circleThroughChordR` solves the circle of (as close as possible to) that
  radius passing through **both** real shots exactly, picking the solution on
  the same side as the overall fit so direction stays consistent. Z is linear
  between each real P.Z/Q.Z, so every shot's elevation is hit exactly too.
- **Never sample straight off the single least-squares circle** — real noisy
  shots don't sit on it, so the drawn curve drifts off the actual points
  (build 25's bug). Always solve per consecutive pair.
- **`circleFitLS` recenters on the points' local centroid before fitting**, then
  shifts the solved centre back to world coordinates. Real N/E are state-plane
  coordinates in the 100,000s-1,000,000s of feet, and squaring values that
  large loses double precision (catastrophic cancellation) in the normal
  equations. **Always test this code with realistic large coordinates** — small
  coords near the origin hide that whole class of bug.
- **Two independent ways a span is rejected to the cubic-spline fallback**, both
  of which also interpolate every point exactly:
  1. **Whole-span fit quality** — `circleFitLS` returns `null` when the max
     residual exceeds **12 % of the solved radius**. Real data can otherwise
     "fit" a circle whose shots deviate by half the radius.
  2. **Local-window sanity** — every segment's own locally-fitted radius (that
     pair plus one shot each side) is compared against the whole-span radius;
     if **any** ratio falls outside **[0.15, 6]×**, the WHOLE span returns
     `null`. A Kåsa fit through near-coincident shots can return an absurdly
     tiny radius that passes its own residual check, which draws a tight
     self-crossing loop.
  Also `null` for effectively collinear points (no meaningful circle) and for a
  2-point span (no unique circle — stays a straight line).
- Once a span passes both gates, **each segment uses its own locally-fitted
  radius**, not the one whole-span radius. A real compound curve's radius
  drifts along the run with no marker to say where; a genuinely constant-radius
  run agrees with itself window to window, so nothing changes there. The
  whole-span fit still supplies the side-of-chord tie-break reference.
- **`PCC` (compound curve) / `PRC` (reverse curve)** on the point where radius
  or direction changes splits the span into independently-fitted sub-arcs
  without ending the run (`breakIndices`/`splitAtBreaks`; the marker point is
  shared by both sub-spans, so there is no gap). Both `strokeFigure` and
  `drawOffsets` fit per sub-span. **Crews do not actually type these** (the
  owner confirmed they are curve-engineering terms), so never rely on them
  being present — the automatic per-segment radii above are what handles a real
  unmarked compound curve.
- **Offset lane lines through a curve derive their radius from the base
  segment**, not an independent re-fit: `curvedOffsetPts` reads each base
  segment's already-solved `{center,R,sweep}` and targets `R ± h` (outward
  `+h` when the base sweeps CCW, inward when CW), then solves the circle at
  exactly that radius through the two real offset points. When
  `arcSegmentsForSpan` returns `null` (a non-circular span), the lane falls
  back to running `sampleCurve` on **its own offset points** — never a straight
  chord, which would leave the lane faceted alongside a curving base line.
- **`offsetAt` mitres corners, it does not pinch them.** At an interior vertex
  it offsets the incoming and outgoing segments individually and intersects the
  two offset lines (`lineIntersect`) — the standard CAD extended/mitered corner
  (`OFFSETGAPTYPE=0`). A 1.0 ft offset at a 90° corner lands 1.4142 ft (√2)
  from the true corner, not 1.0. A straight run falls back to the plain
  perpendicular (no false miter), and a near-180° reversal stays finite.
- **Do not nudge curve samples by a curb code's steps.** `strokeFigure` has no
  `activeSteps` mechanism: a `BC` vertex carrying a curb code (e.g.
  `"RBCB B BC R624"`) must render through its true shot positions like every
  other vertex. Curb cross-sections are handled entirely by `applyKnockdown()`
  and `drawOffsets`/`curvedOffsetPts`; anything else draws a spurious second
  line parallel to the real one.
## OC tangent-arc corner — offset lane lines (`tangentArcGeom`/`offsetTangentArc`, build 48)

- **`OC`/`POC`** rounds a corner between two straight tangent runs with a
  smooth arc that's tangent to both and passes through the coded `OC` point
  (`fitTangentArc`, unrelated to `BC..EC` — no design radius is fit here,
  the arc is fully determined by the two tangent lines plus the one point).
  This was always handled correctly for the base figure line, but
  `drawOffsets` (the green H/V curb cross-section lane lines) never had any
  `OC` handling at all — every `OC` corner fell through to the plain
  `offsetAt` mitered/extended corner math (build 28), correct for a real
  sharp corner but wrong for a smooth fillet, producing the same class of
  "offset lane doesn't track the base line's curve" complaint build 27/36
  already fixed for `BC..EC` spans.
- The owner's screenshot showed exactly this at a real `RBCB` corner (point
  9674, `"RBCB OC"`, between 9673 and 9675): the magenta base line curved
  smoothly through the corner while the green offset lanes on either side
  went sharp/faceted, with visible dashed miter-guide lines instead of a
  curve.
- Fix: extracted `fitTangentArc`'s internal solve into a shared
  `tangentArcGeom(B,d1,C,d2,OC)` returning the fitted arc's `center` and
  tangent points — `fitTangentArc` itself now just calls this and samples,
  same exact computation, confirmed byte-identical output for the base
  line. Then, since perpendicular-shifting a line tangent to a circle by a
  constant distance keeps it tangent to a **concentric** circle (radius
  R±that distance) — the same "parallel offset of a circle stays centered
  the same place" principle build 29 already used for `BC..EC` offset
  lanes — `offsetTangentArc(A,B,C,D,OC,Boff,Coff)` reuses the BASE arc's
  own solved `center` (not an independent re-fit) and finds where the
  already-offset tangent lines (`Boff`/`Coff`, the existing `offsetAt`
  points on either side of the corner) touch a circle centered there.
  Verified algebraically and numerically: both of the offset arc's tangent
  points come out at the exact same radius from the base center (to 4
  decimal places) — a real circle, not two mismatched arcs — equal to the
  base radius plus the lane's own `h` offset distance.
- `drawOffsets` tracks a new `ocAt` flag alongside `bcAt`/`ecAt`; hitting an
  `OC` vertex mid-lane skips straight to the smooth offset arc (same
  skip-the-OC-vertex indexing `strokeFigure`'s own base-line handling
  already uses — the OC vertex itself is never drawn as a lane point, the
  arc runs from the offset of the point before it to the offset of the
  point after) instead of the plain miter.
- Verified against both real `OC` corners in the Hamline job (points 9254
  and 9674) in a real browser: the green lane lines now curve smoothly and
  concentrically with the base line at both, no console errors. Purely
  additive — only fires when `ocAt[k]` is true with valid bounds (mirroring
  `strokeFigure`'s own `k>=2&&k<=len-3` guard) and both neighboring offset
  points exist, so every non-`OC` curb offset in the file renders exactly
  as before.

## SO (stop offset) — offset span boundaries (`offsetAt`/`spanAdj`/`offsetPerCont`/`laneOffsetArrays`/`offsetLaneChains`)

Current rules (builds 66-68, 94-100; full build-by-build narrative in
`HISTORY.md` — this area took fifteen builds to settle, so read the rules below
before changing any of it).

- `SO` on a point stops that point's active curb cross-section offset **after**
  that point (`parseDesc` sets `map[cur].so`). It stops only the green offset
  lane/rib rendering, **never the base line**, which keeps running through
  whatever real shots follow. A later point with a fresh `H/V` template
  restarts the offset there. The offset is still drawn **at** the `SO` point
  itself.
- **A real `SO` is the only thing that breaks an offset lane.** `offsetPerCont`
  returns `per[]` (the active template per vertex) and `cont[]`, where
  `cont[k] = k>0 && per[k-1]!=null && !stopAt[k-1]` — continuity into `k`
  depends **only** on whether the prior point carried `SO`.
- **Never compare templates by object reference.** `expandCurb` returns a fresh
  array on every call, so a redundant restatement of the same curb code (very
  common in real field data — `R612` repeated on consecutive points of one
  curve) reads as a different object and would falsely break the lane. That bug
  silently killed the offset through 14 real curves across 4 job files.
- **A lane's own H/V values changing mid-run does not break it.** As long as the
  lane exists on both sides of a vertex it flows through the ordinary mitering
  branch, whatever its `h`/`v` do. This is safe because `offsetAt` only ever
  uses *this* vertex's own `h`/`v` plus its real neighbours' directions — never
  the previous point's — so a widening offset or a varying reveal (including
  Knockdown's REF-derived reveal, which is unique per point by design) tracks
  smoothly instead of jogging to a disconnected fresh start.
  **Verified invariant across every real job file: `contPrev[k] === cont[k]` at
  every drawable lane point.** If a change makes those diverge, it has
  reintroduced a false break.
- **A lane that a shorter callout drops bridges straight across to wherever it
  next reappears.** `laneOffsetArrays` tracks `lastStep` (this lane's last seen
  value, cleared only by a real `SO`): a vertex where the lane has no step of
  its own but `lastStep` exists gets a one-sided **cap** at that real vertex
  using the old value, tagged `real:false`; vertices deeper into the drop are
  left `null`. Both consumers — `drawOffsets`'s lane-line loop and
  `collectOffsetSegments` — treat a `null` op as a **soft skip**, resetting
  `started`/`prev` only when `cont[k]` says an actual `SO` broke it, so the
  next real point is joined by a plain `lineTo` from the cap. Real example:
  Lexington `RBCB1`, where 7497 connects directly to 7502, skipping 7498-7500.
- **`offsetAt(all,k,h,v,contPrev,contNext)`** mitres an interior corner only
  when the offset is both physically adjacent **and** continuous on both sides.
  A one-sided span boundary gets a plain single-segment perpendicular cap off
  whichever side is continuous (falling back to whatever is physically there
  only for a fully isolated single-point template, so it never crashes on a
  missing neighbour). Omitting both flags keeps the old physical-adjacency-only
  behaviour, so a caller that doesn't track continuity doesn't silently change
  meaning. Deciding a corner from array adjacency alone mitres an `SO` end-cap
  against a segment that carries no offset — at a real 98.7° corner that landed
  0.58 ft off a proper cap, more than the 0.5 ft offset distance itself.
- **A `BC..EC` curve fit may sample any *drawable* point, capped or real**
  (`op.slice(k-1,j+1).every(Boolean)`, not `real.slice(...)`), and reads its
  h/v from `hv[]` rather than reaching into `per[m][L]` — a capped `EC` vertex
  (whose callout restated fewer lanes, which real `EC` callouts routinely do)
  must still be allowed to curve. Only a true `null` gap disqualifies the span.
  Reading `per[m][L].h` directly crashes on a capped vertex.
- **`offsetLaneChains(all,per,cont,bcAt,ecAt,ocAt,L)` is the single source of a
  lane's drawn geometry** — straight runs, `curvedOffsetPts` through a `BC..EC`
  span, `offsetTangentArc` through an `OC` corner, and the cap/bridge rules
  above. `drawOffsets` draws exactly what it returns and
  `collectOffsetSegments` builds its snap segments from the same chains, so
  rendering and OSNAP cannot drift apart. Before this, snap used one straight
  chord per lane and sat up to 244 px from the visibly curved line it was
  supposed to snap to.
## Point cloud viewer + polygon export (`readLasBuffer`/`drawCloud`/`openCloudDialog`/`startPolyTool`/`exportPolyCSV`, build 136)

- `cloud` = `{E,N:Float64Array, Z:Float32Array, I, C, RGB, n, hdr, b, zAdj, xf, dE, dN, colorBy, size, show, hidden:Set<class>, stride}`; E/N/Z are stored already converted to app coords (Ramsey County US ft) by the current transform `xf` + shift `dE/dN` (`cloudSetXf` re-transforms in place via the exact inverse); `zAdj` is applied at draw/export time.
- `hdr.crs` (from `lasCRS`) = `{name, proj:{fwd,inv} metres↔lat/lon, hU, vU, src}` or `{name, unsupported}`; only TM and LCC projections are handled.
- LAZ needs laz-perf from `cdn.jsdelivr.net/npm/laz-perf@0.0.7/lib/web/` (script + wasm); if that fails the user gets an alert — a plain `.las` needs no download.
- Polygon export uses the classes currently shown. A file thinned on load exports only the kept points.
- Build 140: several files load into one cloud (`loadCloudFiles`; `c.files`, total cap `CLOUD_TOTAL_MAX` 8 M via one common stride); `c.dens` (default 0.10) is display only (`cloudDispStep`). ⫴ XSEC (`startXsTool`/`xsCompute`/`cloudZAt`) makes cross-section points from all loaded points.
- Session only — cleared by Unload or a page reload; not touched by Load FBK.

## REF / REF1 / REF3 — three different markers, never interchangeable

The owner's standing rule, in their own words: **REF adjusts the flow line,
REF1 adjusts the edge of traveled way, and REF3 centres a point between two
shots. Never swap them.**

- **`REF`** — the ordinary flow-line reference shot Knockdown measures a nearby
  RBCB point's reveal from (`findRefPoints`, 1.4 ft search radius, back of curb
  only). See the Knockdown section above.
- **`REF1`** — adjusts only the **outermost (last-stated) V** of an
  already-baked RBCB cross-section, i.e. the edge of traveled way, within 3 ft
  (`applyRef1Adjustment`, build 106). Automatic, folded into ⚙ Knockdown.
- **`REF3`** — centres a point between two shots (⊛ REF3 Center, build 168,
  below). Nothing to do with curb reveals.

`findRefPoints()` excludes **both** `REF1` and `REF3` (`REF_RESERVED`), so
neither can ever be picked up as a flow-line reference. Build 168 fixed this
for `REF3`: before it, only `REF1` was excluded, so a `REF3` shot sitting near
an uncoded RBCB point could be used to derive that point's reveal.

## ⊛ REF3 Center — centre a point between two shots (`computeRef3Pairs`/`applyRef3`, build 168)

- **The field problem.** You can't stand the rod in the middle of a tree trunk
  (or a pole, a post, a hydrant), so the crew shoots the object from **both
  sides**: one side carries the real code and its size (e.g. `TDTR 12`), the
  opposite side is shot as `REF3`. Either side can be shot first — the pair is
  normally shot back to back, but the tool doesn't require it.
- **What the tool does.** For every live `REF3` point it pre-picks the
  **nearest coded vertical object within `REF3_SEARCH_RADIUS` = 3 ft**, then
  opens an editable review (`#ref3Scrim`). On **Apply** each resolved pair gets
  a brand-new `NEZ` point at the exact midpoint of the two shots (`Z` = average
  of the two), carrying the object shot's **own full description**, and **both
  original shots become plain `REF3` and are commented out on export** — they
  stay live in the app (so they can still be inspected and checked), CAD just
  never sees them.
- **Which codes count as a vertical object** (`REF3_OBJ_CODES`): trees
  (`TCTR`/`TDTR`/`TSTP`/`TSHRB`), poles and towers
  (`UPP`/`ULP`/`UTPP`/`ULS`/`UGP`/`UETW`), posts, signs and standards
  (`TPST`/`TFLG`/`TSGN`/`THC`/`UPED`/`UPYS`/`UTS`/`UTSL`/`USLPD`/`MBB`/`MAIL`),
  hydrants (`WHYD`/`WTNH`/`WYH`), wells/tanks/risers
  (`WELL`/`MON-WELL`/`USTK`/`UGSR`/`UGVP`/`UWM`) — a standing/round feature
  whose centre the rod can't occupy. A plain ground shot next to a `REF3` is
  deliberately **not** auto-paired (verified). The list only gates the
  AUTOMATIC pick: a target typed or picked by hand is honoured whatever its
  code, as long as it has a code at all — the escape hatch for a mis-coded or
  unlisted object, the same reasoning as the UGW→CPN review.
- **Pairing rule.** Nearest coded object within 3 ft wins; two candidates
  within half a foot of each other are a tie, decided by whichever sits next to
  this shot in the field book (`Math.round(d/0.5)` then `|index diff|` then `d`
  — a consistent total order, so the sort is deterministic).
- **The review** (`renderRef3List`) is one row per `REF3` point: an editable
  **Object pt** field (blank = skip this REF3, nothing touched), the auto pick
  and its distance, **📍** pick-on-canvas (works in 2D and 3D via the ordinary
  `pick()`; the modal hides, the cursor goes crosshair, and a looping gold ring
  marks the REF3 origin so it's obvious which pair is being retargeted; Esc
  cancels), **⌖** zoom-to-point (keeps the review open), and a live result line
  reading `skip` / `no such point` / `can't pair with itself` / `that point has
  no code to move` / `<d> ft apart → centre "<desc>"`. Two rows aimed at the
  same object are warned about and only the first is applied. **Cancel / Esc /
  backdrop writes nothing**, same contract as the other review modals. Loading
  a new file closes an open review.
- **File position.** The centre point is `srcLine:-1` with `posAfter` =
  whichever of its two source shots comes **last** in the file, so export step
  2c writes its `NEZ` immediately after both of them — the same anchor
  mechanism the ⊙ CTR circle-centre point uses (build 38).
- **Commenting the originals out** reuses the existing `Deleted-` marker
  (`REF_DEL`, build 135) through a new export pass (2e): any point flagged
  `refCmt` gets its line prefixed, never twice. `parse()` strips the marker off
  `RAW` (so every editor/parser below sees a plain line) and tags the point
  `refCmt` again, so a job round-trips byte-identically. **Deliberate change to
  build 135's behaviour:** `parse()` now only turns the GLOBAL "comment out
  every REF-only line" checkbox back on for a stripped line that isn't a `REF3`
  shot — otherwise opening a job that used this tool would silently comment out
  every other REF in the file too. The build-109 open item still applies: it is
  **not confirmed** that Civil3D skips a `Deleted-` line quietly (the `-- `
  marker provably doesn't), so if an import throws "Unrecognizable input" on
  one of these lines, that's the same class of problem build 109 fixed for
  `REF_HIDE` and needs the same kind of fix — don't assume it's fine by analogy.
- **Re-running is a no-op** (`ref3Used`). A real bug found in testing: once a
  pair is centred, the new centre point carries the object's own code and sits
  half the pair spacing from each original shot — a perfect-looking partner, so
  a second run paired every old `REF3` shot with it and created a duplicate. A
  `REF3` shot that has already been centred is now excluded from the candidate
  list, keyed off the `Deleted-` comment flag (`refCmt`, which survives export
  and reload) plus an in-session `ref3Done`; a centre point (`ref3From`) is
  never the object half of another pair. The review's hud says how many were
  left out, so this is visible rather than silent. One consequence to know: a
  `REF3` shot that was commented out some other way (the global Check-codes
  checkbox) also reads as already centred and is left out.
- **Undo** restores both descriptions and removes the centre points (one
  `saveState` for the whole Apply).

## Insert point by COGO (`insertCogoPoint()`) — keep FBK format valid

- An inserted point must carry the **figure code** (e.g. `RCFL1`), never a
  placeholder like `COGO inserted`. CAD needs the code or the linework breaks.
- Insert at **start** (pos 0): new point gets `<code> B`; the `B` is MOVED off
  the old first point (it drops to just `<code>`).
- Insert at **end**: if the old last point had `E`, move it to the new point
  (`<code> E`); otherwise the new point is just `<code>`.
- Inserted points have `srcLine = -1` and export as fresh `NEZ` records placed
  in the right file position (not appended to a non-existent source line).

## MAP background — tiled plain-`<img>` mosaic (`fetchMapTiles`/`drawMapBackground`)

- **Why not the ArcGIS SDK:** an ArcGIS `ImageryLayer`/`MapView` loads via `fetch`/XHR
  which needs **CORS**, and `maps.co.ramsey.mn.us` sends none → blank. The service SR
  is also a custom **Ramsey County Lambert Conformal Conic** (US ft, custom datum, no
  wkid) the client can't reproject. So `USE_ARCGIS=false`; the SDK code (`initArcGIS`/
  `syncArcGIS`, `RAMSEY_WKT`, `#agmap`) is left in but dormant. Flip `USE_ARCGIS` only
  if the county server ever adds CORS.
- **Ramsey (default):** a **3×3 grid** of `/exportImage` requests (plain `<img>`, no CORS),
  each ~near-screen resolution, fired in parallel and drawn as each arrives — so it's
  ~3× sharper than one capped export and streams in progressively (fixes dark/low-res/
  slow). Survey coords are passed as the bbox directly (native county SR). Tiles are
  `[{img,ext,ok}]` in `mapTiles`; `drawMapBackground` paints a white backing then the
  bright tiles (α `mapAlpha`, brightness/contrast lift), overlapping 0.5px to hide seams.
  - **Build 22 fix:** this was `/export` (the MapServer operation name) against an
    **ImageServer**, whose REST op is `exportImage` — every county tile 404'd silently,
    so the map was always blank and immediately fell through to Esri. Fixed to
    `/exportImage`.
  - **Build 23 fix:** each grid cell requested a fixed *square* `size` even though its
    bbox (1/3 of the viewport) is almost never square — `adjustAspectRatio` defaults to
    **true**, so the server silently expanded each cell's bbox to match the square pixel
    size, by a different amount per cell (depends how far that cell's aspect ratio is
    from 1:1), making adjacent tiles drift apart as you zoomed. All 3 map sources
    (`ramsey`/`esri`/`naip`) now send `adjustAspectRatio=false` so the server always
    honors the exact bbox we compute — the one `rect()` in `drawMapBackground` also
    uses to place the tile, so the two now agree.
- **Esri fallback:** if every county tile errors, `mapSource='esri'` fetches one
  World_Imagery image (Web Mercator via `surveyToLL`/`llToMerc` calibrated transform).
- **NAIP fallback (build 22):** if the Esri tile also errors, `mapSource='naip'` tries
  one USGS NAIP image from `imagery.nationalmap.gov/.../USGSNAIPPlus/ImageServer/exportImage`
  (same Web Mercator transform/URL shape as Esri, just a different host+op) before giving
  up and setting `mapErr`. Chain is county → Esri → NAIP → error banner.
- **Refresh:** `scheduleMapRefresh` (350ms debounce) refetches on viewport change; keyed
  by `viewKey` to skip duplicates. Hidden in 3D and when MAP is off.
- **Untested here:** the sandbox blocks `maps.co.ramsey.mn.us`, so live verification needed.

## Import CSV / PNEZD (`importCSV`, ↥ Import CSV button)

- Comma-delimited coordinate import: **point number, Northing, Easting, Elevation
  (Z), Description** (PNEZD). Rows become `srcLine=-1` NEZ/control points; figure
  codes in the description drive linework like any other coded point.
- A **header row** is auto-detected (non-numeric N/E in row 1) and skipped. The
  **description may contain commas** (fields 5+ are re-joined). Blank/duplicate
  point numbers are auto-renumbered. Points are **appended** to whatever is loaded
  (import several files, or layer onto an FBK).
- Export safety net (`exportFBK` step 3b): every non-deleted `srcLine<0` point not
  already written in a figure block is emitted as a fresh `NEZ` at the end — so
  CSV-imported and simple Add-Point (COGO) points are never dropped, even with no
  FBK loaded (RAW empty).
- **Export CSV** (`exportCSV`, ↓ Export CSV button): writes every non-deleted point
  back out as a `Point,Northing,Easting,Elevation,Description` file (3-dp coords,
  header row, descriptions CSV-quoted when they contain commas/quotes). Round-trips
  with `importCSV`.

## Export DXF (`exportDXF`, ↓ Export DXF button, build 111)

- Writes a drawing, not just data — FBK/CSV export gave text a downstream CAD
  package could import, but never a drawing file with the actual linework
  already traced. `exportDXF()` produces a plain ASCII (R12-style) DXF with
  just an `ENTITIES` section — no `HEADER`/`TABLES` needed, since AutoCAD/
  Civil3D auto-creates any layer an entity references that doesn't already
  exist in the drawing, the same shortcut every minimal DXF writer relies on.
- **Coordinate convention:** `X=Easting, Y=Northing, Z=Elevation` throughout —
  the standard state-plane CAD convention, matching how a PNEZD point file
  (Export CSV) already gets consumed downstream.
- **What gets written, and from where:**
  - Every non-deleted point → a `POINT` entity (layer `POINTS`, or
    `CONTROL-POINTS` for `p.kind==='ctrl'`) plus a `TEXT` label using
    `pointLabelText(p)` — the exact same string the 🏷 Labels toolbox already
    shows on screen (falls back to the bare point id if every label checkbox
    is off, so a point is never unlabeled in the DXF).
  - Every figure (`figures()`) → `figurePolyline(f)`, the SAME
    already-verified (build 107) function rendering and the snap engine both
    use for a figure's actual tessellated geometry (a circle's full loop,
    each `BC..EC` sub-span's fitted arc/spline, an `OC` tangent arc, every
    `RT`/`X`/`RECT` jog) — never a re-derived approximation. A circle figure
    becomes a true `CIRCLE` entity; anything else becomes an old-style 3D
    `POLYLINE`/`VERTEX`/`SEQEND` block (real per-vertex Z survives, so a
    curve's elevation profile comes through, not just its plan shape) on a
    layer named `LINE-<code>` (`dxfLayer()` sanitizes the code to valid DXF
    layer characters).
  - CPN/RPN ties → `LINE` entities on layer `TIES`, from both sources a tie
    can come from: a figure's own `f.links`, and any tie whose origin point
    isn't part of a figure at all (the same `CONNECT`-minus-figured-indices
    logic `drawConnectLinks` already uses, so nothing gets drawn twice and
    nothing gets missed).
  - Standalone `⊙ CTR` circles (the `circles` global) → `CIRCLE` entities on
    layer `CIRCLES`, at the same `radiusFt*0.3048` world radius `drawCircles`
    itself renders at.
  - Curb offset cross-section lane lines → `POLYLINE`s on layer
    `OFFSET-<code>`, built by calling `offsetPerCont`/`offsetLaneChains`
    *directly* — the exact functions `drawOffsets`/`collectOffsetSegments`
    already use, carrying forward this project's entire build 94-100/108
    gap/bridge/curve-continuity history for free — rather than re-deriving
    that geometry a third time and risking a fresh instance of the same
    class of subtle bug this codebase has spent 15+ builds fixing there.
- **Nothing new was invented for geometry** — every entity's shape comes from
  a function this app already renders and snaps with. The DXF writer's own
  code (`dxfLayer`/`dxfNum`/`dxfPoint`/`dxfText`/`dxfLine`/`dxfCircle`/
  `dxfPolyline`) is pure text formatting, nothing that computes a curve,
  offset, or intersection itself.
- Verified end-to-end in a real headless browser against a synthetic job
  exercising every entity type at once (a plain 2-vertex line, a `BC..EC`
  curve, a lone 3-shot `CIR` cluster, and an `RBCB1` curb run with a real
  `H/V` offset template through its own `BC..EC` span): the DXF starts with
  `SECTION`/`ENTITIES` and ends with `ENDSEC`/`EOF`; exactly one `POINT` and
  one `TEXT` per parsed point; the `CIR` cluster produces a `CIRCLE`; the
  straight line and the curve both produce a `POLYLINE` with a matching
  `SEQEND`, the curve's with more than 2 `VERTEX` records (confirming real
  tessellation, not a straight chord); the `RBCB1` run's `H/V` template
  produces a real offset-lane chain that shows up as an `OFFSET-RBCB1`
  polyline; zero `NaN`/`undefined` anywhere in the output; zero console
  errors beyond the pre-existing, already-documented map-tile network block.
  A second synthetic test confirmed a `CPN` tie between two figures exports
  as a `LINE` entity on the `TIES` layer. `index.html`'s inline script still
  parses clean (`node --check`).

## Mobile UI pass (build 39)

- **Toolbar (`.bar`) horizontal scroll:** it's a single-row flex bar with no wrap.
  On a narrow phone viewport the row was wider than the screen with no way to
  reach the overflow — confirmed with a real headless-browser test at 390px
  width: `.bar`'s own bounding box was wider than the viewport (no scrollbar,
  no clipping) and buttons past ~373px were unclickable (Playwright's
  coordinate-based click landed on `.bar` itself, not the button, since that
  screen position wasn't really visible content). Fixed with
  `.bar{overflow-x:auto;...}` plus `.bar>*{flex-shrink:0}` (every direct child,
  including `.brand`, keeps its natural size instead of getting squished/
  wrapped into unreadable fragments) — the whole row now swipes/scrolls
  instead of overflowing invisibly. Verified every button (first and last)
  is reachable via `scrollIntoView`/swipe and actually clickable afterward.
- **Left tool column, and a real pre-existing bug it exposed:** `.tools` (the
  vertical SEL/MOVE/PAN/… icon column) is now `top:12px;bottom:12px` with its
  own `overflow-y:auto` instead of a fixed height, so it scrolls internally on
  a short viewport instead of tools running off-screen. The zoom **+/−**
  buttons used to be a SEPARATE absolutely-positioned block hardcoded to
  `top:430px` — with 10 tool buttons now (after build 38 added **CTR**), the
  tools column had grown tall enough that this fixed offset landed the zoom
  buttons ON TOP of the **MAP** button, hiding it (confirmed in a screenshot —
  MAP had visually vanished). Moved `zIn`/`zOut` to be plain trailing children
  of the SAME `.tools` flex column (with a small `margin-top` for grouping)
  instead of a second absolutely-positioned block, so this whole class of bug
  (a hardcoded pixel offset silently overlapping content as the tool list
  grows) can't recur — the column just gets one item taller/scrollable.
- **Inspector side panel — mobile drawer instead of vanishing:** below 840px
  the panel used to just `display:none` — since almost every editing action
  (viewing a point's fields, the figure/line editor, Review/edit FBK code)
  lives in that panel, this made the app effectively read-only-ish on a phone
  with zero visible feedback when you tapped a point. It's now a slide-in
  drawer (`#sidePanel`, `position:fixed;right:0` sliding in via `transform`)
  toggled by a new **☰ Inspector** toolbar button (`sideToggleBtn`, itself only
  shown below 840px), a **✕** close button in the panel header
  (`sideCloseBtn`), and a tap-to-close backdrop (`#sideScrim`). `openSideMobile()`
  — called from `inspect()`, `inspectFig()`, and `inspectMulti()`, guarded so
  it only fires on an actual selection (not the "click a point" placeholder
  state) — auto-opens the drawer the moment you select a point/figure/box-set
  on a narrow screen, so the existing selection flows didn't need to change
  at all; only the container around them gained show/hide behavior.
- **Modal width:** `.modal` was a fixed `300px` — changed to `width:min(300px,92vw)`
  (plus `max-height:90vh;overflow:auto`) so a dialog can't run wider than a
  narrow phone screen or taller than its viewport.
- **A real regression caught and fixed before pushing:** the new `#sideScrim`
  backdrop div sits, in the HTML, as a direct child of `.main` (the 2-column
  CSS Grid: `.stage` + `.side`) alongside `.stage`/`.side` — with no `display`
  rule of its own outside the mobile media query, it defaulted to
  `display:block` and was silently counted as a THIRD grid item. Grid
  auto-placement filled row 1 with `.stage` (col 1) and the invisible scrim
  (col 2), leaving no room for `.side` in that row, so it wrapped to row 2 —
  which visually shoved the entire desktop Inspector panel into a full-width
  band BELOW the canvas instead of docked on the right, even though every
  `getComputedStyle`/JS-level check (`display:flex`, `position:static`, no
  `.open` class) looked completely correct. Only comparing actual
  `getBoundingClientRect()` output against a real screenshot exposed it — a
  reminder that computed-style checks alone don't prove a layout is actually
  correct; a `display:none` element is invisible in a screenshot but still
  very much present to a Grid/Flexbox parent unless it's explicitly told not
  to be. Fixed with a base (non-media-query) `.sideScrim{display:none}` rule
  (and the same for `.sideClose`, the drawer's close button, which had the
  identical bug — visible by default on desktop with no base rule). Verified
  at 1400px (desktop: 2-column grid intact, no stray close button), 768px
  (tablet: drawer behavior, since it's under the 840px breakpoint), and 390px
  (phone: toolbar scroll + drawer both working) with real screenshots at each
  width, not just computed-style checks, specifically because of what this
  bug taught about the gap between the two.

## CIR doesn't need a B (build 40, `buildLinework`/`figures`, build 47)

- Every OTHER figure code needs an explicit `B` (begin) token somewhere to become
  a line at all — this is intentional and documented in the toolbar hint ("Lines
  need a B (begin) — codes with no B stay points"). **`CIR`/`CIRCLE` is the one
  exception**: it's inherently a fixed 3-point construct (a circle through
  exactly 3 shots), and in practice crews often shoot a small incidental circular
  feature (a manhole rim, a tree trunk) as 3 plain points with no B/E at all —
  just the shared code on all 3, and `CIR` on one of them.
- Before this fix, that pattern was silently dropped in one of two ways: (1) if
  the code had genuinely no `B` ANYWHERE in the whole file, `buildLinework`'s
  `if(!CODES[code].some(e=>e.f.begin))delete CODES[code]` deleted the code
  entirely before `figures()` ever ran (confirmed on the real job file: the
  `TRL` code has a real B for one run elsewhere, so it wasn't deleted, but a
  code with NO B anywhere would have been) — or (2) even when the code
  survived, `figures()`'s run-builder only ever starts a run at `f.begin`
  (`if(!run)return;` skips everything else), so a `CIR`-only cluster with no
  active run just never became part of any figure. Confirmed both failure
  modes on the real job file: `TRL`'s `6377 CIR / 6378 / 6379` cluster and
  `MISCL`'s `5605 CIR / 5606 / 5607` and `5608 CIR / 5609 / 5610` clusters
  were all completely invisible — never rendered, never exported as linework
  (though still present as plain shots, since that part of parsing is
  unaffected).
- Fix: `buildLinework` now keeps a code if it has a `begin` **or** a `cir`
  anywhere (`e.f.begin||e.f.cir`) — purely additive, never deletes a code the
  old rule would have kept. In `figures()`, a `cir`-flagged point with no run
  currently open implicitly starts a new run (flagged `implicitCir:true`),
  which then **auto-closes once it collects exactly 3 vertices** — regardless
  of any `E`/`CLS` token, since a circle's vertex count is always exactly 3
  by construction (this mirrors `strokeFigure`'s own `f.circle&&vs.length>=3`
  + `circle3(vs[0],vs[1],vs[2])`, which only ever look at the first 3 verts
  of a circle figure anyway). This only ever fires when `run` is null —
  a `CIR` token encountered while an explicit `B`-started run is still open
  (the normal case, e.g. a curb corner marked `CIR` mid-line) behaves exactly
  as before, just tagging that vertex for `f.circle` detection on the whole
  run, same as always.
- Verified against the real job file: `figures()` goes from 156 to 159 —
  exactly the 3 previously-invisible circles above, each now rendering as
  a proper 3-point circle (`f.circle===true`) — and every one of the other
  156 figures is byte-for-byte identical (same code, same vertex list, same
  order) to before the fix, confirmed via a full before/after diff, not just
  a spot check. A pre-existing, unrelated quirk in the same data was
  deliberately left alone: `MISCL`'s `5300 B...5304` run has no `E`/`CLS` of
  its own, so it stays open and incorrectly swallows a later, unrelated
  `5580 CIR/5581/5582` cluster into the same run — that's a "run never
  closes" problem, not a "CIR needs B" problem, and fixing it would mean
  guessing when an unclosed run should implicitly end, a materially
  different and riskier change than this one.
- **Build 47 fix — the "unclosed run swallows a later CIR cluster" problem
  build 40 deliberately left alone turned out to be a real, live bug, not
  just theoretical:** the owner's Hamline job showed a real manhole circle
  (`RCED` points 9572/9573/9574, right next to a labeled `UTS` point) not
  drawing at all — just a plain line running through where the circle
  should be. `RCED` in this file has a genuine long curb-edge line
  (`9488 B` ... `9583 E`, 6 real vertices) that happens to pass near **six
  separate** small manhole-rim `CIR` clusters coded with the SAME `RCED`
  figure code (`9095-97`, `9103-05`, `9180-82`, `9275-78`, `9417-19`, plus
  the reported `9542-44` and `9572-74`) — since that host run is still open
  (no `E`/`CLS` hit yet) by the time it reaches each `CIR` point, build 40's
  `!run&&f.cir` guard is false, so the implicit-3-point-circle path never
  fires; the `CIR` points just get appended as plain vertices into the host
  run, which then ALSO picks up `.circle=true` (`r.circle=...||
  verts.some(v=>v.cir)`) and renders one bogus circle through the host
  run's first 3 vertices only (nowhere near the actual manholes) instead of
  drawing the host line at all.
  - Fix: `figures()` now tracks a SEPARATE `cirRun` alongside the host
    `run`. Any `CIR`-flagged point that ISN'T also an explicit `B` on the
    same vertex pulls itself and the next 2 vertices OUT of the host run
    entirely (the host run is left untouched, effectively paused) into
    their own independent 3-point circle; once that circle collects exactly
    3 vertices it's pushed as its own figure, and the host run resumes
    exactly where it left off. This is different from just "close the host
    run and start a new one at the CIR point" (which would still lose
    whatever came after the last cluster if no fresh `B` ever appears
    before the real `E`) — the host run's identity and open/closed state
    are never touched by a `CIR` interruption at all.
  - The one combo deliberately left as-is: a vertex with `B` **and** `CIR`
    together (e.g. the real `"MISCL B CIR RWLK6 BC"` in the Dale job) still
    opens a normal explicit-begin run exactly as before — the new
    cir-pull-out branch only fires when `f.cir&&!f.begin`, so `f.begin`
    always wins on a shared vertex, matching the only real example of that
    exact combo on file.
  - Verified against both real jobs: Hamline's `RCED` now produces 9 correct
    figures instead of 1 wrong merged one — 7 standalone circles (the 6
    pre-existing ones plus the reported `9572-74`) all rendering as proper
    3-point circles, PLUS the host curb-edge line intact end-to-end
    (`9488→9524→9527→9528→9582→9583`, correctly skipping only the
    circle-cluster vertices) — confirmed in a real headless-browser
    screenshot that the 9572-74 circle now actually renders next to `UTS`.
    Dale's long-standing documented `MISCL@369` anomaly (called out in build
    40's own notes above, never fixed until now) is fixed as a natural
    consequence of the identical root cause: it now splits into
    `[5300,5301]` (a clean 2-vertex line, which as a side effect also makes
    its `"RT 6 RECT"` box finally render — see the RT/X/RECT section below)
    plus two correct standalone circles `[5302,5303,5304]` and
    `[5580,5581,5582]`. Total figure count: Dale goes from 159 to 161 (net
    +2, matching one wrong figure splitting into three correct ones), and
    every one of the other 150 non-`MISCL` figures is byte-for-byte
    identical to before — confirmed via a full figure-by-figure diff, not a
    spot check. Hamline's other 90+ figures (every code besides `RCED`) are
    likewise untouched.

## RT / X / RECT — right-turn, extend, rectangle (`parseDesc`/`strokeFigure`)

Current rules (builds 42-46; full build-by-build narrative in `HISTORY.md`).
Vendor (Trimble/Carlson-style) description-key codes for inserting computed
vertices without shooting every corner. The value may be glued (`RT6`) or
spaced (`RT 6`).

- **`X<value>`** (Extend) extends the current segment (prev→this point)
  straight through this point by `value` — negative falls short of the shot.
- **`RT<value>`** (Right Turn) turns 90° off the current travel direction at
  this point and draws a perpendicular segment of `value` — positive jogs right
  of travel, negative left.
- **`RECT<value>`** (Rectangle) closes the jog into a closed rectangle.
- **A chain of values may follow one `RT`.** The vendor doc's own example,
  `"BLD1 RT X10.1 5 -12.2 -5 -12.2"`, extends the segment then jogs
  perpendicular four more times, each off the **previous leg's** own direction.
  `parseDesc` therefore stores a **`jogs` array**, not scalars — every value in
  the chain survives in order, tagged `x` (straight extend) or `rt` (90° turn,
  sign = right/left). While an `RT` chain is open, a **bare number** token is
  another `rt` leg; any other real token closes the chain, so a standalone
  `X<value>` with no `RT` is still a single extend. `strokeFigure` walks the
  array leg by leg, each turn rotating 90° off whatever direction the previous
  leg ended facing.
- **A jog's incoming direction comes from the true last-drawn pen position, not
  from the previous vertex in the array.** `strokeFigure` tracks
  `lastE/lastN/lastZ`, updated after **every** `put()` — plain vertices, curve
  spans, `OC` tangent arcs, and every synthetic jog point — and RT/X/RECT read
  their direction from that. The two coincide only for the first `RT` in a
  chain; for a chain of consecutive `"CODE RT <d>"` points (common for a wall
  shot needing a constant correction) the real incoming segment runs from the
  *previous jog's endpoint* back to this point. Using `vs[k]-vs[k-1]` instead
  was ~70° out in azimuth on a real figure and landed jog points up to 11.5 ft
  from their true CAD position; the fixed version matched a Civil3D `LIST` dump
  to 0.008 ft.
- **`RECT` has three mutually exclusive branches** — check them in this order:
  1. **`v.jogs.length`** — `RECT` closes an `RT`/`X` chain: project the chain's
     own endpoint onto the base segment's perpendicular axis through the prior
     point (`d = dot(pos − prior, perp)`, `corner = prior + perp·d`). This is
     the "perpendicular/perpendicular line intersection back to the starting
     segment" the vendor doc describes, and it collapses to exactly the old
     single-value formula when the chain has one `rt` leg.
  2. **`v.rect != null`** — a standalone jog plus close at an explicit (or
     `rt`-inherited) distance. A **bare `RECT` with no value of its own**
     inherits the distance of the last `rt` leg (`rectSeen` post-pass) — in real
     usage the closing `RECT` never carries its own number, so without this it
     silently rendered as one dangling perpendicular tick.
  3. **`closeL`** — a bare `RECT` with **no value and no `rt`/`x` legs at all**,
     i.e. three real corner shots meant to close into a box (e.g.
     `"RCED B"` / `"RCED"` / `"RCED E RECT"`). Three corners fully determine the
     fourth, so no distance is needed: `corner4 = p1 + (p3 − p2)`, the standard
     parallelogram-closing vector sum.
- **`closeL` must not retrace to the current point.** The other two branches end
  `put(corner); put(prior); put(v)`, which is harmless because `prior→v` was
  already drawn as the plain base segment. In `closeL`, `p1` is two vertices
  back, so a trailing `put(v)` draws a brand-new `p1→v` chord straight across
  the box — a spurious diagonal. The path stops at `p1`, still updating
  `lastE/lastN/lastZ` to `v` for bookkeeping.
- A `CIR` cluster sharing the figure code can swallow the run before any of this
  is reached — see the CIR section; a clean 2-vertex figure is what these
  branches expect.
## Point at circle center (`startCircleCtrPick`, build 38, ⊙ CTR toolbar button)

- Places a new point at the **circumcircle center** of 3 points — for a manhole,
  catch basin, or any feature shot as 3 points around its rim rather than at its
  actual center.
- Click the **⊙ CTR** tool, then either **click 3 points** on the canvas (highlighted
  gold with a 1/2/3 order marker as you go), or **click an existing CIR-coded line**
  (a figure with a `CIR`/`CIRCLE` token — see the toolbar hint / `f.circle` in
  `figures()`) to use that line's own first 3 vertices instead of picking manually.
  **Esc** cancels a pick in progress.
- `circle3(p1,p2,p3)` (already used by `strokeFigure`'s `f.circle` branch) computes
  the center — collinear points return `null` and the tool just reports "collinear —
  no circle" with no dialog, rather than crashing or silently producing a nonsense
  center.
- **Elevation prompt:** reuses the same `zpickScrim` chooser as the apparent-
  intersection snap (`openZPick`, build 32), via a new `openAvgZPick(avg,hint,onDone)`
  that shows a single "average of 3 points" option plus the existing custom-Z field —
  `circle3` already computes that average (`(p1.Z+p2.Z+p3.Z)/3`), so this is just a
  confirm-or-override step. (Hardened `openZPick` itself to always set its own hint
  text, since the two now share the same dialog markup and a stale hint from one
  flow must never leak into the other.)
- **Code/description prompt:** a small dialog (`circleCtrScrim`) shows the computed
  N/E/Z read-only and asks for a code/description — this point doesn't belong to any
  existing figure's linework, so (unlike `insertPointOnLine`/`insertCogoPoint`) it
  gets **whatever code the user types**, not a figure's code.
- **File position — "after the 3rd point":** the new point is tagged
  `posAfter: <PTS index of the 3rd point picked>` (or the CIR line's 3rd vertex).
  `exportFBK` step 2c (new, runs before the main line-assembly loop so `nezBefore`
  is fully populated first) resolves that anchor's *current* `srcLine` and emits the
  new point as an `NEZ` record via `nezBefore[anchorSrcLine+1]` — immediately after
  the anchor's own line, the same "insert extra lines before line L" hook build 31's
  `PRISM` bracketing and the added-point logic (step 2b) already use. If the anchor
  itself has no valid position (deleted, or itself a synthetic/inserted point with no
  real `srcLine`), the point safely falls through to the existing step-3b safety net
  (dumped as a plain `NEZ` at the very end) instead of being lost.
- Verified end-to-end against the real job file: picking real points 5519/5520/5521
  computed a center, average-Z, and produced a point whose exported `NEZ` line landed
  on the line immediately following point 5521's own line; the CIR-line shortcut
  (picking figure `MISCL@369`, `.circle=true`, 8 vertices) correctly used its own
  first 3 vertices instead of requiring 3 manual clicks; 3 synthetic collinear points
  correctly showed "collinear — no circle" with no new point created and no dialog.

## Add Point (COGO) canvas pick + CAD snap (`startCogoPick`/`snapPoint`)

- The **Add Point (COGO)** dialog has a **📍 Pick on canvas (snap)** button. It
  hides the dialog, lets you click the drawing, and fills N/E/Z from the click.
- Basic CAD object snap (`snapPoint`, 2D only) in priority order: **endpoint**
  (any point/vertex — **and, since build 107, a circle's own center and its 4
  quadrant points**, from `collectCircles()`), **intersection** of two lines
  (since build 107 this requires the two REAL segments to genuinely cross —
  see below; before that it was "apparent," lines extended past their own ends
  until they crossed), **midpoint**, then **nearest** on a segment. Z is
  interpolated along the segment (W2S is affine, so the screen-space parameter
  equals the world parameter); an intersection's Z is the average of the two
  lines' Z at the crossing.
- **Build 107 — snap follows the actual rendered line, not a straight
  vertex-chord approximation of it.** `collectSegments()` used to build one
  straight segment per pair of consecutive FIGURE VERTICES, so a `BC..EC`
  curve, an `OC` tangent-arc corner, and an `RT`/`X`/`RECT` jog chain — all of
  which draw through extra COMPUTED points, not just the real shots — snapped
  onto their straight chord instead of the actual curve, sometimes tens of
  feet off on a real compound curve. Fixed by extracting the exact point-walk
  `strokeFigureMain` already used to draw a figure into a shared
  `figurePolylineFromVerts(f,vs)`/`figurePolyline(f)` (a circle's full
  72-sample loop, each curve sub-span's fitted samples, a tangent arc's
  samples, every jog point) — `strokeFigureMain` now just draws whatever this
  returns, so rendering and snapping read from the exact same geometry, with
  no way for the two to drift apart. `collectSegments()` also now includes a
  figure's own CPN/RPN tie lines, any CPN/RPN tie whose origin isn't part of a
  figure at all, and every standalone `⊙ CTR` circle — none of these could be
  snapped onto at all before. The curb offset lane lines
  (`collectOffsetSegments`) were LEFT UNCHANGED in this build — still straight
  per-vertex chords, a known pre-existing tradeoff (see build 27 below)
  deliberately left alone given `drawOffsets`'s own long, fragile bug history
  (builds 66-100). **Build 108 fixed this** — see below; the owner reported
  "snap not working on offset lines" right after this build shipped, and it
  turned out to be exactly this gap (a curved offset lane's chord could sit
  hundreds of pixels from the actual rendered curve).
- **Build 107 — intersection now requires the two segments to actually
  cross.** The owner asked for this explicitly, reversing build 12's own
  original "apparent" (extended-lines) design. `lineLineX`'s `t`/`u`
  parameters are now both checked against `[-0.02,1.02]` (a small numerical
  margin, not an open-ended extension) before a crossing counts — in both
  `snapPoint` and `pickSegmentForInsert` (which previously bounded only its
  OWN line's `t`, never the other line's `u`). Every segment also carries a
  `src` tag identifying which single rendered line it came from (a figure id,
  `id|off<lane>` for an offset lane, `id|link|<pt>`/`connect|<a>|<b>` for a
  tie, `circle|<i>` for a standalone circle); the intersection scan skips any
  pair sharing the same `src`, since two adjacent samples of ONE figure's own
  fine curve tessellation trivially "intersect" at the sample point they
  share — without this, the finer segments from the point above would
  manufacture a false self-intersection on every curve on screen. `drawSnapMarker`'s
  label/comments were reworded from "apparent intersection" to plain
  "intersection" throughout.
- **Build 108 — the curb offset lane lines now snap onto their actual
  rendered geometry too (straight, curved, or the OC tangent arc), not just
  a straight chord across the whole lane.** The owner's report right after
  build 107 shipped — "SNAP NOT WORKING ON OFFSET LINES" — traced to exactly
  the tradeoff build 107 disclosed and deliberately left alone: a `BC..EC`
  or `OC` offset lane's own chord (straight point-to-point across the whole
  curved/rounded span) could sit **hundreds of pixels** from the actual
  drawn curve, so hovering anywhere near the visible (curved) green offset
  line found nothing within any snap tolerance — confirmed numerically (a
  244px gap on a synthetic curved lane at a typical zoom). A plain straight
  offset lane snapped fine both before and after, which is why the report
  read as a blanket failure rather than "only broken on curves." Fixed by
  extracting `drawOffsets`'s own per-lane point-walk — straight runs,
  `curvedOffsetPts` through a `BC..EC` span, `offsetTangentArc` through an
  `OC` corner, and build 99's gap/bridge/cap rules for a lane a callout
  temporarily drops — into a shared `offsetLaneChains(all,per,cont,bcAt,
  ecAt,ocAt,L)` that returns the lane's real drawn geometry as world-point
  chains (breaking only at a genuine `SO`, exactly like the draw loop)
  instead of calling `ctx.moveTo`/`lineTo` directly. `drawOffsets` now just
  draws whatever this returns (byte-verified unchanged rendering);
  `collectOffsetSegments()` walks the SAME chains into fine snap segments
  instead of one chord per lane — the identical single-source-of-truth
  pattern build 107 already used for `figurePolyline`, just extended to the
  one function build 107 had explicitly left out. `offsetPerCont`/
  `laneOffsetArrays` themselves (the fragile build 94-100 machinery) were
  not touched — only how their output becomes drawable/snappable shape
  changed. See the build 108 entry in the version-history table above for
  full verification (render-output byte-identical, snap-accuracy numbers,
  and the full regression battery).
- A live osnap marker is drawn under the cursor (▢ endpoint, ○ intersection,
  △ midpoint, ⋈ nearest — build 56 changed intersection from an X/cross to a
  circle per the owner's request; endpoint/midpoint already matched; build 107
  added a circle+cross for **center** and a diamond for **quadrant**, both
  folded under the same `endpoint` OSNAP toggle rather than a new checkbox).
  No snap in range → free pick (N/E only, Z left for the user). **Esc**
  cancels and reopens the dialog. Both the figure linework (build 107: the
  actual rendered curve/circle/jog geometry, not a straight-chord
  approximation — see above) **and the curb cross-section offset lane lines**
  are snapped (`collectOffsetSegments` rebuilds the offsets as world segments
  from `offsetLaneChains` — the same actual drawn geometry `drawOffsets`
  itself uses, straight/curved/tangent-arc alike, since build 108 — see the
  build 108 note above).
- **Intersection elevation prompt** (`openZPick`): an apparent intersection of two
  lines can have two different Z values, so picking an intersection sets N/E and
  then opens a chooser — line A's Z, line B's Z, the average, or a custom value.
  Esc/Cancel returns to the Add Point dialog.
- **Build 32 — `openZPick` generalized:** it used to hardcode writing the chosen
  Z into the COGO dialog's `#simplCogoZ` field. It now takes `openZPick(snap,
  onDone)` — `onDone(z)` gets the chosen Z (or `null` on cancel) and the CALLER
  decides what to do with it. The COGO call site's callback reproduces the old
  behavior exactly (fills `#simplCogoZ`, re-shows the dialog, hud message).
  This is what let **Insert point on line** (below) share the same chooser
  without touching the COGO flow at all — only that one call site changed to
  pass a callback; `applyZPick`/`closeZPick` themselves are now just plumbing
  (`zpickCtx.onDone(z)` / `onDone(null)`).
- **Insert point on line snap (`pickSegmentForInsert`, build 32):** the
  separate, simpler **⊕ Click line to insert point** tool (`insertPt` /
  `insertPointOnLine` — distinct from the COGO dialog above; it drops a plain
  `NEZ` point at a clicked spot along one figure's own segments, chosen by
  nearest screen distance) previously had no CAD snap at all — a click only
  ever projected onto the figure's own line. It now also checks, for whichever
  of the figure's own segments is nearest the click, whether that segment
  crosses ANY other line (another figure, or a curb offset lane, via
  `collectSegments()` + `lineLineX` — the same primitives `snapPoint` already
  uses) within `TOL_X=14`px of the click; an in-range crossing wins over the
  plain along-the-line landing. On a crossing, `openZPick` prompts for the
  elevation (line A / line B / average / custom) exactly like COGO's
  intersection snap, and only then calls `insertPointOnLine(...,t,z)` — a new
  optional 5th arg that overrides the plain `p1.Z+(p2.Z-p1.Z)*t` interpolation.
  N/E still come from `t` along the figure's own segment (equivalent to the
  crossing point, verified: intersecting two synthetic lines crossing at a
  known world point recovered that exact E/N, and each line's own Z at the
  crossing to float precision). 2D only (guarded by `!is3D`, matching
  `snapPoint`), same as the insert tool itself (its toolbar button doesn't
  render in 3D).
- **Build 33 — `insertSnapOn` checkbox:** the crossing-snap above always won
  over the plain along-the-line landing whenever a crossing was in range,
  with no way to opt out — inserting near a crossing you didn't actually
  want to snap to always triggered the elevation prompt. A **Snap to line
  crossings** checkbox next to the insert-mode button (checked by default)
  gates the whole intersection-detection pass in `pickSegmentForInsert`
  (`if(!is3D&&insertSnapOn){...}`); unticked, a click always lands at the
  plain along-the-line position, same as before build 32. Purely a global
  UI toggle (`insertSnapOn`), not per-figure — persists across figures/tool
  switches, resets only on a fresh page load.
  **Superseded by build 57's OSNAP toolbox, below** — `insertSnapOn` is
  gone, replaced by `snapEnabled.intersection`.
- **Build 57 — shared OSNAP toolbox (`#snapBox`, `snapEnabled`, `syncSnapBox`):**
  the owner asked for a way to check/toggle which snap types are active, and
  for the same capability on insert-on-line, which until now only had the
  single build-32/33 intersection checkbox above. One `let snapEnabled=
  {endpoint,intersection,midpoint,nearest}` (all `true` by default) now
  gates BOTH `snapPoint()` (COGO) and `pickSegmentForInsert()` (insert-on-
  line) — each function tries its 4 stages in the same priority order
  (endpoint > intersection > midpoint > nearest), skipping any stage whose
  `snapEnabled` flag is off, and stopping the whole cascade (returning
  `null`) if `nearest` is off and nothing higher-priority matched either.
  `pickSegmentForInsert` gained two stages it never had: an **endpoint**
  snap (lands exactly on one of the clicked figure's own vertices) and a
  **midpoint** snap (lands exactly on one of its segments' midpoints) —
  both scoped to that figure's own segments only, since an inserted point
  has to stay on the line being edited; the existing intersection-crossing
  logic (build 32/33) is unchanged, just now reads `snapEnabled.intersection`
  instead of the old standalone `insertSnapOn`.
  - A floating panel (`#snapBox`, bottom-right of the canvas, CSS class
    `.snapbox`) shows a checkbox per type and appears whenever a
    snap-driven pick is actually live — `cogoPick` truthy, or `insertPt`
    truthy and 2D — via `syncSnapBox()`, called on every `draw()` so it
    never goes stale. Whichever type is engaged right now under the cursor
    (`cogoSnap.type` or the new `insertSnap.type`, tracked the same way
    `cogoSnap` always was — insert-on-line gets a live hover preview via
    `drawSnapMarker` for the first time, it previously only computed a
    landing on click) gets a green `.active` highlight on its checkbox row.
  - **A real bug found and fixed:** the box is an ordinary DOM element
    sitting on top of the canvas, so with no `pointer-events` handling it
    silently swallowed mouse events anywhere its own footprint overlapped
    the canvas — confirmed directly against a real Dale job figure whose
    segment midpoint happened to fall exactly under the toolbox's own
    `midpoint` row: every mouse event there stopped reaching `#cv`
    entirely (`pickSegmentForInsert` never even got called, confirmed by
    monkeypatching it and seeing zero invocations). Fixed with
    `.snapbox{pointer-events:none}` plus `.snapbox label{pointer-events:
    auto}` — the box's empty background/padding lets clicks pass straight
    through to the canvas underneath, while the checkbox rows themselves
    stay clickable. This is the same tradeoff every other floating overlay
    in the app (`.legend`, `.tools`) already makes just by existing on top
    of the canvas; picking a target away from the toolbox's own corner
    confirmed the underlying snap logic is unaffected.
  - Insert-on-line's side-panel UI lost the standalone `insertSnapChk`
    checkbox (superseded) — its hint text now just points at the shared
    on-canvas toolbox.
  - Verified through the REAL UI (actual button clicks, not poked state)
    on both real job files: Add Point (COGO) → Pick on canvas shows the
    toolbox and correctly highlights `endpoint` beside a real point;
    opening a figure → ⊕ Click line to insert point shows the toolbox and,
    at real segment locations, correctly resolves `intersection` → (with
    intersection off) `nearest` → (with nearest off too) `null`, no crash
    — the same cascade COGO already used. A 25-figure × 2-file
    insert-on-line sweep and a 40-point × 2-file COGO-pick sweep produced
    zero console errors beyond the pre-existing, already-documented
    `ERR_CONNECTION_RESET` from blocked map-tile fetches.

## Zoom window in 3D (`setMode`, `endInteract`, build 30)

- The **Zoom window** tool (⊕ WIN toolbar button / `Z` key, `mode='zoom'`) already
  worked in 2D (drag a box, `S2W` inverts the two corners to world coords, fit
  `view.s`/`view.x`/`view.y` to them). It did **nothing** in 3D — worse, clicking
  it while orbiting silently forced you back to 2D, because `setMode` treated
  "which view" (`is3D`) and "which tool" (`mode`) as the same switch: every tool
  except `'orbit'` set `is3D=false`.
- Fix: `setMode` now only forces `is3D=false` for tools OTHER than `'zoom'` —
  `if(m==='orbit')is3D=true;else if(m!=='zoom')is3D=false;`. Picking Zoom while
  orbiting leaves you in 3D with `mode='zoom'`; every other tool (`sel`/`move`/
  `pan`/`inv`) still forces 2D exactly as before — this is the one deliberately
  new reachable state (`is3D && mode==='zoom'`), not a general "any tool works in
  any view" change.
- `pointerdown`'s `is3D` branch checks `mode==='zoom'` first and starts the same
  `zw` marquee box used in 2D instead of starting an orbit-drag.
- **The actual zoom math is different in 3D**, because there's no inverse of the
  oblique orbit projection (`P3`) back to world coordinates the way `S2W` inverts
  the 2D affine view — so `endInteract` computes the new `orbit.s/ox/oy` directly
  in **screen space**: `f=min(w/dx,h/dy)` (fit the tighter axis), then
  `orbit.ox=-(bx-w/2-orbit.ox)*f` and the same for `oy` (`bx,by` = the drawn
  box's screen-space center). This comes directly from solving `P3`'s own affine
  form (`sx=x1*orbit.s+w/2+orbit.ox`) for the `ox` that puts the box center
  exactly at the viewport center after scaling `orbit.s` by `f` — verified
  numerically (a standalone reimplementation of `P3`): the box center maps to
  exactly `(w/2,h/2)` post-zoom and the box's half-size scaled by `f` exactly
  matches the viewport's half-size on the binding axis. (First draft of this
  formula had a copy-paste bug — an extra `w/2 -` term carried over from the
  2D `view.x` formula, which has a genuinely different shape — that put the
  box center at `(w,h)` instead of `(w/2,h/2)`; caught by that same numeric
  check, so always verify a projection-math change like this against the
  actual forward projection, not just "the code runs without throwing.")
- Cursor and the 3D hint text (`#orbHint`) now key off `mode==='zoom'` before
  `is3D`, so the cursor shows `zoom-in` and the hint reads "drag a box to
  zoom…" instead of the orbit-drag hint while the tool is active in 3D.

## 3D orbit navigation — pivot retargeting, zoom-about-cursor, middle-mouse pan (`retargetOrbitPivot`/`zoomOrbit`, build 80)

- The owner: orbiting is hard to control when there's a large distance
  between points (a real job site spans hundreds of feet), and asked for the
  mouse **middle button** to actually be put to use. Three real bugs, all in
  the same area of the pointer-handling code, combined to cause this:
  1. **The orbit pivot (`orbit.cx/cy/cz`) was set once by `fit()`/`⌖ Go to
     point` and then never moved again** until you called `fit()` again.
     Rotation genuinely happens *around* that fixed world point — so once
     you'd zoomed into a corner of a large site far from the pivot, even a
     tiny mouse drag swept that corner across a huge arc on screen (the
     farther a point sits from the pivot, and the more you've zoomed in
     — i.e. the larger `orbit.s` — the more its screen position moves for a
     given rotation). That's the literal mechanism behind "hard to orbit
     with a large distance between points."
  2. **Every zoom (wheel, or the +/− buttons) silently re-centered the
     pivot to the exact middle of the screen** via `refreshOrbitPivot()`
     (`orbit.ox=w/2-center[0]`, discarding whatever `orbit.ox/oy` pan
     offset was already there). So panning over to a distant part of the
     site with shift-drag, then scrolling to zoom in on it, would snap the
     view straight back to being centered on the old pivot — undoing the
     pan you'd just done and forcing you to redo it, over and over.
  3. **Middle-mouse-button drag was a dead no-op in 3D.** Its `pointerdown`
     handler ran BEFORE the `is3D` check and always stored `view.x/y` as
     the drag anchor — but the 3D projection (`P3`) never reads `view.x/y`
     at all (it uses `orbit.ox/oy`), so nothing visibly moved during the
     drag; then on release, `if(drag.pan&&is3D)refreshOrbitPivot()` would
     even snap the view back to center on the pivot, an unrelated jump on
     top of the button already doing nothing useful.
- **Fix 1 — retarget the pivot at the start of every orbit drag
  (`retargetOrbitPivot(sx,sy,pt)`):** unless Shift is held (Shift-drag is
  still a plain pan, untouched), `pointerdown`'s `is3D` branch now calls
  this before starting the drag. If a real point is under the cursor (the
  same `pick()` already used to select it for the inspector), that point's
  own `E,N,Z` becomes the new pivot. Otherwise the cursor is unprojected
  onto the **horizontal plane at the pivot's own current elevation**
  (inverting just the rotation step of `P3`, assuming `z1=0`: `x1=(sx-w/2-
  orbit.ox)/orbit.s`, `y1=-(sy-h/2-orbit.oy)/(orbit.s·sin(el))`, then
  `e=x1·cos(az)-y1·sin(az)`, `n=x1·sin(az)+y1·cos(az)` — the rotation
  matrix `P3` applies is orthonormal, so its inverse is just its
  transpose). Either way, since the new pivot's own projection is trivially
  `(w/2+ox, h/2+oy)` (its own `e,n,u` are all zero by construction), setting
  `orbit.ox=sx-w/2` and `orbit.oy=sy-h/2` lands it exactly under the cursor
  with **zero visual jump** at the moment of retarget — confirmed
  algebraically and numerically. Every orbit drag now rotates around
  whatever you actually clicked or pointed at, near or far from the site's
  overall centroid — **⊡ Fit** (or `F`) still resets to the whole-model
  pivot on demand, unchanged.
- **Fix 2 — zoom about the cursor instead of snapping to the pivot
  (`zoomOrbit(f,sx,sy)`):** replaces the old `orbit.s*=f;
  refreshOrbitPivot()` pattern in both the wheel handler (about the cursor)
  and the `zIn`/`zOut` buttons (about the viewport center, `w/2,h/2`).
  Since only `orbit.s` changes (rotation is untouched), the projected
  screen offsets of any fixed world content scale linearly with `orbit.s`
  around the current `ox,oy` — so `dx=sx-w/2-orbit.ox` (and `dy`) computed
  BEFORE the scale change, then `orbit.ox=sx-w/2-dx*f` (same for `oy`)
  AFTER it, keeps whatever's under the cursor pinned to that exact screen
  position through the zoom — the same principle as the 2D wheel handler's
  existing `view.x=sx-wx*view.s`, just derived for the oblique 3D affine
  form instead of `S2W`'s true inverse. This is a strict improvement over
  the old recenter-on-pivot behavior: it can only keep the view where you
  already had it (or center it, for the toolbar buttons), never yank it
  back to some other point.
  `refreshOrbitPivot()` itself is now dead code (nothing called it besides
  the wheel handler, the zoom buttons, and the middle-mouse-pan cleanup
  below, all three replaced) and was deleted rather than left unused.
- **Fix 3 — middle-mouse-button drag actually pans the 3D view:** the
  `pointerdown` middle-button branch now checks `is3D` and stores
  `orbit.ox/oy` as the drag anchor when true (`view.x/y` otherwise,
  unchanged for 2D); the matching `pointermove` handler for `drag.pan` now
  branches the same way, updating `orbit.ox/oy` during the drag instead of
  the unused `view.x/y`. The `endInteract` cleanup that used to call
  `refreshOrbitPivot()` after a middle-mouse pan (undoing the very pan that
  had — before this fix — not even visibly happened) is gone; nothing needs
  to run after a pan that already updated the right variables live.
  `e.preventDefault()` was added to the middle-button `pointerdown` branch
  too — without it, the browser's own native middle-click autoscroll cursor
  was starting at the same time as our drag and competing with it, which
  is itself part of why "using the middle button" felt broken.
- The `#orbHint` text (both its static HTML default and `setMode`'s dynamic
  version) and the 3D inspector note were updated to mention that orbiting
  re-centers on click and that middle-drag pans, alongside the existing
  shift-drag pan.
- **Verified two ways.** First, a standalone reimplementation of the
  exact projection/retarget/zoom formulas (`P3`, `retargetOrbitPivot`,
  `zoomOrbit`) confirmed numerically: retargeting onto a real point causes
  **zero** screen movement of that point; a 0.3 rad rotation immediately
  after retargeting leaves the (now-pivot) point's screen position
  completely unmoved, since it IS the pivot (rotating around a point
  doesn't move that point); retargeting onto empty ground (no point picked)
  correctly re-projects back to the exact cursor pixel; and `zoomOrbit`
  keeps a world point's screen position fixed to sub-millipixel precision
  through a 1.8× scale change. Second, and more importantly, this was
  re-verified **end-to-end through the real, running `index.html`** in a
  real headless browser (Chromium via Playwright) — no synthetic
  reimplementation this time — using synthetic point data spanning a large
  area (since this repo has no sample `.fbk` job file checked in to load a
  real one from): switching to 3D and dragging to orbit starting exactly on
  a real point snapped `orbit.cx/cy/cz` to that point's exact real
  coordinates with **zero** visual jump (the point's own `P3()` screen
  position was byte-identical before and after retarget), and the
  subsequent drag moved `az`/`el` by exactly the drag-distance formula
  (`0.008`/`0.006` rad/px, matching the pre-existing, unchanged rotation
  math); a middle-mouse-button drag panned `orbit.ox/oy` by **exactly** the
  mouse's own screen-space delta (previously a complete no-op — confirmed
  broken on the pre-build-80 code path before fixing it); and a real mouse
  wheel event over a specific point changed `orbit.s` by the expected
  ×1.12 factor while leaving that point's screen position unchanged to
  within a fraction of a pixel (a small floating-point/DPR rounding
  residual, not a formula error). Also confirmed the inline script still
  parses (`node --check`) and that ordinary 2D pan/zoom/orbit-tool-select
  behavior is untouched (the 2D code paths in every changed function are
  the pre-existing `else` branches, unmodified).

### Entering orbit with a point selected zooms to it (`setMode`, build 104)

- The owner: "when I have point select and I press to 3d orbit the[n] that
  default to zoomed to point and when nothing is select it behavior like
  normal like before."
- `setMode('orbit')` — the single function both the `#tOrbit` toolbar button
  and the `O` keyboard shortcut call — already ran `fit()` on the 2D→3D
  transition, unconditionally framing the WHOLE model regardless of any
  current selection. If a point (`sel>=0`, not deleted) is selected at that
  exact moment, `fit()` still runs first (for a sane model-scale baseline),
  then the pivot is re-targeted straight onto that point's own `E/N/Z`
  (`orbit.cx/cy/cz`, the same "pivot = a real point" idea build 80's
  `retargetOrbitPivot` already established for orbit-dragging, just applied
  once up front here), the zoom floor is bumped to `orbit.s=Math.max(orbit.s,
  6)` (the identical `6` px-per-foot floor `zoomToPoint`'s 2D branch already
  uses — `orbit.s` scales world coordinates the same way `view.s` does, so
  the same constant carries straight over), and `ox/oy` are zeroed — with
  the pivot now equal to the point's own coordinates, `P3` projects it to
  exact screen-center automatically. The same gold flash-ring
  (`flash={i:sel,...}`) build 41's `zoomToPoint` already uses plays for
  feedback.
- **Nothing selected → completely unchanged:** `sel<0` skips straight to the
  same plain `fit()` every orbit-entry already used, framing the whole
  model exactly as before this build. A selected point that's since been
  deleted falls back the same way (mirrors `zoomToPoint`'s own guard).
  Re-clicking Orbit while already in 3D (no view transition happening)
  still only ever hits the untouched `else draw()` branch, so it never
  re-snaps the view while already orbiting.
- Verified end-to-end through the real, running UI in a real headless
  browser with synthetic points spanning a large area (no sample `.fbk`
  checked into this repo): no selection reproduces `fit()`'s own
  whole-model centroid pivot byte-for-byte; a real, non-centroid selected
  point (via an actual `#tOrbit` click) lands the pivot exactly on that
  point's `E/N/Z`, `orbit.s` at the `6` floor, and the point's `P3()`
  projection at exact screen-center; re-clicking Orbit in 3D leaves the
  pivot untouched; a selected-then-deleted point correctly falls back to
  the whole-model fit. `index.html`'s inline script still parses clean
  (`node --check`).

## 3D view editing — Inspector unlocked (`inspect`/`inspectMulti`, build 83)

- The owner: "WHEN IN VIEW 3D AND SEL PION OR LINE MAKE ITT THE I CAN EDIT
  IN THAT VIEW" — 3D orbit mode should let you edit a selected point or
  line right there, not force a trip back to a 2D tool first.
- **What was actually gating edits, and why most of it had no real reason
  to:** `inspect()` (the single-point Inspector) rendered every field —
  `fDesc`/`eId`/`eN`/`eE`/`eZ` for a control/coded-NEZ point, plus
  `eHA`/`eSD`/`eZA`/`eRod` for a shot point — with `${is3D?'disabled':''}`
  baked into the HTML string, and swapped the entire Apply/Delete button
  group for a dead-end `<div class="warnbox">3D inspect mode — switch to a
  2D tool to edit.</div>` whenever `is3D` was true; `inspectMulti()` did the
  identical swap for its Delete/Restore/Clear buttons. None of this
  reflected a real technical constraint — `applyPointEdit(p)`,
  `toggleDel(p)`, and `multiDelete(bool)` (the actual functions that write
  to point data) never read `is3D` anywhere in their own bodies; they just
  take a point object (or the current `selSet`) and mutate it, identically
  regardless of which view triggered the call. The `disabled`/`warnbox`
  gating was purely a UI decision layered on top of already view-agnostic
  logic, not something the underlying edit machinery required.
- **Checked `inspectFig()` (the figure/line editor) before touching
  anything, since it's the OTHER half of "point or line":** it turned out
  to already be fully editable in 3D with zero gating anywhere — vertex
  reorder (▲▼), remove (✕), per-vertex code edits, the "render as NEZ"
  checkbox, zoom-to-point (⌖), and Street View (📷) all already worked
  identically in both views, since `inspectFig` was never written with an
  `is3D` check at all. So the real scope of this request was narrower than
  it first read: only the single-point Inspector and the multi-select
  panel needed unlocking, not the figure editor.
- **Fix:** removed every `${is3D?'disabled':''}` from both branches of
  `inspect()` (the `p.kind==='ctrl'` branch and the plain shot-point
  branch) — `fDesc`, `eId`, `eN`, `eE`, `eZ`, `eHA`, `eSD`, `eZA`, `eRod`
  are now always plain, always-enabled inputs regardless of view. Replaced
  the `${is3D?warnbox:...}` ternary in both branches with the Apply/Delete
  `chgrp` rendering unconditionally, and folded the old warning into the
  trailing note instead of blocking the action entirely — the control-
  point branch's note now reads `Edits republish this NEZ record on export
  (coords, code & point #).${is3D?' Editable here in 3D too — dragging to
  move a point still needs a 2D tool.':''}` (the shot-point branch's
  equivalent note got the same treatment). Removed the `if(!is3D){...}`
  wrapper that had gated wiring `$('applyEdit').onclick`, the
  Enter-key-submits-on-any-field handler, and `$('delBtn').onclick` — all
  three now always run. `inspectMulti()` got the same treatment: the
  `${is3D?warnbox:...}` ternary around its Delete/Restore/Clear buttons is
  gone (always rendered), and the `if(!is3D){...}` wrapper around wiring
  `$('mDel')`/`$('mRestore')`/`$('mClear')` was removed so those three
  always attach their handlers.
- **What deliberately stays 2D-only, and why — not an oversight:**
  1. **Dragging a point to a new position** — this is driven by 2D screen-
     to-world math (`S2W`) with live object-snap under the cursor; the 3D
     oblique projection (`P3`) has no such inverse (the same limitation
     build 30's own zoom-window fix and build 80's orbit-pivot math both
     already had to work around with screen-space-only formulas), so there
     is no way to know where in 3D world space a screen drag should land a
     point without inventing an assumption the app has no basis for.
  2. **The three canvas-click "insert a brand-new point" flows** — Insert
     point on line (`pickSegmentForInsert`), Add Point (COGO) → Pick on
     canvas (`snapPoint`), and ⊙ CTR circle-center picking
     (`startCircleCtrPick`) — all three depend on the same 2D-only object-
     snap primitives (`snapPoint`/`collectSegments`/`collectOffsetSegments`,
     explicitly documented elsewhere in this file as 2D-only, e.g. under
     "Add Point (COGO) canvas pick + CAD snap") for locating an endpoint/
     intersection/midpoint/nearest snap target. These already correctly
     don't render their trigger buttons in 3D (per those sections' own
     `!is3D` guards) — this build doesn't change that, since a canvas-
     click-driven pick still has nowhere valid to resolve to in the oblique
     3D projection.
  - Both of these are the exact same "no world-space inverse for the
    oblique 3D projection" limitation build 30 (Zoom window in 3D) already
    documented and designed around — this build doesn't touch either of
    them, it only unlocks the part of editing that never actually needed
    canvas geometry at all: typing a new value into a field and applying it
    is a plain textbox-to-object write (`applyPointEdit`), the same
    operation in either view.
- **Help surfaces updated so nothing still describes the old restriction:**
  the Inspector's own empty-state note (shown before anything is selected)
  changed from "3D orbits the survey by elevation — inspect only; switch
  back to a 2D tool to edit." to "**3D** orbits the survey by elevation —
  click a point or line to edit its fields right here in the Inspector,
  same as 2D; only dragging to move a point or clicking to insert a new one
  still need a 2D tool. Orbiting re-centers on whatever you click..."; the
  Help modal's **Getting Started** tab 3D bullet dropped "for inspection
  only (no editing)" and gained "Clicking a point or line opens the same
  editable Inspector/figure editor as 2D — only dragging to move a point,
  and clicking to insert a brand-new one, still need a 2D tool."; and
  `HELP_CANVAS_TOOLS`'s `'⟲ 3D'` row was reworded to `'3D orbit view (O) —
  click a point or line to edit it right there, same as 2D; see Getting
  Started for the orbit/pan/zoom controls.'` — confirmed via a full-file
  grep that no "inspect only" / "3D inspect mode" / "switch to a 2D tool"
  text remains anywhere in `index.html` after these edits.
- **Verified two ways in a real headless browser, both against the actual
  live `index.html` code paths, not a reimplementation:**
  1. **Poked-state sweep** — with `is3D=true` and a real point selected,
     confirmed every field's `.disabled` property reads `false` for both a
     control point and a shot point (`fDesc`/`eN`/`eHA`/`eRod` spot-checked
     directly), the Apply/Delete buttons exist with no `warnbox` present;
     editing `#fDesc` and clicking the real `#applyEdit` button actually
     changed the underlying `PTS[i].desc` (verified `"RBCB B"` →
     `"RBCB B RENAMED"`); editing `#eE` and applying it changed
     `PTS[i].E` to the typed value on a real control point; clicking the
     real `#delBtn` flipped `p.deleted` to `true`, and clicking it again
     (now reading "Restore") flipped it back to `false`; confirmed
     `inspectFig`'s own vertex-reorder button is present and enabled in 3D
     (proving the figure editor needed no changes, consistent with the
     investigation above); and a real click on the multi-select panel's
     Delete button in 3D actually deleted the expected count (2) of
     selected points. Zero console errors.
  2. **Real-UI, real-click sweep** (`test_3dedit4.js`) — rather than poking
     `is3D`/`sel` directly, this test clicked the real `#tOrbit` toolbar
     button to actually enter 3D through the UI, computed a target point's
     current on-screen pixel via the app's own live `P3(E,N,Z)` projection
     (not a guess at screen coordinates), and drove real
     `page.mouse.move()`/`.down()`/`.up()` events at that exact pixel — a
     single `page.mouse.click()` had proven unreliable for this canvas's
     pointer handlers in earlier build-80 testing (selection silently
     never happened), so the same move/down/up sequence already proven
     reliable there was reused. Confirmed the real click actually selected
     the target point (`sel` changed to the right index) with the real
     `#fDesc` input now present and enabled; typed a new value into it via
     `page.fill()`, clicked the real `#applyEdit` button, and confirmed
     `PTS[i].desc` updated to the typed text; then clicked the real
     `#delBtn` and confirmed `PTS[i].deleted` flipped to `true` — all
     through actual DOM interaction, immediately after the same test had
     already proven the identical edit flow works through the real UI in
     2D on a different point in the same run, showing the two views now
     behave identically for this purpose. Zero console errors.

## Face-2 (reciprocal-face) shots — export was silently un-reversing them (`finalLine`, build 110)

- **What "Face 2" means here:** a total-station shot recorded on the reversed
  telescope face reads its zenith angle as the explement of the true angle
  (`za_raw = 360 − za_true`) and its horizontal angle offset by 180° from the
  Face-1 equivalent. `parse()` (line ~743) and `applyRawLine()` (the raw-FBK
  code-editor path) both detect this and correct it the moment a line is
  read: `if(t[0]==='F2'&&za>180){za=360-za;ha=(ha+180)%360;}`. From that
  point on, **`p.ha`/`p.za` are ALWAYS stored in the corrected
  (Face-1-equivalent) form** — the raw, as-shot Face-2 numbers are never kept
  anywhere on the point object. The Inspector's own HA/ZA edit fields
  correctly show this same corrected value (that's the right thing to let
  someone edit) — this was never the bug.
- **The bug:** `finalLine()` — the one function behind both the "Review/edit
  FBK code" line preview and the real file export — took a shortcut for
  every `F1`/`F2 VA` line that ignored all of this: it always wrote
  `t[3]=deg2dms(p.ha)` and `t[5]=deg2dms(p.za)` straight from the
  already-corrected internal values, while leaving `t[0]` (the original
  `F1`/`F2` token, read straight off the source line) completely alone. A
  Face-1 shot is unaffected by this (F1 never gets corrected, so `p.ha`/
  `p.za` already equal the raw values) — but a genuine Face-2 shot whose raw
  ZA was over 180° got its parse-time correction silently **undone** on
  every export: the corrected (now ≤180°) angle got written back out under
  the unchanged `F2` label, which is exactly the "HA shifted 180°, ZA =
  360−ZA vs. the original" signature a QC diff between two exports of the
  same job would find — and did: the owner had an independent QC pass done
  comparing `TOPO_PASCAL-EDITED.fbk` against a combined
  `TOPO_COMBINED_-_EDITED-SEP15.fbk`, which flagged 7 points
  (11331/11399/11428/11461/11465/11467/11471) with exactly this reciprocal
  transformation between the two files, both still labeled `F2 VA` in both.
  This wasn't limited to those 7 points — it happens on **every** untouched
  Face-2 shot in **any** file this app exports; those 7 were just whichever
  ones the manual diff happened to check.
- **Why this matters even though re-loading the app's own export back into
  the app itself still computes the right N/E/Z either way** (the
  correction is its own inverse, and the app's `za>180` gate never
  double-fires on its own re-parse of its own already-corrected output) —
  the real risk is any OTHER reader of the exported file (Civil3D, the
  original data collector, or a QC diff exactly like the one that caught
  this) that expects `F2` to still mean "needs the standard correction." A
  tool that gates on ZA>180° the same way this app does would see an
  already-corrected line and correctly do nothing — fine. A tool that
  flips any `F2` line unconditionally would undo the app's own correction
  and land back on the original, WRONG pre-correction angle — a silent,
  genuine position error introduced purely by passing the file through
  this app's export.
- **Fix:** `finalLine()` now re-derives, fresh from the untouched
  `RAW[p.srcLine]` text on every call (never from a stored per-point flag),
  whether THIS line's own original face + ZA combination would have
  triggered the parse-time flip — `const flipped=t[0]==='F2'&&
  dms2deg(+t[5])>180` — a fixed property of the source line's own original
  text, completely independent of whether the point has since been edited —
  and un-applies that same transformation to the CURRENT `p.ha`/`p.za`
  before serializing: `outHa=flipped?(p.ha+180)%360:p.ha;
  outZa=flipped?(360-p.za)%360:p.za`. An untouched point's corrected value
  un-flips right back to its original raw appearance (numerically exact,
  modulo the same DMS-string round-trip precision `id`/`sd` already had); a
  genuinely edited Face-2 point (a rod-height fix, a coordinate edit, or a
  direct angle edit in the Inspector) still serializes correctly — the
  edit lands in the SAME raw-Face-2-looking convention (ZA still >180°) the
  source line used, so it reduces to the right position whether re-parsed
  by this app or by any other tool following the standard reciprocal-face
  convention.
- Verified against the REAL extracted `finalLine`/`dms2deg`/`deg2dms`
  source (not a reimplementation), first reproducing the exact bug
  numerically (a raw `F2 VA` shot with HA 45°/ZA 250.5432° parses to the
  corrected 225°/110°, and the OLD code exported it right back out as
  `F2 VA ... 225 ... 110` — the identical transformation the QC report
  described) before writing the fix, then confirming 4 cases against the
  fixed code: an untouched genuine Face-2 shot (raw ZA>180°) now round-trips
  its HA/ZA back to the original raw values, where the old code exported
  the wrong, reversed pair; a plain `F1` shot is completely unaffected; an
  `F2`-labeled shot whose raw ZA was already ≤180° (never needed the flip
  in the first place) round-trips unchanged either way; and a genuinely
  EDITED Face-2 shot (Inspector ZA changed from the corrected 110° to
  105°) exports as a proper raw-Face-2-looking line (ZA still >180°) that
  re-parses back to exactly the edited 105°, not the original 110° and not
  a double-flip.
- **Checked every other area an angle-on-a-shot could get "messed up" the
  same way** (per the owner's ask to look everywhere this can happen), by
  grepping every `deg2dms(p.ha)`/`deg2dms(p.za)` call site in the file:
  the Inspector's own HA/ZA edit fields (correctly show the corrected
  value, by design — this was never wrong) and the `moveTo`/edit-log
  message (a cosmetic before→after string in the edit log, never exported)
  were both already fine and needed no change. `finalLine()` was the only
  place with this bug. `index.html`'s inline script still parses clean
  (`node --check`).

## Rod height (prism) — view + correct (`origPrism`, build 31)

- A shot's rod/prism height (`p.prism`) was always parsed (from the FBK's
  standalone `PRISM <value>` line, which applies to every subsequent shot on
  that setup until the next `PRISM` line) and used to compute `Z = station.Z +
  hi + vertical_component - prism`, but it was never shown or editable — if a
  crew logged the wrong rod height for one shot, there was no way to fix it
  in the app.
- The inspector now shows a **Rod HT** field for shot points (next to the
  `From STN … (HI …)` line). Editing it and hitting Apply sets `p.prism` and
  calls `reduce(p)` — the exact same recompute used for an angle/distance
  edit — which leaves `p.ha/p.sd/p.za` (the actual total-station observation)
  untouched and only recomputes `Z`. If N/E/Z or HA/SD/ZA are edited in the
  *same* Apply, the new rod height is applied first, so `setShotFromNEZ`/the
  angle branch both pick it up automatically — no special-case interaction
  needed, verified physically: increasing the rod height by 0.5 ft lowers Z
  by exactly 0.5 ft, nothing else on the shot changes.
- **Export is the tricky part**, because `PRISM` is not a per-shot field — one
  line sets the height for every subsequent shot on the setup, so you can't
  just rewrite it in place without silently changing every OTHER unedited
  shot that relied on the original value. `exportFBK` instead brackets only
  the corrected shot: a `PRISM <new height>` line immediately before it (in
  `nezBefore[p.srcLine]`, the same "insert extra lines before line L" hook
  the NEZ-reordering logic already uses) and a `PRISM <original height>` line
  immediately after (`nezBefore[p.srcLine+1]`) restoring it for whatever
  follows. `p.origPrism` (captured once at parse time, never mutated) is what
  the restore line and the "is this shot edited" check (`p.prism!==
  p.origPrism`) both key off.
- Verified with a full round trip: parsed a synthetic setup (`PRISM 5.000`
  then three shots), edited the middle shot's rod height to `5.500`,
  generated the bracketed export text, then re-parsed THAT text with the
  unmodified original parser — the edited shot's Z came back exactly
  corrected, and both neighboring shots (before and after, same setup) came
  back with their Z completely unchanged, proving the bracket never leaks
  into any other point's data.

## Box (marquee) multi-select (`selSet`, `inspectMulti`, `multiDelete`)

- In **SEL** mode, dragging on empty canvas draws a marquee (reuses `#zwbox`); on
  release, every non-deleted point whose `W2S` screen position is inside the box is
  added to `selSet`. **Shift/Ctrl-drag** adds to the existing set instead of replacing.
- A short drag (<5px) is treated as a **click** → figure pick / deselect (so clicking
  a line still selects the figure). `sel` (single) and `selSet` (multi) are mutually
  exclusive — selecting one point clears `selSet`.
- Selected points highlight gold (`drawPt` uses `hot=i===sel||selSet.has(i)`).
  `inspectMulti()` shows the count with **Delete / Restore / Clear**; `multiDelete()`
  bulk-sets `.deleted` (archived as Deleted on export). **Del/Backspace** deletes the
  set, **Esc** clears it (both guarded against typing in inputs). Undo/redo clears it.

## Figure / line code review (`inspectFig`)

- Each vertex row shows its **current** formatted FBK line via `pointFbkLine()`
  (reflects edits; inserted points with `srcLine = -1` render as an `NEZ`
  record instead of a blank line). After a COGO insert the panel refreshes
  automatically so the new point's line shows.
- **Render line as NEZ** checkbox (`figNEZ[figId]`) → on export, every vertex
  of that line is emitted as an `NEZ` coordinate record (originals archived as
  `Deleted`). Use it so the linework is independent of which setup each point
  was shot from. The FBK code editor (`applyRawLine`) now also accepts `NEZ`
  lines, not just `F1/F2 VA`.
- **Zoom to point (build 41):** each vertex row's button group has a **⌖**
  button (alongside ▲▼ reorder / ✕ remove) that calls the new `zoomToPoint(i)`
  — pans the view to center that point, zooms in (`view.s=Math.max(view.s,6)`
  in 2D, re-centers `orbit.ox/oy` in 3D), and plays the same gold flash-ring
  animation (`flash`/`drawFlash`) as the toolbar's **⌖ Go to point**. Unlike
  Go to point, it does **not** call `inspect()`/change `sel`/`selFig` — you
  stay on the figure's vertex list instead of getting bounced to the
  single-point inspector, since the point being useful here is jumping the
  *canvas* to a vertex while still mid-edit on the line, not inspecting that
  one point in isolation. `gotoPoint()` (the toolbar button/`G` key) was
  refactored to call the same `zoomToPoint(i)` internally instead of
  duplicating the pan/zoom/flash math — one implementation, two entry points.

## Street View (`svOpenForPoint`/`openSvModal`/`svGoto`/`svShowMarkers`, builds 51-54, 58-59, 78-79)

A live, embedded Google Street View panorama for eyeballing the linework against
reality. Two entry points: the single-point inspector's **📷 Street View**
button, and a per-vertex **📷** on every row of the figure/line editor. The full
build-by-build history — including a six-build CSS chase whose root cause turned
out to be billing — is in `HISTORY.md`.

- **Obtaining the panorama:** `new google.maps.Map($('svPanoDiv'), {center, zoom,
  streetViewControl:false})` → `.getStreetView()` → `.setOptions({...})` →
  `.setVisible(true)`, matching Google's own `streetview-overlays` sample. Do
  **not** construct `new google.maps.StreetViewPanorama(...)` directly. `svPano`
  is cached and reused across modal opens (`if(!svPano){...}`).
- **Every vertex of the current line is a numbered marker on the panorama
  itself** — `new google.maps.Marker({position, map: svPano, ...})`. A `Marker`'s
  `map` property accepts `Map|StreetViewPanorama|null`; this is the point of the
  feature, so do not "fix" it into markers on a plain `Map` (a `Map`'s markers
  do not carry into its panorama once the panorama takes the div).
- `svGoto(idx)` moves position and heading (`setPosition`/`setPov`, heading from
  `headingAt`) and updates the `pt <id> · <k>/<n>` label and the Prev/Next
  `disabled` state at both ends. It **no-ops until `svPano` exists**, and
  `openSvModal` disables the nav buttons until the first `svGoto` runs —
  clicking Prev/Next before the async Maps script loads used to throw.
- **`ensureGMaps(cb)`** polls (150 ms, ~22 s) for `google.maps.StreetViewPanorama`
  before anything touches it. On timeout the modal swaps in a plain
  `streetViewURL` deep link rather than leaving a dead loading state. That
  fallback content must be wrapped in its own nested block `<div>` —
  `#svPanoDiv` is a flex container, so a bare `<br>` between direct flex
  children does not break the line.
- **↗ New tab** opens the current point (`svCtx.idx`) on the real Google Maps
  site via `streetViewURL`/`headingAt`, with `noopener`. Works even if the
  embedded panorama never loads, since `svCtx` is set synchronously.
- **The API key is embedded in `index.html`'s closing `<script src=".../js?key=...">`.**
  That is normal for Maps JS keys — they are restricted by HTTP **referrer**, not
  kept secret. Rotating the key means editing that one line. A referrer-restricted
  key will not load from a `file://` page (no `Referer` header is sent).

**Root cause of the long colour chase — read before touching any CSS here.**
Builds 72-77 iterated on `filter`/`mix-blend-mode` resets against reported
inverted-then-black panoramas. The real cause was in the browser console all
along: `"You must enable Billing on the Google Cloud Project"`. Without billing
the panorama degrades to an unstable rendering state, and whichever CSS tweak
happened to be live just changed how the already-broken output looked. **No CSS
in this repo can fix that.** If colour or blackout symptoms return, get the
browser console output first — do not iterate on CSS blind.

- **Keep** `color-scheme:light only` + `forced-color-adjust:none` on `#svPanoDiv`
  (build 54). That is a genuinely separate, independently-confirmed fix for
  Chrome's own forced-dark-mode heuristic misreading the panorama canvas.
- **Never force `filter` or `mix-blend-mode` on `#svPanoDiv`'s descendants.**
  Google's renderer uses its own blend modes to cross-fade loading tiles;
  overriding them on `canvas`, `img`, `.gm-style` or `#svPanoDiv *` made the
  view go black on orbit and on markers appearing.
- **Inversion, if ever wanted again, is an independent overlay** (builds 78-79,
  on branch `claude/streetview-color-test` only, **not merged**): `#svPanoDiv`
  wrapped in `#svPanoWrap`, with `#svInvertOverlay` as a **sibling** (never a
  child) using `mix-blend-mode:difference` against white, `pointer-events:none`,
  toggled by an **Invert colors** checkbox (`svInvertOn`, synced by
  `syncSvInvertOverlay()` on every open). Because it touches nothing Google
  manages, it cannot be wiped by the panorama mount or fight its style updates.
  `svSyncOverlayFullscreen()` (on `fullscreenchange` + the webkit variant)
  reparents it **into** the fullscreen element at `position:fixed` — the
  Fullscreen API only paints descendants of the fullscreened element, so a
  sibling overlay simply stops rendering otherwise.
- **This sandbox cannot reach Google's domains** (`maps.googleapis.com`,
  `www.google.com`, `cbk0.google.com` all blocked by the network policy), so the
  live panorama, its markers, and anything colour-related can only be verified in
  a real browser by the owner. Everything else (modal open/close, Prev/Next,
  premature-click guard, the fallback path, computed styles) is testable here.

**Still open:** markers reportedly not lining up perfectly with the curb. This
may be a real bug in `svLatLng`/`surveyToLL`, or ordinary Street View parallax —
the panorama is shot from wherever Google's car drove, which is never the curb
line a marker sits on. Do not touch the coordinate transform without a
screenshot showing which it is.
## Point marker symbols (`drawPtSymbol`, build 55)

- The 2D canvas draws every point as a small colored dot (`drawPt`) — control
  points gold, shots blue/green, selected gold-and-bigger, deleted a red X.
  That tells you the point's *state* at a glance but nothing about its
  *feature type* without opening the inspector. `drawPtSymbol(p,x,y,r)` adds
  a small outline shape drawn AROUND that same dot (the dot stays visible in
  the center — this is an addition, not a replacement) so common feature
  families are readable straight off the canvas:
  - **☐ Square** — any point carrying a real curb code in its description.
    Reuses the exact same token scan `applyKnockdown` already uses to find a
    curb code (`(p.desc||'').toUpperCase().split(/\s+/).some(t=>CURB_BOC[t]||
    CURB_FL[t])`) — so "has a curb code" means the same thing here as it does
    everywhere else in the app, no separate/duplicate definition to drift out
    of sync. A point whose curb code has already been baked into H/V tokens
    by Knockdown no longer matches (the literal code string is gone from the
    description at that point) — consistent with how `applyKnockdown` itself
    treats that case.
  - **△ Triangle** — a figure code (the description's first whitespace token)
    starting with the letter `C` — e.g. `CP` (control point), `CHK`
    (checkpoint), `CIP`, `CNL` in the real job files on hand.
  - **🌲 Tree emoji** — the two tree codes `TCTR`/`TDTR` specifically (an
    exact match, not just "starts with T").
  - Checked in that order (tree → square → triangle) since tree is the most
    specific match (an exact code, not a prefix or token-membership test);
    in practice a point only ever matches one of the three anyway, since
    curb codes and the sample `C`-prefixed codes on file don't overlap.
- Wired into `drawPt` behind the SAME visibility gate the point-ID label
  already uses (`p.kind==='ctrl'||view.s>3||hot`) — symbols only show at a
  reasonable zoom level (or for control points / the hot/selected point),
  so a zoomed-out full-file overview doesn't turn into visual noise, exactly
  matching how the existing ID labels already declutter themselves.
- Legend (`#legend`, top-right of the canvas) gets three new rows matching
  the on-canvas colors — a square-outline swatch, a CSS-border-triangle
  swatch, and the tree emoji itself — so the symbols are self-explanatory
  without needing to ask what they mean.
- Verified in a real headless browser against both real job files: zoomed
  screenshots of a real `TCTR` point (9089, Hamline), a real `CP` control
  point (point 1, Hamline), and a real curb point (`"RBCB EC L824"`, point
  9231, Hamline) each show exactly the right symbol, correctly centered, not
  obscuring the dot underneath. A full sweep classifying every non-deleted
  point in both files into exactly one bucket found sane, non-zero counts
  for all three categories on both files (Hamline: 33 tree / 5 square / 59
  triangle / 869 none out of 966; Dale: 38 tree / 46 square / 53 triangle /
  1586 none out of 1723), and forcing a full canvas redraw at `view.s=1`
  (well past the zoom threshold, so every symbol actually draws) produced
  zero console errors on either file.

## St Paul code list & symbols (`SP_CODES`/`SP_SYMN`/`SP_SYMP`, build 167)

- The City of Saint Paul's own December 2026 survey code list, built straight
  into `index.html` from the city's kit (the `St Paul Survey Codes` artifact) —
  **not** retyped by hand, so it can't drift from what the crews' controllers
  and the Civil 3D template actually use.
- **`SP_CODES[CODE] = [type, description, category, CAD layer, controller
  groups ('|'-joined), symbol, CAD label format]`** — 208 codes.
  `type` is `'P'` (point code: draws a symbol) or `'L'` (line/figure code).
  `symbol` is either an **index into `SP_SYMN`/`SP_SYMP`** (one of the city's
  own symbol blocks) or `'x'` / `'dot'` / `'tri'` for the three plain Civil 3D
  markers its point styles use where no block is involved — `m_X` (the city's
  own "one marker style for all marker points", a plain X), `_DotSmall` and
  `AeccTickTriangle`. Sources: the code register for code/description/type/
  layer/groups, and the `DescriptionKeys` + `PointStyles` sheets of
  `StPaul_Civil3D_CodeList_2026.xlsx` for the label format and the
  code → point style → symbol-block mapping.
- **`SP_SYMP[i]`** is block `SP_SYMN[i]`'s geometry, extracted from
  `StPaul_Point_Blocks_2026.dxf` with `ezdxf`: nested `INSERT`s expanded,
  `WIPEOUT` masks dropped (they're a background mask, not linework),
  arcs/bulges/ellipses tessellated, Douglas-Peucker simplified, and **scaled by
  the largest |x| or |y|, never re-centred on the bounding box** — that keeps
  the block's own insertion point (the shot itself) at `(0,0)`, so a symbol the
  city deliberately draws *off* its insertion point (`V-TOPO-SIGN` — the sign
  head sits above the post base) keeps that offset instead of sliding onto the
  point. Primitives, y up, all inside [-1,1]:
  `['l',x,y,…]` polyline · `['f',x,y,…]` filled polygon · `['c',cx,cy,r]`
  circle · `['t',x,y,height,text,halign,valign,rotation]` text (DXF align
  codes). 90 blocks, ~40 KB.
- **On the canvas** (`drawPtSymbol`, 2D): the point's first description token is
  looked up first. A **point** code with a block of its own draws that block
  around the dot at half-size `r+9` px, coloured by its category
  (`SP_CAT_COL`), behind the same `p.kind==='ctrl'||view.s>3||hot` visibility
  gate build 55 already used — so symbols declutter when zoomed out exactly as
  before. A code whose city point style is only a plain marker (93 of the 208 —
  ground shots, `REF`, floor elevations, building lines) is **deliberately left
  to build 55's existing fallbacks** rather than stamping an X on every ordinary
  shot; it still appears, marker and all, in the Help list so the register is
  complete.
  - Deliberate behaviour change from build 55: `TCTR`/`TDTR` draw the city's
    real conifer/deciduous tree blocks instead of the 🌲 emoji, and
    `CP`/`CHK`/`CIP`/`CMN`/… draw their real monument symbols instead of the
    generic "code starts with C" triangle. Both fallbacks still fire for any
    code that is **not** in the city list, and the legend says so.
- **❓ Help → St Paul Codes** lists all 208 rows (rendered symbol, code,
  description, type, CAD layer, controller group), built once like the Curb
  Database tab and filtered live by code/description/layer/group. A `'L'` code
  shows a small polyline glyph instead of a symbol.
- The single-point **Inspector** shows a `St Paul code` row (description · type ·
  CAD layer) whenever a point carries a code from the list (`spCodeKv`).
- Not done, deliberately: nothing here changes export. `↓ Export DXF` still
  writes its own `POINT`/`TEXT` entities, not `INSERT`s of the city blocks —
  that would need the block definitions in the DXF too, and nobody asked for it.

## Point label toolbox (`pointLabelText`/`labelShow`/`labelSize`, build 71, 🏷 Labels button)

- Before this, a point's on-canvas text label was hardcoded to exactly one
  field, picked purely by point kind: a control point always showed its
  **code** (`p.desc.split(' ')[0]`), every other point always showed its
  **point number** — fixed 10px font, no way to see a shot's code or
  elevation on the canvas without opening the inspector, and no way to
  resize the text.
- **🏷 Labels** (top toolbar) toggles a small floating panel (`#labelBox`,
  reuses the `.snapbox` OSNAP-toolbox CSS for consistent styling, an
  additional `.labelbox` rule repositions it bottom-left — `left:64px`
  clears the tool column, `bottom:44px` clears the hud text row — so it
  never collides with either) with three independent checkboxes —
  **Point #**, **Code**, **Elevation** — plus a **Size** range slider
  (7-20px, live readout).
- `pointLabelText(p)` builds the label string from whichever of
  `labelShow.num`/`.code`/`.elev` are checked, space-joined in that fixed
  order (e.g. Code+Elevation with Point # off on a real `UGW` point reads
  `"UGW 229.00"`; all three reads `"11236 UGW 229.00"`), returning `''`
  when every box is off — the caller skips the `fillText` call entirely on
  an empty string, so unchecking everything draws no label at all rather
  than an empty string artifact.
- One shared function drives **both** the 2D (`drawPt`) and 3D (`draw3D`'s
  point-painter loop) label draws — both were switched from their old
  hardcoded `ctx.font='600 10px ...'` + single-field `fillText` to
  `pointLabelText(p)` + the `labelSize` variable
  (`` `600 ${labelSize}px ui-monospace,monospace` ``) — so the toolbox
  controls what's on screen in plan view and orbit view identically, one
  set of checkboxes for both.
- **Default state reproduces the old look almost exactly:**
  `labelShow={num:true,code:false,elev:false}`, `labelSize=10` — plain
  point numbers at 10px, same as every non-control-point always showed
  before this build, so nothing changes for anyone who never opens the
  toolbox. The one deliberate behavior change: a **control point** now
  also defaults to showing its number instead of its code (previously
  code-only for control points specifically) — tick **Code** back on to
  get the old control-point look, since the whole point of this feature is
  no longer hardcoding a different field per point kind; every checkbox
  now applies uniformly to every point.
- Verified through the real UI on the real Pascal job file: toggling **🏷
  Labels** shows/hides the panel; a zoomed screenshot at the default state
  matches the pre-existing plain-point-number look; ticking Code+Elevation
  (Point # off) shows `"UGW 229.00"` next to point 11236 — confirmed both
  via a direct `pointLabelText()` call and a real rendered screenshot;
  ticking all three shows `"11236 UGW 229.00"`; dragging the size slider
  to 18px visibly enlarges every on-screen label and updates the panel's
  own readout; unchecking all three produces an empty string and draws
  nothing. Re-ran the full regression sweep across all 5 real job files
  cycling every checkbox combination (num-only / code-only / elev-only /
  all-three / none) through both `draw2D()` and `draw3D()`: figure counts
  unchanged (70/99/161/36/43), zero console errors beyond the
  pre-existing, already-documented map-tile network block on any file.

## Help & Reference modal (`openHelp`/`renderHelpTables`/`curbCardsHTML`, build 81, ❓ Help button)

- The owner asked for a help menu covering how to use the app, what each
  tool does, and a list of the curb data — this had never existed; the only
  documentation was scattered across button `title=` attributes, the
  inspector's `.note` div, and this file (which the owner never sees inside
  the app itself).
- **`#helpBtn`**, top toolbar — deliberately **never `disabled`**, unlike
  almost every other toolbar button (Fit/Export/Knockdown/etc. all require a
  file loaded first) — so a brand-new user can open Help before loading
  anything at all.
- **4 tabs** (`.helpTab`/`.helpPane`, toggled by `setHelpTab(name)` — sets
  `.on` on the matching button/pane, plain CSS `display:none` otherwise, no
  framework):
  - **Getting Started** — the load/import → inspect/edit → bulk-tool
    (Knockdown/UGW→CPN) → export workflow, plus a short rundown of the 2D/
    3D/MAP/Labels view controls (including build 80's orbit-pivot-retargets-
    on-click and middle-drag-pans behavior, so this doesn't go stale the
    next time orbit navigation changes — update this tab alongside any
    future 3D nav change).
  - **Tools** — 4 tables built at open-time by `renderHelpTables()` from 4
    plain arrays (`HELP_TOOLBAR`, `HELP_CANVAS_TOOLS`, `HELP_KEYS`, plus the
    hardcoded mouse/touch table): the top toolbar's buttons, the left
    canvas-tool column's buttons, every keyboard shortcut the app's own
    `keydown` handlers actually implement (`v/m/p/z/o/i/c/a/f/g`, Ctrl+Z/Y,
    Del/Backspace, Esc), and mouse/touch gestures (left/middle/shift-drag,
    wheel, pinch, Del, Esc). These arrays are hand-written summaries of
    behavior that already exists elsewhere in the code (button `title=`
    text, the `keydown` handlers, the `.note`/`#orbHint` text) — **keep them
    in sync**: if a shortcut or tool's behavior changes, update its row here
    too, the same discipline this file's other sections already expect.
  - **Description-Key Codes** (`HELP_CODES`) — one row per line code this
    app parses (`B`/`E`/`CLS`, `BC..EC`, `PCC`/`PRC`, `OC`, `CIR`, `H<v>
    V<v>`, `SO`, `RT<v>`, `X<v>`, `RECT<v>`, `CPN<n>`/`RPN<n>`, `REF`,
    `PRISM<v>`) — summarizing the behavior already fully documented in this
    file's own dedicated sections (BC..EC curve linework, OC tangent-arc,
    SO stop-offset, RT/X/RECT, CPN/RPN, Knockdown's REF workflow, Rod
    height's PRISM bracketing) so a user doesn't have to dig through this
    whole file to find the one line they need.
  - **Curb Database** — the actual reason this needed live data instead of
    a written table: `curbCardsHTML(db,kd)` reads the app's real
    `CURB_BOC`/`CURB_FL` objects directly (`Object.keys(db).sort().map(...)`)
    and renders one card per code showing its real `H`/`V` step string
    exactly as `expandCurb` would consume it — so this list **cannot drift
    out of sync** with what Knockdown actually does, the way a hand-typed
    second copy of the database eventually would once someone edits
    `CURB_BOC`/`CURB_FL` and forgets the docs. Back-of-curb cards also show
    a `KD <value>` badge when that code has a `CURB_KD` knockdown-reveal
    entry (12 of the 70 codes). `#helpCurbSearch` live-filters the cards by
    code substring (case-insensitive) via plain `style.display` toggling —
    no rebuild, just show/hide. `renderCurbData()` only builds the ~140
    cards once (`helpCurbBuilt` guard), not on every modal open, since the
    underlying data never changes at runtime.
- **Styling** reuses the exact same `.scrim`/`.modal` pattern every other
  dialog in the app already uses (`Go to point`, `Add Point (COGO)`, the
  FBK code editor, etc.) — a new `.modal.help` width variant
  (`min(860px,94vw)`) and a small set of `.helpTab`/`.helpPane`/`.helpTbl`/
  `.curbCard` rules, nothing structurally new. Closes via **✕**
  (`#helpCloseBtn`), a backdrop click (`$('helpScrim').onclick`, the same
  "click === the scrim element itself" pattern every other modal uses), or
  **Esc**.
- **A real interaction bug caught before shipping:** the app's main
  `keydown` handler maps bare letters to tool switches (`o`→3D orbit,
  `v`→SEL, etc.) whenever focus isn't in an `<input>` — the Help modal has
  no inputs except the curb search box, so pressing a letter key while
  reading the Tools tab (e.g. actually typing "O" while looking at the "O =
  3D orbit" row) would have silently switched the canvas's tool/view
  underneath the modal. Fixed by adding `$('helpScrim').classList.contains
  ('show')` to the same early-return guard the Go-to-point modal
  (`$('scrim')`) already used, and adding a dedicated `Escape` check (before
  that guard, so Esc still closes Help even though the guard would
  otherwise swallow it) that calls `closeHelp()`. Undo/redo (`Ctrl+Z`/
  `Ctrl+Y`) are deliberately NOT blocked while Help is open — same as every
  other modal — since undoing/redoing the underlying point data doesn't
  interact with the modal at all.
- Verified end-to-end through the real UI in a real headless browser: the
  button is clickable with zero points loaded (`PTS.length===0`, confirming
  it's genuinely never `disabled`); opening it shows the modal with
  **Getting Started** active by default; switching to **Tools** renders 14
  toolbar rows / 11 canvas-tool rows / 14 keyboard-shortcut rows; **Codes**
  renders 15 rows; **Curb Database** renders exactly 70 BOC cards and 70 FL
  cards, with exactly 12 BOC cards carrying a `KD` badge — all 3 counts
  independently cross-checked against a regex key-count over the raw
  `CURB_BOC`/`CURB_FL`/`CURB_KD` object-literal source, not just re-reading
  the same JS object the app itself uses; typing `624` into the curb search
  box narrows the 70 BOC cards to the 2 real matches (`L624`/`R624`) and
  clearing the box restores all 70; **Esc** and a backdrop click both close
  the modal; reopening it and pressing **O** leaves the app's `mode`
  variable at its pre-open value (confirmed it does NOT switch to `'orbit'`
  the way it would with the modal closed); and a full synthetic
  load→edit→`buildLinework()` cycle performed around an open/close of the
  Help modal produced the correct figure count with zero console errors
  beyond the pre-existing, already-documented map-tile network block.

## Building envelopes from the point cloud (`bldCompute`/`bldRegularize`/`bldRefineRing`, ⬠ POLY → 🏢 Buildings… / ☁ panel → 🏢 Bldg, build 163)

- Pulls building outlines out of the lidar inside a ⬠ POLY polygon and adds them
  as closed `BLD*` figures. The pipeline is the one the literature settles on
  (Zhang/Yan/Chen 2006 → Sampath & Shan boundary extraction/regularization →
  Awrangjeb outline regularization), which is also the order ArcGIS's Regularize
  Building Footprint follows:
  1. **Candidate points** — one of three sources, auto-picked by `bldAutoSrc()`
     from what is actually inside the polygon (build 164):
     - **class 6** (shown classes only) when the file has building points;
     - **height above the ground** when it doesn't but has other above-ground
       returns: every return more than `minH` (default 8 ft) above a
       lowest-return ground grid (`cloudDEM`), keeping only cells smooth enough
       to be a roof — per-cell Z spread ≤ `rough` (2.5 ft) and the 3×3
       neighbourhood spread ≤ 3×`rough`;
     - **gap in the ground layer** (build 164) for bare earth, where the
       building was *removed* from the ground class and the only trace of it is
       the hole — see the bare-earth notes below.
  2. **Occupancy grid** — a cell counts when it holds `minPts` candidate points;
     morphological closing (dilate→erode, `close` cells) bridges the gaps between
     roof returns.
  3. **Holes** — the empty cells are flood-filled from the border; an enclosed
     region is kept as a **courtyard** only if it is ≥ `BLD_MIN_HOLE` (200 sq ft)
     **and** at least 2 of its cells hold a return well below the surrounding
     roof. Anything else (a dark or wet roof, a skylight array, a shadowed patch)
     is a dropout and gets filled.
  4. **Segmentation** — 4-connected components, one per building; dropped below
     `minArea` or `BLD_MIN_PTS` (25 points, the floor below which four edges
     can't be fitted). Under `BLD_LOWCONF` (60) it is flagged low confidence.
  5. **Boundary trace** (`bldTraceRings`) — every cell side whose neighbour is
     empty becomes a directed edge with the building **on its left**, chained at
     the grid corner nodes (right-turn rule at a diagonal pinch). Exact,
     rectilinear, and it gives the hole rings for free with the same
     building-on-the-left invariant, so a courtyard needs no special casing.
  6. **Simplify** — collinear collapse, Douglas-Peucker at `max(simp, 1.3·cell)`
     (it has to be allowed to cut the staircase of a rotated building, or every
     step survives as a false corner), then short jogs collapsed onto their
     midpoints.
  7. **Edge re-fit** (`bldSliceMax`) — the grid outline sits about half a cell
     outside the truth, so each edge is re-fitted to the real lidar: the band
     behind it is cut into slices one cell wide, the **outermost return of each
     slice** is taken (that is where the roof really ends), and the edge is set
     at the **median** of their offsets plus a `1/(density × slice width)`
     correction — the expected depth of the outermost point of a Poisson slice,
     which was worth 5–6 % of area in testing. A non-snapped edge gets its
     direction from a total-least-squares fit through those same points.
  8. **Regularize** (`bldRegularize`) — dominant wall direction from a robust
     Hough-style scan at 0.1° (tent kernel of half-width `regTol`, so an edge
     nowhere near a right angle simply doesn't vote), **refined** from the
     lidar edge fits of the snapped edges (the traced outline's own angles are
     biased by the ragged occupancy edge, and re-scanning an already-snapped
     outline just confirms itself — this refinement is what takes the direction
     from ~1–4° out to under 0.3°). Edges within `regTol` snap to that direction
     or its right angles; same-direction neighbours merge; a short edge that
     would **not** snap is raster noise and is dropped so its neighbours' lines
     meet; the remaining edge lines are re-intersected for the corners. The whole
     pass runs twice, the second from an outline whose jogs are gone.
  9. **Eave inset** — every edge line pushed in by `inset` ft and re-intersected.
     The lidar sees the **roof**: an overhang reads 1–3 ft outside the wall. The
     default is **0**, so what comes out is the roof edge unless the user says
     otherwise (the literature is clear that a constant inset is wrong on a gable
     end anyway, so this is a stated choice, not a silent correction). The same
     `+inset` enlarges a courtyard, which is correct — `−m` is into the building
     for an outer ring and for a hole ring alike.
- **Bare earth / ground-only (`src:'gap'`, build 164).** The owner's own case:
  a tile (or a cloud with only the ground class shown) where every building has
  been classified out, so there is nothing to detect except the hole it leaves.
  - **The void is a distance test, not a count.** "A cell with no return at all"
    is a rare-event test and traces out very ragged (8–19 false corners on a
    rotated building in testing). A cell is building when there is **no ground
    point within `GAP_R` (1.5) × the measured ground spacing**: the cells that
    DO hold ground are dilated by that radius and whatever is left inside the
    polygon is the building. Smooth boundary, at the price of a **known inset of
    `gapR`**, which the rest of the pipeline is told about rather than left to
    fight.
  - **The edge re-fit works from the other side.** `bldSliceMax` takes a `sgn`:
    +1 keeps the *outermost* return of each slice looking out from inside a roof,
    −1 the *innermost* ground return looking in from outside a gap; the
    half-spacing correction flips with it. Because `bldTraceRings` always puts
    the building on the left, the outward normal points away from the building
    material for an outer ring **and** for a courtyard, so a hole uses the **same**
    sign as its outer ring (build 163 passed `-sgn` and looked at the empty side
    — fixed in 164).
  - **The movement clamp gets `gapR·√2` of slack** — the distance a right-angle
    corner travels when each edge is inset by `gapR` perpendicular. Without the
    √2 a 45° building missed the clamp by 0.28 ft and silently kept its shrunken
    traced outline (−30 % on area).
  - Morphology is skipped (the distance test already de-speckles; an opening on
    top only rounds corners), the suggested cell is ≈0.8× the ground spacing, an
    enclosed hole is a courtyard by construction (it has ground in it), and the
    25-point floor and roughness test don't apply. Corner Z can only come from
    the ground or a set value — eave/roof are disabled and the dialog switches.
  - **No eave bias in this mode:** the ground stops at the *wall*, not at the
    roof edge, so gap mode gives the wall directly and the eave inset should
    stay at 0. Measured on a synthetic bare-earth scene at 0.40 pts/ft²
    (with tree clumps thinned to 45 % to make real canopy speckle): correct
    corner counts and areas within 0.7–2.6 %, 0.53–0.88 ft corner error.
- **Two safety nets, both reported rather than silent.** The squaring is thrown
  away and the plain traced outline kept when either fires:
  - **Rectilinearity** `R = |Σ L·e^{i4θ}| / Σ L` below `BLD_RECT_GATE` (0.6) —
    1 for a true rectangle, →0 for a circle. A round tank has no right angles to
    snap to and is left as traced.
  - **Movement clamp** — no corner may end further from the traced outline than
    `2 × point spacing` (clamped 2–5 ft), Esri's `tolerance` in effect. This is
    what catches a roof whose outline is genuinely corrupted (a tree overhanging
    it in the no-classification path): it refuses to square it and says so,
    instead of inventing a wall.
- **Output** — `＋ Add as linework` writes one closed figure per building,
  `BLD1 B … BLD1 CLS`, as `NEZ` points (`srcLine:-1`, exported at the end of the
  FBK), under one `saveState` so Ctrl+Z undoes the lot. The code index
  **continues past any `BLD<n>` already in the job** (`bldNextIndex`), which is
  the "add to the existing BLD*" half of the request; a courtyard is its own
  closed figure coded `BLD1C1`. `↓ Export DXF` writes closed 3D polylines on
  layers `BUILDING` / `BUILDING-COURTYARD`. Corner Z comes from the eave (20th
  percentile of the roof points within `max(3, 2·cell)` of the corner — the
  default), the roof (one level per building), the ground (`cloudDEM`) or a set
  value. The ☁ Smooth ground checkbox only feeds the **ground** grid; roof points
  are always used as shot.
- **Defaults were calibrated, not guessed** (sweep over min points × cell at
  1.5 and 0.35 pts/ft²): **min points per cell 1**, **cell ≈ 2× the measured
  point spacing** (`bldSuggestCell` measures it from the real occupied roof area,
  not the polygon area). Min points 2 at a finer cell looks reasonable and is
  much worse — it rejects about half the boundary cells and left 7–19 false
  corners on sparse data. A 3×3 majority filter on the occupancy grid was tried
  and rejected: it erodes the shape and cost 7–23 % of area.
- **Accuracy to expect.** Sampath & Shan's result is that boundary uncertainty is
  linearly proportional to point spacing, and that is what the tests show: at
  1.5 pts/ft² corners land within 0.11–0.32 ft and area within 1.4 %; at
  0.35 pts/ft² within 0.12–0.82 ft and 2.6 %. The **eave bias is larger than any
  of that**, so this is a roof-edge envelope, not a survey-grade wall.
- **Known limits, deliberate:** a tree touching or overhanging a roof corrupts
  that part of the outline in the no-classification path (with class 6 it is a
  non-issue — the tree is class 5); attached buildings (townhouses, strip malls)
  come out as one blob, since splitting them needs roof-plane growing or a
  height-step split that this build doesn't do; only **one** dominant direction
  per building is found, so a wing at 45° to the main block keeps its own
  free-fitted edges rather than a second frame. The LAS return-number fields
  (a strong canopy discriminator) aren't stored by this app's loader, so the
  roughness test stands in for them.

## Trimble .job files (`parseTrimbleJob`/`jobToFbk`/`openJobView`, build 128)

- Binary, undocumented. Decoded from `TOPO_WESTERN.job` (Trimble Access 2025.11):
  48-byte header (`Trimble General Survey Journal`), then `[uint32 len][len bytes]`
  records to EOF. Per record: parent id uint32 @3, type uint16 @7, own id uint32
  @9, time double @13 (GPS seconds since 1980-01-06), fields @23/@24. Internal
  units metres / radians; converted with the US survey foot.
- Types used: 2 point (token count @24, each token `suffix\0 code\0` + 7 bytes,
  e.g. `RBCB`+`1` → `RBCB1`; then the point name and a 3-char flag `F1'`/`F2'`/
  `MA6`/`CC;`), 17 keyed grid N/E/Z, 21 obs (HA/VA/SD @24/32/40, setup/target/
  backsight ids @84/88/92), 23 mean-turned-angle (listed, not reduced), 27
  backsight (station, BS name, circle reading), 29 setup (station, HI, measure-to
  flag, d1, d2 — bottom of notch: `√(HI²−d1²)+d2`), 135 target (height at name
  end +3, prism constant @len−29, added to SD), 1000 delete flag (0 deleted / 1
  restored, latest wins), 1004 field code edit (latest wins), 1 note text.
- A setup/backsight/target id can be rewritten; the latest copy is used. A point
  record can get a NEW obs record (different id) when re-reduced — only the
  latest obs per point record is kept (the earlier copy was 1.87 ft off).
- Reduction: orientation = az(station→BS) − BS circle; F2 (VA>π) flipped;
  Z = stnZ + HI(trunnion) + SD·cosVA − target ht. Not applied: ppm, curvature/
  refraction, projection scale. Station/BS coords: keyed point first, else the
  first non-deleted reduced shot of that name, in file order.
- Unhandled (not in the sample): GNSS observations, resection results stored as
  coordinates, other instrument types — such points show with no coordinates.

## Project layout

- Single-file app: `index.html` (HTML + CSS + JS inline).
- `CLAUDE.md` is the standing rules + a one-line build index; `HISTORY.md` is the
  full per-build narrative. Ship notes go in `HISTORY.md`, one line in the index.
- Curb template databases live both inline in `index.html` (`CURB_BOC`,
  `CURB_FL`, `CURB_KD`) and as text files in `data/`.

## Workflow

- Develop on branch `claude/ecstatic-mendel-4ngsu9`; owner also wants pushes
  reflected on `main`. Keep the two in sync.
- Verify inline script parses before pushing (e.g. extract `<script>` and
  `new Function(...)` it with node).
