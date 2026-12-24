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
  - History so I can tell what's live:
    | Build | Fruit | Note |
    |-------|-------|------|
    | 1 | 🍎 APPLE | knockdown corrections |
    | 2 | 🍌 BANANA | RCFL flow-line knockdown |
    | 3 | 🍇 GRAPE | RCFL knockdown only at points with their own curb code |
    | 4 | 🍊 ORANGE | COGO insert keeps proper FBK format (code + moved B/E) |
    | 5 | 🍓 STRAWBERRY | editable inspector: any field edit reflects to the FBK |
    | 6 | 🍒 CHERRY | inserted pt shows formatted line in review; per-line "render as NEZ" checkbox |
    | 7 | 🥝 KIWI | drag-and-drop vertex rows to set draw order in the line editor |
    | 8 | 🍑 PEACH | canvas vertex order # moved below node so it doesn't overlap the pt # |
    | 9 | 🍍 PINEAPPLE | line-code review: hover a knocked-down H/V offset to see the curb code + REF that produced it |
    | 10 | 🥭 MANGO | line-code review: rolled back the hover; added a toggle button to show curb codes (before knockdown) vs baked offsets |
    | 11 | 🍐 PEAR | moved the knockdown codes/offsets toggle into the Review/edit FBK code window (off the inspector panel) |
    | 12 | 🍉 WATERMELON | Add Point (COGO): "Pick on canvas" with basic CAD object snap (endpoint, apparent intersection of 2 lines, midpoint, nearest) |
    | 13 | 🥥 COCONUT | COGO snap now includes curb offset lines; intersection snap prompts which elevation to use (line A / line B / average / custom) |
    | 14 | 🍋 LEMON | Import CSV (PNEZD): comma-delimited point#, N, E, Z, description → NEZ points; standalone COGO/CSV points now always export |
    | 15 | 🍎 APPLE | Export CSV (↓ Export CSV): all points → comma-delimited PNEZD file, round-trips with Import CSV |
    | 16 | 🍇 GRAPE | MAP background: brighter aerial (white backing + brightness lift, α0.9) and higher resolution (4096px, 2× DPR, auto-downsize retry) |
    | 17 | 🍊 ORANGE | MAP now uses the ArcGIS JS API — a tiled MapView behind the canvas, synced to the 2D view (fast/progressive tiles); image export kept as fallback |
    | 18 | 🍓 STRAWBERRY | fix "no map": image now ALWAYS loads immediately; ArcGIS only takes over once its imagery layer genuinely loads (no more dead-loading trap) |
    | 19 | 🍒 CHERRY | ArcGIS MapView built in the county's custom projection (Ramsey Lambert WKT) so tiles actually render — was blank because it defaulted to Web Mercator |
    | 20 | 🥝 KIWI | ArcGIS SDK disabled (county server has no CORS); MAP now a tiled 3×3 plain-<img> mosaic — sharper + streams in progressively; Esri single-image fallback |
    | 21 | 🍑 PEACH | box (marquee) multi-select in SEL: drag to select many points, Shift-drag adds, bulk Delete/Restore, Del key + Esc-clear |
    | 22 | 🍍 PINEAPPLE | fix MAP blank/no imagery: county ImageServer request used the wrong REST op (`/export`, a MapServer-only name) instead of `/exportImage` — every tile 404'd silently; added USGS NAIP as a 3rd fallback (county → Esri → NAIP) |
    | 23 | 🥭 MANGO | fix MAP tiles misaligning relative to each other on zoom: grid cells requested a fixed *square* pixel size against a non-square bbox, and `adjustAspectRatio` (default true) was silently expanding each cell's bbox server-side to compensate — by a different amount per cell, so they drifted apart; forced `adjustAspectRatio=false` on all 3 map sources |
    | 24 | 🍇 GRAPE | BC..EC linework now fits a true best-fit constant-radius arc (least-squares circle fit through all the shots) instead of a wiggly cubic spline — matches how a real curve is staked; falls back to the old spline only when the points are near-collinear and don't fit a circle |
    | 25 | 🍊 ORANGE | fix build-24 arc fit silently returning a wildly wrong giant circle on real survey coords: county/state-plane N/E run in the 100,000s-1,000,000s of feet, and squaring raw values that large loses precision (catastrophic cancellation) in the least-squares normal equations — `circleFitLS` now recenters on the points' local centroid before fitting, then shifts the solved center back to world coords |
    | 26 | 🍓 STRAWBERRY | fix build-25 arc: it drew each point PROJECTED onto the single least-squares circle, so real (noisy) shots that weren't perfectly concyclic drifted slightly off their true position — now every consecutive pair gets its own circle of (as close as possible to) the fitted design radius solved to pass through BOTH real points exactly, so the drawn curve always hits every shot on the nose |
    | 27 | 🍒 CHERRY | the green curb offset **lane lines** now curve through a BC..EC run too, instead of chording straight across it — `drawOffsets` detects the run on the base line and runs the *same* `sampleCurve` best-fit-through-every-point machinery on that lane's own offset points, so it independently best-fits (and passes through) its own points, tracking the base curve's curvature in parallel |
    | 28 | 🥝 KIWI | fix `offsetAt` corners: it offset each vertex using the AVERAGED prev→next secant direction, which pinches a sharp corner in short instead of extending it — a 1.0 offset at a 90° corner (e.g. a rectangle) landed only 1.0 from the true corner instead of the correct 1.4142 (√2) miter distance. `offsetAt` now offsets each adjacent segment individually and intersects the two offset lines at interior vertices — the standard mitered/extended corner (CAD `OFFSETGAPTYPE=0`) |
    | 29 | 🍑 PEACH | BC..EC now understands **PCC** (point of compound curve) and **PRC** (point of reverse curve) — either splits the run into independently-fit sub-arcs, so a real compound/reverse curve no longer gets crammed into one meaningless average-radius circle; and the curb offset lane lines through a curve now derive their radius explicitly as that base segment's own fitted radius ± the lane's offset distance (not an independent re-fit of the offset points) |
    | 30 | 🍐 PEAR | Zoom window (⊕ WIN / `Z`) now works in the 3D orbit view, not just 2D — picking it no longer force-switches you back to plan view; drag a box on the 3D canvas and it zooms to fit exactly like 2D does, via a screen-space affine fit of `orbit.s/ox/oy` (there's no world-space inverse for the oblique orbit projection, unlike 2D's `S2W`) |
    | 31 | 🍉 WATERMELON | inspector now shows a shot's **Rod HT** (prism height) and lets you correct it — HA/SD/ZA stay the exact same observation, only Z is recomputed (`reduce()`); export brackets the corrected shot with `PRISM <new>` / `PRISM <original>` lines so it never touches any other point still relying on the original height on that setup — verified with a full parse→edit→export→re-parse round trip |
    | 32 | 🥥 COCONUT | **Insert point on line** (⊕ Click line to insert point) now gets the same CAD apparent-intersection snap as COGO canvas-pick — click near where the line crosses another line (or a curb offset lane) and it snaps to that crossing, then asks which elevation to use, since the two lines can sit at different Z. `openZPick` generalized (caller-supplied callback) so both flows share one elevation-chooser |
    | 33 | 🍋 LEMON | added a **Snap to line crossings** checkbox (`insertSnapOn`, on by default) next to the insert-on-line button — unticking it skips the build-32 crossing-snap pass entirely, so a click always lands at the plain along-the-line position with no elevation prompt, for when you're inserting near a crossing you don't actually want to snap to |
    | 34 | 🍇 GRAPE | fix BC..EC curve rendering a spurious "double line": `strokeFigure` was nudging every curve-sampled point sideways by a curb code's first `H`/`V` step whenever the curve's **BC** vertex happened to carry a curb code (e.g. `BC R624`) — real coded curb points don't; only a bare/uncoded BC would render clean. Removed the whole `activeSteps` mechanism (it was never applied to straight-line vertices, only curve samples, so it never matched CAD/the actual coded cross-section anyway — `applyKnockdown()`/`drawOffsets` already handle curb cross-sections correctly and don't touch this code path) |
    | 35 | 🍊 ORANGE | fix the SAME "double line" complaint for a curve that isn't actually circular: confirmed against a real Civil3D `LIST` dump of the owner's own curb polyline that our one-design-radius arc-fit can silently accept a terrible fit (this run's shots deviated up to **half the fitted radius**) instead of recognizing the points aren't on any circle and falling back to the spline — `circleFitLS` now rejects a fit whose max residual exceeds 12% of the solved radius |
    | 36 | 🍓 STRAWBERRY | owner confirmed build 35 fixed the base curve, but the green curb offset **lane lines** through that same non-circular span weren't following it — they went straight/faceted instead of curving. `curvedOffsetPts` derives each lane segment from the BASE line's `arcSegmentsForSpan`, which now (correctly, since build 35) returns `null` for a non-circular span, but its `null` fallback was a straight vertex-to-vertex chord, not a curve. It now falls back to running `sampleCurve` directly on the lane's own offset points (same spline the base line falls back to) instead of chording it straight |
    | 37 | 🍒 CHERRY | added a **↻ Refresh** toolbar button — forces `buildLinework()`+`draw()` so the drawing (base line + curb offset lanes) is always rebuilt from current point data on demand, in case a line edit ever leaves the canvas looking stale. Smoke-tested in a real headless browser: loads, enables after a file loads, click redraws and shows a hud confirmation, no console errors |
    | 38 | 🥝 KIWI | new **⊙ CTR** tool: click 3 points (or a single existing CIR-coded line, using its own first 3 vertices) and it drops a new point at the circumcircle center — prompts for the elevation (average of the 3 points, or a custom value) and a code/description, then places the point's `NEZ` record immediately after the 3rd point in file order on export |
    | 39 | 🍑 PEACH | mobile UI pass: the top toolbar now scrolls horizontally instead of silently overflowing the page (confirmed with a real narrow-viewport browser test — buttons past ~390px were completely unclickable before); the tool column (left) is one scrollable flex column instead of a hardcoded-pixel-position zoom +/- pair that had started overlapping the MAP button; the Inspector side panel becomes a slide-in drawer (☰ toggle button, auto-opens on selecting a point/figure, ✕ close button, backdrop tap to close) below 840px instead of just vanishing with `display:none`; modals cap at `92vw`. Caught and fixed a real regression along the way: an invisible always-present drawer backdrop div was an unintended CSS Grid item in the 2-column `.main` layout, silently shoving the desktop side panel into its own row below the canvas — fixed by giving it (and the mobile-only close button) an explicit `display:none` base rule |
    | 40 | 🍐 PEAR | fix **CIR** requiring a **B** to draw anything: a code with no `begin` anywhere was dropped entirely (`buildLinework`'s "no B anywhere → not a line" filter), and even when the code survived (a B existed elsewhere for it), `figures()` only ever started a run at an explicit B — so a lone 3-shot circle marker like `"MISCL CIR"`/`"MISCL"`/`"MISCL"` with no B, common for small incidental features (a manhole rim, a tree), was silently dropped or invisible. A `CIR`/`CIRCLE` token now implicitly begins its own 3-point run when no run is currently open, auto-closing once it has exactly 3 vertices — matching how a circle figure is actually consumed (`circle3(vs[0],vs[1],vs[2])` only ever uses the first 3 anyway). Verified against the real job file: recovers exactly 3 previously-invisible circles (`TRL` 6377-6379, `MISCL` 5605-5607, `MISCL` 5608-5610) with zero change to any of the other 156 existing figures |
    | 41 | 🍉 WATERMELON | line code review (`inspectFig`'s vertex row list) gets a **⌖ zoom-to-point** button per row — click it and the canvas pans/zooms in on that exact vertex with the same gold flash-ring animation as **⌖ Go to point**, without leaving the line editor (unlike Go to point, it doesn't switch to the single-point inspector). Extracted the pan/zoom/flash logic Go to point already had into a shared `zoomToPoint(i)` so both now share one implementation |
    | 42 | 🥥 COCONUT | fix **RT ... RECT**: `"CODE RT 6 RECT"` — a right-turn jog of 6, closed into a rectangle — parsed the jog fine but silently dropped the closing `RECT` (it has no number of its own here; the vendor spec says a bare `RECT` "completes" the preceding `RT` at its own distance), so it rendered as one dangling perpendicular tick instead of a closed box. `parseDesc` now tracks that a bare `RECT` was seen and, if it never got an explicit value of its own, defaults it to the same distance as `RT` — confirmed on the real job file's only `RT` occurrence (pt 5301, `"MISCL RT 6 RECT"`): before the fix `rect` stayed `null`; after, it resolves to `6` and renders as a proper closed rectangle between points 5300 and 5301 |
    | 43 | 🍋 LEMON | fix **RT** direction on a CHAIN of consecutive right-turn jogs: real usage repeats `"CODE RT <d>"` on many consecutive points (e.g. a wall shot in a straight run needing a constant correction) — each jog's 90° turn was computed from the direction between the two REAL vertices (`vs[k-1]`→`vs[k]`), skipping over the PRECEDING point's own jog detour entirely. Verified against a real Civil3D `LIST` dump of the actual figure that the correct turn direction is the segment *actually just drawn* (from the prior jog point back to this point, not vertex-to-vertex) — the old code was off by ~70° in azimuth on this real run, landing new jog points up to **11.5 ft** from their true CAD position; the fixed version matches the `LIST` dump to within 0.008 ft. `strokeFigure` now tracks the true last-drawn pen position (`lastE/lastN/lastZ`) through the whole loop — updated after every `put()`, including curve spans and OC tangent arcs — and RT/X/RECT compute their incoming direction from that, not from the previous vertex in the array |
    | 44 | 🍎 APPLE | fix **RECT** per the vendor Civil3D doc (`RT`/`X`/`RECT` reference page, pasted by the owner): the real syntax lets an arbitrary CHAIN of values follow one `RT` — e.g. `"BLD1 RT X10.1 5 -12.2 -5 -12.2"` extends the segment then jogs perpendicular 4 more times, each off the PREVIOUS leg's own direction — but `parseDesc` only ever captured the FIRST value after `RT`/`X` and silently dropped every value after it (confirmed: parsing that exact doc example returned only `rt=5`, discarding `-12.2/-5/-12.2` entirely). Replaced the single `rt`/`x` scalars with a `jogs` array so every value in the chain survives, in order, tagged `x` (straight extend) or `rt` (90° turn, sign = right/left) — `strokeFigure` walks the array leg by leg, each turn rotating 90° off whatever direction the PREVIOUS leg ended facing (same alternating-turn math build 43 already proved correct, just applied within one point's chain instead of across several points). Also fixed **`RECT` closing a chain**: it now computes the true "perpendicular/perpendicular line intersection back to the starting segment" the doc describes — projecting the chain's own endpoint onto the base segment's perpendicular axis through the prior point (`lineIntersect`-equivalent closed form) — instead of only working when `RECT` and `RT` happened to share the same single value. Verified this collapses to the EXACT byte-identical geometry as the old (build 42/43-verified) formula for every real case on file — the single-turn `"RT 6 RECT"` (pt 5300→5301) and the plain multi-point `"RT 9.52"` chain (Hamline BLD1) both reproduced their previously-ground-truth-verified coordinates exactly through the real `index.html` parse→figures→strokeFigure pipeline, not just a standalone reimplementation — before adding the new chain support. No real job file on hand actually uses a multi-value `RT` chain yet, so this is verified against the vendor doc's own worked example (all 5 legs now parsed vs. 1 before) and a synthetic multi-leg chain rendered end-to-end in a real headless browser with no console errors. |
    | 45 | 🍌 BANANA | fix **RECT closing a plain 3-shot L with no `RT` at all**: the owner's real job has `"RCED B"` / `"RCED"` / `"RCED E RECT"` — three real corner shots (9878→9879→9880, ~89° angle between the two segments, near-equal side lengths) meant to close into a box around a nearby manhole/circle feature — with **no `RT` anywhere in the figure**. Build 44's fix only handled `RECT` closing an `RT`-built chain; here `rectSeen` was true but `rect` stayed `null` (no `rt` leg to default from) and `jogs` was empty, so the widened trigger condition (`v.jogs.length||v.rect!=null`) was FALSE and the whole `RECT` was silently a no-op — confirmed exactly matching the owner's screenshot: the app drew only the open `9878→9879→9880` line, no closing box, while their CAD showed a clean 4-sided rectangle around the circle. Added a third, simpler `RECT` case: a bare `RECT` with no explicit value AND no `rt`/`x` legs at all (`closeL`) closes the last TWO real segments (prior-prior → prior → this) into a box using their own already-shot geometry — no distance needed, since 3 corners of a rectangle fully determine the 4th (`corner4 = p1 + (p3 − p2)`, the standard parallelogram-closing vector sum). Verified against the real point data: the 4th corner computed to close 9878/9879/9880 reproduces a proper rectangle (each side vector matches its opposite side's negation to the mm), and a real headless-browser screenshot of this exact figure now shows the identical closed box (with the circle sitting inside it) as the owner's Civil3D screenshot. Re-verified builds 42-44's real cases (Dale 5300/5301 `"RT 6 RECT"`, Hamline `BLD1` `RT`-chain) are completely unaffected — this is a new, mutually-exclusive branch (`jogs.length` → chain-close; `rect!=null` → old standalone jog+close; `closeL` → new no-distance 3-point close), not a change to either existing path. |
    | 46 | 🍇 GRAPE | fix **build 45's own closing side drawing a spurious diagonal**: the owner confirmed the box now closes, but flagged an extra diagonal line cutting straight across it (from `p1` to the RECT vertex). Cause: after drawing the closing corner and `p1`, the code retraced with one more `put(v.E,v.N,v.Z)` to leave the pen "back on the real point" — the same pattern the other two `RECT` branches use, but there it's harmless because THEY retrace `prior→v`, a segment that was already drawn as the plain base segment; here `p1` is two vertices back (not `prior`), so `p1→v` is a straight chord that was never part of the original L-shaped path (`p1→prior→v`) — a brand-new, wrong diagonal. Fix: drop that last `put()` — the path now simply stops at `p1` after closing (`9878→9879→9880→corner→9878`), still updating `lastE/lastN/lastZ` to `v` for bookkeeping so anything after would still compute its own direction off the real point. Verified against the real 9878-9880 data (put-sequence now ends at the closing corner, no trailing chord) and in a real headless browser — the rendered box now matches the owner's CAD screenshot exactly, no diagonal. |
    | 47 | 🍊 ORANGE | fix **CIR clusters swallowed by an unclosed host run** (`figures()`): the owner's Hamline file showed a real manhole circle (RCED points 9572/9573/9574, near "UTS") not drawing at all — just a plain line through them. Cause was the SAME "run never closes" class of bug build 40 already flagged and deliberately left alone (the Dale `MISCL@369` case): `RCED` has a real, legitimate long curb-edge run (`9488 B`...`9583 E`) that happens to pass near SIX separate manhole-rim `CIR` clusters coded with the same `RCED` figure code — since that host run never hit an `E`/`CLS` before reaching each `CIR` point, `!run&&f.cir` was false (a run WAS open) so the whole implicit-3-point-circle path from build 40 never fired, and the `CIR` points just got appended as plain vertices into the host run instead — which then ALSO got `.circle=true` (since `r.circle=verts.some(v=>v.cir)`) and rendered a bogus circle through the run's first 3 vertices only, nowhere near the real manholes. `figures()` now tracks a SEPARATE `cirRun` alongside the host `run`: any `CIR` point (that isn't also an explicit `B`) pulls itself and its next 2 vertices OUT of the host run entirely into their own independent 3-point circle, closes that as its own figure, then the host run RESUMES exactly where it left off — so a `CIR` cluster is no longer just "close and restart" (which would still orphan whatever came after the last cluster with no new `B`), it's "skip these 3 points, keep going." Verified against both real jobs: Hamline's `RCED` splits from 1 wrong merged figure into 7 correct standalone circles (9095-97, 9103-05, 9180-82, 9275-78, 9417-19, 9542-44, 9572-74) PLUS the host curb-edge line intact end-to-end (`9488→9524→9527→9528→9582→9583`, skipping only the circle vertices) — confirmed visually in a real browser, the 9572-74 circle the owner reported now renders. Dale's long-documented `MISCL@369` anomaly (flagged since build 40, never fixed) is ALSO fixed as a natural consequence of the same root cause: it now splits into `[5300,5301]` (a plain 2-vertex line — which ALSO makes its `"RT 6 RECT"` box render correctly for the first time, since a clean 2-vertex figure is exactly what the build-42/45 RECT logic expects) plus two proper standalone circles `[5302,5303,5304]` and `[5580,5581,5582]`. Total figure count: Dale 159→161 (net +2, matching the 1-figure-becomes-3 split), every other one of the 150 non-`MISCL` figures byte-identical; Hamline unaffected elsewhere. The one pre-existing combo this deliberately leaves untouched: a vertex with `B` AND `CIR` together (e.g. Dale's `"MISCL B CIR RWLK6 BC"`) still opens a normal explicit-begin run exactly as before (begin takes priority over the new cir-pull-out branch), matching the only real example of that combo on file. |
    | 48 | 🍓 STRAWBERRY | fix **curb offset lane lines going straight/faceted through an `OC` tangent-arc corner**: the owner's screenshot showed the base line (magenta, RBCB) curving smoothly through a rounded corner at point 9674 (`"RBCB OC"`, between 9673 and 9675), while the green H/V curb offset lane lines through that exact same corner went sharp/faceted instead of following the curve — the same class of "offset lane doesn't track the base line's curve" complaint build 27/36 already fixed for `BC..EC` spans, but `drawOffsets` never had ANY handling for `OC` at all; every `OC` corner fell straight through to the plain `offsetAt` mitered-corner math (build 28), which is correct for a real sharp corner but wrong for a smooth tangent-arc fillet. Fix: extracted `fitTangentArc`'s internal solve into a shared `tangentArcGeom(B,d1,C,d2,OC)` (returns the fitted arc's `center`/tangent points, used as-is by `fitTangentArc` for the base line — byte-identical output, confirmed, since it's the exact same computation just factored out) and added `offsetTangentArc(A,B,C,D,OC,Boff,Coff)`: since perpendicular-shifting a line tangent to a circle by a constant distance keeps it tangent to a CONCENTRIC circle (radius R±that distance) — proven algebraically and confirmed numerically (both tangent points of the offset arc land at the exact same radius from the base arc's own center, to 4 decimal places, equal to base R + the lane's h) — the offset lane's arc reuses the BASE arc's own solved center (not an independent re-fit) and just finds where the already-offset tangent lines (from the existing `offsetAt` points on either side) touch a circle centered there. `drawOffsets` now tracks an `ocAt` flag alongside `bcAt`/`ecAt` and, on hitting an `OC` vertex mid-lane, skips straight to the smooth arc (same skip-the-OC-vertex indexing as `strokeFigure`'s own base-line OC handling) instead of the plain miter. Verified on both real `OC` corners in the Hamline job (points 9254 and 9674) — the green lane lines now curve smoothly and concentrically with the base line at both, confirmed in real browser screenshots with no console errors; purely additive change (only fires when `ocAt[k]` is true with valid bounds), so every non-`OC` curb offset in the file is unaffected. |
    | 49 | 🍒 CHERRY | fix **`BC..EC` forcing ONE shared design radius across a real (unmarked) compound curve**: the owner's screenshot showed a genuinely tangled/crossing mess where an `RBCB1` curb curve and an independently-coded `RWLK` walkway curve run right alongside each other — tracing it against a full Civil3D `LIST` dump (whose start point matched a real shot, point 9754, to the hundredth of a foot) showed `RBCB1`'s `BC..EC` span (9791→9809, 7 real shots) covers TWO genuinely different curvature regimes: a tight ~30 ft curve for the first 4 shots, then a much flatter run (CAD radii up to 514 ft) for the last 3 — while the separately-coded `RWLK` figure happens to end its OWN `BC..EC` exactly at the regime change (point 9800) and gets a correspondingly tighter, more accurate ~31 ft fit for the same physical corner. Forcing `RBCB1`'s single least-squares radius (51.4 ft, a compromise between the two regimes) across the WHOLE span put its curve visibly out of step with `RWLK`'s better-fit curve over the same ground — that's the crossing/tangled look. The project's existing tool for exactly this (`PCC`/`PRC`, build 29) requires an explicit marker in the field data, but the owner confirmed **`PCC`/`PRC` are curve-engineering terms, not codes crews ever actually type** — so no marker will ever exist to split on, and the fix has to be automatic. Tried an automatic "does this span's curvature look consistent?" detector two different ways (local 3-point circle radii; first-half-vs-second-half least-squares radii) and calibrated both against every `BC..EC` span in both real job files — neither can safely tell this genuinely-bad span apart from several already-verified-good ones without also flagging them, so no accept/reject threshold change was made (matches this project's standing rule against guessing at breaks the data doesn't mark, per build 40/47's own reasoning). Instead of deciding UP FRONT whether a whole span needs splitting, `arcSegmentsForSpan` now gives every individual segment its own **locally-fitted radius**: each consecutive shot pair gets a least-squares circle fit from a small window centered on it (that pair plus one shot on each side, clamped at the span's own ends) instead of always reusing the one whole-span design radius — a real compound curve's radius drifts along the run as the window slides, with no marker needed to say where, while a genuinely constant-radius run keeps agreeing with itself window to window (overlapping local fits all land close to the same radius, so nothing meaningfully changes there). The whole-span fit is still computed first and still gates accept-vs-fall-back-to-spline exactly as before (build 35's 12% threshold, untouched) and still supplies the side-of-chord tie-break reference for every segment — this only changes what radius a segment reaches for once the span has already passed that gate. Verified against the real Civil3D `LIST` ground truth for the reported span: worst deviation from CAD's own un-shot intermediate vertices dropped from 0.60 ft (old, one shared 51.4 ft radius) to 0.21 ft (new, per-segment radii of 30.9→29.6→31.3→45.1→80.8→84.3 ft — visibly tracking the real tight-to-flat progression), every other checked point improved too. Then re-rendered every `BC..EC` figure in BOTH real job files (58 total) old vs. new and Hausdorff-compared the sample clouds: the reported span changed by exactly the 0.60 ft the fix targets, 19 other spans shifted by small amounts (all ≤0.30 ft — spot-checked Dale's `RBCB2@1621`, a 4-point span whose overlapping 3-point windows shift smoothly 14.1→11.8→8.6 ft, a plausible real local drift, not a degenerate result) consistent with ordinary shot noise rather than a regression, and the remaining ~38 spans were unaffected; total figure counts (99 Hamline, 161 Dale) and the curb offset lane rendering (`curvedOffsetPts`, which reads each segment's already-solved `{center,R}` and so inherits the new locally-varying radii automatically) were unchanged in count and still render without error on both files. Confirmed visually in a real browser: `RBCB1` and `RWLK`'s independently-coded curves over the same physical corner now track each other closely instead of visibly splaying apart and crossing. |
    | 50 | 🥝 KIWI | fix **build 49's own local-window radius fit producing a tight self-crossing loop** on a DIFFERENT curve: the owner's very next screenshot pair ("FIX THIS CURVED MESS") showed a genuinely wrong tangled loop in a different `RBCB` curve (points 9649-9658), right after build 49 shipped. Root cause: build 49's local-window `circleFitLS` (a least-squares circle fit over a small ~4-point window sliding along the span) is numerically ill-conditioned when the real shots in that window sit unusually close together — this span has 3 real shots (9655/9656/9657/9658) crammed within ~1-2 ft of each other. A Kåsa fit through near-coincident points can return a wildly tiny "radius" that still passes its own internal residual check (the points really are close to *that* circle) while being nowhere near the run's true curvature — confirmed directly: this span's local windows came back with radii of 3.16, 1.43, 1.12 ft against a whole-span design radius of 59.96 ft, and forcing per-segment arcs at those bogus radii is exactly what drew the tight loop. A first fix attempt added a per-segment sanity guard (reject one segment's local fit if its ratio to the whole-span radius fell outside a band calibrated against every `BC..EC` span in both real job files — `[0.28,3.7]×` covers every currently-good span, so `[0.15,6]×` was picked as a safe margin) and fall that ONE segment back to the whole-span radius. But the owner then supplied a much richer 30-segment Civil3D `LIST` dump (matching this exact figure's real start point, N158865.06'/E558343.56', to the hundredth of a foot) that proved this particular span isn't a compound-curve-with-one-bad-segment at all — it's a genuinely non-circular, spline-like real path: the `LIST`'s own true sub-segment radii swing from 86.52 down to 0.76 up to 4388.91 ft within a handful of real shots, the same "short independent bulge per segment" pattern build 35 first identified. Direct nearest-point comparison against the `LIST`'s un-shot intermediate vertices confirmed the plain cubic-spline fallback (already used elsewhere for non-circular spans) tracks this true path far better (0.60 ft max deviation) than forcing even a locally-patched circular arc through it (1.41 ft max deviation) — patching just the one bad segment still isn't a good match once the underlying data isn't circular at all. Final fix: `arcSegmentsForSpan` now computes every segment's local-window ratio FIRST, and if ANY of them falls outside the `[0.15,6]×` band, the WHOLE span returns `null` (not just that one segment) — this is the same signal `sampleCurve` already uses to fall back to the spline, so the entire run drops to the spline fallback instead of forcing part of it into a circle that doesn't fit. The whole-span `circleFitLS` accept/reject gate (build 35's 12%-of-radius threshold) is completely untouched — this only adds a second, independent way a span can be rejected to the spline. Verified with a full before/after scan of every `BC..EC` span in both real job files (94 total): exactly one span changed (the reported 9649-9658 loop, now correctly `null`/spline) and every other span — including the two closest-to-the-band cases on file, Hamline `RBCB@427` (min ratio 0.275) and Dale `RBCB@560` (max ratio 3.711) — passed through completely unaffected, byte-identical radii to build 49. Confirmed the rendered base-line path for the fixed span is now strictly monotonic (E increases continuously through the whole 9649-9658 window with no reversal) — the loop is gone — and confirmed `drawOffsets`/`curvedOffsetPts` (the green curb offset lane lines) still run end-to-end with no error now that this span's `arcSegmentsForSpan` returns `null` (falls back to the existing build-27/36 spline-on-offset-points path, same as any other non-circular span). |
    | 51 | 🍑 PEACH | new **📷 Street View** button — jump to a real-world, ground-level view of any point along the linework, to eyeball it against reality. Added to the single-point inspector (faces along whichever figure the point is on, if any) and to every vertex row in the figure/line editor (faces along that specific vertex's own line direction) — see the new dedicated section below. |
    | 52 | 🍍 PINEAPPLE | owner asked for more than a single Street View jump — wants to **walk the whole line** in Street View, one point at a time. Added **◀ / 📷 Walk line in Street View / ▶** controls to the figure/line editor: Walk starts at vertex 1, Next/Prev step through the line's own vertex order (clamped at both ends, buttons disable there), each step re-navigating the SAME browser tab (not spawning a new one per click) to that vertex's location, facing along the line. Required dropping `noopener` from `window.open` — it forces a brand-new tab on every call regardless of a matching window name, which defeated the whole "one tab, walk through it" idea; safe here since the URL is always one we build ourselves, never user-supplied. Verified in a real headless browser: exactly 1 browser tab/popup opened across 5 Walk/Next/Prev clicks (was 5 separate tabs before dropping `noopener`), the 4 navigated URLs matched the correct vertex sequence exactly (including a Prev landing back on the exact same URL as the earlier Next to that same vertex), and Prev/Next correctly disable at both ends of the line across the first 30 figures of both real job files (60 total) with zero console errors. |
    | 53 | 🥭 MANGO | owner supplied a real Google Maps JavaScript API key — Street View is now a **live, embedded, interactive panorama right in the app** (a modal with a `google.maps.StreetViewPanorama`), not a tab-opening deep link. Every point of the line is overlaid as a numbered marker directly on the panorama (Google's documented "overlays within Street View" — a `Marker`'s `.map` can be a `StreetViewPanorama` instead of a plain `Map`), and Prev/Next inside the SAME modal step the live panorama through the line's own vertex order, updating both position and heading. `streetViewURL`/the old tab-opening `openStreetView` are gone — this is a strictly better replacement, not an alternate mode, since it needs the same coordinate transform either way and a live in-app view beats a new tab every time. See the rewritten Street View section below for the full writeup, including a real bug this exposed (and fixed): clicking Prev/Next before the Maps script finishes loading used to throw (`svPano` was still `null`) — `svGoto` now no-ops until the panorama is ready, and the modal's nav buttons stay disabled with a "Loading Street View…" placeholder until then. **Caveat the owner should know:** this sandbox's own network policy blocks outbound connections to Google's domains entirely (confirmed via repeated `403 policy denial`/`tunnel closed` failures against `maps.googleapis.com`, `www.google.com`, `accounts.google.com`), so the live panorama itself — markers rendering correctly, position/heading actually updating on Next/Prev — could NOT be verified end-to-end from here. Everything reachable from this sandbox WAS verified: the script parses, the modal opens/closes cleanly, Prev/Next/Close never throw (including the premature-click case above), and a full sweep of the first 30 figures in BOTH real job files (60 figures, 241+215 Walk/vertex-row Street View button clicks) produced zero console errors. The owner should confirm the actual panorama+marker rendering once opened in a normal browser with real internet access — and if testing by double-clicking `index.html` locally (a `file://` URL), a referrer-restricted API key will likely refuse to load there (no `file://` origin sends a matching HTTP referrer), so local testing may need the key's restriction loosened temporarily or the page served from an actual domain that matches the restriction. |
    | 54 | 🍐 PEAR | owner tested build 53 in a real browser (the first live confirmation this sandbox's own Google-domain block couldn't provide) and reported two things: markers show up but don't line up well with the real curb, and the panorama's photo colors are inverted (a negative). The color issue turned out to be isolated to the Street View panel itself — nothing else in the app looked wrong — which points at Chrome's own "Force Dark Mode for Web Content" (or a Dark-Reader-style extension) heuristically inverting the panorama's WebGL/canvas imagery because it can't recognize it as a photo the way it recognizes normal `<img>` content, while leaving the rest of the page's ordinary HTML/CSS alone (exactly the asymmetry reported). Fixed by adding `color-scheme:light;forced-color-adjust:none` to `#svPanoDiv`, which explicitly tells the browser this element is intentionally light-themed content it shouldn't auto-invert — confirmed via computed style in a real headless browser that both properties land as set, with no console errors. **The marker-alignment issue is still open** — waiting on a screenshot from the owner before touching any coordinate/marker code, since "markers a little off" could mean either a real bug in our math or plain Street View camera-vs-curb parallax (the panorama's photo is taken from wherever Google's car actually drove, which is rarely the exact curb line a marker sits on — a well-known, unavoidable Street View limitation, not something fixable by us) and guessing which one it is without seeing it risks fixing a non-bug or missing a real one. |
    | 55 | 🍉 WATERMELON | new **point marker symbols** on the 2D canvas, keyed off each point's own description code — a small outline shape drawn AROUND the existing colored dot (dot stays visible in the center) so a feature's type is readable at a glance without opening the inspector: a **☐ square** for any point carrying a real curb code (same `CURB_BOC`/`CURB_FL` token scan `applyKnockdown` already uses), a **△ triangle** for a figure code starting with the letter `C` (e.g. `CP`, `CHK`, `CIP`, `CNL` — catch basin/checkpoint-family codes), and a **🌲 tree emoji** for the two tree codes `TCTR`/`TDTR`. New `drawPtSymbol(p,x,y,r)` checks tree first (most specific — an exact code match), then curb code, then starts-with-C, so a point only ever gets one symbol; wired into `drawPt` behind the SAME zoom/hot visibility gate the point-ID label already uses (`p.kind==='ctrl'\|\|view.s>3\|\|hot`), so symbols declutter at a zoomed-out overview exactly like labels already do. Added matching entries to the on-canvas legend. Verified in a real headless browser against both real job files: zoomed screenshots of a real `TCTR` point, a real `CP` (control) point, and a real `RBCB EC L824` curb point each show the correct symbol with no visual overlap hiding the dot; a full sweep over every non-deleted point in both files (966 Hamline, 1723 Dale) classified each into exactly one bucket (tree/square/triangle/none) with sane counts (Hamline: 33 tree, 5 square, 59 triangle; Dale: 38 tree, 46 square, 53 triangle) and a full canvas redraw at `view.s=1` produced zero console errors on either file. |
    | 56 | 🥥 COCONUT | fix **CAD object snap marker mismatch**: the owner asked for circle=intersection, box=endpoint, triangle=midpoint — endpoint and midpoint already matched (`drawSnapMarker` already drew a box for `'endpoint'` and a triangle for `'midpoint'`), but apparent-**intersection** was drawing an X/cross instead of the requested circle. Changed just that one branch to `ctx.arc(x,y,r,0,7)` (filled+stroked, matching the visual weight of the other two shapes) and updated the on-screen osnap legend hint (`osnap: ▢ endpoint · ○ intersection · △ midpoint · ⋈ nearest`) to match. `nearest` (the bowtie/diamond, not mentioned by the owner) is unchanged. Verified in a real headless browser: a synthetic render of all 4 marker types side-by-side shows the correct box/circle/triangle/bowtie shapes; then swept a full grid of points across the canvas on both real job files calling the real `snapPoint()`/`drawSnapMarker()` pipeline (not synthetic types) — 632 real intersection hits on Hamline, 774 on Dale, plus real endpoint hits on both — zero draw errors. |
    | 57 | 🍎 APPLE | new **OSNAP toolbox** (`#snapBox`, bottom-right of the canvas): a checkbox per snap type (▢ endpoint / ○ intersection / △ midpoint / ⋈ nearest) that shows up whenever a snap-driven pick is live — COGO canvas-pick, or **Insert point on line**, which is the second half of the owner's request ("make this avibal also on add piont aloung a line"). Unticking a type removes it from the cascade entirely (both `snapPoint()` for COGO and a new matching cascade in `pickSegmentForInsert()` now gate each of their 4 stages behind a shared `snapEnabled` object, in the same endpoint>intersection>midpoint>nearest priority order), and whichever type is actually engaged under the cursor right now lights up green in the toolbox (`syncSnapBox()`, called every `draw()`) — the "check the active snap" half of the request. Insert-on-line previously had only one crossing-snap checkbox (`insertSnapChk`/`insertSnapOn`, build 32/33) buried in the figure editor panel; that's replaced by the shared toolbox, and `pickSegmentForInsert` gained real endpoint-snap (lands exactly on one of the line's own vertices) and midpoint-snap (lands exactly on a segment's midpoint) it never had before, scoped to the clicked figure's own segments since an inserted point has to stay on that line. Insert-on-line also gets a live hover preview now (it never had one pre-build-57 — only computed a landing on click) via the same `drawSnapMarker`/hud pattern COGO already used. **A real bug found and fixed along the way:** the toolbox is a normal DOM element floating over the canvas, so with no `pointer-events` handling it silently ate mouse clicks/moves anywhere its own bounding box overlapped the canvas underneath — confirmed directly (a Dale job figure's segment midpoint landed literally under the toolbox's `midpoint` checkbox row, and every mouse event there stopped reaching `#cv` entirely, `pickSegmentForInsert` never even getting called). Fixed with `.snapbox{pointer-events:none}` plus `.snapbox label{pointer-events:auto}` — empty box background/padding passes clicks straight through to the canvas, only the actual checkbox rows stay clickable, the same tradeoff every other floating overlay in the app (`.legend`, `.tools`) already makes just by existing. Verified end-to-end through the REAL UI (button clicks, not poked state) on both real job files: opening Add Point (COGO) → Pick on canvas shows the toolbox and correctly highlights `endpoint` next to a real point; opening a figure → ⊕ Click line to insert point shows the toolbox and, at real segment locations picked to avoid the toolbox's own footprint, correctly resolves `intersection` → (intersection off) `nearest` → (nearest off too, nothing left enabled) `null` with no crash, matching the same priority cascade as COGO; the toolbox hides again on Esc/cancel in both flows. A 25-figure × 2-file insert-on-line sweep plus a 40-point × 2-file COGO-pick sweep produced zero console errors (only the pre-existing, unrelated `ERR_CONNECTION_RESET` from blocked map-tile fetches, already documented under MAP background). |
    | 58 | 🍌 BANANA | added an **↗ New tab** button to the Street View modal header — opens the CURRENT point (whichever one `svCtx.idx` is on right now, kept in sync by Prev/Next) in a real Google Maps browser tab via the existing `streetViewURL`/`headingAt` deep-link math (the same URL scheme builds 51/52 used before the embedded panorama replaced tab-opening, still kept around as the build-53 no-panorama fallback). Owner asked after learning the embedded panorama can get its colors inverted by a browser dark-mode feature or extension (see build 54, and the Dark Reader regression the owner found and linked, `darkreader/darkreader#14919` — a bug in THAT extension, unrelated to and not fixable by anything in our code) — a new-tab escape hatch sidesteps whichever one is misbehaving, since the real Google Maps site handles its own theming. Works even before/if the embedded panorama never loads at all (`svCtx` is set synchronously in `openSvModal`, before the async `ensureGMaps` polling even starts) — verified directly, since this sandbox's own Google-domain network block means the embedded panorama can't be exercised here either. `window.open(url,'_blank','noopener')` — `noopener` here is deliberate and different from build 52's walk-the-line tab (which dropped it to reuse one tab): each new-tab click here is a one-off "look at this externally" action, not a walk sequence, so a fresh tab per click is correct, not a bug. Verified via a real headless-browser test on both real job files: opened a mid-line vertex and a plain control point (not just a figure's first vertex) through the actual UI (button clicks, not poked state), intercepted `window.open`, and confirmed the URL/target/noopener args match `streetViewURL`/`headingAt` computed independently for that exact point — zero console errors. |
    | 59 | 🍇 GRAPE | owner sent a real Google Maps JS sample URL (`developers.google.com/maps/documentation/javascript/examples/streetview-overlays`) to double-check our marker-overlay approach against — I couldn't fetch that page (blocked, same as `maps.googleapis.com`), but the exact same sample lives in the public `googlemaps/js-samples` repo (`samples/streetview-overlays/index.ts`), fetchable and NOT Google-domain-blocked; I read the real, current source there. It does NOT do what build 53's writeup claimed ("a Marker's `.map` can be a `StreetViewPanorama`") — its actual pattern is markers on a regular `Map` plus a **toggleable** panorama obtained via `map.getStreetView()`, shown/hidden with `.setVisible()`. Literally copying that would have dropped the numbered vertex markers from the panorama entirely (a `Map`'s own markers don't carry into its panorama once the panorama takes over the div) — the opposite of what this feature is for. Fix, a synthesis rather than a straight copy: `openSvModal` now obtains the panorama the SAME verified way this sample does — `new google.maps.Map($('svPanoDiv'),{center,zoom,streetViewControl:false})` then `.getStreetView()` then `.setOptions({...})` then `.setVisible(true)` — instead of constructing `new google.maps.StreetViewPanorama(...)` directly (a technique this sample never uses at all) — while STILL placing every vertex's marker directly on the returned panorama object (`new google.maps.Marker({position,map:svPano,...})`, unchanged from build 53). The marker-on-panorama piece remains a separately-documented capability of the classic `Marker` class (its `map` property type is `Map|StreetViewPanorama|null`) that this particular sample just doesn't happen to demonstrate — not something this fix proves either way, but no longer resting on a citation to a sample that turned out to show something else. `svPano` is still cached/reused across modal opens exactly as before (`if(!svPano){...}` guards the Map/getStreetView construction). Verified structurally with a mocked `google.maps` (real `Map`/`getStreetView`/`Marker`/`Panorama` still unreachable from this sandbox): the real call sequence is `Map ctor → getStreetView → pano.setOptions → pano.setVisible(true) → 8× Marker({map:pano}) → pano.setPosition/setPov`, with the fake `StreetViewPanorama` constructor (rigged to throw if called) never invoked; Prev/Next still only calls `setPosition`/`setPov` on the cached pano; the build-58 New-tab button still opens the correct URL unaffected; reopening the modal for a different figure correctly skips reconstructing the Map (`if(!svPano)`) and reuses the cached panorama — all on both real job files, zero console errors. |
    | 60 | 🍊 ORANGE | new **🧭 UGW→CPN** toolbar button (deliberately separate from ⚙ Knockdown — owner asked explicitly to keep guy-wire rotation out of the curb-code tool). For every **UGW** (guy wire anchor) point, finds the nearest **UPP** (utility pole) point by 2D distance — same nearest-by-distance pattern `applyKnockdown` already uses for REF — computes the bearing of the vector UGW→UPP with **0° at west** (same clockwise rotation sense as `headingAt`'s standard 0°=north survey azimuth, just re-zeroed: `(standardAzimuth+90)%360`), and appends `"<angle> CPN<pole id>"` to the UGW point's description — e.g. `"UGW"` → `"UGW 179.36 CPN11258"`, matching the owner's worked example. Re-running updates the pair/angle in place (strips a previous run's trailing `<angle> CPN<id>` before re-appending) instead of stacking duplicate tokens. See the dedicated section below for the full writeup, including an open verification gap: the owner's own worked example gives only bare `F1 VA` shot lines with no `STN`/`BS` setup context, so there's no way to independently reduce those two points to real N/E and confirm the exact `179.36`/`179.31` output from here — checked whether points 11250/11258 exist in either real job file on hand (they don't, so no ground truth available there either) and verified the mechanics instead: on BOTH real job files (which turned out to already contain real UGW/UPP guy-wire data), the nearest-UPP search reliably pairs each UGW with the UPP shot immediately adjacent to it in point-number order (9305↔9304, 5374↔5373, etc.) — exactly the pairing a crew shooting a guy wire right after its pole would produce — and the tool is idempotent (re-running twice yields byte-identical output) with zero console errors on both files. The owner should confirm point 11250 actually reads `179.36` once run on their real file; if it doesn't, tell me the actual output and the correct rotation offset can be solved for immediately from one known-good pair. |
    | 61 | 🍓 STRAWBERRY | fix **UGW→CPN's angle convention** (build 60's own worked example, finally checked against real ground truth): the owner uploaded the actual job file (`TOPO PASCAL`) their original example came from, and it turned out to contain the exact points (11250/11251/11258) verbatim. Run through the app's real `STN 31`/`BS 30` setup chain (not a guess), build 60's clockwise `0=W,90=N,180=E,270=S` formula (which matched the owner's own LATER verbal confirmation, "0 WEST 90 NORTH 180 EST SOUTH 270") produced `179.36`'s point 11250 as **180.39°** and point 11251 as **180.48°** — off by a full ~1°/1.2° from the owner's stated `179.36`/`179.31`. The MIRRORED rotation direction — `0=W,90=S,180=E,270=N`, i.e. counterclockwise, the OPPOSITE of what the owner verbally described — instead produces `179.61°`/`179.52°`, off by only `0.25°`/`0.21°`: a 5x smaller, mutually-consistent residual small enough to be ordinary rounding in a hand-typed reference value. Since the owner's own verbal description and their own real data directly conflicted, and the real data is both authoritative and far more precise than a quick all-caps summary, the mirrored convention won — `bearingFromWest` now computes `(630-az)%360` instead of `(az+90)%360`. Re-verified on both original sample files afterward: idempotent, zero errors, same sensible nearest-pole pairings as build 60 (only the angle values themselves changed). |
    | 62 | 🍒 CHERRY | widen **UGW→CPN's** pole search from UPP-only to **ULP/UPP/UGP** — the owner's original worked example happened to use `UPP`, but a guy wire in the field can anchor any of these pole/pedestal codes, not just `UPP`. `addUgwCpn` now scans a shared `UGW_POLE_CODES=['ULP','UPP','UGP']` list and still just picks whichever single point (of any of the three codes) is nearest by plain 2D distance — no per-code priority order, same nearest-by-distance rule as before, just over a wider candidate set. Verified on all 3 real job files: `TOPO PASCAL`'s UGW points still pair with the same `UPP` points as build 61 (angles unchanged, 179.61°/179.52° for 11250/11251), and both Hamline (which has a real `UGP` point) and Dale (which has a real `ULP` point) still pick the nearest actual pole regardless of code — no regression, idempotent, zero console errors on any file. A synthetic test (placing a `ULP` and separately a `UGP` closer to a `UGW` than any `UPP`) confirmed the search genuinely considers all three codes and picks the truly nearest one, not just falling back to `UPP` when present. |
    | 63 | 🥝 KIWI | new **CPN/RPN connect-to-point** line codes — the owner sent screenshots + the vendor's own doc: `CPN<n>` ("connect to point number") begins a feature by connecting its linework to a previously-shot point `n`, and `RPN<n>` ("recall point number") does the same at a feature's end — both let a crew avoid re-shooting a coincident point just to tie two lines together. This is a REAL, unrelated feature that happens to collide in name with the build-60/62 `addUgwCpn` guy-wire tool (which just appends a plain descriptive `CPN<id>` text token, never parsed as linework) — the owner explicitly said to leave that tool alone and build the real vendor code instead. Confirmed real usage in 2 of 3 job files on hand: Hamline's `RWLK1` uses `CPN9124` on an **E**-flagged point (9588) and `CPN9123` on a **B**-flagged point (9692); Dale's `RWLK3` uses a bare `CPN 5341` with **no B/E at all** (point 5500), and `RWLK4` uses `CPN 5342` on a plain mid-run point (5501 B → 5502 CPN). `RPN` never appears in any real file on hand — implemented symmetrically from the vendor doc text alone, disclosed as unverified against real data. **Superseded the same day by build 64's rendering fix — see below.** |
    | 64 | 🍑 PEACH | fix **CPN/RPN rendering a detour instead of one connector line**: build 63 spliced the linked point INTO the figure's own sequential vertex path, so the main line routed straight THROUGH it (e.g. `9581→9582→9124→9588` instead of the intended tie) — two segments in and out of the linked point, not the single direct connector the owner wanted ("only render one line, active point to call out point"). Reworked so CPN/RPN links are no longer part of `r.verts` at all — they're now a separate `r.links` array (`{at,to,kind}`), and `strokeFigure` draws each one as its own standalone 2-point line (from the point that coded `CPN`/`RPN` straight to the referenced point) AFTER finishing the main path untouched. The main line is now byte-identical to how it rendered before `CPN`/`RPN` existed at all (Hamline's `RWLK1@700` is back to plain `[9581,9582,9588]`); the tie is a clean separate segment. Also fixes the same detour bug for the green curb-offset cross-section lanes and any other consumer of a figure's vertex list, since none of them ever see the linked point mixed into the main sequence anymore. `figures()`'s length filter widened to `r.verts.length>=2||r.links.length` so a lone implicitly-CPN-begun point (Dale's pt 5500, a single real vertex plus its tie) still renders instead of being dropped. `inspectFig`'s line-editor panel now shows connect-to-point ties in their own small "Connect-to-point (CPN/RPN)" section (a `TIE` badge, the linked point's own real FBK line, and a zoom button) instead of as a fake extra vertex row. Verified against all 3 real job files: same figure counts as build 63 (70/99/162), the exact same figures gain links, zero console errors; export safety re-confirmed (point 9124 still exports exactly once, on its own original line); RPN re-verified with the same synthetic figure. **Superseded the same day by build 65 — see below.** |
    | 65 | 🍍 PINEAPPLE | fix **CPN wrongly connecting an ENTIRE code's points into one line**: the owner reported a real case — a figure code with **no `B` anywhere** (meant to stay individual unconnected points/nodes, per the app's own standing rule) where ONE of its points carries `CPN` to tie it to another line — and build 63/64's "CPN implicitly begins a run" logic (mirrored off the `CIR` precedent) swept **every subsequent same-coded point** into one continuous line, since nothing ever closes that implicitly-opened run without an explicit `E`/`CLS`. That was never the intent — `CPN`'s real job is a single point-to-point tie, not "start a whole line." Removed CPN's implicit-begin entirely: `buildLinework` now computes ties in a completely separate global `CONNECT` list (`{at,to,kind,code}`), populated per-point independent of whether that point's code ever forms a figure at all — a code with no `B` stays exactly what it always was (plain nodes, `drawPt` draws each one as a dot), even when one of its points carries `CPN`/`RPN`; that one point just gets its own tie line on top. `figures()` reverted to its pre-`CPN`-work shape (no `cpn`/`rpn` on vertices, no implicit-begin branch, plain `r.verts.length>=2` filter) plus one addition: `r.links` is now a **derived, read-only filter** of the global `CONNECT` list (whichever ties happen to originate from a vertex that's part of THIS figure's real path) — used only for the line-editor's display, never for opening/extending a run. A new `drawConnectLinks()` draws every `CONNECT` tie whose origin point ISN'T part of any figure (the ones `strokeFigure`'s own `f.links` loop can't reach, since there's no figure to call it from); the single-point inspector (`inspect()`) gained the same small "Connect-to-point (CPN/RPN)" section `inspectFig` already had, so a lone tied node still shows its connection somewhere. Verified: a synthetic reproduction of the owner's exact report (a 4-point no-`B` code, one point `CPN`-tied to a real line) now correctly produces **zero figures** for that code (all 4 stay plain nodes) with exactly one `CONNECT` entry for the tied point — confirmed via `figures()` returning nothing for that code and the tie still rendering through `drawConnectLinks`. Re-verified against all 3 real job files: Dale's figure count drops from 162 back to **161** (matching the original pre-`CPN`-work baseline) since point 5500 — which has no `B` nearby either, the exact same shape of case — no longer creates a phantom implicit figure; Hamline's 2 real ties (both on points that ARE part of a genuine `B`-started `RWLK1` run) are completely unaffected, still shown via their figure's own `r.links`. Export safety and the `RPN` synthetic test both re-confirmed unaffected. |
    | 66 | 🥭 MANGO | fix **`SO` (stop offset) drawing a spurious spike instead of a clean end-cap**: the owner sent screenshots of a tangled mess of curb offset lines and, once they supplied the matching job file (`TOPO RAVOUX` — their first-attached file, `TOPO ARUNDEL`, was a mismatch: grepped for zero literal `SO` tokens and none of the screenshots' point IDs, so no code was touched until the correct file arrived), traced it to `offsetAt` — the function every curb-offset lane line, cross-section rib, and OSNAP offset-segment call goes through to compute one offset point, mitered/extended at a corner. `offsetAt` decided whether a vertex was a true "interior corner" (needing a 2-line miter) purely from **physical array adjacency** (`k>0`/`k<n-1` — does a neighboring vertex exist at all in the figure), with zero awareness of whether that neighbor's offset was actually part of the SAME continuous span. At an `SO` stop point, the LAST rendered offset point still physically has a "next" vertex in the array (SO stops the *offset*, not the base line — the real curb keeps going) — so `offsetAt` mitered the end-cap using that next segment anyway, even though no offset is drawn along it. Same bug at the *start* of any offset run (right after `startK`, or right after a fresh restart) — the first point mitered against the PRECEDING "dead" segment. Confirmed on Ravoux's real `RDRC` figure at point 1140 (`"RDRC EC SO RBCB1 B H-0.5 V0"`): segment 1139→1140 turns **98.7°** into segment 1140→1141 (a real corner in the base line, but 1141 carries no offset), and the old mitered corner landed **0.58 ft** off a proper end-cap — more than the 0.5 ft offset distance itself. `offsetAt` now takes explicit `contPrev`/`contNext` continuity flags (omit both for the old physical-only behavior, kept as the default so no caller silently changes meaning); a new `spanAdj(per,k)` helper derives real continuity for free from the `per[]` active-template array `drawOffsets`/`collectOffsetSegments` already build — `per[k-1]===per[k]` (same object reference) means no restart/stop happened in between, since `active` is only ever reassigned at a fresh `stepsAt` entry. Interior mitering now requires BOTH physical adjacency AND continuity; a one-sided boundary uses a plain single-segment perpendicular off whichever side IS continuous (falling back to whatever's physically there only for a fully isolated single-point template, to avoid ever crashing on a missing neighbor). Applied to all 3 call sites: `drawOffsets`'s dashed cross-section ribs, its solid lane lines, and `collectOffsetSegments` (OSNAP). Verified against all 5 real job files (Pascal/Hamline/Dale/Ravoux/Arundel): figure counts unchanged (70/99/161/36/43), zero console errors on load+draw+`collectOffsetSegments()`/`collectSegments()`. Direct before/after screenshots at all 4 of Ravoux's real `SO` points (1097, 1101, 1115, 1136) AND at the natural start of an offset run (1082) each show the exact spurious dashed diagonal spike gone, replaced by a clean perpendicular end-cap tracking the base curve — matching the clean end-cap ticks in the owner's CAD reference screenshots; numerically confirmed the new offset value at 1140 lands exactly on the plain single-segment perpendicular (0.0 ft deviation). **The owner then tested this and reported it still wasn't right — see build 67, the same day.** |
    | 67 | 🍉 WATERMELON | fix **`SO` not actually disabling the offset when the next `H/V` template happens to sit on the VERY NEXT point**: the owner tested build 66 and reported "when SO is applied it should disable the offset leaving that node and resume when the H/V callout is called later down the line" — build 66 only fixed the *corner angle* at a span boundary, it never made the drawn LINE itself break there. The lane-line connecting loop in `drawOffsets` (and the matching one in `collectOffsetSegments`) decided whether to `lineTo` (connect) or start a fresh subpath purely from whether `op[k]` — the computed offset point — was non-`null`; it never checked whether `op[k-1]` and `op[k]` belonged to the SAME active template. Ravoux's real `SO` usage always has the next `H/V` restart on the immediately-following point (`"...SO"` then `"...H-0.5 V0"` right after, e.g. 1097→1098, 1136→1137) — so `op[]` never actually goes `null` in between, and the loop just drew one uninterrupted connected line straight through the boundary, corner-angle fix and all: the offset never visibly "disabled," it just got a correctly-angled corner. Reproduced directly with a synthetic figure (`SO` on point 3, a fresh `H-0.5 V0` on the very next point 4) — the old+build-66 code drew one continuous unbroken green line from point 1 all the way to point 5, with no visible break at 3 at all. Fix: `drawOffsets`'s lane-line loop and `collectOffsetSegments` both now track a parallel `contPrev[]` array (the same `spanAdj(per,k).hasPrev` build 66 already computes for the corner math, just also kept around here) and treat `!contPrev[k]` as a hard break — a fresh `moveTo`/`prev=null` — exactly like a `null` gap, even when `op[k-1]` and `op[k]` are both non-`null` and physically adjacent. This makes "disabled" mean an actual visual gap in the drawn offset line, not just a corrected angle at a still-continuous corner. Verified: the same synthetic repro now draws two genuinely separate green segments (points 1-2-3, and 4-5) with a real gap between them — confirmed at both a normal zoom (visibly two disconnected pieces) and a tight zoom on just the 4-5 segment (confirms that second piece renders correctly on its own, not silently dropped). Re-verified against the real Ravoux `RDRC` figure: point-by-point `per`/`contPrev`/`op` dump for the `1096→1097→1098` transition confirms `contPrev` is `true` between 1096 and 1097 (same template, both still draw connected — correct, since `SO` includes its own point) and `false` at 1098 (the fresh restart — correctly breaks); a tight screenshot centered on 1096/1097 shows the green offset running continuously through both (matching the "still draw at the SO point itself" rule) and then a real gap along the base line all the way to 1098, where a screenshot of that segment shows no offset at all; a screenshot of 1098 onward shows a fresh offset lane starting there with its own clean perpendicular start-cap. All 5 real job files re-verified after this change: figure counts still unchanged (70/99/161/36/43), zero console errors on load/draw/`collectOffsetSegments()`/`collectSegments()`; total offset-segment counts dropped slightly on every file (e.g. Ravoux 134→102) — expected, since spurious connector segments across template boundaries are exactly what this fix removes, not a sign of lost real offset lines (the base line and everywhere-else `per[k]` truthy is untouched). |
    | 68 | 🥥 COCONUT | fix **build 67's own continuity check killing real curve offsets that never had an `SO` anywhere near them**: the owner tested build 67 and reported "the curved corner stopped rendering the offset at curved section," with a screenshot of Dale's `RBCB@1485` curve (points 6398-6403) — the green offset lane was simply gone through the whole rounded corner, base line unaffected. Build 67's `contPrev[k]` check used **object-reference equality** (`per[k-1]===per[k]`) to decide continuity — but a curb-code shorthand like `R612`/`R006` re-expands to a **brand-new array instance every time it's re-stated**, even when it's the exact same code repeated redundantly on consecutive points of the same curve with **no `SO` anywhere nearby** (confirmed: Dale's 6398 `"RBCB BC"` → 6399 `"RBCB R612"` — R612 re-declares the SAME curb template build 67 had no way to recognize as "the same," since `expandCurb` hands back a fresh array each call). Build 67's check treated every one of those redundant re-declarations as a hard break, even with zero `SO` involved — silently killing the offset through any curve where the field data (or the vendor software that generated it) restates the curb code on more than one point of the run, which turned out to be extremely common: a repo-wide scan found this exact false-break pattern on **14 real curves across 4 of the 5 job files** (3 in Hamline, 8 in Dale — including the reported 6398/6399 — 1 in Ravoux, 1 in Arundel), not an isolated case. Fix: replaced the reference-equality check with a `cont[]` array computed directly alongside `per[]` in a new shared `offsetPerCont(all,stepsAt,stopAt,startK)` — continuity from `k-1` into `k` now depends ONLY on whether `stopAt[k-1]` (an actual `SO` on the prior point) fired, not on whether `k` happens to carry its own (possibly redundant) `H/V`/curb-code restatement: `cont[k] = k>0 && per[k-1]!=null && !stopAt[k-1]`. A repeated-but-uninterrupted template is now correctly treated as one continuous run again (matching pre-build-66 behavior for that case), while a genuine `SO` still breaks the line exactly as build 67 intended — the two build 66/67 fixes and this one are no longer in tension, since "was there really an SO" is now the only signal that matters. `spanAdj` takes `cont` instead of `per`; all 3 call sites (`drawOffsets`'s ribs and lane lines, `collectOffsetSegments`) updated to build `per`/`cont` via `offsetPerCont` and pass `cont` through. Verified: the same repo-wide scan that found 14 false breaks now finds **zero** on all 5 files; offset-segment counts are back near (Ravoux: within 2 of) the original build-66 baseline (Pascal 385, Hamline 431, Dale 803, Arundel 181 — byte-identical counts to build 66; Ravoux 132 vs 134, the 2-segment difference being the real `SO` breaks that SHOULD still be there); figure counts unchanged (70/99/161/36/43), zero console errors. Re-ran the build-67 SO-specific synthetic repro and the real Ravoux 1096→1097→1098 point-by-point check — both still show the correct genuine gap at a real `SO` boundary, confirming this fix didn't undo build 67, only narrowed its trigger to what it was actually meant to catch. A direct screenshot of the reported Dale curve (6398-6403) now shows the full 3-lane `RBCB1` cross-section curving cleanly and continuously through the whole corner, matching the pre-regression appearance. |
    | 69 | 🍋 LEMON | **UGW→CPN gets an editable review popup instead of applying blind** — the owner asked: "on guy wire tool I want [a] popup window showing the list and option to ed[i]t target by point or select target point, as automation may not resolve all cases." The nearest-pole automation (build 60-62) always just wrote its pick straight to the point description with no way to correct it short of hand-editing raw FBK text — reasonable for the common case, but a guy wire can legitimately anchor to a pole that ISN'T the physically-nearest one (e.g. the nearest pole is across a street, or on the wrong side of a building), and the tool had no way to say so. `🧭 UGW→CPN` now opens a **review modal** (`#ugwReviewScrim`, new `.modal.wide` CSS variant for the wider list) instead of applying immediately: `openUgwCpnReview()` runs the exact same nearest-pole search as before (`computeUgwPairs()`, factored out of the old `addUgwCpn`) to prefill every row, but nothing is written until the owner hits **Apply**. Each row (`renderUgwReviewList()`) shows the UGW's point id, an editable **Target pt** text input (defaults to the auto-picked pole, with an `auto: <id> ✓` note so it's obvious when a row still matches the automation), a **📍** pick-on-canvas button, and a live-recomputed angle preview (`ugwRowAngle()`, re-run on every keystroke) that reads `skip` for a blank target, `no such point` for one that doesn't resolve, or the real `bearingFromWest` angle otherwise — so the owner sees the exact number that will be written before committing to it. **📍 pick-on-canvas** (`startUgwPick`/`endUgwPick`) reuses the same hide-modal/crosshair-cursor/reveal-modal pattern the existing COGO "Pick on canvas" (`startCogoPick`/`endCogoPick`) and circle-center tool already establish — click any real point on the canvas (via the existing plain `pick()`, not an object-snap search, since the target here is always an existing shot, not a computed location) and it fills that row's target field; **Esc** cancels the pick and returns to the list untouched. Blanking a row's target field means "skip this UGW, don't touch it" — `applyUgwReview()` silently skips both blank rows and rows whose typed id doesn't resolve to a live, non-deleted, non-self point, applying only the rows that DO resolve, then reports "applied to N of M pt(s)" so a skip is never silently confused with "did nothing." `addUgwCpn()` itself is gone — its pairing search lives on as `computeUgwPairs()` and its write logic (strip-old-CPN-then-append, `saveState()`/`logEdit`/`buildLinework()`/`flagDirty()`) lives on unchanged inside `applyUgwReview()`, so this is a UI layer added in front of the exact same, already-verified (build 60-62) math and write path, not a rewrite of either. Verified end-to-end through the real UI (actual clicks/typing, not poked state) on all 3 real job files with genuine UGW/pole data: opening the review shows the correct row count and the same auto-picks build 60-62 already verified (Pascal's 11250/11251 still auto-pair to 11258 at 179.61°/179.52°, byte-identical to the ground-truth-checked build-61 values); **Cancel** leaves every UGW description completely untouched on all 3 files; typing a bad point number live-updates the angle preview to `no such point` with nothing applied for that row; **📍 pick** on a real canvas point (after `fit()`) correctly hides the modal, sets `ugwPick`, resolves the clicked point via the same `pick()` the rest of the app's canvas tools use, fills the target field, and reopens the modal with the picked id and its freshly-computed angle both visible; **Apply** with one row blanked (skip) leaves that UGW's description exactly `"UGW"` (no CPN token added) while the other rows get their normal `"UGW <angle> CPN<id>"` write, confirmed via the actual point descriptions after apply, not just a return value; re-opening the review after an apply and applying again is **idempotent** (byte-identical descriptions both times) on all 3 files, matching build 60-62's own idempotency guarantee. Synthetic edge cases also verified: a UGW with genuinely no ULP/UPP/UGP anywhere in the file correctly shows an empty target / `no pole found nearby` / `skip` row (not a crash or a wrong forced pairing) and still accepts a manual override target typed in by hand (applied and computed correctly, confirming the target field accepts ANY resolvable point, not just pole-coded ones — the whole point of the "automation may not resolve all cases" request); a file with zero UGW points at all correctly hud's a message and never opens the modal. Zero console errors across every scenario tested. |
    | 70 | 🍎 APPLE | **UGW→CPN pick-on-canvas shows an animated ring at the guy wire's own origin point** — the owner: "when picking the point guy target show animated ring of the guy wire origin location." Build 69's **📍 pick-on-canvas** hides the review modal and lets the owner click anywhere on the canvas to find the target pole — but nothing on screen marked which UGW point that pick was FOR, so on a busy job file with several rows it was easy to lose track of which guy wire you were currently assigning a target to while panning/zooming around looking for the right pole. The app already had one ring-flash mechanism (`flash`/`drawFlash`, used by `⌖ Go to point`/`zoomToPoint`) — a gold ring that shrinks and fades out once over exactly 1200ms — but that's the wrong shape for this: a pick can take an arbitrary amount of time (finding the right pole across a street, zooming/panning to look), and a one-shot fade would disappear long before the owner finishes looking. Added a **second, separate** ring function, `drawUgwPickRing()`, purpose-built to stay visible for the pick's entire duration instead of a single fade: it reads the currently-picking row's origin point directly off `ugwPick`/`ugwReviewRows` (both already tracked by build 69's `startUgwPick`/`endUgwPick`) and draws a ring whose radius/opacity **loops** on a 900ms cycle (`(performance.now()%900)/900`, radius 8→30px, fading out and restarting) via its own `requestAnimationFrame(draw)` chain — same animation-loop pattern `drawFlash` already established, just repeating instead of terminating. No new state was needed beyond what build 69 already tracks: the ring simply reads `ugwPick`/`ugwReviewRows[ugwPick].i` each frame and draws nothing at all once `ugwPick` goes back to `null` (set by `endUgwPick`, on both a real click and an Esc cancel) — so the ring starts the instant `startUgwPick` is called (its existing trailing `draw()` call) and stops on its own the very next frame after the pick ends, no explicit teardown code needed. Wired into both `draw2D()` and `draw3D()` right next to the existing `drawFlash()` call (`drawUgwPickRing()` added immediately after it in both), so it works the same in 2D and 3D/orbit view exactly like every other picking overlay in the app. Verified end-to-end through the real UI on the real Pascal job file (its 3 real UGW points): starting a pick on UGW pt 11236 correctly hides the modal, shows the crosshair cursor + hud hint, and a screenshot centered on that point shows a visible gold ring around it — a second screenshot ~300ms later shows the ring at a different radius/opacity, confirming it's actually animating/looping rather than a static circle; clicking a real different point (pt 11226) correctly completes the pick (`endUgwPick`), fills that row's target field, reopens the modal, and the ring stops (confirmed via `ugwPick===null` and a screenshot with the modal back on top and no stray ring); Escape mid-pick correctly cancels the same way with the row's target left untouched. Re-ran the full regression sweep across all 5 real job files (Pascal/Hamline/Dale/Ravoux/Arundel): figure counts unchanged (70/99/161/36/43), `collectSegments()`/`collectOffsetSegments()` still run with no error, every file's UGW review (including Arundel, which correctly has zero UGW points and never opens the modal) opens/picks/cancels cleanly, re-running Apply is still idempotent, and zero console errors beyond the pre-existing, already-documented map-tile network block on every file. |
    | 71 | 🍌 BANANA | new **🏷 Labels toolbox** — the owner: "add tool set to control point by showing point number and code and elevation, have check box to activate and deactivated and size slider." Before this, a point's on-canvas label was hardcoded to exactly one of two things — a control point always showed its code (`p.desc.split(' ')[0]`), every other point always showed its point number — at a fixed 10px font, with no way to see a shot's code or elevation without opening the inspector, and no way to change the text size. Added a toolbar toggle button (`#labelBtn`, "🏷 Labels") that shows/hides a small floating panel (`#labelBox`, styled off the existing `.snapbox` OSNAP-toolbox CSS so it matches the app's look, positioned bottom-left clear of both the tool column and the hud) with three independent checkboxes — **Point #**, **Code**, **Elevation** — plus a **Size** range slider (7-20px). A new shared `pointLabelText(p)` builds the label string from whichever fields are checked, in that fixed order, space-joined (`labelShow.num`/`.code`/`.elev`, each independently toggleable — e.g. Code+Elevation with Point # off reads `"UGW 229.00"`; all three reads `"11236 UGW 229.00"`), returning `''` when every box is unchecked so nothing is drawn at all. Both the 2D (`drawPt`) and 3D (`draw3D`'s point-painter loop) label draws were switched from their old hardcoded `ctx.font='600 10px ...'` + single-field `fillText` to `pointLabelText(p)` + the new `labelSize` variable (`` `600 ${labelSize}px ui-monospace,monospace` ``), and skip the `fillText` call entirely when the built string is empty — one shared function drives both views identically, so the toolbox controls 2D and 3D at once. Default state (`labelShow={num:true,code:false,elev:false}`, `labelSize=10`) reproduces the OLD non-control-point look exactly (point number only, 10px) so nothing changes for anyone who doesn't open the toolbox; the one deliberate default behavior change is that a **control point** now also defaults to showing its number instead of its code (previously code-only for control points, number-only for everything else) — the owner can tick **Code** back on for control points same as any other point, since the whole point of this feature is no longer hardcoding one field per point kind. Verified through the real UI on the real Pascal job file: toggling the toolbox button shows/hides the panel; zoomed screenships at the default state show plain point numbers exactly as before; ticking Code+Elevation (Point # off) shows e.g. `"UGW 229.00"` next to point 11236 — confirmed via both a direct `pointLabelText()` call and a real rendered screenshot; ticking all three shows `"11236 UGW 229.00"`; dragging the size slider to 18px visibly enlarges every label on screen and updates the panel's own `18px` readout; unchecking all three produces an empty string and no label draws. Re-ran the full regression sweep across all 5 real job files cycling every checkbox combination (num-only / code-only / elev-only / all-three / none) through both `draw2D()` and `draw3D()`: figure counts unchanged (70/99/161/36/43), zero console errors beyond the pre-existing, already-documented map-tile network block on any file. |
    | 72 | 🍇 GRAPE | **UNVERIFIED, on branch `claude/streetview-color-test` only — NOT merged to main or `claude/street-view-linework`.** Added `filter:none!important` to `#svPanoDiv` (additive, alongside the existing build-54 `color-scheme`/`forced-color-adjust` fix, which was NOT removed) as a low-risk experiment against a possible remaining Street View color-inversion path — declined a third-party suggestion to also restore a supposedly "missing" COGO code block (the real `openCogoDialog`/`insertCogoPoint` were never missing and are more correct than the suggested replacement) and to drop the build-54 CSS fix entirely (already verified working). See the Street View section below for the full writeup. Merge only after the owner confirms in a real browser that this actually helps — this sandbox still can't reach Google's domains to check itself. |
    | 73 | 🍓 STRAWBERRY | **STILL UNVERIFIED, same branch `claude/streetview-color-test` only — NOT merged.** Owner asked to try a pre-invert instead of a no-op: `#svPanoDiv`'s `filter` changed from build 72's inert `filter:none!important` to `filter:invert(1) hue-rotate(180deg)` — the standard "cancel out an external color inversion" trick, additive to (not replacing) the untouched build-54 `color-scheme`/`forced-color-adjust` fix. **Real tradeoff, not hidden:** this helps if something really is externally inverting the panorama (a forced-dark heuristic, a dark-mode extension in filter mode) but actively makes the photo wrong if nothing was inverting it in the owner's actual browser — unverifiable from this sandbox either way (still blocked from Google's domains), which is exactly why this stays on its own unmerged branch until the owner reports back what they actually see. Verified only what's checkable without live imagery: script still parses, the computed filter lands exactly as written, all 3 original real job files redraw with unchanged figure counts and zero new console errors. |
    | 74 | 🍒 CHERRY | **STILL UNVERIFIED, same branch `claude/streetview-color-test` only — NOT merged.** Owner asked to check a fix a DIFFERENT AI had produced against this repo (`index_streetview_color_fixed.html`) — diffed it directly against the real file (unlike the earlier pasted suggestion, this one was a real, small, purely-additive CSS diff, nothing fabricated or removed) and adopted the bulk of it, REPLACING build 73's speculative pre-invert: neutralizes `filter`/`mix-blend-mode`/`forced-color-adjust` on `#svPanoDiv` AND everything Google's own JS mounts inside it (`.gm-style`, `canvas`, `img`), plus `isolation:isolate` (defeats a blend-mode-based "smart invert," a different mechanism than build 54's forced-dark-heuristic fix) and `color-scheme:light only` (a stronger signal than plain `light`). Dropped the one piece NOT kept — a forced `background:#fff` that would have hurt the loading/fallback placeholder's contrast for no anti-inversion benefit. Unlike build 73's pre-invert (helps XOR hurts depending on whether something really was inverting it), this one can only help or do nothing. See the Street View section below for the full writeup. Still fundamentally unverifiable from this sandbox (no Google-domain network access) — merge only after the owner confirms in a real browser. |
    | 75 | 🥝 KIWI | **Real regression fix, same branch `claude/streetview-color-test` only — still NOT merged.** Owner confirmed build 74 fixed the colors but reported the live panorama going black while orbiting/panning. Root cause: build 74's `mix-blend-mode:normal!important`, forced onto every descendant of `#svPanoDiv` (not just the container), was almost certainly stomping on whatever blend mode Google's own renderer uses internally to cross-fade newly-loading tiles as the view moves — fine once settled, black mid-transition. Fix: the anti-inversion protection only ever needed `isolation:isolate` on the CONTAINER (that alone blocks an ancestor's blend-mode-based invert from compositing through) — removed both build-74 rules that reached into `#svPanoDiv`'s descendants (the universal `#svPanoDiv *{...}` rule and the `.gm-style`/`canvas`/`img`-specific one) and replaced them with one container-only rule, no `mix-blend-mode` anywhere. Verified nothing in our CSS touches descendants anymore (a synthetic child element's own `mix-blend-mode:screen` now survives, computed style confirms it's not forced to `normal`), figure counts unchanged (70/99/161) on all 3 files, zero new console errors, Street View modal still opens normally. Still needs the owner to confirm in a real browser that orbiting no longer goes black before this merges anywhere. |
    | 76 | 🍑 PEACH | **Real color regression from build 75, fixed narrower — same branch `claude/streetview-color-test` only, still NOT merged.** Owner pulled build 75 (which dropped every descendant-targeting rule) and reported the inversion came back — a useful signal that something applies its counter-invert DIRECTLY to the panorama's own `canvas`/`img` elements, not as a blend from outside `#svPanoDiv` that `isolation:isolate` alone could block. Put back a `filter:none!important;mix-blend-mode:normal!important` reset, but scoped ONLY to `#svPanoDiv canvas,#svPanoDiv img` — not `.gm-style`, not `.gm-style>div`, not the universal `#svPanoDiv *` build 74 used — so the generic wrapper `<div>` layers Google's own tile cross-fade needs (the actual cause of build 74/75's orbit-goes-black) stay untouched while the two leaf element types that actually render pixels get their counter-invert cancelled. Verified the split holds: a synthetic plain `<div>` keeps its own `mix-blend-mode:screen`, while a synthetic `canvas`/`img` with an injected `filter:invert(1)`+`mix-blend-mode:screen` both correctly come back to `none`/`normal`. Figure counts unchanged (70/99/161), zero new console errors, modal opens normally. Owner needs to confirm BOTH correct colors AND smooth orbiting in a real browser before merging. |
    | 77 | 🍍 PINEAPPLE | **3rd real black-out trigger reported (this time on markers appearing, not orbit) — same branch `claude/streetview-color-test` only, still NOT merged.** Lined up all 3 real-browser reports: every build that reset `filter`/`mix-blend-mode` on `<canvas>` inside `#svPanoDiv` went black at SOME later interaction (build 74: orbit; build 76: markers appearing); the one build that never touched `<canvas>` (build 75) never went black, only had the color regression. Conclusion: `<canvas>` was never actually where the color fix needed to happen — dropped it from the reset selector entirely, keeping only `#svPanoDiv img{filter:none!important;mix-blend-mode:normal!important}`; both `<canvas>` and every wrapper `<div>` are now completely untouched. Verified with synthetic elements: a `<div>` AND a `<canvas>` with injected `filter:invert(1)`/`mix-blend-mode:screen` both now survive completely unmodified, while a synthetic `<img>` with the same injected properties still gets correctly reset. Figure counts and console errors unchanged across all 3 real job files, modal opens normally. This is the 4th CSS-only iteration on this issue — if it still goes black, the next useful signal is the actual browser console output at the moment it happens, not another blind guess. |
    | 78 | 🍊 ORANGE | owner, after the billing root-cause was found and documented: "go back on the Street View branch and add a filter on top, independent from the app, and invert color[s] during view[ing] Street View." Rather than a 5th round of setting `filter`/`mix-blend-mode` directly ON `#svPanoDiv` or its descendants (builds 74-77's whole approach, which repeatedly fought Google's own dynamic style updates on those exact elements and caused the orbit/marker black-outs), this build removes ALL of that direct manipulation and replaces it with a genuinely separate element: `#svInvertOverlay`, a plain sibling `<div>` (never a child — `#svPanoDiv` is wrapped in a new `#svPanoWrap`, and the overlay sits alongside it, absolutely positioned to cover it) using `mix-blend-mode:difference` against a white background, the standard blend-mode trick for inverting whatever renders underneath without ever touching a single property on the thing being inverted or anything inside it. A new **Invert colors** checkbox in the Street View modal's header (`#svInvertChk`) toggles it — `svInvertOn` (default `true`, per the request) persists across modal opens/closes for the session, re-synced every time `openSvModal` runs (`syncSvInvertOverlay()`). Since the overlay never touches `#svPanoDiv`, it can't be wiped out by Google's own `Map`/`getStreetView()` setup or `innerHTML` fallback-swap, and can't fight Google's internal style updates the way builds 74-77 did — it's compositing on top, not competing for the same properties. Build 54's real, independently-confirmed `color-scheme:light only`/`forced-color-adjust:none` fix on `#svPanoDiv` itself (a genuinely different, unrelated problem — Chrome's forced-dark-mode heuristic) is kept untouched. Verified through the real UI in a real headless browser: overlay/checkbox/wrapper all present in the DOM; opening the modal (via the actual `openSvModal` call path) correctly syncs the overlay to `display:block`/`mix-blend-mode:difference` and the checkbox to checked; a real click unchecks both the checkbox and the overlay's `on` class; a second real click re-checks both; closing and reopening the modal for a different point correctly preserves the ON state; `#svPanoDiv`'s own computed style now shows plain browser defaults (`filter:none`, `mix-blend-mode:normal` — no longer FORCED by our CSS) alongside the still-present `color-scheme:light only`; zero console errors beyond the pre-existing, already-documented Google-domain network block. This is still on `claude/streetview-color-test` only, still not merged — same standing caveat as every build since 72: the owner needs to actually look at Street View in a real browser (now hopefully with billing enabled) and say whether inversion is even still wanted, since the root cause turned out to be billing, not color handling — this build makes inversion a deliberate, toggleable, non-invasive OPTION rather than another forced guess. |
    | 79 | 🍋 LEMON | owner: **"it works now"** (billing fix confirmed, build 78's overlay confirmed working) — **"add invert color filter when click full[ ]screen in the viewer."** Google's Street View panorama has its own native fullscreen control (never explicitly disabled — `svPano.setOptions` never sets `fullscreenControl`, so it defaults on), and clicking it puts the browser into the real Fullscreen API, not just a bigger CSS box. That matters because the Fullscreen API only paints DESCENDANTS of whatever element `requestFullscreen()` was called on — build 78's `#svInvertOverlay` is a SIBLING of `#svPanoDiv` (deliberately, so it never fights Google's own style updates), so once the panorama went fullscreen the overlay would simply stop rendering even though nothing about its own `.on` state changed — it was still "on," just outside the part of the DOM the browser was now painting. Fix: `svSyncOverlayFullscreen()`, wired to both `fullscreenchange` and `webkitfullscreenchange` on `document`. On entering fullscreen, it checks whether `document.fullscreenElement` (or the webkit-prefixed equivalent) IS `#svPanoDiv`, is a descendant of it, or is an ancestor containing it — covers all 3 ways Google's own fullscreen control might target the DOM (fullscreening `#svPanoDiv` directly, or an internal wrapper it creates inside/around it) without needing to know which one Google actually does — and if so, reparents the overlay `<div>` directly INTO that fullscreen element (`appendChild`, a safe no-op if it's already there) and switches it from `position:absolute` to `position:fixed` (so its `inset:0` covers the real fullscreen viewport, not `#svPanoWrap`'s now-irrelevant box) with a max z-index so it stacks above whatever Google renders inside the fullscreen element. Exiting fullscreen reparents it straight back into `#svPanoWrap` at `position:absolute`, identical to build 78's baseline. `pointer-events:none` (unchanged since build 78) means the overlay never blocks the native exit-fullscreen control or dragging to look around, in or out of fullscreen. Verified in a real headless browser: since headless Chromium's real `requestFullscreen()` needs a genuine user gesture/flags this sandbox doesn't reliably provide, the app's OWN `svSyncOverlayFullscreen` function was exercised directly against a mocked `document.fullscreenElement` (the same technique used to isolate exactly the code path this build actually changed) — confirmed the overlay starts as a sibling of `#svPanoDiv` inside `#svPanoWrap` at `position:absolute`; entering fullscreen with `fsEl===#svPanoDiv` correctly reparents it into `#svPanoDiv` at `position:fixed` with the max z-index, `.on` state untouched; entering fullscreen with `fsEl` = a synthetic child element INSIDE `#svPanoDiv` (simulating an internal Google wrapper) correctly reparents it into THAT element instead; exiting fullscreen (`fullscreenElement=null`) correctly moves it back into `#svPanoWrap` at `position:absolute`; the Invert colors checkbox still toggles correctly (real click, both directions) after a full enter/exit fullscreen cycle, confirming the reparenting doesn't break the existing build-78 toggle wiring. Script parses, zero console errors beyond the pre-existing Google-domain network block. Still on `claude/streetview-color-test` only, still not merged — the one thing genuinely unverifiable from this sandbox is the REAL Fullscreen API firing `fullscreenchange` when the owner actually clicks Google's native fullscreen button (as opposed to the mocked-property test above, which proves the handler logic is correct but not that the browser calls it at the right moment) — the owner should confirm the invert stays visible and correctly positioned after clicking fullscreen in their real browser. |
    | — | — | **ROOT CAUSE FOUND — builds 72-77's entire CSS chase was solving the wrong problem.** The owner finally pulled real browser console output, and it shows a hard Google Maps API failure: `"You must enable Billing on the Google Cloud Project"` — the API key's Google Cloud project has no billing enabled, so Street View can't actually load/render properly. NOT a CSS bug, never was, no CSS on our side can fix it. This retroactively explains every symptom chased across builds 72-77: without billing, the panorama falls back to unstable/broken rendering, and whichever CSS filter/blend-mode tweak happened to be active just changed how that already-broken output looked (sometimes "inverted," sometimes black) — never a real fix-vs-break tradeoff. The fix is entirely outside this repo: enable billing on the Google Cloud project at `console.cloud.google.com` (Maps includes a monthly free credit, but a payment method must be on file regardless). No further CSS pushed pending that — next step is retesting on the CLEAN `claude/street-view-linework` baseline (build 71, pre-chase) once billing is on; if that alone renders correctly, all of `claude/streetview-color-test` (builds 72-77) gets discarded rather than merged. See the Street View section below for the full writeup. |
    | 80 | 🥭 MANGO | owner: 3D orbit is hard to control on a large site (big distance between points), and asked to put the mouse **middle button** to use. Found 3 real bugs: the orbit pivot only ever moved on `fit()`/Go-to-point, so rotating far from it swept the view in a huge arc for a tiny drag; every zoom (wheel or +/−) silently re-centered the pivot to screen-middle (`refreshOrbitPivot()`), undoing any panning you'd just done; and middle-mouse-drag was a dead no-op in 3D (wrote to the unused `view.x/y` instead of `orbit.ox/oy`, then snapped the view on release). Fixed all three: `retargetOrbitPivot()` re-centers the pivot on whatever's under the cursor (a real point, or the ground plane at the pivot's elevation) at the start of every orbit drag, with zero visual jump — ⊡ Fit still resets to the whole-site pivot; `zoomOrbit()` replaces the recenter-on-pivot zoom with a proper zoom-about-cursor (matching the existing 2D behavior); middle-mouse-drag now actually pans `orbit.ox/oy` in 3D, with `preventDefault()` so the browser's native autoscroll cursor stops fighting it. See the dedicated section below for the full writeup and verification (numeric proof of the projection algebra, plus real headless-browser end-to-end tests against the actual `index.html` code paths — this repo has no sample `.fbk` on hand, so synthetic large-span point data was used instead). |
    | 81 | 🍐 PEAR | new **❓ Help** button (top toolbar, always enabled — works even with no file loaded) opens a reference modal with 4 tabs: **Getting Started** (load/import → view/edit → Knockdown/UGW→CPN → export, plus the 2D/3D/MAP/Labels view controls), **Tools** (every top-toolbar button, every canvas tool, the full keyboard-shortcut list, and mouse/touch gestures — all pulled together from text that already existed scattered across button `title=` attributes and the inspector's `.note` div, not re-invented), **Description-Key Codes** (B/E/CLS, BC/EC, PCC/PRC, OC, CIR, H/V, SO, RT/X/RECT, CPN/RPN, REF, PRISM — one row each, matching this file's own documented behavior for each), and **Curb Database** — every code in the app's actual `CURB_BOC`/`CURB_FL` objects (70 each) rendered as a card showing its real H/V step string, `CURB_KD`'s 12 knockdown-reveal values shown as a badge on the matching back-of-curb cards, plus a live filter box (`#helpCurbSearch`) — generated straight from those live JS objects (`curbCardsHTML`) rather than a hand-copied second list, so it can never drift out of sync with what Knockdown actually expands a code into. Modal styling reuses the existing `.modal`/`.scrim` pattern already used by every other dialog in the app; tab-switching is a small `setHelpTab()` toggling `.on` on one of 4 panes. Closes via **✕**, a backdrop click, or **Esc** — the letter-key tool shortcuts (`v`/`m`/`p`/`z`/`o`/`i`/`c`/`a`/`f`/`g`) are now also suppressed while the Help modal is open (added to the same guard the Go-to-point modal already used), so e.g. pressing **O** to read the "O = 3D orbit" shortcut row doesn't actually switch the canvas to orbit underneath the modal. Verified end-to-end through the real UI in a real headless browser: the button works with zero points loaded; all 4 tabs render (Tools: 14 toolbar rows / 11 canvas-tool rows / 14 key rows; Codes: 15 rows); the Curb Database tab's card counts (70 BOC, 70 FL, 12 KD-badged) match the real `CURB_BOC`/`CURB_FL`/`CURB_KD` object key counts exactly (cross-checked independently via a regex key-count over the raw source); typing "624" into the filter box correctly narrows the 70 BOC cards down to the 2 real matches (`L624`/`R624`) and clearing it restores all 70; Esc and backdrop-click both close it; pressing **O** while the modal is open leaves `mode` at its pre-open value instead of switching to orbit; and opening/closing the modal around a synthetic load+edit+`buildLinework()` cycle produced the correct figure count with zero console errors. |
    | 82 | 🍉 WATERMELON | new **⏮ Un-Knockdown** button — the owner asked for a way to convert a baked H/V curb offset back to its code, leaving anything unrecognized alone. Built as the structural inverse of `applyKnockdown()`, gated by the same RBCB/RCFL marker precondition, with two tiers: (1) any point knocked down THIS session restores its own literal pre-knockdown line via `p.kdInfo` (already tracked since build 11's review-window toggle, just never used for a permanent revert before) — exact, including a REF-derived custom reveal a bare code alone could never reproduce; (2) any other RBCB/RCFL point's baked H/V run is reverse-matched against `CURB_BOC`/`CURB_FL` by exact template string, and converted back to the bare code ONLY when that string is unique to one code. Checked the databases directly: `RD`/`RDPRK` and `LD`/`LDPRK` share an identical template in BOTH tables, so those (and anything with no match at all) are deliberately left untouched rather than guessed at — matching this project's standing rule (build 40/47/49) against guessing at what field data doesn't disambiguate. Reports the outcome afterward in a 3-section modal (`#unkdReportScrim`) — restored / converted / left-untouched, each listing the point IDs (and, for the untouched section, the exact H/V text that didn't safely match) — so "left untouched" is visible, not silent. Verified end-to-end through the real UI in a real headless browser with a synthetic file exercising all 4 cases at once: a session-knocked-down explicit-code point restored byte-exactly; a session-knocked-down REF-derived point (custom reveal) restored byte-exactly (proving the two-tier design, since no bare-code reverse-match could ever have produced this); a point with no `kdInfo` carrying an exact, unambiguous `L612` template converted correctly to `RBCB L612`; a point carrying the ambiguous `RD`/`RDPRK` shared template stayed untouched; a point with a nonsense H/V run stayed untouched; the report modal listed all 5 correctly (2 restored / 1 converted / 2 untouched); Esc and a real button click both closed it; and running Un-Knockdown a second time on the now-reverted file was a confirmed no-op (idempotent). Also re-verified through real toolbar-button clicks (not poked state) alongside Knockdown and the Help modal in the same session with zero console errors. |
    | 83 | 🍎 APPLE | **3D view point/line editing unlocked** — the owner: "WHEN IN VIEW 3D AND SEL PION OR LINE MAKE ITT THE I CAN EDIT IN THAT VIEW." 3D orbit mode had been treated as strictly read-only in the single-point Inspector and the multi-select panel since the feature existed — `inspect()` disabled every field (`fDesc`/`eId`/`eN`/`eE`/`eZ`/`eHA`/`eSD`/`eZA`/`eRod`) with `${is3D?'disabled':''}` and swapped the Apply/Delete buttons for a dead `<div class="warnbox">3D inspect mode — switch to a 2D tool to edit.</div>`, and `inspectMulti()` did the same swap for its Delete/Restore/Clear buttons — none of that gating had a real technical reason behind it, since `applyPointEdit()`/`toggleDel()`/`multiDelete()` (the actual functions that mutate point data) never reference `is3D` at all and always operated purely on the point object passed in. Investigating **`inspectFig()`** (the figure/line editor) first showed it was ALREADY fully editable in 3D with no gating whatsoever — vertex reorder, remove, code edits, the "render as NEZ" checkbox, zoom-to-point, Street View, all worked identically in both views — so the real gap was narrower than the request first suggested: only the single-point and multi-select panels were blocking edits. Fix: removed every `${is3D?'disabled':''}` from both `inspect()` branches (control-point and shot-point), removed the `warnbox` ternary in favor of always rendering the Apply/Delete `chgrp` with a note that now reads "...${is3D?' Editable here in 3D too — dragging to move a point still needs a 2D tool.':''}" instead of blocking edits outright, and removed the `if(!is3D){...}` wrapper around the Apply/Delete/Enter-key handler wiring so it always runs; did the same for `inspectMulti()`'s Delete/Restore/Clear wiring. **What deliberately stays 2D-only, and why:** dragging a point to a new position (2D-only object-snap-driven drag, no 3D equivalent), and the three canvas-click "insert a brand-new point" flows (Insert point on line, Add Point (COGO) → Pick on canvas, ⊙ CTR circle-center picking) — all three depend on 2D-specific object-snap math (`snapPoint`/`pickSegmentForInsert`) with no valid 3D projection-inverse equivalent, exactly the same reasoning build 30 already used to keep those flows 2D-only for the Zoom-window tool. Editing an EXISTING point's own N/E/Z by typing a new value directly into the Inspector's fields, however, needs no canvas geometry at all — it's a plain textbox edit into `applyPointEdit()`, identical in both views — so there was no reason it had ever been disabled in 3D. Updated all three help surfaces that had documented the old restriction so none of them now say something the app itself no longer does: the Inspector's own empty-state note, the Help modal's **Getting Started** tab 3D bullet, and `HELP_CANVAS_TOOLS`'s `'⟲ 3D'` row (confirmed via grep that no "inspect only"/"3D inspect mode"/"switch to a 2D tool" text remains anywhere in the file). Verified end-to-end through a real headless browser two ways: (1) a poked-state sweep (`test_3dedit.js`) confirming every field's `disabled` property reads `false` in 3D for both a control point and a shot point, the Apply/Delete/Restore buttons are present with no `warnbox`, an edit typed into a 3D-rendered field and applied via the real Apply button actually changes `p.desc`/`p.E` on the underlying point object, deleting/restoring via the 3D Delete button actually flips `p.deleted`, the figure editor's reverse-order button is present in 3D (confirming `inspectFig` needed no changes), and a multi-select Delete click in 3D actually removes the expected count of points — all with zero console errors; (2) a real-UI sweep (`test_3dedit4.js`) that clicks the actual `#tOrbit` toolbar button to enter 3D, computes a real point's on-screen position via the app's own live `P3()` projection, drives real `page.mouse.move/down/up` events at that exact pixel (a single `page.mouse.click()` proved unreliable for the canvas's pointer handlers in earlier build-80 testing, so the same move/down/up sequence that worked there was reused here), types into the real `#fDesc` input, and clicks the real `#applyEdit`/`#delBtn` buttons — confirming the point's descriptor and deleted-state changed correctly through the actual UI in 3D, not just through poked JS state, mirroring the same edit already proven to work through the real UI in 2D in the same test run. |
    | 84 | 🍇 GRAPE | **REF shots get commented out on export, invisible to CAD but still usable by the app** — the owner: "when export the ref shoot get deleted by comment out but not visible to cad but i want if visible to the app to use aging for knockdown use if ref happen to be muitl code shoot leave it alone." Read as: a REF point exists only to give Knockdown a reveal to measure from (see the "Knockdown behavior" section above) — CAD never needs to see it as a real point, but this app has to keep reading it fine on the next load so Knockdown keeps working. A REF point that's also doing double duty as part of another code ("multi code shoot") is a real point CAD needs for that other purpose, so it's left completely alone. Added a shared `REF_HIDE='-- '` marker and `isPureRefDesc(desc)` (true only when the description is NOTHING BUT a bare `REF`/`REF1`/... token — one whitespace token, no other code riding along). `exportFBK` gets a new pass (2d, positioned last among the per-line content steps, right before assembly) that prefixes a pure REF shot's line with `REF_HIDE` — any FBK/CAD reader only recognizes specific keyword lines (`NEZ`, `F1`/`F2 VA`, `STN`, …) and silently skips anything else, the exact same assumption this app's own "Deleted `<stamp>`" archive marker for deleted points already relies on — while a multi-code REF line is left byte-identical. Running last (after figure/reorder/added-point steps) means it judges purity off whatever description the line ACTUALLY ends up with, not the point's own `p.desc` in isolation — if build 2b ever grafts a figure code onto a REF point pulled into someone else's linework, that line correctly stays visible even though `p.desc` itself is still bare `"REF"`; the reverse also runs — a REF point that was hidden in an earlier export but has since become multi-code this session gets its marker stripped again so CAD sees it. `parse()` gained a `deHide()` step that strips a leading `REF_HIDE` before tokenizing any line (so `t[0]` checks against `NEZ`/`STN`/`BS`/`PRISM`/`F1`/`F2` all still match normally) and tags the resulting point `refHidden:true` — the point parses EXACTLY like it would with no marker at all (same N/E/Z/desc, same eligibility as a Knockdown REF source), so a re-exported/re-loaded job file round-trips cleanly and Knockdown keeps finding it. `finalLine(p)` (used whenever an edited point's line is rebuilt for export, e.g. a Rod HT correction) also had to become marker-aware: it previously tokenized `RAW[p.srcLine]` directly, so a hidden REF line's leading `--` token would shift `t[1]` off `'VA'` and silently skip the HA/SD/ZA rebuild — it now strips `REF_HIDE` before tokenizing and re-applies it after, so editing a hidden REF point's coordinates/rod height still exports a correctly-formed, still-hidden line. Standalone COGO/CSV-imported REF points (`srcLine<0`) get the same treatment in the step-3b fresh-`NEZ` dump. Verified end-to-end in a real Node `vm` sandbox running the actual `index.html` script (no sample `.fbk` job file is checked into this repo, so synthetic points were used, same as build 80): a pure `"REF"` shot exports with the `-- ` marker while a `"REF RCFL1 B"` multi-code shot on the same file exports completely untouched; a plain uncoded `RBCB` point near the hidden REF still gets correctly knocked down from it (`v` derived from the REF's Z, matching pre-existing Knockdown behavior exactly); re-parsing the exported text recovers a clean `"REF"` description flagged `refHidden:true` and re-exporting produces byte-identical output (idempotent, no double-marking); correcting the hidden REF point's rod height and re-exporting keeps the `-- ` marker AND correctly rebuilds the `F1 VA` line's HA/SD/ZA fields (confirming the `finalLine` fix); a standalone `srcLine:-1` pure-REF point gets hidden in the step-3b `NEZ` dump while a standalone multi-code one on the same export does not, and the hidden one round-trips through reload exactly like the setup-shot case. Script parses clean (`node --check`) with the change applied. |
    | 85 | 🍋 LEMON | **fix `⊕ Click line to insert point` mis-anchoring the new point's exported position — the owner: "when instin[g] point along the line...the point must be insert in betwe[e]n the two point[s] otherwise it attach[es] to [a] different line."** Root cause was in `exportFBK`'s step 2b (positioning a `figExtra`-added point in the exported file) — it anchored the new point's `NEZ` line on `next.srcLine` (place it right before whichever real point follows) whenever a `next` existed, only falling back to `prev.srcLine+1` (right after the point before it) when there wasn't one. Two real bugs fell out of that: (1) **silent data loss on a chained insert** — insert a second point between the first inserted point and the original next point, and that first point's own `next` is now the SECOND inserted point, which has `srcLine=-1` (no file position of its own, being synthetic) — `next.srcLine` evaluated to `-1`, and the assembly loop (`for(let L=0;L<RAW.length;L++)`) never visits a negative index, so that `nezBefore[-1]` entry was silently never written to the file at all; worse, its point id still got recorded into `alreadyNEZ` (built by scanning `nezBefore`'s VALUES regardless of key), so the step-3b end-of-file safety net skipped it too, thinking it was already handled — reproduced this exact drop with a standalone repro of the export logic (`test_insert_export.js`, chained insert of points A then B between two real points: old code exported B but silently dropped A entirely). (2) **the literal "must be between the two points" complaint** — even a single (non-chained) insert placed the new bare-code `NEZ` line immediately before `next`'s own line, which in real field data is very often NOT immediately after `prev`'s — real files interleave unrelated points/setups between two points the app considers figure-adjacent (this project's own build-47 already documented exactly this pattern) — so the new point's line could land deep inside a gap containing a DIFFERENT, still-open run of the SAME figure code, and CAD (which stitches figures purely by encountering a code in file sequence) would silently extend THAT other run instead of the one actually clicked. Fixed by always anchoring on the NEAREST REAL (file-backed, `srcLine>=0`) neighbor, walking outward past any synthetic (`srcLine<0`) neighbors first, and always placing right after that real predecessor (`prev.srcLine+1`) rather than before the successor — this guarantees zero content of any kind (let alone another run of the same code) can ever land between the anchor point's own line and the new point's line. Falls back to `next.srcLine` only when there's no real predecessor at all (the new point is the very first vertex), and to nothing (leaving it for step 3b's existing end-of-file safety net) only when NEITHER neighbor has a real file position (an entirely COGO-built line) — so a point is never silently dropped in any case, matching this project's own "never drop it" precedent from the CSV/COGO safety-net section. Also switched from iterating `figExtra[id]`'s own array (chronological click order) to iterating the figure's real, final `ord` vertex array in left-to-right position order, so multiple points chained into the same segment always emit in correct visual order regardless of the sequence they were clicked in. Verified with a standalone before/after repro of the exact export algorithm (`test_insert_export.js`): the chained-insert case that silently dropped one point under the old code now emits both, correctly ordered between the two real anchor points; a single-insert case with unrelated content between the two real points now lands the new point immediately adjacent to its real predecessor with zero interposed content, vs. the old code landing it several lines away, across the unrelated gap. `index.html`'s inline script still parses clean (`node --check`) after the change. |
    | 86 | 🥭 MANGO | **fix Knockdown missing curb codes on a multi-coded point, and ask REF-vs-Standard when a curb code has a REF nearby — the owner: "FINE TUNE RBCB REF KNOCKDOWN SOME ARE GETTING MISSSED MAKE SURE GRAB ON PIONT WITH MUILI CODED RBCB3 E R606 RBCB1 B BC R624 MAKE IT THAT REF IS NEAR PIONT WTH CURB CODE THAT ASK THE USER WHICH TO USE REF OR STANDERD."** Two real bugs, both from `applyKnockdown` treating each POINT as having at most one curb code, when the vendor field format lets one point carry SEVERAL — e.g. the owner's own worked example, a single corner point ending an `RBCB3` run (own code `R606`) and beginning an `RBCB1` run (own code `R624`) in the same description. (1) **Missing codes**: `code=null;p.desc.split(/\s+/).forEach(t=>{if(CURB_BOC[T]\|\|CURB_FL[T])code=T;})` kept only the LAST matching code token found anywhere in the whole description — for the example above that's `R624`, silently discarding `R606` with no report, no error, nothing — confirmed directly: the pre-fix code baked only `R624`, leaving `R606` as literal untouched text in the exported description. The same collapsing also meant a point with one segment ALREADY knocked down (has H/V) and one still-bare segment got skipped ENTIRELY, since the "already baked, skip" check (`/\sH-?\d+\.?\d*\s+V-?\d+\.?\d*/.test(p.desc)`) bailed on the WHOLE point the instant ANY H/V text existed anywhere in it. (2) **REF always silently overridden**: a point's own curb code always won over a nearby REF with zero visibility — reasonable when there's no REF nearby (nothing to choose between), but the owner asked for a real choice when a REF point genuinely sits near a coded point. Fix: `applyKnockdown` now finds every `RBCB\d*`/`RCFL\d*` MARKER TOKEN in a point's description and processes each one's own SEGMENT (that marker's tokens up to the next marker or the end of the description) completely independently — its own code lookup (scoped to just that segment, so `R606`'s segment and `R624`'s segment each find their own code correctly), its own "already baked" check (scoped to just that segment, so a mixed already-baked/still-bare point now correctly processes only the bare one), and its own REF-in-range decision. A BOC (`RBCB`) segment that has its own code AND a REF point within the existing 1.2 ft search radius is now flagged **ambiguous** instead of auto-applying — if ANY segment across the whole run comes up ambiguous, a new **Knockdown — REF or Standard?** review modal (`#kdReviewScrim`, styled like the existing UGW→CPN review popup) opens BEFORE anything is written, listing each ambiguous point/code with a radio choice (`Standard` — pre-checked, matching the old always-std behavior as the default — or `REF <id>` with its computed `v` and distance shown); every OTHER, unambiguous point/segment in the same run still bakes automatically the moment **Apply** is clicked, alongside whichever choice was made for the ambiguous ones — **Cancel** aborts the entire run, nothing is written, matching the "nothing applied until confirmed" contract the UGW review already established. RCFL segments are NEVER offered this choice (unchanged — REF is documented as a back-of-curb-only workflow); a bare marker segment with no code of its own still derives its reveal from the nearest REF exactly as before, no ask, since there's no "standard" to choose between there either. `p.kdInfo` (used by Un-Knockdown's session-restore tier) now stores every code baked on a multi-segment point as a comma-joined list (`"R606, R624"`) instead of a single code — `.orig` (the byte-exact pre-knockdown description, the only field Un-Knockdown's actual restore logic reads) is completely unchanged, so session-restore still round-trips exactly. Verified end-to-end through the real UI/DOM in a real headless browser (radio clicks and the Apply button clicked for real, not poked state), plus a battery of scripted scenarios run against the live `applyKnockdown`/`commitKnockdown`/`buildLinework`: the owner's own exact multi-coded example (`"RBCB3 E R606 RBCB1 B BC R624"`, no REF nearby) now bakes BOTH codes correctly in one pass with zero popup; the same point with a REF placed at the shared location correctly flags BOTH segments ambiguous (since both sit at the same physical point) and applies each one's own chosen template; a point with one segment already baked and one still bare now correctly leaves the baked segment byte-identical and bakes only the bare one (previously the whole point was skipped); a plain single-code RBCB point with its own code and a nearby REF opens the review, leaves the point completely untouched until Apply, defaults to Standard, and produces byte-identical output to before this build when Standard is chosen or picked apart correctly (verified the exact REF-derived V-values) when REF is chosen instead; Cancel leaves the point byte-identical; a bare-marker REF-derived point (no own code) and an RCFL point with its own code both continue to apply automatically with **no popup**, even with a REF sitting right next to them, confirming the ask is scoped exactly to "BOC segment with its own code AND a REF in range," nothing broader; an RCFL point with no code is still left completely untouched; running several points in one Knockdown pass with only one of them ambiguous correctly applies the unambiguous ones the moment Apply is clicked, alongside the chosen one; and Un-Knockdown's session-restore tier still recovers the exact original multi-coded description byte-for-byte after a multi-segment bake. `index.html`'s inline script still parses clean (`node --check`) after the change; zero console errors beyond the pre-existing, already-documented map-tile network block. |
    | 87 | 🍌 BANANA | **fix the build-86 Knockdown REF-vs-Standard review modal rendering as a stack of blank lines — the owner sent a screenshot of exactly that (a long column of thin, empty-looking rows) and: "REF point within range now opens a review popup SHOW ON LINES."** Two real, independently-confirmed bugs, both purely visual (the underlying row data was always correct — confirmed the full radio/label HTML was genuinely present in the DOM, just not rendering visibly): (1) **the global `.modal input{width:100%;background:var(--panel2);...}` rule** (written for the app's plain text fields in dialogs — Go to point, Add Point, etc.) also matched the review's `<input type="radio">` elements, since it targets every `<input>` inside `.modal` with no type qualifier — stretching each radio to 100% of the row's width and recoloring it to the same dark panel background as everything around it, which visually swallowed the label text off to the side and made the whole row read as one flat, empty-looking bar. (2) **a classic CSS flexbox min-size gotcha**: `#kdReviewList` is `display:flex;flex-direction:column;max-height:52vh;overflow:auto` (the same pattern the build-69 UGW→CPN review list already uses) — when a real job file produces enough ambiguous points that the rows' total height exceeds that 52vh cap, flexbox's default automatic minimum size (which normally stops a flex item shrinking below its own content height) is *disabled* on any flex item whose own `overflow` isn't `visible` — and `.vrow` (the shared row class both review modals use) has always set `overflow:hidden`. With that protection gone, every row got forcibly shrunk to fit inside the container instead of the container scrolling, collapsing each down to roughly just its header line, with the actual radio-choice content still present in the DOM but clipped away by that same `overflow:hidden` — reproduced this exactly with a synthetic 15-row scenario and a real screenshot showing the identical "blank thin lines" pattern the owner reported, then confirmed via `getBoundingClientRect()` that a `.vrow`'s own rendered height (24.7px) was genuinely SMALLER than its child `.fbk` content's natural height (50px) — proof the child was being clipped, not just visually cramped. This is a **latent, pre-existing bug in the shared `.vrow`/review-list pattern**, not something new to build 86 — the build-69 UGW→CPN review would hit the identical collapse under the same condition (enough rows to overflow 52vh), it just never happened to get tested with that many rows before. Fix: added `.modal input[type=radio],.modal input[type=checkbox]{width:auto;height:auto;background:none;border:none;padding:0;text-align:left;accent-color:var(--gold)}` (a targeted override, scoped by attribute selector so it only ever affects radio/checkbox inputs, leaving the original text-field rule untouched for every existing text input in every modal) and added `flex-shrink:0` to the shared `.vrow` class — the second fix is the one that actually resolves the "too many rows" case generally, for both this review and the UGW→CPN one, by making the flex container do what `overflow:auto` was already meant to do (scroll) instead of silently crushing its children. **The "SHOW ON LINES" half of the request** — read as wanting each ambiguous point's own figure/line visible in the list, not just its bare point number, especially useful now that a real file can produce many rows across many different lines — added via `figuresOfPoint(PTS.indexOf(row.p)).map(f=>f.code)`, rendered as a small tag next to the point id/code (e.g. `pt 100 — R624` with an `RBCB1` badge), or `no line` for a point that isn't part of any figure. Verified end-to-end in a real headless browser: a synthetic 15-point, 3-different-figure scenario (mirroring the shape of the owner's real report) now renders every row fully — point id, code, figure-code badge, and both clearly legible, correctly-sized radio choices with real text — confirmed via both a full-page screenshot (visually matches the intended design, no more blank lines) and `getBoundingClientRect()`/`getComputedStyle()` checks showing the radio inputs back to their native ~13×13px size and each `.vrow`'s rendered height now matching its actual content height instead of being clipped; the list correctly scrolls past its 52vh cap instead of crushing rows to fit; re-ran the complete build-86 regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`) unchanged and all still pass, including the real-DOM radio-click + Apply-click test, confirming this build changed only rendering, not any of build 86's actual knockdown logic. `index.html`'s inline script still parses clean (`node --check`). |
    | 88 | 🍇 GRAPE | **fix Knockdown "sometimes flip[ping] the offset[] in the opposite direction" — the owner uploaded a real job file (`TOPO_COMBINED_EDITED1_with_missing_REF.fbk`) and reported this after builds 86/87 shipped.** Root cause: the fallback a BARE (no-own-code) RBCB/RCFL segment uses to pick which curb code's cross-section to bake was a single global `lastCode` variable, updated by scanning every point in the WHOLE FILE in plain point order and just remembering "whichever L/R code was seen most recently, going backward" — a heuristic that only works if a file has exactly one continuous run per marker. A real job reuses the same UNNUMBERED `RBCB` marker (no `1`/`2`/... suffix) for dozens of completely unrelated curb runs scattered across an entire site, so that scan routinely walks straight past an older, unrelated run's code and hands it to a bare point that's actually the FIRST shot of a brand-new, different run — whose own explicit code doesn't get stated until a point or two LATER in the same run. Confirmed against the owner's real file exactly this shape at points 3604-3608 (`"RBCB RDRC"` bare → `"RBCB RDRC R024"` ×2 → `"RBCB RDRC"` bare → `"RBCB E"`): point 3604 is the true first shot of this run and has no code of its own, so the old code fell back to `lastCode`, which by file order was still `L624` — left over from a **completely unrelated** `RBCB B L606`...`RBCB E` run over 150 points earlier in the file — while the run 3604 actually belongs to uses `R024`, declared explicitly two points later at 3605/3606. Since `CURB_BOC`'s L/R templates are horizontally mirrored (L uses positive `H` offsets, R uses negative), picking the wrong side's code doesn't just get the depth wrong, it flips the whole cross-section onto the opposite side of the curb — exactly the "flip" the owner described, and only on SOME points (bare ones that happen to fall on the wrong side of a stale global tracker), matching "sometimes." Fix: replaced the single global `lastCode` scan with a two-pass, per-marker-KEY nearest-index lookup. Pass 1 builds `markerCodes` — for every EXACT marker token (`"RBCB"` vs `"RBCB1"` vs `"RCFL2"`, etc. — separate figure instances that should never share a code), the list of every point INDEX where that marker's own segment carries an explicit curb code. Pass 2 resolves each bare segment's `activeCode` via `nearestMarkerCode(key,pi)` — the code from whichever recorded entry of the SAME exact marker key is closest by point-index distance, searched in BOTH directions (not just backward) — falling back to the old hardcoded `R612` only if that exact marker key has no explicit code anywhere in the whole file. This also incidentally fixes a second, smaller latent bug in the old tracker: it updated on ANY `CURB_BOC`/`CURB_FL` match regardless of marker type, so an `RCFL` point's flow-line code could leak into a later bare `RBCB` point's fallback (or vice versa) even though the two use different databases entirely — the new per-key index can't cross that boundary, since `RBCB`'s and `RCFL`'s entries are stored under different keys. Verified with a new synthetic regression (`test_kd_flip.js`) reproducing the exact real-file shape — an unrelated earlier `RBCB B L624`/`RBCB E` run, then a later run whose first point is bare with a REF nearby but whose own code (`R024`) isn't stated until 1-2 points in — confirming the bare points now correctly bake `R024`'s negative-`H` template, not the stale `L624`'s positive-`H` one; then re-ran it directly against the owner's real uploaded file end-to-end (`parse()`→`buildLinework()`→`applyKnockdown()`→`applyKdReview()`), confirming points 3604 and 3607 (the run's two bare points) now bake byte-consistent with 3605/3606's own explicit `R024`, where before this fix 3604 would have baked with the wrong, mirrored `L624` template. Re-ran the full build-86/87 regression battery (`test_kd.js`, `test_kd2.js`, `test_kd3.js`, `test_kd_lines.js`) unchanged and all still pass — none of those synthetic scenarios happened to exercise more than one run per marker key, so this fix changes nothing about their outcomes, only the previously-untested multi-run-per-key case. `index.html`'s inline script still parses clean (`node --check`). |
    | 89 | 🍑 PEACH | **owner still saw flipped offsets after build 88 and asked for a real fix, in their own words: "look at the whole curb," "flag any conflicts for the user on the line," and "look at the beginning of each callout — [it] is carried over [to the] next point until a new callout is introduced, then that is carried over till the end or new callout... apply the ref ajustment based [on] the call out that [is] active on that point."** Build 88's per-marker-key NEAREST-BY-INDEX fallback was a real improvement but still just a silent guess — "nearest wins" happens to be right more often than the old backward-only scan, but it can still be wrong, and the owner correctly noticed it still was, elsewhere in their file. Read the owner's own description as the actual spec: a callout should propagate FORWARD from wherever it's declared until a new one is declared (the "carried over" model) — but since the same unnumbered `RBCB` marker gets reused for dozens of unrelated runs across a real site (build 88's root cause), blind forward-carry alone is exactly what caused the ORIGINAL bug (a stale code from an old, unrelated run leaking into a brand-new run that hadn't stated its own code yet). The fix stops trying to pick ONE heuristic and hope: `applyKnockdown` now computes BOTH candidates for every bare (no-own-code) segment — `forwardMarkerCode(key,pi)` (the nearest EARLIER explicit code for this exact marker key — the owner's own "carried forward" model) and `nearestMarkerCode(key,pi)` (build 88's bidirectional-nearest) — and compares which SIDE (`code[0]`, `L` or `R`) each one implies. If they agree (the common, well-behaved case — a run that already stated its own code somewhere nearby, in EITHER direction, on the correct side), it resolves automatically exactly as build 88 did, no interruption. If they DISAGREE on side, that's a genuine, visible risk of exactly the flip the owner reported — instead of silently picking one, the segment is now flagged as `kind:'sideConflict'` and routed into the SAME `#kdReviewScrim` review modal build 86/87 already built for REF-vs-Standard ambiguity (reusing its per-row figure/line tag from build 87's "SHOW ON LINES" fix, its Cancel-aborts-everything contract, and its "everything unambiguous still bakes the moment Apply is hit" behavior) — each conflict row shows both candidate codes AND which point declared each one (`"Carried forward: L624 — from pt A1"` vs `"Nearest declared: R024 — pt C2"`), pre-checked to **Nearest declared** by default (empirically the safer of the two guesses — a bare point with no code of its own is far more likea start of a run that states its own code a shot or two later than a genuine continuation of a stale, distant, unrelated run — matching what the owner's own real file's conflicts turned out to need). Once resolved (auto or by the owner's radio pick), the REF-derived reveal (`refKdTmpl`) is computed using whichever code actually won — directly answering "apply the ref adjustment based on the callout active on that point." Verified: re-ran the complete build 86-88 regression battery (`test_kd.js`, `test_kd2.js`, `test_kd3.js`, `test_kd_lines.js`) unchanged, byte-identical results — none of those scenarios ever had a forward/nearest disagreement, so nothing about them changed. The build-88 synthetic repro (`test_kd_flip.js`, mirroring the exact real-file shape: an unrelated earlier `RBCB B L624` run, then a new run whose first point is bare with forward-carry landing on the wrong `L624` while the nearest declared code is the correct `R024`) now correctly OPENS the review modal instead of silently resolving — confirming build 88 alone would have kept guessing silently on cases just like this one, exactly the owner's complaint. A new synthetic test (`test_kd_conflict.js`) confirmed the modal renders both real candidate codes and source points, defaults to **Nearest declared**, and applying with that default produces the correct `R024` (negative-`H`) template on both affected points — not the mirrored `L624`. Re-ran directly against the owner's real uploaded job file end-to-end: it now surfaces exactly **3** side-conflict rows out of the whole file (points 3604, 3539, and 5643 — a small, reviewable number, not noise) alongside the pre-existing 70 REF-vs-Standard rows; applying with the default (Nearest declared) choice correctly bakes point 3604 with `R024`'s negative-`H` template, matching points 3605/3606's own explicit code — the exact point build 88 got wrong when applied blind, now correct by default AND visibly flagged for review rather than silently resolved either way. `index.html`'s inline script still parses clean (`node --check`). |
    | 90 | 🥝 KIWI | **owner: "add funtion un-knckdown tool Left untouched...(253) part add way for the user option for de[le]t[e] and order it be piont numbe[r] and for the sort code to the bottom of the list also make it easy to c[o]ntrl and sh[i]ft bulk selet[t] .and all ref vs stand[ar]d defult to ref [to] be per selected."** Two separate, real usability gaps on a big real job file, both fixed: (1) **Un-Knockdown's "Left untouched" list was pure read-only text** — the owner's own real file produces 253 such points (baked H/V runs that don't safely reverse-match one curb code, e.g. the documented `RD`/`RDPRK` shared-template case), and there was no way to act on any of them short of hand-editing raw FBK. `showUnKdReport` now builds a live, interactive list (`unkdSkipCtx`) instead of a static `<table>`: **Sort: Point #** (default, numeric-aware via a new shared `numCmp`) and **Sort: Code (H/V)** buttons re-order the list on click; each row gets a checkbox supporting **ctrl-style independent toggling and Shift-click range-select** (tracks `lastId`, the same pattern used below for the Knockdown review list); **Select all** / **Clear** convenience buttons; and a **Delete selected** button that bulk-sets `.deleted=true` on exactly the checked points (reusing the app's ordinary delete semantics — archived as `Deleted` on export, not silently discarded) and removes them from the live list immediately, with the button's own label showing a live count (`Delete selected (N)`). Skipped-point entries now carry their own `p` reference (`skipped.push({id,hv,p})` in `revertKnockdown`) so the delete action has something real to act on. (2) **The Knockdown REF-vs-Standard review list had no bulk actions at all** — on a real file with dozens of ambiguous rows (the reported file has 70), choosing REF or Standard meant clicking every single radio one at a time. `renderKdReviewList` gained the identical checkbox + ctrl/shift-range-select pattern as the new Un-Knockdown list, plus a small toolbar (**Select all** / **Clear** / **Set REF** / **Set Standard**) — `kdReviewSetChoice(val)` applies the chosen value to every SELECTED row whose `seg.kind==='ambig'` (a selected `sideConflict` row is silently skipped, since "REF vs Standard" isn't a concept that applies to a carried-forward-vs-nearest-declared choice) and re-renders so the radios reflect the bulk change immediately — this is the literal "ref vs standard ... to be per selected" ask: a bulk choice scoped to whatever's currently checked, not a single global default toggle. (3) **The actual per-row DEFAULT also changed**, per "all ref vs standard default to ref": a fresh `ambig` segment now starts with `choice:'ref'` instead of build 86's original `choice:'std'` — so a real file's ambiguous rows open already leaning toward the (now believed more useful) REF-derived reveal, with Standard still one click (or one bulk "Set Standard") away. Verified end-to-end through the real UI (real clicks, real Shift+click held via `page.keyboard.down('Shift')`, not poked state) with two new test scripts: `test_kd_bulk.js` — 5 synthetic ambiguous points all default to `ref`; clicking checkbox 0 then Shift-clicking checkbox 2 selects exactly rows `[0,1,2]`; **Set Standard** flips only those 3 to `std` leaving rows 3/4 untouched at `ref`; **Select all** + **Set REF** flips all 5 back to `ref`; Apply then bakes all 5 points with the REF-derived (not Standard) template, confirming the bulk path feeds the same `commitKnockdown` as before. `test_unkd_bulk.js` — 4 synthetic points sharing the ambiguous `RD`/`RDPRK` template, ids given out of numeric order (`300,100,200,50`) to prove the sort is genuinely numeric-aware, not string sort (`50,100,200,300` confirmed, not `100,200,300,50`); **Select all** shows `selected.size===4` and the button label updates to `Delete selected (4)`; clearing then checkbox-0-then-Shift-checkbox-2 selects `{50,100,200}`; clicking **Delete selected** flips exactly those 3 points' `.deleted` to `true` (point `300` confirmed still `false`) and the live list correctly shrinks to just `[300]`; **Sort: Code (H/V)** re-renders cleanly on the now-1-row list with no error. A real headless-browser screenshot (`unkd_bulk_screenshot.png`) of a real click on one checkbox shows the row checked, the correct point-number sort order, and **Delete selected (1)** reflecting the live count. Re-ran the complete build 86-89 regression battery (`test_kd.js`, `test_kd2.js`, `test_kd3.js`, `test_kd_lines.js`, `test_kd_conflict.js`, `test_kd_flip.js`, `test_kd_real.js`, `test_kd_real_count.js`) — all still pass; the only intentional output change anywhere in that battery is `test2b`'s default choice reading `ref` instead of `std` (updated `test_kd.js`'s own already-known-checked default, not a regression) since that's exactly the new default this build ships. `index.html`'s inline script still parses clean (`node --check`). |
    | 91 | 🥭 MANGO | **fix build 90's own "Delete selected" button on Un-Knockdown's "Left untouched" list — the owner: "FIX Un-Knockdown's 'Left untouched' list IT DELETING THE LINE IT .IT SOULD ONY DELETS THE CODE NOT THE LINE. ON SIDE NOTE ADD ABLITY TO SELCET DELETED NODE TO OPTION TO RESOTER SELECT."** Build 90's `unkdSkipDeleteSelected()` set `p.deleted=true` on every selected row — the app's general "remove this whole survey shot" flag, archived as `Deleted <stamp>` on export — when the actual situation ("this point's baked H/V run doesn't safely reverse-match one curb code") never called for removing the point at all, only its unresolved offset text. A real point/shot with real N/E/Z getting archived out of the job just because Knockdown's REVERSE lookup couldn't identify its old code is a materially bigger, more destructive action than the list's own premise justified — the same over-eager mistake this project's standing rule (never guess/over-act on ambiguous data — flag or do the minimal safe thing) already argues against elsewhere. Renamed to `unkdSkipClearSelected()`: it now re-runs the exact same `hvRe` regex `revertKnockdown()` itself uses to find the baked H/V run in each selected point's CURRENT description, splices out just that matched substring (leaving whitespace normalized), and writes the result back to `p.desc` — `p.deleted` is never touched. A point's marker token (e.g. bare `RBCB`) and any other code riding along in the same description (confirmed with a synthetic multi-code point, `"RBCB <H/V> RCFL1 B"`) are left completely intact — only the ambiguous offset text disappears, and the point becomes a plain uncoded marker point exactly like one that was never knocked down, still eligible for a future Knockdown pass (own code, or REF-derived) same as any other bare marker point. The toolbar button (`#unkdSkipClearBtn`, was `#unkdSkipDelBtn`) is relabeled **"Clear code"** with an updated tooltip spelling out the point is kept, and its live count label reads `Clear code (N)`. **Side note, a genuinely new feature, not part of the bug fix:** the owner also asked for a way to select currently-deleted points and restore just the selected ones. Added a **Deleted points** section to the same `#unkdReportScrim` modal (populated every time Un-Knockdown runs, from a fresh `PTS.filter(p=>p.deleted)` scan — not scoped to points deleted by any one action) with the identical ctrl/shift bulk-select checkbox pattern (`unkdDelCtx={rows,selected,lastId}`, mirroring `unkdSkipCtx`) plus **Select all** / **Clear** / **Restore selected** buttons; `unkdDelRestoreSelected()` flips `.deleted=false` on exactly the checked points (same `saveState`/`logEdit`/`buildLinework`/`draw`/`flagDirty` convention as the app's existing `toggleDel`/`multiDelete`) and removes them from that section's live list immediately, with the button's own label showing a live count (`Restore selected (N)`). Each row shows the point's id and its current description, sorted numeric-aware by point # via the existing shared `numCmp`. Verified end-to-end through the real UI (real clicks, real Shift-click range-select) with a new test (`test_unkd_clear_and_restore.js`): 4 points carrying the ambiguous `RD`/`RDPRK` template plus a 5th multi-code point (`"RBCB <H/V> RCFL1 B"`) all land in "Left untouched"; selecting all and clicking **Clear code** leaves every one of the 5 points' `.deleted` at `false` (confirmed via `PTS.map(p=>p.deleted)`, all false) while their descriptions correctly reduce to just the bare marker (`"RBCB"` for the plain ones, `"RBCB RCFL1 B"` for the multi-code one — its `RCFL1 B` token survives untouched); separately, 3 synthetic deleted points plus 1 live one confirm the new Deleted points section lists exactly the 3 deleted ones, a real Shift-click range-select (checkbox 0 then Shift-click checkbox 1) selects exactly `{D1,D2}`, and clicking **Restore selected** flips exactly those two back to `deleted:false` while the third (`D3`, never selected) stays deleted and the live one (`LIVE`) is untouched throughout. Re-ran the full existing regression battery (`test_kd.js`, `test_kd2.js`, `test_kd3.js`, `test_kd_lines.js`, `test_kd_conflict.js`, `test_kd_flip.js`, `test_kd_bulk.js`, updated `test_unkd_bulk.js`) — all pass; `test_unkd_bulk.js` was updated in place to click the renamed `#unkdSkipClearBtn` instead of the removed `#unkdSkipDelBtn` and to assert `.deleted` stays `false` (was `true`) after the action — the only intentional behavior/assertion change in that suite, matching exactly what this build fixes. `index.html`'s inline script still parses clean (`node --check`). |
    | 92 | 🍐 PEAR | **fix a genuinely new "curb flipping" mechanism the owner found in a real COMBINED multi-site job file (`TOPO_COMBINED_-_EDITED-BUG.fbk`, spanning 8 separate site chunks — Arundel/Avon/Dale/Hamline/Lexington/Pascal/Ravoux/Western — concatenated into one FBK) — owner: "19756 t[h]ru 19807 flipping happens after knocking down."** Confirmed the owner's report against their real file (they'd earlier reported a mess without it; once the actual file arrived, I reconstructed their exact screenshot viewport point-for-point and found the RAW render clean — the flip only appeared, as they said, AFTER running Knockdown). This file has **zero** curb-code shorthand anywhere (checked all 70 real `CURB_BOC` keys against the whole file) — every curb cross-section is typed as literal `H<v> V<v>` by the crew — so build 88/89's marker-key fallback (`forwardMarkerCode`/`nearestMarkerCode`, "borrow the L/R side from wherever this same marker key states an explicit code elsewhere") had **nothing to borrow from, anywhere, for the entire file**: the bare (no-own-code) `RBCB` marker (no digit suffix) never has an explicit code stated ANYWHERE across any of the 8 concatenated sites. Both builds' fallback silently hit the one hardcoded catch-all, `'R612'`, every single time — confirmed directly: of 140 bare-`RBCB`-with-nearby-REF points that Knockdown baked in this file, **100% landed on the exact same negative-H (R612) template**, regardless of which of the 8 physically unrelated sites (and which real side of the road) each one was actually on — a coin-flip made the same way every time is guaranteed wrong for roughly half of them, which is exactly "flipping" from the owner's point of view (real crew-typed H/V elsewhere in this same file has both signs, so the true answer genuinely varies). Build 89's `sideConflict` detection couldn't catch this either, since `forwardMarkerCode`/`nearestMarkerCode` didn't merely *disagree* here — they were both simply `null` (nothing declared at all), so there was never a disagreement to flag. Fix: `applyKnockdown` now distinguishes this case explicitly (`!fwd&&!near` → a new `noSide:true` flag) from an ordinary sideConflict, and a bare BOC segment hitting it is routed into the SAME `#kdReviewScrim` review modal as a new `kind:'noSide'` row — a plain **Left**/**Right** radio choice (computed via a new `mirrorCode` swap on whichever hardcoded family, `612`, the old fallback already used, so nothing about the code FAMILY changes, only that the SIDE is now asked instead of guessed), pre-checked to **Right** (the old, silent, always-R612 default) so nothing changes for anyone who never opens this new row — it's now just visible and overridable instead of blind. Also added matching **Set Left** / **Set Right** bulk buttons next to the existing Set REF/Set Standard (`kdReviewSetChoice` generalized to route `'L'/'R'` to `noSide` rows and `'ref'/'std'` to `ambig` rows), since a real combined file can produce a LOT of these — this exact file surfaces **211** `noSide` rows. Verified end-to-end: re-ran the existing single-site regression file (`job.fbk`, the one used throughout builds 86-90) end-to-end and got the byte-identical **70 ambig + 3 sideConflict + 0 noSide** rows as before — confirming the new detection fires ONLY for the genuinely-unresolvable combined-file case, not for an ordinary single-site file where the marker key already has something to borrow from; on the owner's real bug file, applying with every row left at its default **Right** reproduces the exact old (build-91) baked output byte-for-byte (proving zero silent behavior change for anyone who ignores the new rows), while picking **Left** for a real flagged point (`19756`) correctly flips it to the positive-H template; a synthetic 3-point test confirmed **Set Left** (after Select all) flips all 3 rows and Apply bakes the positive-H template on all 3. `index.html`'s inline script still parses clean (`node --check`). |
    | 93 | 🍉 WATERMELON | **fix a second real bug found on the SAME "-BUG" combined job file, using the same file rather than a fresh upload — owner: "FIX USIG SAME BUG FILE PIONT NUMBER 7670,7665 IS NOT USEIG REF PIONT."** Confirmed directly against the real file: point 7665 (`"RBCB RDRC"`, bare marker) has its own genuine REF shot right next to it (pt 7666), and point 7670 (`"RBCB R0PARK RDRC"` — `R0PARK` isn't a recognized `CURB_BOC` code, likely a field typo for `RPARK`, so this segment is ALSO effectively bare) has its own REF right next to it too (pt 7671) — but `applyKnockdown`'s `nearestRef` search silently found neither, because their true distances (**1.224 ft** and **1.234 ft**) sit just a few hundredths of a foot PAST the hardcoded `maxSearchRadius=1.2` cutoff, so both fell through to "no REF in range" and were left completely untouched instead of getting a REF-derived reveal. Rather than just nudging the threshold to cover these two specific points and calling it done, histogrammed the TRUE nearest-REF distance for every single `RBCB`/`RCFL` point in the whole 6581-point combined file (1243 points) to check whether 1.2 ft was ever the right number to begin with: the real data shows one coherent, smoothly-decaying cluster of REF standoff distances from about 0.3 ft up through **1.353 ft** (the crew's own real, consistent placement convention — hundreds of points densely packed in the 0.5-0.9 ft range, thinning out but still present through the low 1.2s and topping out at 1.353), then a genuine gap before the next, clearly separate value at 1.49 ft and a long unrelated tail climbing steadily into the hundreds of feet beyond that (REF shots that just happen to be nearby but belong to a different feature entirely). The old 1.2 ft cutoff cut straight through the MIDDLE of that one real cluster, not at its edge — silently excluding a real, correct REF match for any point unlucky enough to land in the 1.2-1.353 ft tail, points 7665/7670 included. Widened `maxSearchRadius` from `1.2` to `1.4` — comfortably covers the full real cluster (up to its true max, 1.353 ft) with margin on both sides, while stopping well short of the next, genuinely separate group starting at 1.49 ft, so it doesn't start pulling in unrelated REFs from other features. This is the ONLY place `maxSearchRadius` is referenced anywhere in the file (confirmed via grep) — a single, narrowly-scoped constant change, not a new code path. Verified: points 7665 and 7670 now both correctly bake a REF-derived reveal (`"RBCB H-0.5 V0.0 H-0.67 V-0.335 H-1.67 V-0.275 RDRC"` and `"RBCB H-0.5 V0.0 H-0.67 V-0.129 H-1.67 V-0.069 R0PARK RDRC"` — non-default V values, confirming the REF geometry was actually used, not the flat std template); re-ran the complete existing regression battery (`test_kd.js`, `test_kd2.js`, `test_kd3.js`, `test_kd_lines.js`, `test_kd_conflict.js`, `test_kd_flip.js`, `test_kd_bulk.js`, `test_noside_bulk.js`) — every one byte-identical to before, since none of those synthetic scenarios happen to place a REF in the newly-widened 1.2-1.4 ft gap; re-ran the existing single-site regression file (`job.fbk`, builds 86-90's own file) end-to-end — still the exact same **70 ambig + 3 sideConflict + 0 noSide** rows, confirming the wider radius doesn't manufacture any new false matches there either; re-ran the full combined bug file end-to-end — figure count unchanged (614), zero console errors, and the build-92 `noSide` row count rose from 211 to **218** (the 7 additional bare points, 7665/7670 included, that now correctly find their real nearby REF instead of being silently skipped for "no REF in range"). `index.html`'s inline script still parses clean (`node --check`). |
    | 94 | 🍇 GRAPE | **fix the offset lane line drawing a diagonal jog at a genuine mid-run H/V value change — owner: "FIX THE OFFET LINE WHEN NEW CALL OUT HV THE LINE SHULD DRARW FROM THE PREVAUS CALL OUT TO THAT POINT AND NEW CALL OUT SHOULD START LEAVING FROM THAT POINT."** Build 68 correctly made a curb-code RESTATEMENT with the SAME numeric value fully continuous (no false break just because `R612` re-expands to a fresh array each time), and builds 66/67 correctly made an explicit `SO` a real gap — but neither one ever asked "did the h/v VALUE itself actually change here?" A point that restates its own `H/V` (or a different curb code) with a genuinely DIFFERENT numeric value, with **no `SO` in between**, still had `cont[k]=true` (nothing stopped it) — so `offsetAt` mitered vertex k's corner using ONLY the new value on both adjacent legs, and the segment connecting it back to the previous (old-value) offset point silently jogged diagonally between two different offset distances, instead of the owner's expected "old lane ends here (old value), new lane starts here (new value)." Confirmed this is a common REAL pattern, not an edge case: scanning the real combined bug file (`TOPO_COMBINED_-_EDITED-BUG.fbk`, the same file builds 92/93 fixed) with `offsetPerCont` found **113** such genuine value-change points across the file. Fix: `offsetPerCont` now also returns `changed[k]` — true only when `stepsAt[k]`'s H/V values genuinely differ (by value, via a new `sameTemplate(a,b)` — never by object reference, learning from build 68's own reference-equality bug) from whatever template was active going into that vertex, and false for a same-value restatement (build 68, unaffected) or a resume-after-`SO` (build 66-68, unaffected, since `active` is `null` there so there's nothing to differ from). A new shared `laneOffsetArrays(all,per,cont,changed,L)` (used by both `drawOffsets` and `collectOffsetSegments`, replacing their previously-duplicated per-lane loops) computes, at a `changed[k]&&hasPrev` vertex, TWO points instead of one: `oldCap` — the OLD lane's own end-cap at k, computed with the PRIOR template's h/v and `offsetAt(...,true,false)` (a one-sided cap using the incoming k-1→k direction) — and `op[k]` itself forced to a NEW-lane start-cap, `offsetAt(...,false,hasNext)` (a one-sided cap using the outgoing k→k+1 direction, the new value). `contPrev[k]` is forced `false` at that vertex so the draw/snap loops break there instead of connecting; the old lane's own drawing loop gets one extra `lineTo(oldCap[k])` right before that break, so the old lane visibly reaches all the way to point k at its own (old) offset distance before the new lane picks up from the same point at its own (new) distance — no diagonal segment between the two. `collectOffsetSegments` (the OSNAP-facing rebuild) got the matching treatment so snap targets on the offset lines stay consistent with what's actually drawn. Verified: a synthetic 3-case Playwright check confirmed (A) a genuine value change with no SO produces `changed=[_,_,true,_]`, `contPrev` forced false at the change point, `oldCap` populated with the OLD value's end-cap and `op` with the NEW value's start-cap and no connecting segment between them; (B) a same-value redundant restatement stays fully continuous (`changed` all false, `oldCap` all null) — byte-identical to build 68; (C) a real `SO` gap-then-different-value-restart is NOT flagged `changed` (correctly handled by the pre-existing `cont`/gap mechanism instead, no double-handling). Re-ran the FULL existing Knockdown/Un-Knockdown regression battery (`test_kd.js`, `test_kd2.js`, `test_kd3.js`, `test_kd_lines.js`, `test_kd_conflict.js`, `test_kd_flip.js`, `test_kd_bulk.js`, `test_noside_bulk.js`, `test_unkd_bulk.js`, `test_unkd_clear_and_restore.js`) — every one byte-identical to before, since this change only touches offset LANE-LINE drawing, never `applyKnockdown` itself. Confirmed `collectOffsetSegments()` and a full `draw()` pass run with zero errors on both `job.fbk` (612 figures) and the real combined bug file (614 figures, 3087 offset segments); screenshotted a real occurrence (point 7276, a genuine H-value change mid-run) before and after the fix and confirmed the rendered output actually changed (not a no-op). `index.html`'s inline script still parses clean (`node --check`). |
    | 95 | 🍎 APPLE | **fix build 94's own fix leaving TWO real gaps — a lane that a callout drops or re-adds needs its own end-cap/fresh-start too, and a lane whose value is unchanged across that same callout must NOT break at all — owner sent a sketch + real point range (`7497` to `7502` on the bug file) showing "if there is call out making 3 offset line then next call out is making on 2 offset line[,] the 3rd line end or wait till the next call out with 3 offset and rejoin with that."** Build 94's `changed[k]` was computed once per VERTEX from the WHOLE template (`sameTemplate` — same length AND same values) and applied identically to every lane at that vertex. That correctly drew the "old lane ends here, new lane starts here" transition when a lane's own VALUE changed (build 94's original case), but had two real gaps once a callout changes the LANE COUNT instead (e.g. a real 3-step `H-1 V0.0 H-1.17 V-0.5 H-2.17 V-0.44` template dropping to a 2-step `H-1 V0.0 H-1.17 V-0.5` one — confirmed 9 real occurrences of exactly this shape in the bug file, on the `TBW`/`TTW` codes): (1) the disappearing 3rd lane had **no end-cap at all** — `laneOffsetArrays` checked `L<s.length` on the NEW (shorter) template FIRST and bailed straight to `null` for that lane, so it just stopped one vertex too early instead of drawing a clean perpendicular cap at the actual transition point; and (2) EVERY lane — including the 1st and 2nd, whose own h/v values are completely unchanged across that same callout — got a **spurious break** anyway, since `changed[k]` fires the instant the template's LENGTH differs, with no per-lane awareness that lanes 1/2's own numbers never moved. Fix: `laneOffsetArrays` no longer reads the coarse per-vertex `changed[k]` as its actual break decision — it now compares THIS LANE's own step (`prevStep` vs `curStep`, by `h`/`v` value) directly, computing a per-lane `laneChanged` that's true only when this exact lane's value genuinely differs, or the lane appears/disappears here; `changed[k]` is still consulted only as a cheap first gate (nothing to compare when the whole template didn't change at all). A disappearing lane now correctly gets `oldCap` (its own old-value end-cap, right at the transition vertex) even though it has no `op` there; a reappearing lane gets a fresh start-cap (`op`) with no `oldCap` (nothing to close, since it didn't exist a moment ago) — together this is the literal "3rd line end[s], or wait[s] till the next call out with 3 offset and rejoin[s] with that": a clean stop, a real gap through the reduced-lane stretch, and a fresh pickup once the callout restores the dropped lane, with the OTHER lanes (1st/2nd) staying completely unbroken the whole time since their own values never moved. Verified with a new synthetic 3→2→3-lane repro (`test_lane_drop.js`) mirroring the real `TBW` shape exactly: the persisting lanes (0 and 1) show `contPrev` staying `true` throughout with zero `oldCap` entries (confirming build 94's original spurious-break bug is gone); the dropped 3rd lane (lane 2) draws normally through the 3-lane stretch, gets a real `oldCap` exactly at the drop point (its own old value), goes `null` through the 2-lane stretch, then gets a fresh `op` start-cap exactly where the callout restores 3 lanes, with `contPrev` correctly `false` at both transition points (no jog either direction). Re-ran build 94's own 3-case regression (`test_offset_change.js`) unchanged — byte-identical, confirming the refined per-lane logic still produces the exact same result for the simple same-lane-count value-change case it was built for. Re-ran the complete existing Knockdown/Un-Knockdown regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`) — every one byte-identical, since this change is still scoped entirely to offset lane-line drawing. Confirmed `collectOffsetSegments()`/a full `draw()` pass still run with zero errors and unchanged figure/segment counts on both `job.fbk` and the real combined bug file; found and dumped 9 real lane-count-change points in the bug file (`TBW`/`TTW` codes) confirming this is a real, not just synthetic, pattern. `index.html`'s inline script still parses clean (`node --check`). |
    | 96 | 🍌 BANANA | **fix build 95's own fix never actually DRAWING the disappearing lane's end-cap — the owner uploaded the real job file (`TOPO LEXINGTON-EDITED.fbk`) containing the exact point range they'd cited (7497-7502) and reported "It not behaving like I showd you."** Build 95 correctly computed the right DATA (`laneOffsetArrays` returns a populated `oldCap[k]` at the vertex where a lane drops from 3 to 2 offsets) but both places that actually consume it — `drawOffsets`'s lane-line loop and `collectOffsetSegments` — checked `op[k]` FIRST and bailed out (`started=false;continue` / `if(!o){prev=null;return;}`) before ever reaching the `oldCap[k]` check below it. At a vertex where a lane disappears, `op[k]` is correctly `null` (no new point for that lane there) — but that's exactly the vertex whose `oldCap[k]` needed to be drawn, and the early-exit skipped past it every time. Net effect: the disappearing 3rd lane simply stopped one real vertex too early (at 7495, not 7497) with no closing segment at all, instead of the clean end-cap right at the transition point the owner's sketch showed — a real, user-visible rendering bug build 95's own (numerically-correct) unit tests never caught, since they only checked the `laneOffsetArrays` return values, never that the drawing loops actually consumed `oldCap` correctly. Confirmed directly against the owner's real Lexington file: point 7497 (`"RBCB1 H-1 V0.0 H-1.17 V-0.5"`, dropping from 7443's 3-lane `H-1/H-1.17/H-2.17` template to just 2) is exactly this case — `oldCap` at 7497 for lane 2 computed correctly (`{E:561270.697,N:159061.145}`, ~2.17 ft from the base point, matching the dropped `H-2.17` lane's magnitude) but was never rendered. Fix: moved the `if(started&&oldCap[k]){...lineTo...}` check in `drawOffsets` to run BEFORE the `if(!op[k]){started=false;...}` early exit (so it fires even when this lane has no new point at `k`), and made the identical reordering in `collectOffsetSegments` (the `if(prev&&oldCap[k])` push now runs before the `if(!o){prev=null;return;}` bail). Both changes are pure reordering — no new conditions, no changed math — so every case that was already correct (same-lane-count value changes, redundant same-value restatements, real `SO` gaps) is untouched; only the "lane disappears entirely" case, which previously could never reach the `oldCap` branch at all, now does. Verified against the owner's real file: a wide screenshot centered on 7497 now shows the 3rd green offset line ending in a clean, isolated segment stopping exactly at the transition point (previously it just vanished one vertex early with no visible end at all); a matching screenshot at 7502 shows the 3rd lane starting fresh there, no diagonal connecting it back across the 2-lane gap — both screenshots match the owner's own sketch shape-for-shape. `collectOffsetSegments()` re-checked directly: it now emits a segment ending exactly at the same `{561270.70,159061.15}` point the draw path uses, confirming OSNAP and the visible canvas agree. Re-ran build 95's own synthetic 3→2→3-lane test (`test_lane_drop.js`) and build 94's 3-case test (`test_offset_change.js`) — both byte-identical (this fix is in the DRAW consumers, not the data-producing `laneOffsetArrays`, so their outputs are unaffected). Re-ran the complete existing Knockdown/Un-Knockdown regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`) — every one byte-identical. Confirmed `collectOffsetSegments()`/a full `draw()` pass still run with zero errors on both `job.fbk` and the combined bug file; offset-segment counts rose slightly on both (job.fbk 3033→3077, bug file 3087→3090) — expected and correct, since these are exactly the previously-missing closing segments this fix now draws, not a sign of anything spurious. `index.html`'s inline script still parses clean (`node --check`). |
    | 97 | 🍒 CHERRY | **fix builds 94-96's own "genuine value change" detection over-firing on ordinary V-only variation — the owner: "Next fix on the offset the line are showing breaking and not flowing to the trantion like view build ago," clarified as "It happing on regular curb code and when applying the ref vertical ajustment."** Builds 94-96 treat ANY difference in a lane's own H/V numbers (`prevStep.h===curStep.h&&prevStep.v===curStep.v`, an exact equality on BOTH fields) as a genuine new callout that must end the old lane and start a fresh one — correct for the case build 94 was built around (an H distance that actually changes), but wrong for the far more common case of a V-only difference: a real curb's own vertical reveal legitimately varies from shot to shot along one continuous run at the SAME offset distance, whether it's crew-typed literal `H<v> V<v>` text (confirmed on the real combined bug file: point 3916→3917, `H0.5 V0.0 H0.67 V-0.5 H2.67 V-0.38` → `H0.5 V0.0 H0.67 V-0.02 H2.67 V0.1`, same 3 H values, V drifting up to 0.48 ft) or, even more so, Knockdown's own **REF-derived reveal** (`refKdTmpl`, this file's Knockdown section) — which by design computes a genuinely UNIQUE V from each point's own nearby REF geometry, so two adjacent REF-baked points on the very same curb code will almost always differ in V even though nothing about the callout itself changed. Scanned the real combined bug file end-to-end after running Knockdown (`applyKnockdown()`→`applyKdReview()` with every ambiguous row left at its default, exactly what a user clicking through the review modal without changing anything would produce): of every point where `offsetPerCont`'s coarse `changed[k]` gate fired, **231 of 345 (67%)** were this exact same-H/different-V shape — the SAME lane at the SAME offset distance, just a different (often REF-driven) reveal — and every single one of them was getting a spurious break (old lane ends, gap, fresh lane starts) instead of flowing through, exactly matching the owner's "breaking and not flowing to the transition" description and both halves of their clarification ("regular curb code" = the literal-H/V case; "ref vertical adjustment" = the REF-derived case). Fix: `laneOffsetArrays`'s `laneChanged` now compares ONLY `h` (`!(prevStep&&curStep&&prevStep.h===curStep.h)`, dropping the `&&prevStep.v===curStep.v` half entirely) — H is which physical offset distance/lane this is, so a real H change is still a genuine new lane (still breaks, unchanged); V is just that lane's own vertical reveal AT one point, and `offsetAt` already only uses this vertex's own `h`/`v` plus its real neighboring points' directions to compute the offset (never the PREVIOUS point's h/v), so letting a same-H/different-V vertex flow through the ordinary continuous branch (`hasPrev`/`hasNext` mitering, unchanged) produces exactly the right thing: the offset stays at the same distance from the base line, mitered normally at any real corner, with its Z simply following the new V — the same way the base line itself already flows through varying real Z without breaking. `changed[k]`/`sameTemplate` (the coarse whole-template gate feeding into this) were deliberately left untouched — they still fire on a V-only difference too, but that's fine, since the actual break decision now lives entirely in `laneOffsetArrays`'s per-lane, H-only check; a lane appearing/disappearing (build 95) is completely unaffected, since that's decided by `prevStep`/`curStep` being `null`, not by this comparison at all. Verified against the real combined bug file: re-ran the same real-Knockdown-then-scan sweep and checked, for every one of the 345 `changed[k]` events, whether each individual lane's `contPrev` at that vertex now matches the new H-only rule — **732 same-H lane-vertex instances now correctly flow continuously (`contPrev=true`), zero exceptions; 235 genuinely-different-H lane-vertex instances still correctly break (`contPrev=false`), zero exceptions** — a perfect split with no case landing on the wrong side either way. Re-ran build 96's own real Lexington-file verification (`test_lex_lane2.js`, the 7497→7502 lane-count-drop case) unchanged — `oldCap` still fires exactly at 7497, the 2-lane stretch through 7498-7500 stays correctly gapped, and 7502 still gets a correct fresh start — confirming this fix (a value comparison) doesn't touch the separate appear/disappear logic (a null-presence check) at all. Re-ran build 94's own 3-case regression (`test_offset_change.js`) and build 95's 3→2→3-lane regression (`test_lane_drop.js`) — both byte-identical, since neither test's synthetic "changed" scenario happened to be a same-H/different-V case (build 94's own test used an H change, `h:-1→h:-2`) — so this fix doesn't alter either test's already-verified outcome, it only corrects the real-world case neither test happened to cover. Re-ran the complete existing Knockdown/Un-Knockdown regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`) — every one byte-identical, since this change is scoped entirely to offset lane-line continuity, never `applyKnockdown` itself. Confirmed `collectOffsetSegments()`/a full `draw()` pass and a real Knockdown-apply pass still run with zero errors on `job.fbk` (612 figures), the combined bug file (614 figures), and the real Lexington file (114 figures). `index.html`'s inline script still parses clean (`node --check`). |
    | 98 | 🍋 LEMON | **treat H the same as V — the owner, right after confirming build 97's V-only fix: "That's better. But you should treat the horizontal the same way you did the vertical. Let's try this again."** Build 97 stopped a same-H/different-V restatement from breaking the offset lane, but left a same-V/different-H restatement (or a different-H-and-different-V one) still forcing an old-lane-ends/new-lane-starts break — the owner's own reasoning for V (a real curb's own number legitimately varies point to point along one continuous run, and shouldn't be mistaken for "a new lane") applies just as directly to H: a real curb's offset distance can genuinely widen or narrow gradually shot to shot (a driveway apron easing in, a walk widening) without that being a brand-new, disconnected line either — and `offsetAt` already mitres purely off THIS vertex's own `h`/`v` plus its real neighboring points' directions, with no dependency on the PREVIOUS point's `h`, so letting a changing H flow through the same ordinary continuous branch build 97 already proved safe for V produces exactly the same right thing: the offset tracks the new distance smoothly, corner-mitred as usual, instead of jogging to a disconnected fresh start. Fix: `laneOffsetArrays`'s `laneChanged` dropped the `prevStep.h===curStep.h` comparison entirely — `const laneChanged=changed[k]&&hasPrev&&!(prevStep&&curStep);` — so a lane now only gets an end-cap/fresh-start when it genuinely **appears or disappears** at that vertex (one side has no step for this lane at all, build 95's lane-count-change case); as long as the lane exists on both sides, it flows continuously no matter what its own H or V numbers do, matching build 97's V-only precedent extended to both fields. Verified against the real combined bug file: re-ran the same real-Knockdown-then-scan sweep and checked every lane at every `changed[k]&&cont[k]` vertex — **977 lane-vertex instances where the lane exists on both sides now correctly flow continuously (`contPrev=true`), zero exceptions** (up from build 97's 732, since this now also covers the 235 different-H cases that build 97 still broke); **10 genuine appear/disappear instances still correctly break, zero exceptions**. Re-ran build 96's own real Lexington 7497→7502 lane-count-drop verification unchanged — byte-identical `op`/`contPrev`/`oldCap`, confirming this fix (relaxing the VALUE comparison further) has zero effect on the separate PRESENCE-based appear/disappear logic. Re-ran build 94's own 3-case regression (`test_offset_change.js`): case A (a synthetic `h:-1→h:-2` genuine distance change, previously build 94-97's own worked example for "this must break") now correctly flows continuously (`A_contPrev=[false,true,true,true]`, `A_oldCap` all null) — the deliberate, requested behavior change; cases B (same-value restatement) and C (real SO gap) are unaffected. Re-ran the complete existing Knockdown/Un-Knockdown regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`) plus `test_lane_drop.js` — all exit clean, since this change is scoped entirely to offset lane-line continuity, never `applyKnockdown` itself. Confirmed `collectOffsetSegments()`/a full `draw()` pass and a real Knockdown-apply pass still run with zero errors on `job.fbk` (612 figures), the combined bug file (614 figures), and the real Lexington file (114 figures), figure counts unchanged from build 97. `index.html`'s inline script still parses clean (`node --check`). |
    | 99 | 🍇 GRAPE | **a lane a shorter callout drops now bridges STRAIGHT to wherever it next reappears, instead of capping and leaving a visible gap — the owner, with a concrete real example: "example 7497 to 7502 on the Lexington file... make it there the 3rd out most line piot 7497 connect to 7502 sipping 7498,7499,7500."** Builds 95/96 deliberately gave a dropped lane a clean perpendicular end-cap at the drop point, a real visual gap through the reduced-lane stretch, and a fresh start-cap where the callout restored it — the owner's OWN build-95 wording ("the 3rd line ends, or waits till the next call out with 3 offset and rejoins with that") is exactly what that shipped. This build is the owner asking for something genuinely different: no gap at all — the outermost (3rd) lane should visibly run straight from its last real point (7497) to its next real point (7502), skipping over 7498/7499/7500 where the callout only specified 2 offsets, the same way a real crew's curb line wouldn't show a hole just because a mid-run callout happened to omit that lane for a few shots. Fix: `laneOffsetArrays` now tracks `lastStep` (this lane's own most recently seen value, cleared only by a genuine SO or the very start of the run) — a vertex where the lane has no step of its own but `lastStep` exists gets a one-sided **cap** placed AT that real vertex using the OLD value (so the line still visibly reaches 7497's own position, not stopping one vertex short), tagged `real:false`; every vertex deeper into the drop (7498-7500) is left `null` with nothing to draw. Both `drawOffsets`'s lane-line loop and `collectOffsetSegments` now treat a `null` op as a **soft skip** — they only reset `started`/`prev` when `cont[k]` says a real `SO` actually broke it there; otherwise they skip straight through without resetting anything, so when the lane's own value resumes (7502), the draw path is still sitting at 7497's cap and a plain `lineTo` bridges the two directly, cutting straight across the gap — no cap-to-cap jog, no moveTo, no visible break. Build 94-98's whole `changed[]`/`oldCap` machinery (the "compare values, break on any change" model) is gone entirely, since it's no longer needed: `laneOffsetArrays` now only ever distinguishes "does this lane have a step here" (draw it, or bridge from wherever it last had one) from "did an actual SO stop it" (a real gap, unchanged, still driven purely by `cont[]`) — `offsetPerCont`'s `sameTemplate`/`changed[]` were dead code once nothing consumed them and were deleted along with `sameTemplate`. One real bug caught while implementing this: the BC..EC curve-fitting branch in `drawOffsets`'s lane loop used to gate on `op.slice(k-1,j+1).every(Boolean)` to decide whether every vertex in a curve span had a real per-vertex `h`/`v` to sample from — with drop-caps now able to make `op[k]` non-null even when `per[k]` doesn't actually carry this lane, that check would have read a cap's position as if it were a genuine step and then crashed trying to read `per[m][L].h` on a vertex that has no such entry; added a new `real[]` array (true only for a genuine step, false for a cap or a null) and switched that one check to `real.slice(k-1,j+1).every(Boolean)`, so a curve-fit only ever runs across a span where every vertex genuinely carries the lane — caught by a real crash in headless testing before it could ever reach the owner. Verified: the exact reported case (Lexington file, `RBCB1`, points 7493-7507) now shows lane 2's `op` as `[…,7495:real,7497:CAP(E=561270.697,N=159061.145 — the same value build 96 already ground-truthed),7498:null,7499:null,7500:null,7502:{E=561266.328,N=159074.287,contPrev:true},…]` — exactly "7497 connects to 7502, skipping 7498/7499/7500," with zero console errors. A new whole-file invariant check (`test_build99_verify.js`) confirms, across `job.fbk` (3433 drawable lane-points checked), `bugfile.fbk` (3384), and `lexington.fbk` (783): **`contPrev[k]` equals `cont[k]` (i.e. "was there really an SO") at every single drawable point, zero exceptions** — meaning a lane gap can now ONLY ever be forced by a genuine SO, never by a value change or a lane merely dropping in and out; and real bridged gaps (a lane null somewhere with non-null, no-SO points on both sides) are genuinely exercised on real data — 17 on `job.fbk`, 1 on `bugfile.fbk`, 26 on `lexington.fbk` — not just the synthetic case. Re-ran the complete existing Knockdown/Un-Knockdown regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`) — all pass, unaffected, since this change is scoped entirely to offset lane-line continuity. `test_lane_drop.js` and `test_offset_change.js` (builds 95/94's own synthetic scenarios) were updated in place to the new `{op,contPrev,real}` return shape and the new expected bridging behavior — the only intentional assertion changes in either script, matching exactly what this build changes; `test_fix98_verify.js`'s build-98-specific "appear/disappear always breaks" assertion is superseded outright by this build's own `test_build99_verify.js`, which checks the equivalent (and now different) invariant directly against real data. Confirmed `collectOffsetSegments()`/a full `draw()` pass and a real Knockdown-apply pass still run with zero errors on `job.fbk` (612 figures), the combined bug file (614 figures), and the real Lexington file (114 figures); a real screenshot centered on the reported 7497-7502 stretch shows the outer green lane running distinctly from the two persisting inner lanes through that span, consistent with a direct bridge rather than a smooth multi-point trace. `index.html`'s inline script still parses clean (`node --check`). |
    | 100 | 🍊 ORANGE | **fix the outermost offset lane NOT curving through a real BC..EC span on the Lexington file — owner: "next I want you to fix that outer most line is not curving 7502 to 7512 on Lexington file."** Root cause was a direct side effect of build 99's own `real[]` eligibility gate on `drawOffsets`'s BC..EC curve-fit branch: real point 7502 is the `BC` of a genuine curved run (`"RBCB1 BC H-1 V0.0 H-1.17 V-0.5 H-2.17 V-0.44"`, 3 lanes) that curves through 7504/7507/7508/7510 to its `EC` at 7512 — but 7512's own callout (`"RBCB1 EC H-1 V0.0 H-1.17 V-0.5"`) only restates 2 lanes, not 3, since the crew's real EC callout simply doesn't re-state the outermost lane's value at the curve's own endpoint. For lane 2 (the outermost), that means the EC vertex has no `curStep` of its own — build 99's `laneOffsetArrays` correctly gives it a one-sided **cap** there (borrowing lane 2's last real value from 7510) so the line still visibly reaches 7512, but tags it `real:false` (a cap, not a genuine step) exactly as designed. The BC..EC curve-fit eligibility check, `real.slice(k-1,j+1).every(Boolean)`, was written to guard against sampling a curve through a true gap (a `null` — no position and no h/v at all) — but it couldn't tell that apart from a perfectly good cap (a real, already-computed position, just derived from a borrowed h/v instead of a fresh one), so it rejected the WHOLE 7502-7512 span the instant it saw 7512's cap, falling through to the plain per-vertex `lineTo` (straight/faceted) for that entire lane — exactly the "not curving" the owner reported, confirmed directly against the real file (`lane2_real` dumped `false` at 7512, `true` everywhere else in the span). Fix: `laneOffsetArrays` now also returns `hv[]` — the actual `{h,v}` that produced `op[k]`, whether from a genuine step or a cap's borrowed value — and the curve-fit eligibility check in `drawOffsets` switched from `real.slice(...).every(Boolean)` to `op.slice(...).every(Boolean)` (any drawable point — real or capped — is a valid curve endpoint; only a true `null` gap still disqualifies the span), with `hSub` built from `hv[m].h` instead of reaching into `per[m][L].h` directly (which is exactly what would have crashed on a capped vertex, the bug build 99 originally guarded against — `hv` sidesteps that by carrying the effective h/v value along with `op`, whether real or borrowed, so the crash-prone direct `per[]` lookup is gone entirely, not just newly guarded). Verified against the real Lexington file: the eligibility check for lane 2's 7502-7512 span now reads `true` (was `false`), `curvedOffsetPts` returns 40 smooth curve samples along the real fitted arc (was 0, falling to the straight per-point path), and a real headless-browser screenshot centered on the hairpin at 7502-7512 shows all 3 green offset lanes curving smoothly and concentrically with the magenta base line through the whole turn, matching the base curve's own shape with no facet. Re-ran the complete existing regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`/`test_offset_change.js`/`test_lane_drop.js`/`test_build99_verify.js`) — every one still passes unchanged (`test_build99_verify.js`'s own invariant, `contPrev[k]===cont[k]` at every drawable point, still holds with zero violations and the same 26 real bridged gaps on the Lexington file), confirming this fix only widens which points a curve-fit may sample from, without touching the SO/gap/bridging behavior those tests check. `index.html`'s inline script still parses clean (`node --check`). |
    | 101 | 🍎 APPLE | **Knockdown's baked H/V must always land AFTER the line-control tokens (B/E/CLS/BC/OC/EC), and the curb DB code must always be removed regardless of REF or Standard — owner: "On the ref an standard tool when the ref is selected make sure to remove the curb db code out and when inserting hv code make it after BC,OS,EC,E,CLS as these contral the line .also double check that it that like that on the knockdown tool as well."** Checked `commitKnockdown` (the single function both the direct-apply path AND the `#kdReviewScrim` REF-vs-Standard/side-conflict/no-side review's Apply button both call — so there was only ever ONE place to fix, already answering "double check the knockdown tool too") against both halves of the report. The curb DB code half was already correct: a segment with its own code (`s.codeTokIdx!=null`) always got that exact token SPLICED OUT and replaced by the chosen template (`toks.splice(s.codeTokIdx,1,...tmplToks)`), whether `segTmpl(s)` returned the REF-derived reveal or the Standard cross-section — `refKdTmpl` returns only H/V numbers, never the code name, so no path could leave the literal db code text behind. The insertion-POSITION half was a real bug: a bare (no-own-code) segment's H/V always got spliced in right after the marker token (`toks.splice(s.start+1,0,...tmplToks)`), with no regard for where `BC`/`OC`/`EC`/`E`/`CLS` (or `B`) actually sat in the segment — a segment like `"RBCB B BC"` (REF-derived, no own code) would bake to `"RBCB H-0.5 V0.0 ... B BC"`, planting the offset BEFORE the very tokens that tell `figures()`/`strokeFigure` where the run begins and where its curve starts — the wrong side of the "line" boundary these tokens define, exactly what the owner flagged. Fix: a new `KD_LINE_CTRL` set (`B`, `BC`/`PC`, `OC`/`POC`, `EC`/`PT`, `E`, `CLS`/`CL` — the aliases parseDesc already treats identically) is scanned across the segment's own tokens (skipping the code token itself, which is never a line-control token) to find the LAST such token present; the H/V template is always inserted right after it, or right after the marker if the segment has none. The curb-code-removal path was also made explicit rather than relying on splice-replace: the code token is spliced OUT first, then the insertion index is corrected by −1 if the removed token sat before the computed insertion point — so removal and correct positioning both hold together even when the code token and a control token are in either order in the source data. **A real regression caught before shipping:** the first version of `KD_LINE_CTRL` (matching only the 5 tokens the owner named — `BC`/`OC`/`EC`/`E`/`CLS`, not `B`) broke the single most common real shape on file, `"RBCB B R612"` (a bare code with `B` stated first) — with no control token in the set, the H/V defaulted to landing right after the marker, shoving `B` all the way to the END: `"RBCB H-0.5 V0.0 ... B"`, moving the begin-token out of its normal leading position. `B` is exactly the same kind of line-control token as the other 5 (it's what `figures()` checks to open a run at all) — adding it to `KD_LINE_CTRL` fixed this and the owner confirmed the corrected requirement directly ("B E EC BC CLS be in front of hv code"). Verified: the exact multi-segment example from build 86's own docs (`"RBCB3 E R606 RBCB1 B BC R624"`) still bakes to the byte-identical, already-ground-truthed `"RBCB3 E H-0.5 V0.0 H-0.67 V-0.5 H-1.17 V-0.47 RBCB1 B BC H-0.5 V0.0 H-0.67 V-0.412 H-2.67 V-0.292"` (both `E` and `BC` were already positioned after their own segment's code token in every real case on file, so this fix is additive — it only changes output where a control token comes AFTER the marker but BEFORE where the bake would otherwise have landed); a new synthetic case (`"RBCB B BC"`, REF-derived, no own code) now correctly bakes to `"RBCB B BC H-0.5 V0.0 H-0.67 V-0.512 H-1.67 V-0.452"` (H/V after both `B` and `BC`, was before both, pre-fix); another synthetic case (`"RBCB B R624 BC"`, own code BEFORE a later `BC`, REF chosen in the review modal) now correctly bakes to `"RBCB B BC H-0.5 V0.0 H-0.67 V-0.512 H-2.67 V-0.392"` — `R624` is completely gone and the H/V lands after `BC`, not between `B`/`R624`'s old position and `BC`. Re-ran the complete existing Knockdown/Un-Knockdown regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`) plus the unrelated offset-lane battery (`test_offset_change.js`/`test_lane_drop.js`/`test_build99_verify.js`, to confirm this commit-path change didn't disturb anything in the separately-tested drawing code) — every one byte-identical to its already-documented expected output. `index.html`'s inline script still parses clean (`node --check`). |
    | 102 | 🍌 BANANA | **Knockdown's own RBCB/RCFL segment could leak into a totally different figure code sharing the same line — owner: "Noticed other[] bug on knockdown and ref vs standard when there is multi[]code RBCB and RWLK on the same line[.] hv must [go] after RBCB code and B,E,BC,EC,OC,CLS[,] be careful there could [be] many code[s] on the same line[,] knockdown is only relevant to RBCB[,] RBCB.1-RBCB.9 code[.] basically just replace where the curb code occurs[,] R624[,] don't rearrange things."** Root cause: a marker's own SEGMENT (`start`/`end` in `applyKnockdown`) was bounded only by the next RBCB\d*/RCFL\d* marker — with no idea any OTHER figure code (RWLK, TBW, …) could sit on the same line, `end` fell all the way to the end of the description whenever no second RBCB/RCFL marker followed. Build 101's own control-token scan (added the same day, for the bare-no-own-code insertion case) then walked straight through that wrongly-unbounded range and could find `RWLK1`'s own `B`/`E` and land the baked H/V AFTER them — e.g. `"RBCB1 B BC RWLK1 B"` baked to `"RBCB1 B BC RWLK1 B H-…"`, planting the offset inside/after a figure Knockdown has no business touching at all. Two-part fix: (1) a new `curbSegEnd`/`isOtherCodeStart` correctly bounds a segment at the next GENUINE other marker — a non-RBCB/RCFL word counts as a real boundary only when it's immediately followed by an actual line-control token (`B`/`E`/`BC`/`EC`/`OC`/`CLS`/`PCC`/`PRC`/`CIR`/`SO` or their aliases), mirroring exactly how `parseDesc`'s own tokenizer would give it real flags right there — a bare descriptive word with nothing structural after it (the real, already-verified `"RDRC"`/`"R0PARK"` filler from builds 88/93) stays part of the CURRENT segment, unchanged; the segment's own curb-code family (`db`) is also excluded from ever counting as a boundary, so `R624` always stays in-segment. Both places `end` was computed (the pass-1 `markerCodes` index and the main per-point segment loop) now use this shared bound. (2) Per the owner's explicit "just replace where the curb code occurs, don't rearrange": build 101's own-code branch (`codeTokIdx!=null`) is simplified BACK to a plain in-place `toks.splice(codeTokIdx,1,...tmplToks)` — no control-token scanning or repositioning at all for this path, since every real, already-verified file has its own curb code positioned after `B`/`BC` by the time a crew types it, and scanning for a hypothetical rearrangement is exactly the mechanism that leaked into RWLK's tokens. The build-101 control-token-after-scan is now used ONLY for a truly bare segment (no code of its own — REF-derived), which still needs an insertion point of some kind and is now correctly bounded by the fixed `curbSegEnd`. Verified: the exact reported shape, `"RBCB1 B BC RWLK1 B"` (bare, REF-derived) now correctly bakes to `"RBCB1 B BC H-0.5 V0.0 H-0.67 V-0.512 H-1.67 V-0.452 RWLK1 B"` — H/V lands after `B`/`BC`, strictly before `RWLK1`, and `RWLK1 B` is completely untouched; the own-code variant, `"RBCB1 B BC R624 RWLK1 B"` (REF chosen in review), bakes to `"RBCB1 B BC H-0.5 V0.0 H-0.67 V-0.512 H-2.67 V-0.392 RWLK1 B"` — `R624` gone, replaced exactly where it sat, `RWLK1 B` untouched. Build 86's own multi-segment worked example (`"RBCB3 E R606 RBCB1 B BC R624"`) still bakes to the byte-identical, already-ground-truthed output. **A real regression caught before the fix above:** the first version of `isOtherCodeStart` treated ANY unrecognized capitalized word as a boundary regardless of what followed — this broke the real, already-verified build-88/93 `"RBCB RDRC R024"` case outright (`R024` fell OUTSIDE the shrunk segment entirely, `test_kd_conflict.js` crashed on a `null` `kdReviewCtx` and `test_kd_flip.js`'s `C1_hasPositiveH` flipped to `true` — the exact wrong-side flip build 88 had already fixed, regressed by this over-eager first attempt); the "must be immediately followed by a real control token" refinement fixed both while still catching the reported RWLK case. Re-ran the complete existing Knockdown/Un-Knockdown regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`) plus build 101's own ordering test and the REF-hide round-trip test — every one byte-identical to its already-documented expected output. `index.html`'s inline script still parses clean (`node --check`). |
    | 103 | 🍓 STRAWBERRY | **removed the build-92 "no code anywhere for this marker — Left/Right?" popup entirely — owner: "I don't [know] what left and right review it should already [be] known... the knockdown is purely adjusting the vertical[,] final adjustments[,] [I] don't [know] why the[re's a] confusion here."** Asked to see a concrete real trigger before changing anything (project's own standing rule — never guess-fix without real data); pulled the exact case from a real combined multi-site job file (`bugfile.fbk`): point 3784, `"RBCB RDRC"`, part of a real 26-point curb line (`RBCB@116`, pts 3749→3986) where NOT ONE point ever states an actual code name (`L612`/`R612`) — several already have literal `H<v> V<v>` numbers typed directly instead of a code reference, everything else is bare. That's genuinely all 218 of this file's Knockdown-relevant points — every single one landed in the build-92/build-89 "no explicit code anywhere for this marker key" (`noSide`) bucket, which since build 92 asked the user to pick **Left**/**Right** per point (or in bulk) rather than silently guessing. After seeing the real data, the owner's actual instruction: **"if there isn't any code present, just skip the entire line and do not process it. The user will notice... that [it] wasn't drawn... and then... apply the code scan and run it again."** — i.e. don't ask, don't guess, don't bake anything: leave the segment completely untouched so its offset visibly fails to draw, which is the signal to go add a real code and re-run. Fix: the `!fwd&&!near` branch in `applyKnockdown` (previously flagging `noSide:true` and defaulting to a mirrored `R612` guess) is now a plain `return` — the segment is skipped before it's ever added to `segs`, so it's never in `pointWork`, never baked, never part of the review modal, and the point's description is byte-identical before and after Knockdown runs. Removed everything downstream that only ever existed to support the removed `kind:'noSide'` case as genuinely dead code: the `noSide` branches in `segTmpl`/`segActiveCode`/`segLogLabel`, the `noSide` Left/Right row markup in `renderKdReviewList`, the `ambigList` filter's `||seg.kind==='noSide'` clause, the **Set Left**/**Set Right** bulk buttons (HTML + `syncKdReviewToolbar` + `kdReviewSetChoice` + their `onclick` wiring) and openKdReview's hud text ("...or an unknown side"). The `sideConflict` (Carried forward vs Nearest declared — a genuine disagreement between two real candidates, not "nothing at all") and `ambig` (REF vs Standard) review kinds are completely untouched — they're a different situation (real, conflicting data) from `noSide` (no data at all) and the owner's objection was specifically to being asked about the latter. Verified: a synthetic lone bare `"RBCB RDRC"` + nearby REF with no code anywhere for that marker key now produces zero modal, zero PTS mutation, byte-identical description; a MIXED batch (one legit `ambig` row on a different point in the SAME Knockdown run, plus a `noSide`-shaped bare segment) still opens the review for the legit row, bakes it correctly on Apply, and leaves the noSide-shaped point completely untouched both before and after Apply — confirming the skip is scoped per-segment, not an all-or-nothing bail on the whole run; re-ran the real `bugfile.fbk` end-to-end and confirmed Knockdown now correctly hud's "no RBCB/RCFL curb codes to knock down" with zero points changed (all 218 of its points were exactly this case) and the concrete point shown to the owner, 3784, is still literally `"RBCB RDRC"` afterward; re-ran `job.fbk` (the file with real, legitimate ambiguity) end-to-end and got the byte-identical **70 ambig + 3 sideConflict + 0 noSide** rows and 324-point apply count already documented for it; re-ran `lexington.fbk` end-to-end (unaffected either way, since it never had a `noSide` case) — figure counts unchanged on all three (612/114/614), zero console errors. `index.html`'s inline script still parses clean (`node --check`). |
    | 104 | 🍒 CHERRY | **entering 3D orbit with a point selected now zooms to that point — owner: "when I have point select and I press to 3d orbit the that default to zoomed to piont and when nothing is select it behavior like normal like before."** `setMode('orbit')` (both the toolbar `#tOrbit` button and the `O` keyboard shortcut go through this one function) already called `fit()` on the 2D→3D transition (`is3D!==wasOrbit`) — that always framed the WHOLE model regardless of any current selection, discarding any point the user had just selected in 2D the instant they switched to orbit. Now, on that same transition, if a point is selected (`sel>=0`, and it isn't a deleted point) `fit()` still runs first (to get a sane baseline `orbit.s`/rotation for the model's own scale), then the pivot is re-targeted directly onto the selected point (`orbit.cx/cy/cz=p.E/N/Z` — the same "pivot = a real point" idea build 80's `retargetOrbitPivot` already established for orbit-dragging, just applied once up front here instead of needing a drag first), the zoom is bumped to at least `orbit.s=6` (the exact same absolute px-per-foot floor `zoomToPoint`'s 2D branch already uses, `view.s=Math.max(view.s,6)` — since `orbit.s` multiplies world coordinates the same way `view.s` does, the same constant carries over directly), and `ox/oy` are zeroed — since the pivot now equals the point's own coordinates, `P3` projects it to dead screen-center automatically with no extra offset math needed. The same gold flash-ring (`flash={i:sel,...}`) build 41's `zoomToPoint` already uses plays for visual feedback, matching every other "jump to a point" action in the app. **Nothing selected → completely unchanged**: `sel<0` skips the new branch entirely and falls through to the exact same `fit()` call as before, framing the whole model exactly like every orbit-entry did pre-this-build. A selected point that's since been deleted also falls back to the plain `fit()` (mirrors `zoomToPoint`'s own `if(!p)return` guard against acting on a stale/gone selection). Toggling `Orbit` again while already IN 3D (`is3D===wasOrbit`, no view transition happening) is untouched either way — it only ever hit the `else draw()` branch before and still does, so it can't re-snap the view out from under an owner who's already orbiting. Verified end-to-end through the real, running UI in a real headless browser (no sample `.fbk` job file is checked into this repo, so synthetic points spanning a large area were used, same approach as builds 80/83): with nothing selected, entering orbit reproduces `fit()`'s own whole-model centroid pivot exactly (byte-identical `orbit.cx/cy/cz` to computing it independently from `bounds()`); with a real point selected (including a non-centroid, off-center point, via an actual `#tOrbit` button click, not poked state) entering orbit sets the pivot to EXACTLY that point's own `E/N/Z`, `orbit.s` to the `6` floor, and the point's own `P3()` projection lands at EXACTLY screen center (sub-hundredth-pixel precision) — confirming the "zoomed to point" framing is real, not just a pivot change; re-clicking `Orbit` while already in 3D leaves the pivot completely unchanged (no unwanted re-snap while already orbiting); selecting a point and then marking it deleted before entering orbit correctly falls back to the plain whole-model `fit()`, matching the "acts normal" fallback. `index.html`'s inline script still parses clean (`node --check`). |
    | 105 | 🥝 KIWI | **new single-point REF knockdown tool — owner: "add single point ref knockdown[,] make user select RBCB point then REF point."** The whole-file `⚙ Knockdown` always finds its OWN REF automatically (nearest one within 1.4 ft, build 93) — with no way to override it for one specific point whose real REF sits out of that radius, or where more than one REF nearby means the wrong one gets auto-picked. New **🎯 REF Knockdown (1 pt)** toolbar button: click it, click the RBCB/RCFL point to knock down, then click its REF point directly on the canvas (works in 2D or 3D — plain point-picking via the same `pick()` used by `⌖ Go to point`/UGW pick, no geometric snap needed) — the chosen REF is used exactly as given, with the 1.4 ft search radius completely bypassed, since a manual pick is definitionally "the right one." Refactored `applyKnockdown`'s internals first, purely mechanically (verified byte-identical output before/after against the pre-refactor file on 3 scenarios, including build 86's own multi-segment worked example) — hoisted its previously-inline helpers (`KD_CTRL_TOKENS`/`isOtherCodeStart`/`curbSegEnd`/`refKdTmpl`, the marker-code index/`forwardMarkerCode`/`nearestMarkerCode` factory, and the whole per-point segment-resolution loop as `buildKdSegsForPointWork`) to module scope so the new tool reuses the EXACT same, already-verified (builds 86-103) own-code / bare-code-fallback / side-conflict logic instead of a second, drifting copy — only difference is `nearestRefFn`, a parameter now instead of a closure: `applyKnockdown` passes its usual distance-search version, the new `applySingleRefKnockdown(rbcbIdx,refIdx)` passes one that always returns the manually-picked REF regardless of distance. An own-coded segment still opens the existing `#kdReviewScrim` REF-vs-Standard review (pre-checked to REF, build 90's default) so the owner can see the exact number and back out or switch to Standard before anything is written; a bare (no-own-code) segment with no side conflict bakes immediately, since choosing this tool at all already answers "which REF" and there's nothing left to ask. Picking guards against the obvious mistakes: the first click must land on a point whose description carries an `RBCB\d*`/`RCFL\d*` marker (else a hud error, pick stays open for another try); the second click must land on an actual REF point (`isRefPoint`, same `/^REF\d*$/` first-token test `applyKnockdown` already uses) and can't be the same point as the first; **Esc** cancels a pick in progress at either step. A pulsing gold ring (`drawRefKdPick`, wired into both `draw2D`/`draw3D`) marks the picked RBCB point on screen while the REF pick is pending, the same "which point is this action about" pattern build 70's `drawUgwPickRing` already established. Verified two ways: (1) a real headless-browser regression comparing `applyKnockdown`'s output on 3 scenarios (the build-86 multi-segment example, the build-88/93 forward-vs-nearest RDRC shape, and a plain RCFL own-code case) against a byte-for-byte capture of the SAME scenarios run on the pre-refactor `index.html` — all 3 identical, zero console errors on either version, confirming the hoisting changed nothing about `applyKnockdown` itself; (2) real-UI, real-click end-to-end tests of the new tool in BOTH 2D and 3D (actual `#refKdBtn`/canvas/`#kdReviewApply` clicks, not poked state): an own-coded point with a REF placed 5 ft away (well outside the automatic tool's 1.4 ft radius — confirmed the automatic `⚙ Knockdown` correctly ignores it and bakes the flat std template instead) gets picked, opens the review pre-checked to REF, and Apply bakes the REF-derived reveal using that exact far REF; a bare point resolvable via the existing forward/nearest-code fallback bakes immediately with the manually-chosen REF's own v, no popup; clicking a non-RBCB point first is rejected with a hud message and the pick stays open; clicking a non-REF point or the same point again as the "REF" is rejected without consuming the pick; Esc cancels cleanly; the full sequence (button → RBCB point → REF point → Apply) reproduces correctly in 3D orbit view too, including the pulsing pick-ring. Zero console errors across every real-UI scenario. `index.html`'s inline script still parses clean (`node --check`). |
    | 106 | 🍑 PEACH | **new automatic REF1 outermost-vertical adjustment, folded into ⚙ Knockdown — owner: "ADD NEW FUNCTION ON THE KNOCKDOWN CURB[,] HAVE REF1 BE THE CODE TO ADJUST THE OUTER MOST VERTICAL OF THE CODE BY [REFERENCING] POINT WITH THE REF1 POINT[,] HAVE SEARCH [RADIUS] BE 3FT."** A DISTINCT tool from the existing REF/single-point-REF workflows above, triggered by the literal token `REF1` (not a generic `REF`/`REF2`/…) and scoped narrowly: it only ever touches the **OUTERMOST (last-stated) V value** of an already-baked RBCB H/V cross-section — never an earlier "mid" step — using a search radius of **3 ft**, wider than the ordinary 1.4 ft REF radius above. Clarified two open questions with the owner before implementing, given this project's long, costly history of "fix the fix" cycles on REF-related Knockdown logic (builds 86-103): (1) **automatic, folded into ⚙ Knockdown** — not a separate button, not limited to the build-105 manual single-point tool; (2) **REF1 only ever does this new thing** — a REF1-coded point is completely excluded from the ordinary REF-vs-Standard/REF-derived-reveal search (`findRefPoints()` now filters out any point whose token is exactly `REF1`), so the two mechanisms never overlap or double-adjust the same point off the same REF1 shot. `isRefPoint` (used by build 105's manual **🎯 REF Knockdown (1 pt)** tool to validate a hand-picked target) is unchanged — REF1 still validates there, since a manual pick is an explicit override with no search-radius ambiguity to worry about. New `applyRef1Adjustment()`: for every non-deleted, non-REF1 point carrying an `RBCB\d*` marker, finds the nearest `REF1` point within 3 ft (`nearestRef1`/`REF1_SEARCH_RADIUS=3`), computes `v=p.Z-ref.Z` (the same sign convention the ordinary REF-derived reveal already uses), and overwrites ONLY that marker segment's LAST `V<n>` token with `V`+`(-v-0.012).toFixed(3)` (the same baseline formula `refKdTmpl`'s own mid-step reveal already uses) — deliberately WITHOUT reapplying any `CURB_KD` per-code offset, since by the time a segment is already baked its original curb-code NAME is gone (replaced by numbers), so there's no code left to look a per-code kd delta up under; reapplying one would mean guessing which code it used to be, exactly the kind of guess this project's standing rule (build 40/47/49/103) argues against — disclosed as a deliberate design tradeoff, not an oversight. Idempotent (an exact-string comparison skips a token that's already correct, so re-running Knockdown twice never double-adjusts or logs a spurious edit) and multi-segment-safe (a point carrying more than one `RBCB` marker, e.g. the build-86 corner-point example, gets each marker's OWN outermost V adjusted independently, exactly mirroring how the rest of Knockdown already treats each marker segment on a point as its own unit). Scoped to RBCB (back-of-curb) only, matching this app's existing "REF-derived reveals are a back-of-curb-only concept" rule for RCFL (see the RCFL bullet below) — a nearby REF1 point never touches an RCFL segment. Runs at the tail of the single `commitKnockdown()` choke point both `applyKnockdown()`'s direct-apply path and the `#kdReviewScrim` review's Apply button funnel through (and, as a result, also automatically after build 105's single-point tool commits) — one wiring point, every Knockdown entry path gets it for free. **A real gap found and fixed while testing, not just a happy-path wire-up:** `applyKnockdown()` was found to bail out early — `hud('no RBCB/RCFL curb codes to knock down');return;` — the instant every RBCB/RCFL marker in the file was ALREADY fully baked (nothing fresh left to knock down), which meant `commitKnockdown()` (the only place the REF1 pass ran from) was never even reached — REF1 would have silently done nothing on a file that was knocked down in an earlier pass, exactly the realistic case a crew would actually use this for (shoot one extra REF1 point next to an already-curbed corner to fine-tune just the outer reveal, without wanting to touch anything else). Fixed by adding a dedicated branch right at that early-return point: if any `REF1` point exists in the file at all (a cheap precheck so the overwhelmingly common REF1-free case pays zero extra cost), `saveState()` then `applyRef1Adjustment()` run directly, and only fall through to the plain "nothing to knock down" hud if that pass, too, changed nothing. Verified end-to-end in a real headless browser: a regression scenario with NO REF1 anywhere (the build-86 multi-segment worked example, `"RBCB3 E R606 RBCB1 B BC R624"`, no REF/REF1 in the file) bakes byte-identical to before this build, with no REF1 mention in the hud; a REF1 point sitting within BOTH the old 1.4ft ordinary-REF radius and the new 3ft REF1 radius correctly skips the REF-vs-Standard review entirely (own code bakes flat Standard, no ambiguity) and THEN gets its outermost V adjusted by the REF1 pass immediately after — two independent mechanisms both firing, exactly as designed, not a conflict; an already-fully-baked 3-lane RBCB point with a REF1 within 3ft gets ONLY its last V token changed (the earlier `V0.0`/`V-0.5` steps confirmed byte-untouched) via the real `⚙ Knockdown` button click through the actual UI; a REF1 point beyond 3ft has zero effect and the point's description is byte-identical before/after; an RCFL point with a REF1 sitting right next to it is confirmed completely untouched (back-of-curb-only, as documented); running the adjustment twice in a row is confirmed idempotent (first pass adjusts 1 point, second pass adjusts 0); a multi-segment point (two separate `RBCB` markers in one description) gets each segment's own outermost V adjusted independently and correctly. Re-ran the existing build-105 regression suite (`test_single_ref_kd.js`/`test_single_ref_kd_3d.js`/`test_regression_compare.js`) and the orbit-zoom suite (build 104) — all pass unaffected, confirming this build's changes don't touch anything outside the Knockdown REF1 path. `index.html`'s inline script still parses clean (`node --check`). |
    | 107 | 🍇 GRAPE | **snap accuracy overhaul — owner: "CAN YOU IMPROVE THE ACCURACY OF THE SNAP AL[L] HAVE THE SNAP WORK ON ANY RENDERD LINES[.] INTERCETING LINE SNAP SHOULD ONLY SNAP WHEN TWO LINE INTERSECT EACH ON PLAN[.] I ALSO WANT TO ON CIRLCAS AND CURVES," linking MxCAD's own OSNAP reference doc.** Three real gaps in the OSNAP engine (`snapPoint`/`pickSegmentForInsert`/`collectSegments`, "Add Point (COGO) canvas pick + CAD snap" section above), all fixed: (1) **snap geometry was straight vertex-to-vertex chords, not the actual rendered line** — a BC..EC curve, an OC tangent-arc corner, and an RT/X/RECT jog chain all draw through extra computed points (`sampleCurve`/`fitTangentArc`/the jog-walk in `strokeFigureMain`) that `collectSegments()` never saw at all, so nearest/midpoint/intersection on a curve silently fell back to a straight chord across it — sometimes tens of feet off the true curve on a real compound curve. (2) **intersection was "apparent"** (build 12's own deliberate original design: two lines extended past their own ends until they cross) — the owner now wants the opposite: a hit only where the two REAL segments actually cross. (3) **no snap onto circles/curves specifically** — a `CIR` figure's or a standalone `⊙ CTR` circle's own center and 4 quadrant points (standard CAD "node"-like geometry, never on any chord) had no way to be targeted at all. Fix, in three parts: **(a)** extracted the exact point-generation walk `strokeFigureMain` already used to draw a figure into a new shared `figurePolylineFromVerts(f,vs)`/`figurePolyline(f)` — a circle's full 72-sample loop, each BC..EC sub-span's fitted arc/spline samples, an OC corner's tangent arc, and every RT/X/RECT synthetic jog point, returned as a plain world-space point array instead of being drawn straight to the canvas; `strokeFigureMain` itself was rewritten to just draw whatever that function returns, so there is now exactly ONE place that decides what a figure's line actually looks like, used by both rendering and the snap engine — no way for the two to drift apart. `collectSegments()` rebuilt on top of it: fine consecutive-pair segments per figure (tagged with a `src` id — see below), PLUS (new) the figure's own CPN/RPN tie lines (`f.links`), PLUS (new) any CPN/RPN tie whose origin isn't part of a figure at all (the same set `drawConnectLinks` draws), PLUS (new) every standalone `⊙ CTR` circle (`circles` array, tessellated at the exact same `radiusFt*0.3048` world radius `drawCircles` itself renders at, so snap matches the picture on screen even though that conversion factor is arguably a pre-existing separate oddity in `drawCircles` — deliberately left untouched, out of scope for a snap-accuracy pass). The pre-existing `collectOffsetSegments()` (curb cross-section offset lanes) is unchanged — still each lane's own straight vertex-to-vertex chords, a known, already-documented (build 27) tradeoff deliberately left alone here given `drawOffsets`'s own extremely fragile, 30-plus-build history (builds 66-100) of subtle correctness bugs in that exact function; duplicating its curve-fit logic for snap purposes was judged not worth the risk this pass. **(b)** `snapPoint`'s intersection stage now requires the crossing point to fall within BOTH segments' real parameter range (`X.t`/`X.u` both in `[-0.02,1.02]`, not unbounded) — a genuine crossing, never an extension past either line's own end; `pickSegmentForInsert`'s matching stage already bounded its OWN segment's `t` but never the OTHER line's `u` — now bounds both. Every segment from every source carries a `src` tag (a figure's own id, `id|off<lane>` for an offset lane, `id|link|<pt>` for a tie, `connect|<a>|<b>` for an unfigured tie, `circle|<i>` for a standalone circle) so the intersection scan can skip a pair sharing the SAME `src` — without this, two adjacent samples of one figure's own fine curve tessellation trivially "intersect" at the sample point they share, which would have manufactured a false self-intersection on literally every curve on screen; this is a NEW failure mode the fine-tessellation change in (a) would otherwise have introduced, caught and fixed in the same pass. **(c)** new `collectCircles()` returns every on-screen circle (`CIR` figures via `circle3`, standalone `⊙ CTR` circles) as `{E,N,Z,r,label}`; `snapPoint`'s endpoint tier (still gated by the same `endpoint` OSNAP checkbox — a center/quadrant point is exactly the same kind of precise "node" geometry a real point already is, so it didn't need a whole new toggle) also tests each circle's center and its 4 quadrant points (0°/90°/180°/270°, matching how the app's own circle tessellation already parameterizes a circle) against the cursor. `pickSegmentForInsert` deliberately does NOT gain a quadrant candidate — `insertPointOnLine` always re-derives the new point's E/N by interpolating between the two REAL vertices it's told to insert between, and a quadrant point isn't between any two real vertices, so there's no valid `(i1,i2,t)` to hand it (a first attempt tried anyway with a placeholder `t=0`, which silently inserted the new point at the WRONG location — caught before shipping, see below). `drawSnapMarker` gained two new marker shapes (a circle+cross for `center`, a diamond for `quadrant`) and the on-screen label/button text/comments were reworded from "apparent intersection" to plain "intersection" throughout. **A real bug caught and fixed before shipping, not just a clean first draft:** the initial quadrant addition to `pickSegmentForInsert`'s endpoint tier set `i1=i2=0,t=0` as a placeholder — since `insertPointOnLine(figId,i1,i2,t)` computes `newE=p1.E+(p2.E-p1.E)*t`, with `p1===p2===vs[0]` and `t=0` this collapses to exactly `vs[0]`'s own position, silently inserting the new point AT vertex 0 instead of at the clicked quadrant — found by re-reading the consuming function before considering the feature done, not by a test failure; removed entirely rather than patched, per the reasoning in (c) above. Verified: (1) a full render-output regression — captured every `ctx.moveTo`/`ctx.lineTo` screen-coordinate call for a scenario exercising all 6 branches (plain line, `CIR` circle, a `BC..EC` curve with an interior `PCC` split, an `OC` tangent-arc corner, an `RT`-chain-into-`RECT`, and a bare-`RECT` `closeL`) on this build vs. the pre-refactor committed file — **byte-identical, 173/173 draw calls**, confirming the `strokeFigureMain`/`figurePolyline` split changed nothing about what's actually drawn. (2) New real-browser feature tests: a circle's center and a quadrant point (deliberately placed away from all 3 real defining vertices) both resolve via `snapPoint` to the correct `type`/`E`/`N`; a standalone `⊙ CTR` circle likewise; two lines with a genuine crossing correctly resolve to `type:'intersection'` at the true crossing point; two SHORT lines whose infinite extensions would cross (the old "apparent" behavior) correctly resolve to `null`/non-intersection now that both segments are bounded; a click on an interior sample point of a `BC..EC` curve's own tessellation (deliberately NOT one of its real vertices) correctly resolves to `type:'nearest'`, never a false self-`'intersection'`; a `CPN`-tied point's tie line is confirmed present in `collectSegments()`'s output. (3) Real-UI (not poked-state) verification: opening **Add Point (COGO) → Pick on canvas**, hovering the real mouse over a circle's center, and clicking correctly fills the dialog's N/E fields with the circle's exact center coordinates via the genuine `startCogoPick`/pointermove/pointerdown pipeline. Re-ran the complete existing regression battery (`test_ref1.js`, `test_single_ref_kd.js`/`_3d.js`, `test_orbit_zoom.js`/`test_orbit_zoom2.js`) — all pass unaffected (the only non-passes are the same pre-existing, already-documented Google-Maps-network-block console noise these suites have always carried, unrelated to this change). `index.html`'s inline script still parses clean (`node --check`). |
    | 108 | 🍊 ORANGE | **fix "SNAP NOT WORKING ON OFFSET LINES" — the owner's terse follow-up right after build 107 shipped.** Build 107 deliberately left `collectOffsetSegments()` (the curb cross-section offset lane lines' own snap geometry) as straight vertex-to-vertex chords, disclosed at the time as a known tradeoff given `drawOffsets`'s 30+-build fragility history. Confirmed empirically this was the actual root cause, not a vague complaint: built a synthetic RBCB run with a real `BC..EC` curved offset lane and compared the OLD chord (straight BC-to-EC) against the actual rendered curve at its own midpoint — the chord sat **244px away** from the true curve at the tested zoom, far outside every snap tolerance (`TOL_NEAR=8`, `TOL_MID=11`, `TOL_X=14`), so hovering anywhere near the visibly-curved green offset line found nothing to snap to at all. A dead-straight offset lane (the common case) still worked (confirmed both before and after this fix), which is why the report reads as a blanket "not working" rather than "only broken on curves" — a user hovering a curved corner (a very common real shape for a curb run) gets zero snap and reasonably generalizes that offset-line snap is broken outright. Fix: extracted `drawOffsets`'s own per-lane point-walk (straight segments, `curvedOffsetPts` through a `BC..EC` span, `offsetTangentArc` through an `OC` corner, build 99's gap/bridge/cap rules for a lane a callout temporarily drops) into a new shared `offsetLaneChains(all,per,cont,bcAt,ecAt,ocAt,L)` — returns the lane's actual drawn geometry as world-point chains (a chain breaks only at a real `SO`, exactly like the draw loop) instead of calling `ctx.moveTo`/`lineTo` directly. `drawOffsets` now just walks whatever this returns and draws it (unchanged rendering, byte-verified); `collectOffsetSegments()` walks the SAME chains and builds fine snap segments from consecutive chain points instead of one chord per lane — the exact same single-source-of-truth pattern build 107 already used for `figurePolyline`/`strokeFigureMain`, just applied to the one function build 107 had explicitly left out. No changes to `offsetPerCont`/`laneOffsetArrays` themselves (the fragile build-94-100 gap/bridge/value-change machinery) — this only changes how their OUTPUT gets turned into a drawable/snappable shape, reusing that output identically in both places. Verified: (1) a full render-output regression (every `ctx.moveTo`/`ctx.lineTo` call, a scenario with a straight offset run, a `BC..EC` curved offset run, and an `OC` tangent-arc offset corner, pre- vs. post-fix) — **byte-identical, 142/142 draw calls**, confirming `drawOffsets`'s actual on-screen output is completely unchanged. (2) The same curved-lane scenario re-tested for snapping: hovering the real curve's own midpoint-tessellation sample now resolves via `snapPoint` to `type:'nearest'` at that exact point (sub-0.001ft error), where before the fix the chord-only geometry left it far outside tolerance; offset-segment count for a 3-figure scenario (straight + curve + OC corner) rose from 10 (old chords) to 29 (new tessellated segments) — expected, not a sign of anything spurious, matching exactly the extra curve/arc detail now being captured. (3) Straight-lane offset snapping (the pre-existing, already-working case) re-confirmed byte-behavior-identical — midpoint and nearest tiers still resolve correctly on a plain straight RBCB offset run. Re-ran the complete build-107 regression battery (`test_render_regression.js`, `test_snap_features.js` — circle center/quadrant, standalone circle, genuine intersection, rejected extended-only intersection, curve self-intersection avoidance, CPN tie segments) plus the existing Knockdown/REF1/orbit-zoom suites (`test_ref1.js`, `test_regression_compare.js`, `test_single_ref_kd.js`/`_3d.js`, `test_orbit_zoom.js`/`test_orbit_zoom2.js`) — every one passes unaffected (the two REF1 suites' own strict per-script error filter still flags the same pre-existing, already-documented `ERR_CERT_AUTHORITY_INVALID` console noise as a hard failure the way it always has, unrelated to this change — every actual assertion in both prints `true`). `index.html`'s inline script still parses clean (`node --check`). |
    | 109 | 🍋 LEMON | **fix a real Civil3D 2024 import failure — the owner uploaded their own job file (`TOPO_COMBINED_-_EDITED-SEP15.fbk`, exported by this app) and a screenshot of Civil3D's own import error: "File ... Line 490, Error: Unrecognizable input. (Improper number of parameters)" with Yes/No/Cancel to abort/ignore/ignore-all.** Line 490 of the uploaded file was exactly a build-84 `REF_HIDE` marker line (`"-- NEZ 4097 ... \"REF\""`) — confirming build 84's core assumption ("any FBK/CAD reader silently skips a line it doesn't recognize, the same way it skips a `Deleted <stamp>` archive line") was WRONG for a real Civil3D 2024 import: instead of skipping an unrecognized `-- `-prefixed line, Civil3D throws a BLOCKING per-line error dialog. This file has **407** such hidden REF lines (confirmed via grep) — meaning a real import of this file would pop that same dialog 407 times unless the owner clicked "Cancel" (ignore this and all subsequent) on the very first one, an extremely disruptive, easy-to-get-wrong workflow for a feature whose entire point was to be invisible/frictionless. Tried to find Civil3D's own documented FBK comment-line syntax to fix the marker itself rather than remove the feature, but every Autodesk domain (`help.autodesk.com`, `www.autodesk.com`, `forums.autodesk.com`, `docs.autodesk.com`) is blocked from this sandbox (the same standing limitation already documented under the RT/X/RECT vendor-doc section) and a web search turned up no independent source stating the exact accepted syntax — so, per this project's own standing rule against guessing at something the data (or, here, the actual target software) doesn't confirm, the fix does NOT try a different unverified marker. Instead: **build 109 stops writing REF_HIDE entirely.** A pure REF shot now exports as a perfectly ordinary line — identical in shape to every one of the other ~7000 lines in this exact file that DID import fine per the report — sacrificing the "hidden from CAD" cosmetic goal (REF points will now show up as plain visible points in Civil3D) in exchange for an import that actually works, which is unambiguously the higher priority once "hidden" turned out to mean "breaks the import." `REF_HIDE`/`deHide()`/`refHidden` are all KEPT on the READ side (`parse()`) so a job file exported by an OLDER build (84-108) — like the one the owner just uploaded — still loads correctly; `isPureRefDesc()` is deleted as now-genuinely-dead code (its only two call sites, both on the WRITE side, are gone). `exportFBK`'s step 2d is flipped from "hide a pure REF, un-hide a now-multi-code one" to a pure **self-heal**: it now only ever STRIPS a leftover `REF_HIDE` marker off any REF point that still has one from an older export (never adds one), so simply re-opening and re-exporting an already-broken job file fixes it — no separate "unhide" tool needed, and no user action beyond a normal export. `finalLine()` (used to rebuild an edited point's line, e.g. a Rod HT correction) got the matching simplification: it now only ever strips a leftover marker when present, never restores one. The step-3b end-of-file safety-net dump for standalone/COGO REF points was simplified the same way (always plain `NEZ`, no hide branch). Verified end-to-end against the owner's OWN real uploaded file, not a synthetic reproduction: parsing it directly confirmed 439 total REF points, 407 of them (exactly matching the grep count) flagged `refHidden:true` on load; exporting it through the real `exportFBK()` pipeline (Blob intercepted directly, not a real download) produced **zero** lines starting with `"-- "` anywhere in the 7502-line output; re-parsing that exported output confirmed all 439 REF points survive with `refHidden:false` on every one (self-healed) and the figure count unchanged at 618 both before and after, zero console errors. A separate synthetic test confirmed the forward-going behavior on a FRESH (never-hidden) file: a plain pure-REF shot (`"REF"`) now exports as an ordinary `F1 VA ... "REF"` line with no marker at all, and a multi-code REF shot (`"REF RCFL1 B"`, already always left untouched) is unaffected. Re-ran the complete existing regression battery (`test_ref1.js`, `test_regression_compare.js`, `test_single_ref_kd.js`/`_3d.js`, `test_orbit_zoom.js`/`test_orbit_zoom2.js`, plus build 107/108's own `test_render_regression.js`/`test_snap_features.js`/`test_offset_render_regression.js`) — every one passes unaffected (none of this touches Knockdown/REF1/snap/orbit logic at all, only how a REF line is written on export). `index.html`'s inline script still parses clean (`node --check`). **Open item the owner should confirm:** whether Civil3D's own "Deleted `<stamp>`" convention (the OTHER marker this project has relied on since early builds, for archiving a deleted point) also throws this same error — the uploaded screenshot only showed the FIRST error encountered (line 490, a REF_HIDE line), so it's not yet confirmed whether later dialogs (for other `-- ` lines, or possibly `Deleted` lines too) also appeared. If the owner reports `Deleted` lines ALSO throw this error, that would need the same kind of fix — flag it if so, rather than assuming it's fine by analogy alone (the same assumption that turned out to be wrong for `REF_HIDE`). |
    | 110 | 🍉 WATERMELON | **fix `finalLine()` silently "un-reversing" every genuine Face-2 shot's HA/ZA on export — the owner had a QC pass done on two real job files (`TOPO_PASCAL-EDITED.fbk` vs. a combined `TOPO_COMBINED_-_EDITED-SEP15.fbk`) that found 7 points (11331/11399/11428/11461/11465/11467/11471) with different HA/VA between the two, both still labeled `F2 VA` in both files, confirmed as an EXACT reciprocal-face transformation (HA shifted precisely 180.00000°, VA transformed to exactly 360°−VA) — and asked to look at every area in the app where an angle on a shot could get messed up this way.** Root cause, confirmed with a standalone numeric trace before touching any code: `parse()` (and `applyRawLine()`, the raw-FBK-code-editor path) both correctly flip a genuine Face-2 reading — `if(t[0]==='F2'&&za>180){za=360-za;ha=(ha+180)%360;}` — into its Face-1-equivalent form the moment the file loads, and `p.ha`/`p.za` are stored INTERNALLY in that corrected form from then on (the Inspector's own HA/ZA fields, `deg2dms(p.ha)`/`deg2dms(p.za)`, deliberately show this same corrected value for editing — that part was always fine). But `finalLine()` — the single function behind BOTH the "Review/edit FBK code" line preview and the real file export — took a completely different, buggy shortcut for every `F1`/`F2 VA` line: it always wrote `t[3]=deg2dms(p.ha)` and `t[5]=deg2dms(p.za)` straight from those already-corrected internal values, while leaving `t[0]` (the original `F1`/`F2` face token) untouched from the raw source line. For an ordinary Face-1 shot this is harmless (F1 never gets flipped, so `p.ha`/`p.za` already equal the raw values). For a genuine Face-2 shot with a raw ZA over 180°, though, this silently reversed the parse-time correction on **every single export**, of **every** untouched Face-2 point in the file — not just the 7 the owner's QC pass happened to diff — because it wrote the CORRECTED angle back out under the UNCHANGED `F2` label, producing exactly the "HA+180°, ZA=360−ZA vs. the original" signature the QC pass found. Traced this numerically first (a raw `F2 VA` shot with HA 45°/ZA 250.5432° parses to the corrected 225°/110°, and the old `finalLine` exported it right back out as `F2 VA ... 225 ... 110` — byte-for-byte the same transformation the owner's report described) before writing any fix, confirming this is the actual mechanism, not a guess. This matters for real use even though re-loading the app's own export back into the app itself computes the same N/E/Z either way (the correction is its own inverse, so the app's `za>180` gate never double-fires on its own re-parse) — the danger is any OTHER FBK-reading software (Civil3D, the original data collector, or a QC diff like the one the owner ran) that expects `F2` to mean "still needs the standard correction": it would see an already-corrected, no-longer->180° ZA under an unchanged `F2` label and either silently skip a correction it should apply, or (if it flips unconditionally rather than gating on ZA like this app does) undo the app's own correction and land back on the wrong, pre-correction angle — a real, silent position error in whatever consumes the exported file. Fix: `finalLine()` now re-derives, fresh from the untouched `RAW[p.srcLine]` text every time (never from any stored per-point flag), whether THIS line's own original face/ZA combination would have triggered the parse-time flip (`const flipped=t[0]==='F2'&&dms2deg(+t[5])>180`) — a fixed property of the source line's own original text, completely independent of whether the point has since been edited — and un-applies that same transformation to the CURRENT `p.ha`/`p.za` before serializing (`outHa=flipped?(p.ha+180)%360:p.ha; outZa=flipped?(360-p.za)%360:p.za`). An untouched point's corrected value un-flips right back to its original raw appearance (byte-for-byte numerically, modulo the same DMS-string round-trip precision `id`/`sd` already had); a genuinely edited Face-2 point (a rod-height fix, a coordinate edit, or a direct angle edit in the Inspector) still gets serialized correctly — the edit lands in the SAME raw-Face-2-looking convention (ZA still >180) the source line used, so it reduces to the right position whether re-parsed by this app or read by any other tool that follows the standard reciprocal-face convention. Verified with the REAL extracted `finalLine`/`dms2deg`/`deg2dms` source (not a reimplementation) against 4 cases: an untouched genuine Face-2 shot (raw ZA>180) now round-trips its HA/ZA back to the original raw values, where the old code exported the wrong, reversed pair; a plain `F1` shot is completely unaffected (never flips, matching before); an `F2`-labeled shot whose raw ZA was already ≤180 (never needed the flip in the first place) round-trips unchanged either way; and a genuinely EDITED Face-2 shot (Inspector ZA changed from the corrected 110° to 105°) exports as a proper raw-Face-2-looking line (ZA still >180) that re-parses back to exactly the edited 105°, not the original 110° and not a double-flip. Also grepped every other `deg2dms(p.ha)`/`deg2dms(p.za)` call site in the file to confirm `finalLine()` was the only place with this bug — the Inspector's own HA/ZA edit fields (correctly showing the corrected value for editing) and the `moveTo`/edit-log message (cosmetic only, never exported) were both already fine and untouched. `index.html`'s inline script still parses clean (`node --check`). |
    | 111 | 🥭 MANGO | **new ↓ Export DXF button** — the app could export FBK/CSV but never a drawing file, so getting the linework into CAD meant re-importing the FBK/CSV and re-tracing every curve/circle/curb offset by hand. `exportDXF()` writes a plain ASCII (R12-style) DXF with just an `ENTITIES` section — no `HEADER`/`TABLES` needed, since AutoCAD/Civil3D auto-creates any layer an entity references — X=Easting, Y=Northing, Z=Elevation throughout (the standard state-plane CAD convention, matching how a PNEZD point file already gets consumed downstream). Every non-deleted point gets a `POINT` entity (layer `POINTS`/`CONTROL-POINTS`) plus a `TEXT` label using `pointLabelText(p)` — the exact same string the 🏷 Labels toolbox already shows on screen, so the DXF labels match whatever the owner currently has configured (falls back to the bare point id if every label checkbox is off, so a point is never unlabeled in the DXF). Every figure's line is written via `figurePolyline(f)` — the SAME already-verified (build 107) function rendering and snap both use for a figure's actual tessellated geometry — as either a `CIRCLE` entity (when the figure IS a circle) or a 3D `POLYLINE`/`VERTEX`/`SEQEND` block (real per-vertex Z, so a curve's elevation profile survives, not just its plan shape) on a layer named `LINE-<code>`; CPN/RPN ties (both a figure's own `f.links` and any tie whose origin isn't part of a figure at all, mirroring `drawConnectLinks`'s own two-source logic) become `LINE` entities on layer `TIES`; standalone `⊙ CTR` circles become `CIRCLE` entities on layer `CIRCLES`. The curb offset cross-section lane lines are written the same disciplined way — by calling `offsetPerCont`/`offsetLaneChains` directly, the exact functions `drawOffsets`/`collectOffsetSegments` already use (build 94-100/108's hard-won gap/bridge/curve machinery) — as `POLYLINE`s on layer `OFFSET-<code>`, rather than re-deriving that geometry a third time and risking yet another subtle offset bug in a brand-new code path. Deliberately reused every existing, already-battle-tested geometry function instead of writing new tessellation/offset logic, given this project's own long history of exactly that class of bug. Verified end-to-end in a real headless browser (not a reimplementation) against a synthetic job exercising every entity type at once — a plain 2-vertex line, a `BC..EC` curve, a lone 3-shot `CIR` cluster, and an `RBCB1` curb run with a real `H/V` offset template through its own `BC..EC` span: the exported DXF starts with `SECTION`/`ENTITIES` and ends with `ENDSEC`/`EOF`; exactly one `POINT` and one `TEXT` per parsed point; the `CIR` cluster produces a `CIRCLE`; the straight line and the curve both produce a `POLYLINE` with a matching `SEQEND` and more than 2 `VERTEX` records for the curve (confirming real curve tessellation came through, not a straight chord); the `RBCB1` run's `H/V` template produces a real `offsetLaneChains` chain that shows up as an `OFFSET-RBCB1` polyline; zero `NaN`/`undefined` anywhere in the output; zero console errors beyond the pre-existing, already-documented map-tile network block. A second synthetic test confirmed a `CPN` tie between two figures exports as a `LINE` entity on the `TIES` layer. `index.html`'s inline script still parses clean (`node --check`). |
    | 112 | 🍎 APPLE | **added the City of Saint Paul logo to the top-left toolbar** — owner: add `https://www.governmentjobs.com/AgencyPages/stpaul/agencyImages/download/stpaul-logo-vertical-sky-tinted-blue.png` to the top-left corner. Added directly as an `<img class="brandLogo">` inside the existing `.brand` div (which already reads "Saint Paul · Public Works / FBK Canvas" — this app is the city's own internal tool, so its own city logo belongs there), switching `.brand` from a single vertical flex column to a horizontal row (`flex-direction:row;align-items:center;gap:8px`) with the logo on the left and the existing two text lines now wrapped in a plain `<div>` so they keep stacking vertically next to it. `.brandLogo{height:30px;width:auto}` sizes the logo to the toolbar's own height without distorting its aspect ratio. **Verification is genuinely partial, disclosed rather than assumed:** confirmed the HTML/CSS is structurally correct — `node --check` passes, the `.brand` flex layout renders with the logo and text side by side with no layout breakage, zero console errors — but this sandbox's own network policy could not actually fetch the image (`naturalWidth`/`naturalHeight` both came back `0`, the same "loaded, but failed" signature the Street View sections above document for Google's domains), so the ACTUAL logo artwork — whether it looks right at 30px, whether its own aspect ratio/whitespace looks good next to the existing text — is unverified from here, the same standing caveat every external-asset feature in this app carries. The owner should confirm the real image renders and looks right in their own browser. |
    | 113 | 🍌 BANANA | **iPad: `.fbk` files no longer greyed out in the Load FBK picker** — every iPadOS browser (Edge included) uses WebKit's file picker, which maps `accept` extensions to system file types (UTIs); `.fbk` has no registered UTI, so `accept=".fbk,.txt"` greyed .fbk files out. On iOS/iPadOS (detected via `iPad/iPhone` UA, or `Macintosh` UA + `maxTouchPoints>1`, since iPadOS reports a desktop UA) the `accept` attribute is removed from `#fileInput` at startup; desktop keeps the filter. The loader never checked the extension anyway (reads any file as text). Verified in headless Chromium: iPad-emulated context (maxTouchPoints 5) → `accept` removed; desktop → `.fbk,.txt` unchanged. Real-iPad confirmation still needed. |
    | 114 | 🍓 STRAWBERRY | **Un-Knockdown now strips a REF-applied reveal off back-of-curb shots and restores the curb code** — owner: "when using un-knockdown make sure all the back curb shot[s] that had ref applied remove it and use the curb code to restore curb codes." A REF-derived bake (`refKdTmpl`) only rewrites a template's `V-0.5` reveal and its final V (REF1 can rewrite the final V too), so its text never exactly matches any `CURB_BOC` template — Un-Knockdown's tier-2 exact reverse-match sent every such point to "Left untouched" whenever it had no session `kdInfo` (e.g. a file knocked down, exported, and reloaded). New `refRevBOC(run)`: a code is REF-consistent when it has the same step count and identical H steps, and every V matches except the ones REF/REF1 may rewrite (the template's `V-0.5` slot and its last V); ties go to the code with the most exact V matches, and a remaining tie (`RD`/`RDPRK`, `LD`/`LDPRK`) is still left untouched. That is enough to tell a code family apart (e.g. `R612` vs `R112`/`R812`), because each family member has its own fixed mid-V and REF only rewrites `-0.5`. RBCB only (REF is back-of-curb only; RCFL still needs an exact match). Tier 2 also now reverts **each RBCB/RCFL marker segment on a point separately** (it used to convert only the first H/V run on a multi-coded point), and "Clear code" now clears exactly the unresolved run(s), leaving a converted segment on the same point alone. Converted rows that had a REF reveal are tagged "(REF reveal removed)" in the report. Tier 1 (this session's own knockdown, `kdInfo.orig`) is unchanged. Verified in headless Chromium: bake via real `applyKnockdown()` with REF points next to `R612`/`R624`/multi-coded `RBCB3 E R606 RBCB1 B BC R624`, clear `kdInfo` to simulate a reload, then `revertKnockdown()` → all restored to `RBCB B R612` / `RBCB R624` / `RBCB3 E R606 RBCB1 B BC R624`; a std-baked `L112` and `RCFL1 R612` still convert exactly; `RD` stays untouched; a REF1-shaped run (only last V changed) → `R612`; a second run is a no-op; partial-skip clear removes only the unresolved run. Zero page errors. |
    | 115 | 🍒 CHERRY | **🎯 REF Knockdown (1 pt) reworked** — owner: "when using, clear any H/V on the curb and leave any stacked code on the point, only edit what's tied to the curb; let the tool ref any point, but ask the user to select the FL vertical first, then ask skip or select to adjust the edge-of-travelway vertical." New flow: click the RBCB point → click **any** point (not just a REF shot) for the flow-line (FL) vertical → a dialog (`#refKdScrim`) shows the curb code it will use per RBCB segment (own code; else recovered from that segment's baked H/V via the now module-level `refRevBOC`/exact match; else borrowed from the nearest same-marker code, with a side-conflict note; editable dropdown either way), the FL V, and the edge-of-travelway choice: **📍 Pick point** (any point) or **Skip** (keep the code's own standard gutter slope off the new FL), plus a live result preview. Apply replaces only each RBCB segment's old H/V tokens and curb code with the new template (`singleKdTmpl`: FL = template's second-to-last V, edge = last V, both `refZ − ptZ − 0.012`, the same formula refKdTmpl/REF1 use); B/E/BC and any other stacked code (RWLK1 B etc.) stay exactly where they were. RCFL-only points are rejected (FL/edge reveal is back-of-curb only). The automatic REF1 pass is not run by this tool so it can't overwrite a hand-picked edge. Esc while picking the edge returns to the dialog; Esc elsewhere cancels. Undo works; kdInfo is set so Un-Knockdown's session restore still works. Verified in headless Chromium (real button + real canvas clicks for the first case): `RBCB B BC R624 RWLK1 B` + FL pt (ΔZ −0.5) + skip → `RBCB B BC H-0.5 V0.0 H-0.67 V-0.512 H-2.67 V-0.392 RWLK1 B`; an already-baked stacked `RBCB3 E …(R606) RBCB1 B BC …(REF-baked R624) RWLK E` recovered R606/R624, re-baked both with FL+edge picks, `RWLK E` untouched; a bare `RBCB B` borrowed R612 from the next point; RCFL-only point rejected; Undo restored. Zero page errors. |
    | 116 | 🥝 KIWI | new **📜 FBK code** floating panel — owner: "add a floating panel to view the fbk file code and function when select point the map it scroll to the line on the code and allow it to be editable." A draggable (header) / resizable (corner) panel listing every line of the loaded file as it stands now (point lines via `pointFbkLine`, so edits show live; inserted/COGO/CSV points with no source line listed at the end with a `+` gutter). Selecting a point on the canvas scrolls to and highlights its line; selecting a figure highlights all its vertex lines; box-select highlights those points. Click a point line → selects that point and zooms to it. Double-click any line to edit in place (Enter applies, Esc cancels): a point line goes through the existing `applyRawLine` (validated on a copy first — an invalid line is refused and the editor stays open); any other line (JOB/STN/BS/PRISM/comments) edits `RAW[L]` directly and exports as typed (setup lines are not re-reduced until reload — the hud says so). `RAW` is now part of the undo/redo snapshot so raw-line edits undo. Find box (Enter = next match). Rows are virtualized (only visible rows in the DOM) and only re-rendered when something changed, so a 7000-line job scrolls smoothly. Double-click is detected by hand because the first click re-renders the rows. Verified in headless Chromium with a 306-line synthetic job: canvas click on pt 250 scrolled the panel to and highlighted line 157; clicking a line selected that point; editing a point line changed `p.desc` and the inspector; a garbage line was refused; a JOB-line edit showed up in the real `exportFBK` output and Undo restored it; figure selection highlighted all 300 vertex lines; typing in the find box didn't trigger tool shortcuts; header drag moved the panel; at 390px wide the panel stays on screen. Zero page errors. |
    | 117 | 🍌 BANANA | **every pop-up and floating toolbox is movable** — owner: "have all pop up panel and tool movable." New shared `makeDraggable(el,handle,container)`: drag the handle to move the element via the CSS `translate` property (stacks on top of the element's existing centering/position/transform, so nothing else about its layout changes); buttons/inputs/labels inside a handle still click normally; the element is clamped fully inside its container (viewport for dialogs, the `.stage` canvas area for toolboxes) so its buttons can't be dragged off-screen; double-click the handle to put it back; positions last for the session (a dialog reopens where you left it). Wired to all 13 `.scrim .modal` dialogs (handle = their `h4` title bar), the tool column (new ⠿ `#toolsGrip`), the legend (whole box), the OSNAP and Labels boxes (their `.sbTitle`, given `pointer-events:auto`), and the 3D VERT EXAG bar (new ⠿ `#vexGrip`). The build-116 FBK code panel already had its own header drag and is unchanged. Help → Getting Started gained a "Moving panels" bullet. Verified in headless Chromium with real mouse drags: all 13 dialogs wired; Go-to-point dialog moved, still worked, reopened at the moved position, double-click reset it; Help's ✕ inside its title bar still closed it; a far drag clamped at the viewport edge with Cancel still clickable; legend, tool column, Labels box, OSNAP box (during COGO pick) and VERT EXAG bar all moved; tool buttons, label checkboxes and canvas point selection still worked afterward. Zero page errors. |
    | 118 | 🍇 GRAPE | **FBK code panel can be edited like Notepad** — owner: "FBK code be able to edit like note pad." New **✎ Edit as text** button in the 📜 FBK code panel swaps the line list for one plain `<textarea>` (`#fbkPanelTA`) holding the whole file as it stands now (same lines as the list, added points at the end): type, paste, cut, add/delete lines, Tab inserts a tab. **Apply / Ctrl+S** (`fbkTextApply`): trims the common unchanged prefix/suffix; if the line count is the same, each changed line is applied on its own (point lines via `applyRawLine`, others into `RAW`) — every changed point line is validated on a copy first and nothing is applied if any is invalid (bad line numbers shown). If lines were added or removed, after a confirm the whole text is re-read with `parse()` like opening it fresh — previously deleted points (matched by kind+id) keep their deleted mark, the 2D view is restored, figOrder/figExtra/figNEZ reset like a load, and Undo (one `saveState` first) brings back the previous state. **Revert** reloads the current text; a ● modified status shows unapplied typing; leaving text mode or closing the panel with unapplied typing asks first. Selecting a point on the map scrolls the text to its line (follow on, not while modified); clicking a line in the text selects its point (only while line count is unchanged). **Pre-existing bug fixed:** the main keydown handler ran app Undo/Redo on Ctrl+Z/Y and letter tool shortcuts even while typing in a textarea (only `<input>` was excluded) — it now returns early for any INPUT/TEXTAREA/SELECT/contentEditable target, so typing never switches tools and Ctrl+Z is the text box's own undo (also fixes the Review/edit FBK code modal). Verified in headless Chromium on a 306-line synthetic job: text mode shows 306 lines; canvas selecting pt 250 scrolled to its line; typing `o` in the text left the tool mode unchanged; Ctrl+S applied a desc edit to pt 250; a garbage line was refused with its line number; a JOB-line edit landed in RAW; adding an NEZ line re-read the file (302→303 pts, the new point present, deleted pt 120 still deleted, pt 250's edit kept) and Undo restored it; clicking a text line selected that point; `p` outside the text still switched to pan; back-to-list works. Zero page errors. |
    | 119 | 🍊 ORANGE | **reorder a line by picking its points on the map** — owner: "when editing line add option to reorder by selecting point." New **🔢 Pick order on map** button in the line editor (`inspectFig`): click the figure's own points on the canvas in the wanted draw order (`ordPick={figId,seq}`, handled in pointerdown before the 3D branch so it works in 2D and 3D). Each pick gets a numbered gold badge on the map joined by a dashed gold path, unpicked points get a faint ring, and vertex rows show a `→n` tag. Clicking a non-member point is refused with a hud message; clicking an already-picked point rolls the sequence back to it; **↶ Undo last**; it auto-applies once every vertex is picked, or **✓ Apply now** puts the unpicked rest after the picks in their current order. Applies through the same `figOrder` path as ▲▼/drag (`saveState` first, so Undo works; export/cross-setup NEZ handling unchanged). **Esc** or the button cancels; loading a file or switching to a non-view tool clears it. Verified in headless Chromium with real canvas clicks on a 5-point line: picking 104,102,(rollback),102,100,103,101 auto-applied to `104,102,100,103,101`, Undo restored `100..104`, a partial pick (103,101 + Apply now) in 3D gave `103,101,100,102,104`, a non-member point was refused, Esc cancelled. Zero page errors. |
    | 120 | 🍓 STRAWBERRY | **fix edits disappearing around the FBK code editors** — owner: "when I use FBK code editor it made edit disappear." Three real causes, all fixed: (1) **a line typed in an editor was frozen verbatim (`rawOverride`)** — any later change to that point (drag-move, Knockdown, Inspector edit) was ignored in the export/code view, and the tools that did reset it (desc edits, Knockdown, UGW, Inspector) rebuilt the line from the ORIGINAL file line, so a typed NEZ coordinate edit was thrown away. New `ptSig(p)` is stored when a line is typed (`p.rawSig`); `finalLine` returns the typed line only while the point still matches it, otherwise it uses the typed line as the base and writes the point's current fields in (NEZ lines now rebuild id/N/E/Z for an edited point; the old reset-to-file-line calls were removed). (2) **FBK code panel inline edit was lost** if you clicked away (canvas, another row, a button) or double-clicked another line — now any press outside the edit box, starting another edit, closing the panel or switching to text mode applies it first (an invalid line stays open with the hud warning); Esc still cancels. (3) **Review/edit FBK code modal discarded typing with no warning** on Esc, Cancel or a backdrop click — including a text-selection drag released outside the box. It now asks before discarding, and a backdrop click only counts if the press also started on the backdrop. Verified in headless Chromium: a typed VA line then a drag-move keeps the typed text and exports the moved angles (re-parses to the moved N/E); a typed NEZ coord edit then a desc edit keeps the coord (was reverted to the file value); panel edit + double-click another row / click on canvas both apply; Esc cancels; modal Esc with changes prompts and stays open; drag-out doesn't close it; earlier panel/text/drag/pick-order tests still pass. Zero page errors. |
    | 121 | 🍑 PEACH | **FBK code panel: select a line and jump to it** — owner: "when using FBK code in edit mode have it have the ability to select and jump to line." New **line #** box in the 📜 FBK code panel header (`#fbkPanelGoto`, works in list and text mode; **Ctrl+G** in the text box fills it with the current line and focuses it): Enter jumps to that line, selects it, and on a point line selects that point and zooms the map to it (`fbkPanelGoto`). In text (edit) mode, clicking a line now also zooms the map to its point (was select + flash only), and moving the caret with ↑/↓/PgUp/PgDn/Home/End follows along (200 ms debounce); the current line gets a gold highlight band (`#fbkPanelTAHL`, tracks scroll). Selecting a point on the map selects its whole line in the text (when the text box isn't focused). Find now works in text mode too (Enter = next match after the caret; Ctrl+F focuses it). Point linking still needs the line count unchanged (add/remove lines → Apply first; the hud says so). Verified in headless Chromium on the 306-line synthetic job: list-mode goto 157 → pt 250 selected and map moved; Ctrl+G focused the box; text goto 10 → whole line selected, pt 103 selected, band shown; ↓ → pt 104; find "F1 VA 250" → line 157; canvas click on pt 200 → its line selected in the text. Zero page errors. |
    | 122 | 🍌 BANANA | **line editor: add a NEW point after a chosen point, in 2D or 3D, auto-numbered** — owner: "when selecting line for edit have it that I can edit in 3D and have the ability to add point: ask the user to select the point that it will add after, then select a point on screen to create new point by using snap or keying it in; automate the point number so no conflict arises." New **➕ Add new point after…** button in `inspectFig` (shown in 2D and 3D; `npAdd={figId,afterIdx,stage}`): step 1 click the line's point the new one goes after (must be on that line); step 2 click where it goes — 2D uses the full OSNAP engine (`snapPoint`, OSNAP box shown), 3D uses new `snap3D` (nearest point, else nearest spot on any drawn line via screen projection, keeping real Z) — or press **Enter** to key in. A dialog (`#npScrim`) then shows the "goes after" dropdown (incl. "at the start"), 📍 re-pick buttons, N/E/Z, and **New point #** pre-filled with `getNextPointNumber()`; a number already in use is flagged red and Apply is disabled. Apply goes through `insertCogoPoint` (now accepts `cogoCtx.newId`, returns the new index) so the figure code, B/E hand-off and export placement are the same as Insert by COGO. Esc steps back/cancels. Also now available in 3D: **＋ Add existing point to line** (its click handling moved ahead of the 3D branch) and **◈ Insert by COGO**. Verified in headless Chromium with real canvas clicks on the 306-line synthetic job: 2D pick after pt 101 → snap on pt 300 filled N/E/Z, id 400 auto, typing 100 disabled Apply, applied → order `100,101,400,102…`, export wrote `NEZ 400 …` right after pt 101's line; 3D after last pt 399 + Enter + keyed coords → pt 401 got `RBCB E` (E moved off 399); 3D endpoint snap on pt 250 filled its Z; Cancel cleared state; earlier panel/text/pick-order tests still pass. Zero page errors. |
    | 123 | 🍇 GRAPE | **3D snap now reaches the curb offset lane lines** — owner: "the snap [is] not working in 3D on the offset line." Build 122's `snap3D` (used by ➕ Add new point after… in 3D) only checked real points and each figure's own `figurePolyline` — the green H/V offset lanes were never candidates, so hovering one found nothing. `snap3D` now also walks `collectOffsetSegments()` (the same offset geometry 2D OSNAP uses, build 108 — straight, BC..EC curve and OC arc alike), re-projecting each segment's world `E/N/Z` with `P3` (the same projection `drawOffsets` draws with in 3D): an offset lane vertex within 10px snaps as `endpoint · <code> offset`, otherwise the nearest spot on a lane within 8px snaps as `nearest · <code> offset`, keeping the lane's own Z (base Z + V). Real points still win first. Verified in headless Chromium: a synthetic `RBCB B H-1 V0.0 H-1.17 V-0.5` line in 3D, hovering 37% along an offset lane snapped to exactly that world spot (E 5018.500 / N 5001.000 / Z 100.185) and clicking filled the dialog with it; the build-122 test (2D snap, 3D key-in, 3D endpoint snap) still passes. Zero page errors. |
    | 124 | 🍊 ORANGE | new **🔢 Dup #** toolbar button: check and fix duplicate point numbers — owner: "add tool to check and fix duplicate point numbers." `findDupGroups()` groups every live (non-deleted) point by its point #; if none share one it just says so. Otherwise a review dialog (`#dupScrim`) lists each duplicated # with every point using it (file line, kind, description, N/E/Z, ⌖ zoom). Exactly one point per group keeps the number: the first control point if the group has one (STN/BS lines refer to control points by #), otherwise the first in file order. Every other point is pre-filled with the next free number (`dupAutoNumber`, starting at `getNextPointNumber()` and skipping every number in use); each is editable, or tick **Delete** for a true duplicate shot. Groups whose # is used on a STN/BS line or in a CPN/RPN token are flagged "keep the right one". Typed numbers are checked live — a blank or still-clashing number turns red and Apply stays disabled. **Auto-number** refills, **Cancel**/Esc/backdrop closes with nothing changed. Apply goes through `saveState` (Undo works), sets `p.id` + `p.edited` (renamed shots/NEZ export with their new # via `finalLine`) or `p.deleted` (archived as Deleted on export), and logs each edit. Verified in headless Chromium with a synthetic file holding 4 duplicate groups (shot vs control pt 2, shot vs NEZ pt 100, two shots 101, two identical shots 105): the control points kept 2/100, the others got 106/107/108, a typed clash with 100 was flagged and blocked Apply, Delete on the second 105 archived it; the exported FBK re-loaded with zero duplicates and the renamed ids on their original lines. Zero page errors. |
    | 125 | 🍓 STRAWBERRY | **🔢 Dup # now classifies repeats instead of flagging every one** — owner supplied a written duplicate-check spec: a repeated point # is usually normal in a field book, and only a # used for two DIFFERENT things is a problem. Build 124 flagged every repeat, so face 1/face 2 pairs and repeat sets would have been renumbered. New `classifyDups()`: points sharing a # are first grouped into observations (same STN setup, same description, within 0.2 ft horizontal and 0.2 ft Z = one face pair / repeat set; each NEZ is its own), then into features (same description from a different setup = a re-shot; a body shot coded `CP <#>` joins the control point). **Normal** (one feature) is ignored and only listed in a collapsed summary; **harmless** (an NEZ entered twice with identical coords and description, 0.01 tolerance) gets an optional "Delete the second copy"; **real** (2+ features) is flagged with its reason: 3a different description, 3b NEZ with different coords, 3c same setup and description but a clearly different spot, 3d control # (NEZ before the first STN) reused for something not `CP <#>`. In a real group the control feature, else the earliest in file order, keeps the number; every other feature gets the next free number (max + 1), applied to all of its lines (face pair renamed together). STN/BS lines are never rewritten; a group whose # appears on one is flagged "keep the right one". After Apply the hud re-runs the check and reports how many real duplicates remain. Not handled: Trimble `Deleted`/`##DELETED##` markers (a shot line still present in the file is treated as live) and `NE` lines (not parsed by the app). Verified in headless Chromium with a synthetic file covering every case: face pair 100, repeat set 101, re-shot 102 from two setups and control re-shot `CP 2` → normal; identical NEZ 600 → harmless; 103 UPP/TFNC1 → 3a, NEZ 601 different coords → 3b, 104 LP at two distances from one setup → 3c, control 1 reused as TCTR → 3d. Renumbered 602-605 (max was 601), deleted the second 600, export re-loaded with 0 real duplicates, the 4 normal repeats still present, STN/BS lines unchanged. Zero page errors. |
    | 126 | 🍑 PEACH | **local browser auto-save** — owner asked for auto-save; chose the no-account local version first (Google Drive sign-in deferred until they send an OAuth Client ID). `flagDirty()` (called by every edit path) now also schedules `autosaveNow()` 2 s later; it stores `exportFBK(false,true)` — the same text Export FBK writes, curb codes left as typed, returned instead of downloaded and not logged (new `textOnly` param) — in `localStorage['fbkCanvasAutosave']` with job name, file name (`curFile`, set by the new shared `loadFbkText`), time, point and line counts. One slot per job+file, newest first, last 5 kept; if storage is full the oldest are dropped and the write retried; failure shows "⚠ autosave failed" in the toolbar status (`#asStatus`, otherwise "● autosaved 2:41 PM"). A pending save is flushed on `pagehide`/tab hidden. On page open with nothing loaded, the `#asScrim` list pops up if any saves exist (Restore / Discard per job); **🕘 Restore** opens it any time; Esc/backdrop closes. Restore loads the text through `loadFbkText` (same reset as opening a file), asks first if a job is already open, and leaves the export buttons gold. Limits: this computer/browser only; private windows and clearing site data lose it; edit log and undo history aren't kept; points deleted before the save come back as `Deleted` lines, so they can't be restored afterwards. Verified in headless Chromium: real Inspector edit + a delete → saved after 2 s (not before), text has the edit and the Deleted line; page reload → prompt listed the job; Restore brought back the edit, export buttons gold; a further edit updated the same slot; 6 jobs → 5 kept; Discard and Esc work. Zero page errors. |
    | 127 | 🍇 GRAPE | **new points stay right after their "after" point in the file, and line edits ask before touching a shared point** — owner: "BE SURE ADD THE NEZ AFTER THE SELECTED POINT IN THE LINE CODE… YOU HAVE BEEN PUTTING [IT] AT THE END… CHECK ALL LINE EDIT TOOL[S] AND ASK USER WHEN A LINE AFFECT[S] ANOTHER LINE THAT SHARE[S A] COMMON POINT." (1) **FBK code panel put every added point at the END** (`fbkPanelBuild` appended all `srcLine<0` points after the last file line). The panel only shows the file, but its **✎ Edit as text** Apply re-reads the whole text when lines are added or removed, so the new point really moved to the end of the file and CAD (which connects a code in file order) broke the line. New `addedPtPlacement()` puts each added point right after the nearest real point before it on its line (same rule as export step 2b), or after its `posAfter` anchor; the panel list and text now show it there, and a text re-read keeps it in place. (2) **Export after a reorder** anchored the new point on its predecessor's ORIGINAL line, but an in-setup reorder permutes the VA lines into other slots, so it landed next to the wrong point. Step 2 now records the slot each point is actually written to (`outLine`) and step 2b anchors on that. A cross-setup reorder's NEZ block now carries the figure's added points in line order, instead of placing them outside the block. (3) **Insert at start/end moved the wrong B/E** on a multi-code point: `dropTok` removed the first `B`/`E` anywhere in the description, so on `"RBCB1 B RBCB2 B"` inserting at the start of RBCB2 could strip RBCB1's B. New `codeTokIdx(desc,code,tok)` finds the token only inside this line's own code segment. (4) **Shared-point confirm** (`askShared`/`sharedOthers`): before an edit that changes a point also on another line, a confirm lists the points and lines; Cancel leaves everything untouched. Covers moving B/E off a shared endpoint (Insert by COGO, ➕ Add new point after…), ▲▼/drag reorder, 🔢 Pick order on map, reverse (asked only when a shared point actually changes position), ＋ Add existing point (also now Undo-able), and the "render as NEZ" checkbox. Insert point on line needs no ask (it only adds a new point). Verified headless on synthetic files: insert after a middle point, chained inserts, at start, at end, after a reorder, and insert on line all export the NEZ right after the chosen point, and the reload gives the identical line; the panel shows `+ NEZ 905` directly after pt 101's line; a text-mode Apply with an added line keeps 905 right after 101; on `"RBCB1 E RBCB2 B"` adding at the start of RBCB2 asks, Cancel leaves it untouched, OK moves only RBCB2's B; reordering a line asks only when its shared point moves. Earlier build-122 add-after test still passes. Zero page errors. |
    | 128 | 🍊 ORANGE | **view Trimble Access `.job` files** — owner uploaded `TOPO_WESTERN.job`: "add the ability to view job file". **↥ Load FBK / JOB** now accepts `.job`; `parseTrimbleJob` decodes Trimble's binary General Survey Journal (undocumented — layout reverse-engineered from this file, see "Trimble .job files" below), reduces every total-station shot to N/E/Z, and `jobToFbk` writes it out as an FBK (keyed points as `NEZ`, shots as `STN`/`BS`/`PRISM`/`F1`/`F2 VA` in US ft, deleted points left out) that loads through the normal `loadFbkText` — so the canvas, inspector, Knockdown and every export work on a job. New **📂 Job** button/modal (`#jobScrim`): Points tab (every point record: code with field edits ✎, keyed/F1/F2/mean-angle, deleted struck through, Stn→BS, raw HA/VA/SD, target height, time; filter box; click a row to zoom to it), Station setups, Notes, Summary. Verified on the uploaded file: 848 point records / 805 shots, all reduced; the app's own FBK reduction matches the decoder to 0.0002 ft on every shot; the 20 backsight checks onto keyed control close within 0.016–0.064 ft horizontal and ≤0.046 ft vertical. Not applied: atmospheric ppm, curvature/refraction, projection scale (mm-level here). Zero page errors. |
    | 129 | 🍓 STRAWBERRY | new **⟋ TMP temp line tool** (`L`) — owner: "add temp line tool for computation purposes; have linework if I decide to create points along the temp line." Click two spots with the full 2D OSNAP (endpoint/intersection/midpoint/nearest, OSNAP box shown; Esc cancels the line in progress, a second Esc stops the tool; any tool switch stops it). Lines live in `tempLines` (session only — cleared on file load, not in undo, never written to FBK/CSV/DXF), drawn dashed orange (2D and 3D). They join `collectSegments()` (`src:'temp|id'`) and the endpoint tier of `snapPoint()`, so COGO pick, insert-on-line, ➕ Add new point after… and other temp lines snap onto them and onto two temp lines' crossing. Click one in SEL to open `inspectTemp()`: bearing/length/ΔZ/grade, editable start/end N/E/Z, or azimuth (DDD.MMSS) + length from the start; Reverse/Delete/Clear all; **Create points along line** — divide into N parts / every interval / one point at a distance, optional offset (+right/−left of start→end), code, and **make linework** (B on the first new point, E on the last, code's first token) — new NEZ points with the next free numbers, Z interpolated (a blank end takes the other end's Z; creation is refused if neither end has Z), `saveState` first so Undo works. Also: `openZPick` now hides a line option with no Z and `snapPoint`'s intersection Z falls back to whichever line has one. Verified headless with real clicks: endpoint-snapped temp line, free lines crossing → intersection snap → custom Z prompt → COGO fields filled; divide 4 with +2 offset made `TEST1 B WALK`…`TEST1 E WALK` 2 ft east with Z 100→104 as one 5-vertex figure; interval and at-distance counts right; az/len edit recomputed the end; export contains the new points and no temp line; Undo removed points and kept the temp lines. Zero page errors. |
    | 130 | 🍑 PEACH | **coding check before FBK export** — owner: "when exporting to FBK run check for coding error like H, V, CPN, RPN — need a space after the number." `parseDesc` only reads a glued value when it is the whole token (`H-0.5`, `CPN9124`), so `H-0.5V0.0` or `CPN9124B` was silently one unreadable token (no offset step / no tie). **↓ Export FBK** and **↓ Export (codes)** now call `codingCheckThen()` first: `findCodingErrors()` runs `codingFix()` on every live point's description — a token that starts with H/V + number, or CPN/RPN + number (glued or spaced, e.g. `H 0.5V0`), and is followed straight by a letter gets a space inserted after the number, repeated until stable so a whole glued chain splits. Nothing found → exports as before. Otherwise a review dialog (`#codeChkScrim`) lists each point (pt #, file line, ⌖ zoom, current text in red, fixed text in green) with a checkbox (all ticked; Select all / Clear): **Fix selected & export** (one `saveState`, so Undo works; each fix logged; `p.edited` so the line is rewritten), **Export as-is**, or **Cancel**/Esc/backdrop (no export). A token like `H2O` would also be listed — untick it. Autosave's `exportFBK(false,true)` does not run the check. Verified headless: `RBCB1 B H-0.5V0.0H-0.67 V-0.5` → `… H-0.5 V0.0 H-0.67 V-0.5` and now parses 2 offset steps; `CPN1B` → `CPN1 B` and the tie appears in `CONNECT`; `H 0.5V0` → `H 0.5 V0`; already-correct lines untouched; an unticked row exported unchanged; Export as-is, Esc and Undo work; zero page errors. |
    | 131 | 🍌 BANANA | **coding check now covers every number-taking code** — owner: "yes for all common code." The build-130 export check (`codingFix`) now also splits a glued **RT**/**X**/**RECT** value (`RT6RECT` → `RT6 RECT`, `X10.1B` → `X10.1 B`, `RT-5E` → `RT-5 E`) and a **curb DB code** glued to the next word (`codingFixCurb`: a token starting with an `L`/`R`/`LD`/`RD` + 3-digit key that exists in `CURB_BOC`/`CURB_FL`, e.g. `R624BC` → `R624 BC`, `LD418E` → `LD418 E`, `R606RBCB1` → `R606 RBCB1`), alongside H/V/CPN/RPN; spaced values too (`RPN 10E` → `RPN 10 E`). A code with no number (`RPARK`), a correct line, an ordinary word (`TFNC1`, `HYD1`, `XFMR`) or a non-curb `R100A` are left alone. Dialog text, hud and Help row updated. Verified headless on 16 sample descriptions (9 fixed, 7 unchanged as expected) and the build-130 export test still passes; zero page errors. |
    | 132 | 🍇 GRAPE | **coding check also catches a missing space BEFORE a code, plus a stand-alone 🔎 Check codes report** — owner: "also check for missing space before the code — V0, H0, CPN 001, RPN 001 — add check code report." New `codingFixBefore()` (run alongside the build-130/131 after-number fixes in `codingFixInfo`, which now also returns why each line changed): a CPN/RPN + number glued to any word in front (`ECPN001` → `E CPN001`); an H/V + number glued to a word in front only when that word is a line-control token (`B`/`E`/`BC`/`EC`/`OC`/`CLS`/`PCC`/`PRC`/`SO`/`CIR`…), an RBCB/RCFL marker or a curb code, or the number has a sign/decimal (`BV0` → `B V0`, `RBCB1H-0.5` → `RBCB1 H-0.5`, `TBWH-1` → `TBW H-1`); the spaced form too (`BRPN 001` → `B RPN 001`); a curb code glued after a line-control token or marker (`BCR624` → `BC R624`). Real codes like `LV1`, `SV2`, `TH1A`, `HYD1`, `XFMR`, `RPARK`, `LD418` and the guy-wire `179.61 CPN11258` are left alone. New **🔎 Check codes** toolbar button (`#codeChkBtn`, enabled once a file is loaded) opens the same dialog as a report (`codingCheckThen(null)`): title "Coding Check Report", a summary line (points to fix · missing space after a number · missing space before a code), each row tagged **space after #** / **space before code**; **Fix selected** (no export, Undo works) or **Close**; with nothing wrong it says "✓ No coding errors found". The pre-export check uses the same rules. Also fixed a latent bug: `applyCodeChk`'s local `sel` shadowed the global selection, so the inspector refresh after a fix never ran. Verified headless on 24 sample descriptions (10 fixed, 14 left alone as expected), report → Fix → re-check clean, export with no errors goes straight through, export with errors shows the export dialog and Export as-is works; zero page errors. |
    | 133 | 🍊 ORANGE | **coding check: no space between H/V and its number** — owner: "the tool missed H<space><number>. Should be H<number> <space>V<number>." `codingFixInfo` now also joins a lone `H`/`V` token directly followed by a number token (`CODING_HV_SPACE_RE`): `H 0.5 V 0` → `H0.5 V0`, `H -0.5 V -0.5` → `H-0.5 V-0.5`, `H .5` → `H.5`; combined with the existing passes, `H -0.67V-0.5` → `H-0.67 V-0.5` and `BV 0` → `B V0`. Rows get a third tag **H/V space → H0.5** and the report summary counts them. CPN/RPN/RT/X/RECT spaced values (`CPN 5341`, `RT 6 RECT`) are valid as written and are left alone. Verified headless: 9 sample descriptions (5 fixed, 4 unchanged), report → Fix selected → both points parse their offset steps, re-check clean; build-132 test still passes; zero page errors. |
    | 134 | 🍓 STRAWBERRY | **coding check: value format for CPN/RPN, X and RT** — owner: "yes do CPN RPN. This code is different: RT<space><number>, RT<space><number><space><number>…, X<number><space>." The build-133 "inside" pass now also closes up a spaced CPN/RPN/X value (`CODING_CPNX_SPACE_RE`: `CPN 5341` → `CPN5341`, `RPN 10` → `RPN10`, `X 10.1` → `X10.1`) and does the opposite for RT (`CODING_RT_GLUE_RE`: `RT6` → `RT 6`, `RT-5` → `RT -5`, `RT6 5 -12.2` → `RT 6 5 -12.2`; the chain values after RT stay spaced). Works with the other passes: `RT6RECT` → `RT 6 RECT`, `CPN 5341B` → `CPN5341 B`, `ECPN 12` → `E CPN12`. RECT is left as written; the guy-wire `179.61 CPN11258` is untouched. The row tag is now **value format** and the summary counts "wrong value format (H0.5 V0 · CPN12 · X10.1 · RT 6)". Verified headless: 17 sample descriptions (12 fixed, 5 unchanged as expected); `parseDesc` gives identical results before and after for `RT6 5 -12.2`, `RT X 10.1 5` and `CPN 5341`; report → Fix selected on a test file → RT jog and CPN tie still parse, re-check clean; build-133 test still passes; zero page errors. |
| 135 | 🍑 PEACH | **Check codes: checkbox to put `Deleted-` in front of every REF-only line** — owner: "on check code add check box to add Deleted- in front of all the line with ref only and when uncheck it restores it back." New checkbox in the 🔎 Check codes / pre-export dialog (`#codeChkRefDel`, shows the REF-only count). REF-only = description is only `REF`/`REF1`/`REF2`… tokens (`isRefOnlyDesc`); `REF RCFL1 B` is left alone. Ticked (`refDelOn`), `exportFBK` prefixes every such `F1`/`F2 VA` or `NEZ` line with `Deleted-` (also COGO/CSV REF points and autosave text); the points stay live in the app, so Knockdown still uses them. Unticked → plain lines again. On load, `parse()` strips a `Deleted-` prefix off REF-only point lines in `RAW` (so every editor/parser sees a plain line) and turns the flag on, so a re-export round-trips; a fresh file load resets it off first. `Deleted <stamp>` archive lines are not affected. Not confirmed yet whether Civil3D skips `Deleted-` lines quietly (see the build-109 open item). Verified headless: 3 of 5 REF points (REF, REF1, NEZ REF) prefixed, `RBCB` and `REF RCFL1 B` untouched; reload → points parse normally, box shows ticked, re-export identical; untick → export equals the original file byte-for-byte; zero page errors. |
| 136 | 🍒 CHERRY | **LAZ/LAS point cloud viewer, elevation adjustment prompt, and ⬠ POLY polygon select → PNEZD CSV** — owner: "add laz file viewer and ask user set elevation adjustment and poly select tool to export PNEZD csv file." **☁ Load LAZ/LAS** reads LAS 1.0–1.4, point formats 0–10; a `.las` is parsed directly, a `.laz` is decoded with laz-perf 0.0.7 (WASM, loaded from jsDelivr only when a .laz is opened). Files over 4 M points are thinned evenly on load (dialog says "showing every Nth"). Right after loading, the **Point Cloud** dialog (`#lazScrim`) asks for the **elevation adjustment** (ft, added to every lidar Z), with **Suggest from survey** = median of (survey Z − nearest lidar ground point within 1 ft); also horizontal units (as in file / metres → US ft / metres → intl ft, auto-guessed from the loaded survey), colour (elevation / intensity / RGB / class), point size, classes shown, show/unload. **☁ Cloud** reopens it. Drawn in 2D and 3D as raw pixels into an offscreen buffer (`drawCloud`); view-only — never in FBK/CSV/DXF exports, undo or auto-save. **⬠ POLY** (`Y`): click corners; double-click / Enter / click the first corner closes, Backspace removes the last corner, Esc cancels. The **Polygon Export** dialog (`#polyScrim`) writes `Point,Northing,Easting,Elevation,Description`: lidar points inside (shown classes only, optional min spacing, first point # defaulting to the next free number, description, optional class name) with Z + adjustment, and/or survey points inside with their own # and description. Verified headless with laspy-made files (LAS 1.2 fmt 3 .las/.laz, 1.4 fmt 7 .laz, fmt 1 .laz, a metres file, a 4.5 M-pt 1.4 fmt 6 .laz): all read correctly, metres file auto-converted, Suggest recovered the synthetic +0.750 offset, 4.5 M pts loaded in ~2 s as 2.25 M, real-click polygon exported only inside points (2 ft spacing → exactly 2500 of 20,168), double-click/Backspace/Esc work; zero page errors. The live jsDelivr download is blocked from the sandbox (served locally in the test) — confirm a .laz opens in a real browser. |
| 137 | 🥝 KIWI | **point cloud lands in the right place: coordinate-system conversion + E/N shift** — owner: "https://mntopo.gis.data.mn.gov/ this is the source; it needs to be E/N adjusted for the app; I tested it, it was in the wrong location." MnTopo lidar is not in Ramsey County ft (the app's system), and build 136 only offered scale-only units, so it landed miles off. The loader now reads the file's own CRS (`lasCRS`: OGC WKT1 `PROJCS`, WKT2 `PROJCRS` incl. compound with a vertical unit, from VLRs or LAS 1.4 EVLRs; else GeoTIFF keys for UTM EPSG 269xx / 6330-6348 / 3740-3751 / 326xx) and converts every point exactly: file coords → lat/lon on the file's ellipsoid (`makeTM` Krüger series / `makeLCC`) → `llToSurvey` (Ramsey County US ft), Z scaled by the vertical unit. **Coordinate system** dropdown replaces "Horizontal units": from the file → Ramsey ft, UTM 15N NAD83 m → Ramsey ft, as in file, metres→US ft, metres→intl ft. Auto-pick: whichever lands on the loaded survey; else the file's CRS; else UTM 15N if the numbers look like MN UTM metres. **E shift / N shift (ft)** added after the conversion. `cloudSetXf` re-transforms in place through the exact inverse; Suggest previews the chosen system and Cancel undoes it. Verified headless: TM/LCC vs pyproj to <1e-6 ft (the app's existing Ramsey formula differs from PROJ by a constant 0.001 ft); WKT1/WKT2/compound/MN South m and ftUS/Ramsey WKT all recognized; synthetic 2 M-pt UTM 15N LAZ files (WKT2, GeoTIFF-keys EPSG 6344, no CRS) all land on a Ramsey-ft survey within 0.003 ft, Suggest recovers +0.500 ft, shift and Cancel work, polygon CSV in Ramsey ft; build-136 tests still pass. MnTopo itself couldn't be reached from the sandbox (DNS blocked) — confirm with a real tile. |
| 138 | 🍌 BANANA | new **✎ DRAW line tool** (`D`) — owner: "add tool so CAD draw line in the FBK format NEZ, tack it at the end of loaded FBK, make dynamic tool that I can draw in 2D or 3D view, ask user for code, the sel pt could be pt to draw on, add B code to start line and E or CLS to end the line and floating tool to add BC and EC or OC code." Click ✎ DRAW (or press D): a dialog (`#dlnScrim`) asks for the figure code (one token, e.g. `RBCB1`), optional extra text for the first point (e.g. a curb code `R624`) and the first point # (defaults to the next free number). Then click vertices in 2D (full OSNAP — snaps to points, lines, offset lanes, crossings) or 3D (`snap3D` — points, lines, offset lanes; a free 3D click lands on the horizontal plane at the box's Z, via `unprojectAtZ`, the inverse of `P3` at fixed Z). A snapped vertex takes the snapped Z (and fills the Z box); a free 2D click uses the Z box. Dashed preview through the real curve code (`figurePolylineFromVerts`), numbered vertex dots with their tags. Floating box (`#drawBox`, draggable): **BC / OC / EC** toggle a tag on the last vertex (or arm it for the first one; OC excludes BC/EC), Z box, **Undo** (Backspace), **End (E)** (Enter, ≥2 pts), **Close (CLS)** (≥3 pts), ✕ (Esc, confirms if vertices exist). A drag pans (2D) / orbits (3D) without placing a vertex. Finish writes one new NEZ point per vertex (`kind:'ctrl'`, `srcLine:-1`, ids from the start number skipping any in use; desc `<code> B [tags] [extra]` … `<code> [tags]` … `<code> [tags] E|CLS`) in one `saveState` (Ctrl+Z undoes the whole line); export step 3b appends them after the last file line, in order. A snapped vertex is a NEW point at that spot — the existing point is not changed. Warns if BC and EC counts differ. Fixed along the way: after Enter in the dialog the hidden code input kept focus and swallowed Esc/Enter/Backspace — it is now blurred. Verified headless with real clicks: 2D line snapped to pt 1 + free clicks with BC/EC → `RBCB1 B R624` … `RBCB1 E` as one curved figure; 3D snap to pt 3 + two free clicks at Z 102 landed exactly on the intended E/N; Close gives `BLD1 CLS` and a closed figure; drag orbit didn't place; export tail lists NEZ 6–13 in order after the file; re-load gives the same 3 figures; Ctrl+Z removed the whole line; Esc cancelled; zero page errors. |
| 139 | 🍇 GRAPE | **✎ DRAW snaps to the point cloud and to its own vertices** — owner: "line not snapping to pt cloud." The build-138 draw tool only snapped to survey points/lines. `dlnSnapAt` now (1) also snaps to the line's own earlier vertices (not the one just placed), so you can close back onto vertex 1 (`endpoint · vertex 1 (start)`), and (2) when nothing else is under the cursor, snaps to the nearest shown lidar point (`cloudSnapAt`, 8 px): 2D uses the existing `cloudNearest` grid and prefers a ground (class 2) point when one is in range (otherwise a tree-top above the curb could win); 3D projects every shown point with the same formula as `P3` and takes the nearest on screen. Z = cloud Z + the cloud's elevation adjustment. Hidden classes are never snapped. New **snap to point cloud** checkbox in the draw box (shown only while a cloud is loaded and shown). Verified headless with real mouse moves/clicks on a 300 k-pt .las and a 2.25 M-pt .laz: 2D hover/click snapped to a ground point (Z incl. +0.25 adj), unticking gave a free click, re-ticking snapped again, hovering vertex 1 snapped to it; 3D hover snapped to a cloud point (2.6 ms for 300 k, 11 ms for 2.25 M per move); zero page errors. |
| 140 | 🍊 ORANGE | **load many LAZ/LAS files at once, ☁ density panel, and ⫴ XSEC cross sections** — owner: "make it load all laz files and add slider floating pop up, load multiple laz files, adjust number of points, default 10% of points displayed; and a tool that creates points at sections of the point cloud: ask to draw the main line alignment and set the section width and frequency distance." (1) **☁ Load LAZ/LAS** takes several files (`multiple`); `loadCloudFiles(files,add)` reads every header first (`f.slice(0,65536)`), keeps the total under `CLOUD_TOTAL_MAX` (8 M) by thinning every file by one common stride, allocates the arrays once and reads each file straight in (`readLasInto`, per-file scale/offset; `cloudPush` takes the header). With a cloud already loaded it asks: OK = add, Cancel = replace. Added files get the cloud's current coordinate transform + E/N shift. A file that fails is skipped and listed; a different CRS name is warned. `c.files` lists each file and how many points were kept; the Point Cloud dialog shows them. (2) New floating **☁ POINT CLOUD** panel (`#cloudBox`, draggable, bottom-right): file/point count, **Shown** slider 1–100% (`c.dens`, default 10%) — display only (`cloudDispStep`; also the 3D cloud snap), 2D snap/POLY/XSEC use every loaded point — ＋ Add files, ⚙ Settings, ✕ hide (☁ Cloud shows it again). (3) New **⫴ XSEC** tool (`X`): click the alignment (2D, OSNAP; double-click/Enter finishes, Backspace, Esc), or with a line selected use its real drawn shape (`figurePolyline`), or reuse the last alignment. Dialog (`#xsScrim`): section width (total, centred), interval along the line, point spacing across (always includes centre and both edges), first section at, search radius, elevation from nearest / average / lowest lidar point within the radius (`cloudZAt`), ground class only (default, if the file has class 2), end section, code (default XS), B…E line per section, first point #. Sections are perpendicular (average tangent at an interior vertex), sampled left→right; a sample with no lidar point in range is skipped. Live preview (section lines, samples, station labels `0+50.00`). **＋ Create points** adds NEZ points (one `saveState`, numbers in use skipped, export at the end of the FBK); **↓ Export CSV** writes the same rows as PNEZD. Verified headless with laspy tiles on a known ground surface plus vegetation: 3 files (2 .laz + 1 .las) loaded as one 600 k cloud, 10% default drew 20 k vs 181 k pixels at 100%, ＋Add made 4 files, main-input OK=add / Cancel=replace both work, two 4.5 M files → stride 2 (4.5 M kept, draw 17 ms); XSEC with real clicks (3rd vertex snapped to a survey point): sections exactly perpendicular, ground Z within 0.02 ft of the true surface (nearest/avg/low), ground off picked up trees (24 ft), CSV 71 rows, Create added 71 points as 8 XS figures with B/E, Ctrl+Z removed them, selected-line mode used the line, FBK export carried them; builds 136–139 tests still pass; zero page errors. |
| 141 | 🍓 STRAWBERRY | **⬠ POLY makes contours from the point cloud** — owner: "add poly tool to create contours from pt cloud." New **〰 Contours…** button in the Polygon Export dialog (and **〰 Contours** in the ☁ panel, which reuses the last polygon or draws a new one, `polyThen='ctr'`). Dialog `#ctrScrim`: interval (1 ft), major every N (5), grid cell (auto from point density inside the polygon), cell Z = average or lowest, fill gaps up to N cells (from ≥3 of 8 neighbours), smoothing passes (1-2-1), simplify tolerance (Douglas-Peucker), drop short contours, ground class only, DXF label height, minor/major codes (CONT/CONTM), first point #. `ctrCompute()`: bins every loaded point of the shown classes on the grid, fills, smooths, drops nodes outside the polygon, marching squares (saddles by cell centre), joins segments by shared edge into open or closed polylines; grid capped at 4 M cells. Preview in 2D (major thicker, labelled) and 3D; stays shown after Close until Clear. **↓ Export DXF**: 3D polylines on CONTOUR-MAJOR/MINOR + rotated TEXT on CONTOUR-LABELS. **＋ Add as linework**: NEZ points, one line per contour (`code B` … `code E`, or `CLS` for a loop), at the end of the FBK, one `saveState`. Verified headless on synthetic tiles: plane surface → 10 straight contours, every vertex within 0.008 ft of the true plane and inside the polygon (37 ms, 305×151 grid); Gaussian mound → 6 closed loops at 2 ft, radius within 0.36 ft of the true circle; vegetation removed by ground-only; DXF 6 polylines/1 label/no NaN; linework 374 pts as 6 closed figures, FBK export carries them, Ctrl+Z undoes; too-small cell refused with a suggested size; builds 136–140 tests still pass; zero page errors. |
| 142 | 🍑 PEACH | **contour labels in the main ↓ Export DXF** — owner: "add contour labels to the main DXF export." New `contourDxfEnts(figs)`, called by `exportDXF()`: contours still on the drawing (`ctrRes`, not yet added as linework) are written as 3D polylines on CONTOUR-MAJOR/MINOR, with elevation labels on the majors; contour linework already added as points (figures coded with the dialog's major code, default `CONTM`, all vertices at one elevation) gets labels too — its polylines are already written as `LINE-<code>`. Labels go on layer CONTOUR-LABELS via the shared `ctrLabelEnts`: TEXT centred on the line (72/73 = 1/2), rotated along it and flipped so it never reads upside down, one per 300 ft of line (at least one, at mid-length), height = the dialog's "DXF label height" (default 1 ft, 0 = no labels). The dedicated contour ↓ Export DXF uses the same helper, so long contours get repeated labels there too. The hud/edit log report the contour and label counts. Verified headless: mound surface, 2 ft interval, major every 2 → main DXF has 3 major + 3 minor contour polylines and 3 labels, each label's text equal to its Z and sitting on its contour (≤0.13 ft from the true circle), rotation within ±90°; height 0 → no labels; after ＋ Add as linework the main DXF has no preview polylines, 3 LINE-CONTM + 3 LINE-CONT polylines and 3 labels at height 2.5; a 1000 ft westward line gets 3 labels at 1/6, 1/2, 5/6 with rotation 0; builds 136–141 tests still pass; zero page errors. |
| 143 | 🍒 CHERRY | **⬠ POLY makes a LandXML TIN surface from the point cloud, with noise smoothing** — owner: "add tool to the poly selection tool to make LandXML surface from pt cloud and add options to smooth out the surface noise." New **△ Surface…** button in the Polygon Export dialog (and **△ Surface** in the ☁ panel — `startPolyAction('surf')` reuses the last polygon or draws a new one). The contour grid code was factored into a shared `cloudDEM(o)` (contours give byte-identical results — build 141/142 tests unchanged) and gained a **median** cell mode (counting-sort per cell; also added to the Contours dropdown) and a **spike filter** (a node differing from the median of its 8 neighbours by more than N ft is replaced by that median). Dialog `#surfScrim`: surface name, grid spacing (auto from density), cell Z = median (default) / average / lowest, remove spikes over (0.5 ft), smoothing passes (1), fill gaps (3), ground class only, shaded-relief preview (`surfShadeImage`, drawn under the linework in 2D, stays after Close until Clear preview). Live stats: points, triangles, spikes removed, roughness (mean |ΔZ| between neighbouring cells). **↓ Export LandXML** (`surfLandXML`): LandXML 1.2, `Imperial` units with `linearUnit="USSurveyFoot"`, one `<Surface>` with `<Definition surfType="TIN">` — `<P id>N E Z</P>` per valid grid node and `<F>` two triangles per cell split along the flatter diagonal (one triangle for a cell with 3 valid corners), counter-clockwise in E/N; elevMin/elevMax/area2DSurf filled; desc records the settings. Export refused above 4 M triangles. Verified headless on synthetic tiles: plane → every node within 0.011 ft; exported XML parses (DOMParser), 36,393 P / 71,969 F, every face references existing ids, all CCW, all points inside the polygon, units USSurveyFoot; with ±0.15 ft noise + 0.3% 3–8 ft spikes added: average/no filter max error 7.65 ft rms 0.20 → median + spike 0.5 max 0.53 rms 0.064 → + 2 smoothing passes max 0.14 rms 0.018; Esc/letter-key guard, Close/Clear and the POLY-dialog entry work; builds 136–142 tests still pass; zero page errors. Civil 3D import itself not tested here. |
| 144 | 🍑 PEACH | **colour the point cloud from the aerial photo** — owner: "add settings for color pt cloud from photographic aerial map." New **🎨 Colour from aerial photo** section in the ☁ Point Cloud dialog (`#lazAerBox`) and an **aerial photo** option under Colour by. Settings: photo source (Auto = Ramsey County 2024 → Esri World Imagery → USGS NAIP, or one by hand), pixel size (0.5 ft default), area (whole cloud / current 2D view only — colours outside the view are kept), points with no photo (elevation colour / grey / hide), and live brightness / contrast / saturation sliders (Cancel reverts them). `cloudColorFromAerial()` uses the dialog's coordinate settings first, splits the area into ≤2048 px tiles (max 100; the pixel size is raised if needed and the message says so), buckets the points by tile, loads each tile as an `<img crossOrigin=anonymous>` and reads its pixels; each point takes the colour of the pixel under it (transparent pixels = no photo). County tiles are in the app's own coordinates; Esri/NAIP tiles are Web Mercator, mapped per tile by bilinear interpolation of the 4 exact corner transforms (`aerTileReq`). The first tile picks the source (no mixing sources); 4 tiles load at a time, each retried once; **Stop** discards the run. Colours are stored in `c.AER` (RGB bytes) + `c.aerHas`, applied in `cloudRecolor` (also in 3D), kept when files are added (new points have none), cleared when the cloud is moved (coordinate system / shift). Reading pixels needs CORS: the county server is documented as sending none, so Auto will normally fall to Esri — confirm in a real browser. Verified headless with intercepted imagery requests serving generated images whose pixel colour encodes position: 600 k points, every sampled point matched its expected pixel for the county (native) and Esri (Web Mercator) paths (0 mismatches of 16,217 checked), county blocked → fell back to Esri, all three blocked → clear message and old colours kept, view-only run kept colours outside the view, brightness slider live + Cancel revert, hide mode, moving the cloud clears colours, Stop leaves nothing changed; cloud/multi-file/surface/contour tests still pass; zero page errors. Real servers can't be reached from the sandbox. |
| 145 | 🍊 ORANGE | **Adaptive (feature-based) TIN for the LandXML surface** — owner: "add option to the poly selection tool: to get the highest detail with the lowest file size when building a dynamic TIN surface from a point cloud, use feature-based extraction paired with elevation-change point thinning rather than a dense, uniform grid." New **Surface type** in the △ Surface dialog: **Adaptive TIN** (default) or **Uniform grid** (the build-143 output), plus **Vertical tolerance** (0.1 ft) and **Max points** (250,000). Adaptive TIN = greedy insertion (Garland–Heckbert) on the filtered grid from `cloudDEM` (median/spike/smoothing unchanged): `tinStart` puts the 4 grid corners (virtual, outside the polygon) and the polygon-edge grid points (thinned to one per 3×3 cells) into a Delaunay triangulation, then `tinStep` repeatedly inserts the grid point furthest (vertically) from the current TIN (per-triangle candidate from `tinScan`, max-heap with stale stamps) until every grid point is within the tolerance or Max points is reached; Lawson flips keep it Delaunay; on-edge inserts split both triangles. All tests run on integer grid coordinates, so orientation / in-circle are exact (grid side capped at 5000 cells). `tinResult` drops triangles on a virtual corner or with the centroid outside the polygon and compacts the points. Runs in 40 ms slices with progress, cancelled by any new setting. The dialog shows points, triangles, file size vs the uniform grid, and the measured max deviation; the 2D preview draws the TIN wireframe over the shading; `surfLandXML` writes the TIN (desc records tolerance and max deviation). Verified headless on synthetic tiles (1 ft grid, 66,490 grid points): flat plane → 454 points / 763 triangles (0.6 % of the grid's 131,754; 0.04 MB vs 7.0 MB), measured max deviation 0.017 ft; plane + 0.5 ft curb step + 3 ft mound → 702 pts at 0.1 ft and 1,064 pts at 0.05 ft, max deviation exactly 0.100 / 0.050 ft over every covered grid point, dense along the step in the screenshot; Max points 600 → capped, message says so; no clockwise triangles, no edge used by more than 2 triangles, 0 Delaunay violations in a 300-triangle spot check, area 66,248 of the 66,500 sq ft polygon (≈0.2 % of edge grid points fall in the dropped staircase at the polygon edge); 0.5 ft grid → 253k grid pts → 9,638 TIN pts in 63 ms; exported XML parses, all face ids valid (0.057 MB vs 6.4 MB grid); uniform grid export, contours and point-cloud tests unchanged; zero page errors. Note: a grid finer than the lidar point spacing keeps per-point noise, which the TIN then follows (0.25 ft test grid → 75 % of points kept) — use a spacing near the lidar spacing. |
| 146 | 🍓 STRAWBERRY | **Survey ↔ point cloud fit report** — owner: "add report on how well my fbk topo fits on the pt cloud." New **📊 Fit** button in the ☁ panel opens `#fitScrim`: for every live point with a Z (control/NEZ optional, leave-out codes like `TTW BLDE` for shots not on the ground) it compares survey Z with the lidar Z at that spot (`cloudLocalZ`: local plane fit through the points within the search radius, robust — fit, drop outliers over max(0.25 ft, 3·robust σ), refit — or nearest / average / lowest), lidar Z includes the cloud's elevation adjustment, ground class only by default. Reports a verdict, count, median/mean/std/RMS, robust spread (1.4826·MAD), min/max, 95% band, % within ±0.10/±tolerance/±0.50, a histogram, flat-vs-sloped RMS, a by-code table (worst first, ✕ leaves a code out) and the outliers (⌖ zooms). **Estimated cloud offset** (`fitShift`): least squares on d ≈ b + gx·sE + gy·sN using the 5 ft robust ground slope at each shot (needs sloped ground), with standard errors; a significant offset (>3σ and >0.1 ft) gets **Apply** buttons that change the cloud's Z adjustment / E-N shift. Coloured rings on the shots in 2D/3D (green within tolerance, red survey above, blue below). **↓ CSV** (per-shot rows) and **↓ Report** (printable HTML). Verified headless on synthetic tiles with a 495-point grid survey (9 TTW shots 2 ft above ground): noise-free → RMS 0.006 ft without TTW, by-code table ranks TTW worst; +0.3 ft Z → offset −0.300, Apply brings median to 0; cloud shifted E+1/N−0.6 → estimated 1.004/−0.604, Apply leaves −0.004/0.004; with ±0.15 ft noise and 3–8 ft spikes (5 seeds) aligned estimates stay within ±0.05 ft and the shifted case reads 0.92–1.02 / −0.50 to −0.59 (se 0.04); CSV/HTML export, zoom, Esc and key guard work; cloud/surface/contour/aerial/TIN tests still pass; zero page errors. |
| 147 | 🍑 PEACH | **📈 Profile view of a selected line, with the point cloud and a corridor width** — owner: "add option to select a line and view the profile view and option to see pt cloud in profile and width factor for the pt cloud." New **📈 Profile view** button in the figure editor (`inspectFig`) opens a floating, draggable/resizable panel (`#profPanel`, bottom of the canvas). It plots station vs elevation along the line's actual drawn shape (`figurePolyline` — curves, OC arcs, RT jogs included), every real point as a labelled dot (`profLine` walks forward along the polyline so a line that doubles back keeps its order). With a cloud loaded: **☁ point cloud** shows the lidar points within **width ±** ft of the line (number box + slider 0.1–25 ft; `profCorridor` — nearest segment wins, station + right-of-travel offset, hidden classes respected, capped at 600k drawn), **ground only**, **lidar ground line** (cyan; median of ground points per station step, 25th percentile when the file has no class 2), colour as cloud / left-right of line / distance from line, point size. Hover: station, line Z, lidar Z and Δ, or the cloud point's Z/offset/class, plus a marker on the map; the corridor is drawn as a dashed band on the 2D map. Wheel zooms about the cursor, drag pans, **V.E.** (blank = auto, fitted to the line + lidar ground, not tree tops), **⊡ Fit**, click a point to select/zoom it. **follow selection** switches to whichever line is clicked; edits redraw it live. **↓ CSV** (each point's station, N/E/Z, lidar ground Z, difference, then the lidar ground profile) and **↓ PNG**. View only — nothing is written to the FBK. Also fixed `xsStaText` showing `1+100.00` for a station like 199.99999 (rounds to 0.01 first). Verified headless on synthetic tiles: a 900 ft line → 37 points at stations 0, 25, 50…, ±1 ft corridor 3,050 pts with every offset ≤1 and station within the line, ±3 ft 9,158; lidar ground line within 0.027 ft of the true surface at every point; a shot raised 1 ft shows clearly above the cyan line; hover at pt 5236 reads `Sta 2+00.00 line Z 907.500 lidar 907.493 Δ +0.007`, click selects it; wheel ×1.2, pan, Fit, V.E. 20, CSV/PNG download; follow switches lines, follow off holds; a Z edit updates it; 3D, cloud off and unload work; 390 px phone layout fits; fit/cloud/surface/contour/multi-file/XSEC tests still pass; zero page errors. |
| 148 | 🍌 BANANA | **Smooth lidar ground noise checkbox (Fit report + Profile view)** — owner: "add check box to apply smooth out the lidar ground noise, find any online project that studied this." Method from the literature: robust locally weighted regression (LOESS/LOWESS, Cleveland 1979, JASA 74:829 — tricube distance weights + bisquare robustness passes, residuals over 6·median|res| get weight 0; same family as PDAL `filters.outlier` statistical noise removal and the ground filters compared by Sithole & Vosselman 2004 / CSF, Zhang et al. 2016). New shared `bisquareW`, `loessPlane` (2D weighted plane, 3 robust passes, counts rejected points) and `loessLine` (1D local linear along a station); `fitPlane` now takes weights (booleans still work). **📊 Fit:** new **Smooth lidar ground noise** checkbox + **over N ft** (default 3): each shot's lidar Z comes from `cloudLocalZ(...,'loess')` over max(N, search radius); "Lidar elevation from" is disabled while ticked; the report and printable HTML say how many noise points were rejected. The offset (shift) solve is unchanged. **📈 Profile:** new **smooth ground noise** checkbox + **±span ft** (default 2; ticking it also ticks lidar ground line): `profGroundLoess` sorts the corridor ground points by station and runs `loessLine` at every step (bins ≤ span/2; ≤3000 pts per window; with no class 2 only the lower half of each window is used), then flags ground points off the smoothed line by more than max(0.15 ft, 3·robust σ) (only low ones without class 2) and draws them red; info line shows the count. Caveat: a large radius/span also rounds off real breaks (curb faces). Verified headless on synthetic tiles with ±0.15 ft noise plus 0.6% high/low 2–6 ft spikes: Fit — lidar error vs the true surface RMS 0.185 ft / max 2.05 ft (plane, 1 ft) → 0.023 / 0.076 ft (smoothed 3 ft) → 0.013 / 0.037 ft (5 ft), 100 % of shots within ±0.2 ft, unticking restores the old numbers exactly; Profile (900 ft line, ±2 ft corridor, all classes) — ground line RMS 0.053 → 0.028 ft (±2 ft) → 0.017 ft (±5 ft), all 25 spikes in the corridor flagged and no other points; build 146/147 fit and profile tests unchanged; zero page errors. |
| 149 | 🍊 ORANGE | **Every lidar ground method, user picks, ⚖ compare marks the best for the topo** — owner: "add all, have user pick the one best for his data and highlight the one that best [fits the] topo data." The build-148 checkbox is replaced by one **Lidar ground method** list (`GROUND_METHODS`, shared by the 📊 Fit report `#fitMode` and the 📈 Profile view `#profGm`): local plane (robust, the old default), nearest, average, lowest, **median** (ranking filter, Zhang et al. 2018), **statistical outlier removal + plane** (PDAL/PCL filters.outlier: mean 3D distance to 8 nearest > mean + 3σ), **robust LOESS** (Cleveland 1979), **progressive morphological filter** (Zhang et al. 2003: grid minimum, openings with windows 3,5,9…, threshold dh0 0.25 + slope 0.5·Δwindow, max 3 ft) and **cloth simulation** (Zhang et al. 2016, simplified local version: inverted points, 2-pass rigid cloth on a grid, ground = within 0.3 ft of the cloth). PMF and CSF first drop low noise (below median − max(1 ft, 5·MAD)), then fit a plane through the ground points. LOESS/PMF/CSF use the **LOESS / PMF / CSF window** (default 3 ft) in the Fit report; the profile uses its **r** for every method; the profile's old median-per-station-step stays the default there. `cloudLocalZ(c,E,N,r,filt,mode,track)` now does all of them and can report which points each method threw out (profile: a point rejected in more than half the evaluations that used it is red). **⚖ Compare all methods** (Fit report, `fitCompareAll`) runs every method on the same survey shots (only shots every method could measure) and lists spread (RMS about the median), robust σ, bias, worst, % within tolerance, noise points and time; the best (smallest spread, ties within 2 % to the smaller bias — a constant offset is the Z adjustment's job) gets ★ and a green row, the list option gets "★ … (best for your topo)", and each row has **Use**; the table says "settings changed" when radius/window/codes/cloud change. **⚖ best for this line** (profile, `profCompareMethods`) does the same at the line's own survey points and marks the profile list. Nothing is switched automatically — the user picks. Also: LOESS now starts its robustness weights from residuals about the median (a single 5 ft spike in a sparse 17-point window was dragging the first fit so far that it was never rejected). Verified headless on synthetic tiles with ±0.15 ft noise + 0.6 % ±2–6 ft spikes (true surface known), lidar Z error RMS / max per method in the Fit report: plane 0.185/2.05, nearest 0.363/4.91, average 0.153/2.04, lowest 0.399/4.90, median 0.110/2.04, SOR 0.195/2.05, LOESS 0.023/0.08, PMF 0.014/0.05, CSF 0.015/0.05 ft; Compare picked PMF (★ ±0.014 ft, CSF ±0.014 close second), Use switched to it, changing the radius marked the table stale; profile ground line RMS: bins 0.053, LOESS 0.039, PMF 0.036, CSF 0.024 ft, all 25 spikes in the corridor flagged by LOESS/CSF (24 PMF); slowest method CSF ~0.2 s per run; build 146/147 fit and profile tests unchanged; zero page errors. |
| 150 | 🍓 STRAWBERRY | **Smoothing slider + 🎯 Auto-fit for the lidar ground** — owner: "still too noisy, is there a way to add a slider to increase till it fits my data." **📊 Fit report:** new **Smoothing** slider (`#fitSmooth`, steps `SM_RAD` 0.5–20 ft) sets the radius the current method smooths over (the LOESS/PMF/CSF window for those, else the search radius), with a live "radius X ft · ~N lidar pts per spot" label (`fitSmoothSync`/`fitSmoothSet`). **🎯 Auto-fit to my topo** (`fitAutoFit`) runs the current method at every radius (or, with **every method** ticked, every method × radius, nearest excluded) on the report's shots, scores each by the spread of (survey − lidar) about its median (shots every setting could measure; ties within 1 % keep the smaller radius), applies the best and lists spread vs radius with bars and per-row **use** (`fitAutoRender`, `#fitAutoOut`). **📈 Profile:** an r slider (`#profGmRR`, same steps; switches "median per step" to LOESS), an **along ±** slider (`#profAlong`, 0–20 ft) that smooths the ground line along the station (`profSmoothGl`: tricube local-linear LOESS + one bisquare pass; raw line kept in `prof.gl0`), and **🎯 Auto-fit** (`profAutoFit`, needs ≥5 points with Z) that tries every r × along {0,1,2,3,5,8,12,20} against the line's own points. Speed: `cloudLocalZ` thins evenly to 2500 points (300 for SOR) for the heavy methods; SOR's 8 nearest found by insertion instead of a full sort. Too much smoothing rounds off real breaks (curb faces) — the spread goes back up, so auto-fit stops at the sweet spot. Verified headless on the noisy synthetic tiles (±0.15 ft + 0.6 % 2–6 ft spikes): plane at 1 ft true lidar error RMS 0.185 / max 2.05 ft; slider to 2/4/8 ft → 0.041/0.011/0.011 ft; Auto-fit picked 6 ft (spread curve 0.369 at 0.5 ft → 0.009 at 6 ft → 0.059 at 20 ft) → true RMS 0.0087 / max 0.046 ft in 1.5 s; every-method auto-fit 27 s, same pick; profile along ±2/5/10 → ground line RMS 0.053 → 0.039/0.027/0.022 ft, r slider 5 ft → 0.012, Auto-fit r 8 → 0.009 ft; build 146–149 fit/profile/method tests unchanged; zero page errors. |
| 151 | 🍑 PEACH | **Smooth ground on/off checkbox on the ☁ POINT CLOUD floating panel** — owner: "show the on off smooth check box on pt cloud floating panel." New **Smooth ground** row (`#cbSmooth` + `#cbSmoothV` label showing the method and radius, or "off (raw lidar)"). No separate setting: it reads the 📊 Fit report controls and the 📈 Profile controls (`smoothFitOn`: method LOESS/PMF/CSF/median/SOR or search radius > 1 ft; `smoothProfOn`: method other than median-per-step, or along > 0) and is ticked when either smooths; `syncCbSmooth` keeps it in step when those controls change. **Untick** (`setSmooth(false)`) remembers the current settings (`smoothSaved`) and sets raw (plane 1 ft, median per step, along 0); **tick** restores them, or with nothing saved uses Auto-fit's pick, else LOESS 3 ft; a profile left raw takes the fit's method/radius. Refreshes an open Fit report and Profile. Also, while on, a snap to the point cloud (✎ DRAW) takes the smoothed ground Z at that spot (`cloudSnapSmooth`, label "· smoothed Z") instead of the single lidar point's Z. The ☁ panel now sits above the Profile panel (`z-index:16`) so it can still be clicked with the profile open. Verified headless on the noisy synthetic tiles with real clicks: tick → LOESS 3 ft in both, cloud snap Z error vs the true ground RMS 6.79 ft / max 24.6 ft (raw snap often lands on vegetation) → 0.021 / 0.077 ft; untick → back to raw and identical raw numbers; after Auto-fit (plane 6 ft) the box shows ticked, untick/tick restores 6 ft and the profile picks up plane 6 ft; clicking it with the Profile open works; build 146–150 fit/profile/cloud tests unchanged; zero page errors. |
| 152 | 🍌 BANANA | **Fit report: click an outlier to zoom to it, report stays open as a side panel** — owner: "add the fit report panel, have it that I can zoom to point when click on the outliers." Before, only the small ⌖ button zoomed, and it closed the report. Now clicking anywhere on an outlier row (`.fitOutRow`, `fitGoTo`) selects the point, zooms to it (`zoomToPoint` + Inspector) and keeps the report open, switching it to a **side panel** (`.scrim.panelMode`: no dark backdrop, the backdrop lets clicks through, the report sits on the left at 460 px) so the map is visible and usable — points can be clicked and keyboard shortcuts work (the keydown guard skips the fit report in panel mode). `fitClearOfPanel` slides the view so the point lands in the middle of the part of the map not covered by the panel (works in 2D and 3D, and after the panel is dragged). The current row is highlighted (gold) and scrolled into view; **◀ ▶** step through the outliers (worst first, wraps) with an `n/N` counter; the hud shows pt, code, survey Z, lidar Z and Δ. **⧉ Panel / ▣ Dialog** button switches between side panel and full dialog. The highlight survives a refresh. Esc still closes. Verified headless with real clicks on the noisy synthetic tiles (16 outliers): clicking row 3 selected pt 5350, view zoomed (scale 6), point drawn at x 806 — the middle between the panel edge (532) and the map edge (1080); ▶ → 4/16, ◀◀ → 2/16; a click on the map with the panel open selected that point; `p` switched to pan; Dialog/Panel toggle; changing the search radius kept the highlight; Esc closed; build 146–151 fit/profile/cloud tests pass (the ⌖ check now reports the report still open, as intended); zero page errors. |
| 153 | 🍇 GRAPE | **Smooth ground now changes the drawn point cloud (3D and elevation colours)** — owner: "after selecting all the adjustments for the pt cloud I can't see any change in 3D orbit view when I toggle smoothing on/off." Builds 148–151 only smoothed the numbers (Fit report, Profile ground line, cloud-snap Z); `drawCloud` always drew raw Z, so the view never changed. With Smooth ground on, `drawCloud` now uses `cloudDispZ(c)`: a display Z per point from `cloudSmoothBuild` — per-cell median of the ground points (class 2; 25th percentile of non-noise points when the file has no ground class), 1 ft spike filter, holes filled, then separable 1-2-1 passes to a Gaussian of σ ≈ radius/2 (radius = the one shown next to the checkbox), bilinear per point. Ground points are drawn on that surface, points more than max(1 ft, 4σ) below it are hidden as low noise, non-ground (trees, buildings) stays raw. It's a fast grid version of the chosen method (running LOESS/PMF/CSF at every displayed point would take minutes); the Fit report/Profile/snap values still use the exact method. Built once per radius (debounced 250 ms, cached; key = n, cloud version, radius, ground-only), so toggling back is instant; moving the cloud or adding files bumps `c.ver`. Elevation colours (and aerial-photo fallback colours) use the displayed Z; the 3D cloud snap uses what is drawn. Unticking draws the raw cloud again. Verified headless on the noisy synthetic tiles (600k pts, ±0.15 ft + 0.6 % 2–6 ft spikes): drawn ground Z error vs the true surface RMS 0.332 / max 6.06 ft (off) → 0.024 / 0.087 ft (on, 3 ft, 284 ms), 213 of 410 sampled spikes hidden (low ones) and the high ones drawn on the surface, non-ground points unchanged; canvas pixels change on/off and go back exactly when off; Fit-slider radius 2 / 8 ft rebuilds (RMS 0.027 / 0.016); close-up side view shows the fuzzy ground band collapsing to a clean surface; zero page errors. |
| 154 | 🍊 ORANGE | **Every lidar output can use the adjusted + smoothed points, and the △ surface shows in the 📈 Profile** — owner: "check also if creating a surface is made with adjusted pts in all format options and have the surface viewable in profile view." Checked first: the △ Surface (adaptive TIN and uniform grid), 〰 Contours, ⬠ POLY PNEZD CSV and ⫴ XSEC already used the cloud's Z adjustment and E/N shift / coordinate conversion (the cloud's E/N/Z are stored converted; every Z adds `zAdj`) — but none of them used ☁ Smooth ground. New **Use the smoothed lidar (☁ Smooth ground)** checkbox in all four dialogs (`smOptSync`/`smOptOn`; ticked and enabled when Smooth ground is on, disabled with "raw lidar is used" when it's off): the points come from the same smoothed set the 3D view draws (`cloudSmZ` → build-153 `c.ZD`, built on the spot if not ready), hidden low noise left out. `cloudDEM` (surface + contours) takes `o.sm`; `cloudZAt` takes an optional Z array; polygon CSV via `polyCloudList`. The surface/contour messages and the LandXML `desc` say smoothed or raw. **Profile:** new **△ surface** checkbox (shown when a surface exists): `profSurfLine` samples the surface along the line's drawn shape (step min(cell/2, L/3000)); `surfZAt` interpolates on exactly the exported triangles (adaptive TIN via a bucket index `surfTinIndex`, or the grid split along the flatter diagonal like `surfLandXML`), drawn pink, with gaps off the surface; included in the auto vertical fit; hover shows `surface Z` and `Δsurf`; ↓ CSV gains SurfaceZ / DiffSurfaceZ columns and a SurfaceStation section; updates when the surface or TIN finishes, disappears on Clear preview. Verified headless on the noisy tiles with the cloud shifted E+2 N−1 and Z adj +0.5 (true surface known): LandXML grid raw RMS 0.025 / max 0.162 → smoothed 0.022 / 0.073 ft; TIN raw 0.045 / 0.162 → smoothed 0.023 / 0.063; contours raw 0.162 / 1.15 → 0.024 / 0.058; polygon CSV ground rows raw 0.325 / 6.07 → 0.023 / 0.084; XSEC (avg) raw 0.132 / 0.956 → 0.026 / 0.063 — all small, so the shift and Z adjustment are applied in every output; profile surface line within 0.096 ft of the true ground over 1,830 samples and within 0.0012 ft of `surfZAt` at the line's points; hover, CSV, untick and Clear work; surface/TIN/contour/DXF/profile/multi-file tests still pass; zero page errors. |
| 155 | 🍓 STRAWBERRY | **Edge-preserving lidar smoothing: flattens even ground, keeps curbs sharp** — owner: "find an adjustment method that weighs flatter surface and keeps the hard edges." The build 153/154 Gaussian (and 1-2-1) smoothing rounds a curb into a ramp. New `edgeGrid(z,nx,ny,cs,o)`: a bilateral filter (Tomasi & Manduchi 1998) on the height grid — spatial Gaussian × range Gaussian, where the range residual is measured against the node's own plane (so even slopes aren't treated as edges) using a minmod-limited slope (smaller of the left/right slopes, 0 if they disagree — van Leer 1979, TVD schemes) so a node beside a curb takes its slope from its own side, and against the median of the 3×3 plane predictions (so a lone spike node is pulled in instead of preserved, the classic bilateral weakness); range σ h auto = 2.5×grid noise (from |z − mean of 4 neighbours|), or set by "keep steps over N ft" (h = N/2.5). Used by: (1) ☁ Smooth ground view — new **style** select on the ☁ panel, **edge-preserving (keeps curbs)** default / Gaussian (soft), plus **keep steps over … ft** (blank = auto); grid cs capped at 1 ft in edge mode; each point takes the smoothed plane of whichever of its 4 surrounding nodes predicts it best when they disagree (blends them on even ground); the cache key includes style/step; (2) △ Surface and 〰 Contours — new **Smoothing type** select (edge-preserving default / average 1-2-1), the passes box sets strength (`cloudDEM` `o.smType`); (3) a new ground method **Edge-preserving bilateral plane** (`edgePlane`, in the Fit report, Profile, ⚖ compare and 🎯 auto-fit lists): tricube × range-Gaussian weighted plane, seeded from the 7 nearest points so a shot keeps to its own side of a break. Also tried first: Sun et al. 2007 / Lindsay et al. 2019 feature-preserving (normal-angle) smoothing — at aerial lidar density (~1.3 pts/ft², 1.7 ft cells) a 0.5 ft curb only tilts the neighbouring normals ~8°, inside the angle threshold, so it smoothed across the curb; replaced. Verified headless on the noisy tiles with a synthetic 0.5 ft step added (true surface known), drawn ground Z error RMS: Gaussian 3 ft — all 0.026, within 0.5 ft of the step 0.223 / within 1.5 ft 0.186; edge-preserving 3 ft — all 0.025, 0.094 / 0.081 (6 ft: 0.022, 0.112 / 0.098 vs Gaussian 0.023, 0.236 / 0.207); a cross-section image shows Gaussian ramping the step over ~6 ft and edge-preserving keeping it vertical (a ~1 ft rise remains on the low side where 1.7 ft cells straddle the step — density limit); surface 1.5 ft grid: average 1 pass all 0.030 / near step 0.140 → edge 0.020 / 0.112; local-Z methods at spots 0.3–1.2 ft from the step (r 3): plane 0.181, LOESS 0.152, median 0.152, edge 0.144 RMS (flat ground 0.029 vs plane 0.014 — tricube weighting); view build 0.5–1.4 s vs 0.3 s Gaussian; build 146–154 cloud/fit/profile/surface/TIN/contour/auto-fit tests pass (adaptive TIN keeps more points along the step, 702 → 852, as expected); zero page errors. |
| 156 | 🍑 PEACH | **Curb-aware ground smoothing (no more low-side rise), curb height setting, and 〽 road crown detection** — owner (with 4 real USGS lidar tiles, St Paul): "fix the low side rise next to the curb, the average curb is 0.5, method to sharpen the edge and detect the crown of the road". Measured first: real ground noise is only ±0.04 ft but ground spacing is ~2.3 ft (0.18 pts/ft²), so build 155's grid came out at 5 ft cells that straddle the curb — the cause of the rise. (1) ☁ Smooth ground "edge-preserving" (with a ground class) is now done **point by point** (`curbPtFit`): each ground point gets its own robust local plane (tricube distance × Tukey bisquare, cut-off 0.6 × curb height, seeded at its own Z, 3 passes, ~60 neighbours, radius ≥ 2.2 × point spacing), so ground beyond about a curb height (the other side of the curb face) gets zero weight. **Sharpening:** a low-support point lying between two groups of neighbour planes more than half a curb height apart (2-means) is snapped to the nearer group (a curb-face return); an isolated point (a spike) takes the weighted mean of its neighbours' planes. Files with no ground class keep the build-155 grid. The ☁ panel's "keep steps over" box became **curb ≈ [0.5] ft**. (2) New **〽 Crown** (☁ panel and the ⬠ POLY dialog, `crownCompute`/`#crScrim`): ground lidar gridded in the polygon (median, fill, one edge-preserving pass). A node is a crown node when, across the road (4 directions), a parabola fit over ± the check width (default 12 ft) is concave with its apex at the node, the fall each side is between min/max % (0.8–8), the roughness is under 0.08 ft, the ridge along the road is less than half as strong, and (option, on by default) there is a curb (rise ≥ 0.4 × curb height within ~7 ft) on both sides, within ±12 ft along the road (driveways), with the crown roughly midway. Nodes are joined along the ridge (gaps ≤ 10 ft), pieces in line are joined across gaps (≤ 150 ft, ≤ 3 ft sideways, ≤ 10°), lines < 50 ft dropped. Drawn dashed violet with cross-fall %; **＋ Add as linework** = NEZ points `CROWN B … E` every 25 ft, Z from the grid. Verified headless: real street (260 ft stacked) gutter points lifted by the smoothing median **0.14–0.16 ft (build 155) → 0.02 ft**, road middle unchanged (−0.006); synthetic 0.5 ft step within 1.5 ft RMS 0.094 → 0.047 ft, all 0.025, spikes ≤ 0.15 ft; on a whole real tile (823k pts) 〽 Crown found 31 lines / 4,899 ft along the streets (incl. both carriageways of a divided road and a curved road) in ~3 s, no false lines in yards after the curb test; add-as-linework made 233 NEZ points in 31 CROWN figures, exported, Ctrl+Z undoes; cloud/fit/profile/surface/contour/TIN/smoothing suites pass; zero page errors. Smoothing is ~2–4.5 s per 480k dense ground points (blocks the page while it builds). |
| 157 | 🥝 KIWI | **3D orbit tilt is free — you can look from below the points** — owner: "unlock the orbit to be free, it doesn't let go below pt." The tilt (`orbit.el`) was clamped to 0.12–1.55 rad, so the camera could never go below the horizon. It now runs from straight below to straight above (`ORBIT_EL_MAX` = π/2 − 0.003, ±); the projection, painter's depth order and cloud draw already handle a negative tilt. Guards for the two places that divide by sin(tilt): `retargetOrbitPivot` keeps the current pivot (no jump) when the view is nearly edge-on to the ground plane and no point is under the cursor, and `unprojectAtZ` (✎ DRAW free 3D click) clamps it away from 0. Verified headless with real mouse drags on the real lidar crop plus survey points: tilt went 0.1 → −0.8 → −1.568 (straight below), from a Fit view down to −0.38 (just below the horizon) and back up to 1.12; pivot stays finite; zero page errors. |
| 158 | 🍌 BANANA | **⟋ TMP temp line and ↔ INV inverse work in 3D orbit** — owner: "make the temp line and the invers tool work in 3d orbt". Both tools used to force the view back to 2D. Now `setMode('inv')` keeps the current view (like zoom) and `startTempTool` no longer switches to 2D. In 3D, with either tool, a left click picks and a drag orbits (new generic `drag.clickFn`, same click-vs-drag rule as ✎ DRAW, pivot retargeted under the cursor). Inverse uses `invClick` (factored out; `pick()` already projects with `P3`). Temp line in 3D uses `tempPtAt` → `snap3D` (points, figure lines, offset lanes, and now temp line ends/along them — `snap3D` gained temp lines, so ✎ DRAW / ➕ Add point in 3D snap to them too), else a free click lands on the level plane at the start point's Z (or the pivot's) via `unprojectAtZ`; live hover hud (snap label, E/N/Z, len, az), snap marker and rubber-band preview in 3D. A temp line can be clicked to select it in 3D (`pickTemp` projects with `P3`). Verified headless with real mouse clicks in 3D: inverse 1→3 gave slope dist 111.821 / ΔZ 2.000 and stayed in 3D; a drag in inverse mode orbited (az +0.64) without changing the picks; temp line endpoint-snapped pt 2→pt 4 with their real Z (101/103); a free click landed exactly under the cursor (0.000 px) at the start's Z; a new line snapped onto temp line 1's end; clicking a temp line in 3D selected it; 2D inverse and temp line unchanged; zero page errors. |
| 159 | 🍇 GRAPE | **⬠ POLY: 🛰 USGS lidar download + 🌐 Google 3D view** — owner: "add way to import google 3d data into the app inside the poly line". Told first that Google's Maps Platform terms don't allow extracting its Photorealistic 3D Tiles (no points/surfaces/exports/caching); owner chose **both** a view-only Google viewer and a free-lidar import. New buttons in the Polygon Export dialog. **🛰 USGS lidar…** (`#usgsScrim`): reads the project index (`hobuinc/usgs-lidar` resources.geojson, cached), lists the USGS 3DEP projects on the public AWS bucket `usgs-lidar-public` whose footprint covers the polygon (newest/full-cover first), walks the Entwine (EPT) octree over the polygon's box to the chosen detail (full / ~2.5 / ~5 / ~10 ft; `usgsPlan`, loads child hierarchy files on demand), shows the estimated point count (refused over the 8 M cloud limit), downloads the node LAZ files 6 at a time (one retry, Stop), decodes them with laz-perf and keeps only points inside the polygon. The result REPLACES the loaded cloud (asks first) as a normal cloud with crs Web Mercator (`USGS_PROJ`, `xf:'file'`: EPSG:3857 m → lat/lon → Ramsey ft, Z m → US ft), then the usual ☁ dialog opens for the Z adjustment — so surface, contours, XSEC, crown, fit report, profile and exports all work on it. **🌐 Google 3D…** (`#g3dScrim`): CesiumJS 1.120 from jsDelivr (loaded on first use) with `Cesium3DTileset.fromUrl('https://tile.googleapis.com/v1/3dtiles/root.json?key=…')` (the app's existing Google key — needs the **Map Tiles API** enabled with billing), credits on screen, `ClippingPolygonCollection` (inverse) to show only the polygon (checkbox), survey points (+ ids when ≤400) as entities and the polygon outline + figure lines as a `PolylineCollection` (worker-free); heights = survey Z (m) + **height offset** (≈ geoid height, default −27.8 m) with **Auto** = median of (Google surface − survey Z) via `sampleHeightMostDetailed` at up to 40 points. Nothing from the tiles is stored; the viewer is destroyed on close. Esc closes; letter shortcuts are blocked while it's open. Verified headless: USGS download for a 240×240 ft St Paul polygon → 68,631 points (all inside, ground median 913 ft, 7 s, project MN_CentralMissRiver_5_B22); against the owner's own uploaded USGS tile (UTM 15N file) the downloaded ground matches with best horizontal shift 0.0 ft and median ΔZ 0.000 ft (mean \|ΔZ\| 0.023 ft over 14,502 1-ft cells); Google viewer with Cesium served locally and a stand-in tileset: tileset loads, clipping cuts it to the polygon and untick shows all, Auto recovered the stand-in's exact offset (−24.93 m median, true −24.32…−25.84), a 403 (API off) shows a clear message with the survey still drawn, Esc/close destroy the viewer, `o` doesn't switch tools; zero page errors. Not testable here: real Google tiles (sandbox blocks Google). Cesium's workers (needed for Google's Draco-compressed tiles) don't run when the app is opened as a local `file://` — the viewer says so; open the app from its web address. |
| 160 | 🍊 ORANGE | **☁ point cloud snap in the OSNAP box, for every snap tool, 2D and 3D** — owner: "on the osnap floating add pt cloud snap have it work on all tools". New **☁ point cloud** checkbox in `#snapBox` (`snapEnabled.cloud`, shown only while a cloud is loaded and shown; hidden for insert-on-line, which must stay on its own line). It is the last tier of both snap engines: `snapPoint` (2D: endpoint > intersection > midpoint > nearest > cloud) and `snap3D` (points/temp ends/offset ends > along lines > cloud), via `cloudSnapAt` (2D prefers a ground class-2 point; Z includes the cloud's Z adjustment and the smoothed ground Z when ☁ Smooth ground is on). So COGO pick, ⟋ TMP temp line (2D/3D), ⫴ XSEC alignment, ✎ DRAW (2D/3D) and ➕ Add new point after… (2D/3D) all snap to lidar points. The ✎ DRAW box's own cloud checkbox now drives the same flag (`dlnCloudSnap` removed). Cloud snaps have their own `type:'cloud'` with a dashed-ring marker and green highlight. `snap3D` now also obeys the endpoint/nearest checkboxes. The OSNAP box now shows in 3D for DRAW, temp line and Add-point (intersection/midpoint dimmed there), and it lifts above the ☁ panel when both are in the bottom-right corner (they overlapped). Verified headless with real mouse moves/clicks on a 300k-pt .las: COGO pick filled N/E/Z exactly from the class-2 lidar point (Z incl. +0.25 adj); unticking the box stopped the snap; temp line 2D and 3D, XSEC, DRAW 3D and Add-point 3D all snapped to the cloud with the cloud row highlighted; OSNAP box sits above the cloud panel; the build-158 3D temp/inverse test still passes; zero page errors. |
| 161 | 🍓 STRAWBERRY | new **🪧 TSGN Rotation** tool — owner: write `TSGN <angle>` on every traffic sign so the Civil 3D block faces the drivers who read it, like 🧭 UGW→CPN (auto first, editable review, nothing written until Apply). Each sign keeps h = travel heading of the traffic it serves (math °, CCW from E); written angle = (sense·(h − zero)) mod 360, default 0 = faces traffic going S, CCW → (h − 270) mod 360, 2 decimals; 0-direction (S/N/E/W) and CCW/CW in the review, remembered in localStorage (`fbkTsgnSettings`). CL lines (`tsgnClLines`): figures whose code matches the glob (default `*CL`) in vertex order, plus *CL points with no B grouped by code in file order (split at gaps > 300). Nearest CL segment gives t and cross: two-way → sign serves the driver with it on the right (h = cross<0 ? t : −t); another CL parallel (|dot|>0.9) within the pair spacing (100) = divided road, one-way each, median on the driver's left; per-line override auto / two-way / one-way → / one-way ←. Flags (orange, listed first): farther than max (150) from every CL; within 1.5 of a two-way CL; intersection (another CL < max(1.6d, d+20) and |dot|<0.5, kept as `alt` for the ↔ button); existing angle > 30° off auto. Row: angle input (blank = skip), auto note (CL, distance, why), resulting description, ⟲ flip, ↔ cross street, 🎯 aim (click where drivers come FROM; 3D solves the 2×2 from P3 of sign/+1E/+1N on the sign's level plane), ⌖ zoom, ↺ auto. 👁 Preview hides the list, click a sign to return to its row, Esc returns. ↥ Upload icon (PNG/SVG of the block at rotation 0, kept in localStorage) + size slider. ↻ Re-run auto clears hand edits; setting changes keep them. Apply: one `saveState`, replaces the number right after TSGN (never stacks), logEdit per change, "written to N of M". `drawTsgn()` (2D and 3D, after `drawUgwPickRing`): pending angles during review/preview, otherwise every TSGN that already has an angle; post circle + face line toward approaching drivers + blue traffic arrow, in screen px; in 3D a post with a panel, red when the camera sees the face, grey from behind, painter-sorted. Verified headless with real clicks on a synthetic FBK: sign S of an eastbound CL 90, N 270, W of a northbound no-B CL 0, E 180; intersection flagged with cross-street alt 0; NBCL/SBCL 60 apart → median and outside NB signs 180, outside SB sign 0; far sign and existing `TSGN 45` flagged; flip, ↔, auto, 2D aim (from W → 90), 3D aim (from S → 180), preview click-back, one-way ← override, hand edit surviving a setting change, Re-run clearing it, icon upload; Apply then Apply again = identical (0 written); 🔎 Check codes leaves `TSGN 90.00` alone; N/CW convention gives the expected values and is stored; zero page errors. |
| 162 | 🍑 PEACH | **🪧 TSGN Rotation: check each road's direction (one-way / two-way) in OpenStreetMap** — owner: "add check status of the direction of the road if it two or one way for the signs tool, see if the online map tool that free to find this out". New **🌐 Check road direction (OpenStreetMap)** button in the TSGN review (`tsgnCheckOsm`): one Overpass API query (free, no key; `overpass-api.de`, then `overpass.kumi.systems`, then `maps.mail.ru` as fallbacks, 30 s each) for every `highway` way in the box around the CL lines + 150 ft (`surveyToLL` corners; refused over ~7.5 mi), footways/paths/cycleways etc. dropped, geometry converted with `llToSurvey`. `tsgnOsmMatch`: samples every ~20 ft along each CL line; every OSM way within 60 ft and parallel (|dot|>0.8) gets a vote; ways covering ≥30 % of the line are candidates, the nearest on average wins. oneway=yes/1/true, junction=roundabout or highway=motorway → one-way, → when the OSM node order runs with the CL vertex order, ← when against; oneway=-1 → reversed; no/missing → two-way; reversible/alternating → left for the user; two opposite one-way ways with the CL roughly midway (both ≥5 ft, distance ratio ≤3) = divided road mapped as two carriageways → two-way (so a separately surveyed NBCL next to its own one-way way stays one-way). The result sets that line's road type (still editable) and shows under it in "CL lines & road type" (green, or orange for no match); the row's reason reads e.g. "one-way ← (OSM)"; a status line gives the counts and the © OpenStreetMap contributors (ODbL) credit. Hand edits on rows survive; a failed lookup shows a red message and changes nothing. The sandbox can't reach any Overpass server, so it was verified headless against a mocked Overpass reply built from the test FBK (ways 3–4 ft off the CLs): a one-way drawn against the RDCL → both RDCL signs 270 (westbound); a two-way residential + footway along AVCL → two-way (footway ignored); one-way NB/SB ways on the NBCL/SBCL pair → → and ←, angles unchanged (180/0); two opposite one-way ways either side of the single NSCL → two-way divided; all three servers failing → error shown, rows unchanged; a hand override after the check works; build-161 tests unchanged; zero page errors. Confirm with a real job in a browser. |
| 163 | 🍌 BANANA | new **🏢 Building envelopes from the point cloud** (⬠ POLY → 🏢 Buildings…, or 🏢 Bldg on the ☁ panel) — owner: "build[,] select area using [POLY] and add to existing code BLD* for lidar data to extract the building envelope[;] look online for good code that does the job well." Researched the literature first (Zhang/Yan/Chen 2006 → Sampath & Shan → Awrangjeb; the same order ArcGIS's Regularize Building Footprint follows) and implemented that pipeline: class-6 (building) points inside the polygon — or, with no classification, every return more than `minH` above a lowest-return ground grid whose cell is smooth enough to be a roof rather than a canopy — are gridded, morphologically closed, hole-filled, split into 4-connected components (one per building, dropped under the smallest-building area or 25 points), traced around the filled cells, Douglas-Peucker simplified, **each edge re-fitted to the real lidar** (the band behind it is cut into one-cell slices and the outermost return of each slice taken, median of their offsets + a 1/(density×slice width) half-spacing correction — the grid outline alone sits about half a cell outside the truth), then **squared up**: dominant wall direction by a robust Hough-style scan (tent kernel, so a genuine diagonal wall can't drag it), refined off the lidar edge fits, every edge within the angle tolerance snapped to it or its right angles, same-direction neighbours merged, short non-snapping edges dropped as raster noise, and neighbouring edge lines re-intersected for the corners. Gated by a rectilinearity score R (|Σ L·e^i4θ|/ΣL ≥ 0.6 — a round tank is left as traced) and by a movement clamp (no corner further from the traced outline than 2× the point spacing, 2–5 ft; over that the squaring is thrown away and reported). Courtyards are kept as their own closed rings when they are ≥ 200 sq ft **and** something low was actually shot inside them (a dark-roof dropout has nothing in it, so it is filled). Corner Z from the eave (20th percentile of the roof points at that corner), the roof, the ground or a set value; an eave inset pushes every edge line in by the roof overhang and re-intersects (the lidar sees the roof, not the wall — default 0, so what you get is the roof edge unless you say otherwise). Preview in 2D and 3D with areas; ↓ Export DXF (layer BUILDING / BUILDING-COURTYARD); ＋ Add as linework writes one closed figure per building, `BLD1 B … BLD1 CLS`, **numbered on past any BLD<n> already in the job** (a courtyard is `BLD1C1`), as NEZ points at the end of the FBK, one `saveState` so Ctrl+Z undoes. Verified in a real headless browser against synthetic lidar with known ground truth at both ends of real aerial density: at 1.5 pts/ft² a 60×40 ft building rotated 18° and a 50×30 ft one at 45° each come out with **exactly 4 corners, 0.11–0.32 ft corner error, area within 1.4 %, dominant direction within 0.3°**, and an L-shaped building with exactly 6; at 0.35 pts/ft² (USGS 3DEP-like) the same three come out with the right corner counts, 0.12–0.82 ft corner error and area within 2.6 %. A donut building recovered its 24×24 ft courtyard; a 12×12 ft shed was correctly dropped by the area filter; class-5 trees were ignored. Real-UI run (mouse-drawn polygon, real clicks): the dialog opens, eave inset 1.25 ft shrinks the outline by 393 sq ft and grows the courtyard by 126 (both as predicted), all four Z modes work, the DXF downloads, ＋ Add makes BLD1 + BLD1C1 as closed figures, a second run starts at BLD2, Ctrl+Z undoes, the FBK export carries the NEZ lines, Esc/Clear/backdrop/drag all behave, the letter-key tool shortcuts are suppressed while the dialog is open, and contours/crown/snap still run on the same cloud — zero console errors throughout. Parameter defaults were calibrated by sweep, not guessed: min points per cell 1 with a cell ≈2× the measured point spacing beat every alternative at both densities (min points 2 at the finer cell left 7–19 false corners on sparse data). One tried-and-rejected idea is recorded: a 3×3 majority filter on the occupancy grid, which erodes the shape and cost 7–23 % of area. **Known limit, by design:** with no class 6, a tree touching or overhanging a roof corrupts that part of the outline (the roughness test can only reject the rough cells) — the movement clamp then refuses to square it and says so, rather than inventing a wall. |
| 164 | 🍇 GRAPE | **🏢 Buildings reads a bare-earth / ground-only layer, where the building is the HOLE and not the points** — owner, after testing build 163: "not great, I just tested using the ground lidar layer, there will [be] open gaps in the lidar." Build 163 only knew two sources, class-6 roof points and height-above-the-ground, and a bare-earth tile (or a cloud with only the ground class shown) has neither — every building has been *removed* from it, so all that is left is the gap. New **Gap in the ground layer (bare earth)** source, picked automatically by a new `bldAutoSrc()` that counts what is actually inside the polygon (class-6 → read the roofs; a real number of other above-ground returns → height above the ground; otherwise → gap). **The void is a distance test, not a count:** "a cell with no return at all" is a rare-event test that traces out far too ragged (first attempt: 8–19 false corners on a rotated building), so a cell is building when there is **no ground point within R**, R = 1.5× the measured ground spacing — the cells that DO hold ground are dilated by R and whatever is left inside the polygon is the building. That makes the boundary smooth, at the cost of a known inset of R, which the rest of the pipeline is told about: the edge re-fit looks for the **innermost** ground return of each slice instead of the outermost (one `sgn` through `bldSliceMax`/`bldRegularize`, the half-spacing correction flipping with it), and the movement clamp gets `R·√2` of slack — the distance a right-angle **corner** has to travel when each edge is inset by R perpendicular (without the √2 the 45° building missed the clamp by 0.28 ft and silently kept its shrunken traced outline, −30 % on area). The morphological opening is skipped in gap mode (the distance test already de-speckles, and an opening on top only rounds the corners), the suggested cell drops to ≈0.8× the ground spacing, a hole in a void is a courtyard by construction (it has ground in it — no low-return test needed), and the 25-point floor and roof-roughness test don't apply. Corner Z can only come from the ground or a set value, so eave/roof are disabled and the dialog switches to ground automatically. **A real sign bug in build 163 found and fixed on the way:** `bldTraceRings` always puts the building on the left, so the outward normal points away from the building material for an outer ring **and** for a courtyard — build 163 passed `-sgn` for holes, which looked for the points on the empty side; corrected to the same sign for both (the roof-mode courtyard is byte-identical to its build-163 verified value again, 548 sq ft, confirming the roof path is back where it was). Verified on a new synthetic bare-earth scene — ground only, 0.40 pts/ft², buildings cut out of it, plus two tree clumps thinned to 45 % to make the speckle voids a real canopy leaves: the mode is auto-picked, and a 60×40 at 18°, a 50×30 at 45°, an L-shape and a 60×60 with a 20×20 courtyard all come out with the **right corner counts (4/5/6/4) and areas within 0.7–2.6 %** (0.53–0.88 ft corner error), while a 12×12 shed and the tree speckle are correctly dropped; ＋ Add as linework writes them as `BLD1 B … BLD4 CLS` plus `BLD2C1` for the courtyard with ground-derived corner Z. A cell-size × closing sweep is recorded: the plain count test gave 8–19 corners on the 45° building at every setting, the distance test gives 4–5, and ≥2.5 ft cells collapse (use the suggested ≈1.25 ft). Re-ran the whole build-163 battery — roof mode byte-identical (A 0.11–0.16 ft / +0.8 %, D 0.13–0.32 ft / +1.4 %, donut 6436 + 548 courtyard), sparse roof mode unchanged, the full real-UI run (polygon by mouse, eave inset, four Z modes, DXF, add-as-linework, second run → BLD2, undo, FBK export, Esc/Clear/drag/key-guard) and contours/crown/snap all still clean, zero console errors. **One thing the owner should know: in gap mode there is no eave bias** — the ground stops at the *wall*, not at the roof edge — so this mode gives the wall directly and the eave inset should stay at 0. |
| 165 | 🍊 ORANGE | **3D stays 3D when you pick SEL, and a new ▣ 2D button** — owner: "fix when 3D view and select tool that it stay in that view, add 2D button above the 3D." `setMode` forced `is3D=false` for every tool except `orbit` (and, since builds 30/158, `zoom`/`inv`), so clicking **SEL** — the tool you need to select and edit anything — threw you straight back to plan view, even though editing in 3D has worked since build 83. `sel` now joins `zoom`/`inv` in leaving the view as it is, and a new **▣ 2D** tool button directly above **⟲ 3D** goes back to plan keeping whichever tool is active (`setView2D`; `mode==='orbit'` falls back to SEL, since orbit is a 3D-only tool). It does not refit: the 2D view you left is restored exactly, because no view transition happens (`wasOrbit` is already false by then). The two buttons now show which **view** is live, not which tool — `t2D` is `on` whenever `!is3D`, `tOrbit` whenever `is3D`. The 2D-only flows that relied on `setMode('sel')` to drop out of 3D (⬠ POLY, ⪴ XSEC, the COGO canvas pick's object snap, the UGW→CPN pick, the Dup # zoom button) would all have silently stayed in 3D after this change — found by grepping every `if(is3D)setMode('sel')` call site before shipping, not by a test failure — so they now call a new explicit `force2D()` helper instead, which keeps their old behaviour exactly. Verified in a real headless browser with real button/canvas clicks on a synthetic job: entering 3D then clicking **SEL** keeps `is3D` true with `mode==='sel'` and the ⟲ 3D button still lit; a real move/down/up click on a point's own `P3()` projection selects that exact point (pt 102) with the Inspector's `#fDesc` enabled, and typing into it + clicking the real **Apply** button changes `p.desc` while still in 3D; a real click on a line selects the figure in 3D; pressing **V** in 3D stays in 3D; **▣ 2D** returns to plan with `mode` still `sel`, the hud reading "2D plan view", the legend back, and `view.s/x/y` byte-identical to before entering 3D; clicking it again says "already in 2D plan view"; **▣ 2D** from `mode==='orbit'` lands on `sel`; ⬠ POLY and the COGO pick still force plain 2D from 3D; ⊕ WIN and ↔ INV still stay in 3D; the Help → Tools table has the new **▣ 2D** row. Getting Started, the `HELP_CANVAS_TOOLS` ⟲ 3D row and the Inspector's own 3D note all updated so none of them still implies SEL leaves 3D. Zero page errors. `index.html`'s inline script still parses clean (`node --check`). |
| 166 | 🍓 STRAWBERRY | **✦ MOVE and ✋ PAN work in 3D too** — owner, right after build 165: "make pan and move tool stay in 3D view too." `setMode` no longer forces the view back to plan for ANY tool: the `else if(...)is3D=false` branch is gone entirely, so ⟲ 3D is the only thing that enters 3D and ▣ 2D the only thing that leaves it (a 2D-only flow still calls build 165's `force2D()`). **PAN in 3D:** a plain left-drag pans (`drag={pan:true,...,x0:orbit.ox,y0:orbit.oy}` — the same drag type build 80's middle-mouse pan already used, so no new pan code), and **Shift**-drag orbits — the opposite way round from every other tool, which is what makes orbiting still reachable without leaving the tool. (The generic 3D branch reads `shift` as "pan", so the shift case asks for an orbit drag explicitly with `shift:false`, after the usual build-80 pivot retarget.) **MOVE in 3D:** dragging a shot point moves it across the **level plane at that point's own elevation**, via `unprojectAtZ(sx,sy,drag.z)` — an exact inverse of `P3` at a fixed Z (already used by ✎ DRAW's free 3D click since build 138), so this is a well-defined operation, unlike the general "where in 3D did this screen drag land" problem that keeps the canvas-click insert flows 2D-only. It is the same `moveTo` as 2D (rewrites HA/SD from the new position, ZA untouched), so a drag in 3D and the same drag in plan produce the same edit. A MOVE drag that doesn't start on a point still orbits; an NEZ/control point still just selects (nothing to rewrite), exactly as in 2D. **A real pre-existing bug found and fixed on the way:** Ctrl+Z after a move only half-worked, in 2D as much as 3D — the live drag overwrites `p.E/p.N` on every `pointermove`, but `saveState()` was called inside `moveTo` on **release**, so the snapshot already held the dragged coordinates: undo restored the original HA/SD and left E/N where they were dropped, i.e. the drawing didn't move back (reproduced directly — `move3D_undoRestoresHaSd` true, `move3D_undoRestoresEN` false). `saveState()` now runs where the move drag STARTS (both the 2D and the 3D branch of `pointerdown`) and `moveTo` no longer takes a snapshot of its own; `moveTo` has exactly one call site, so nothing else is affected. Verified in a real headless browser with real mouse drags on a synthetic job with genuine `F1 VA` shots, each test point first centred with `zoomToPoint` (a first run had the drag pass under the `#legend` overlay, which swallowed the remaining `pointermove`s and the `pointerup` entirely — the same floating-overlay trap build 57 documented; it looked exactly like a broken 2D move until the events were logged): 3D MOVE lands within 0.01 ft of the app's own `unprojectAtZ` at the point's Z, HA/SD rewritten with ZA unchanged, the new HA/SD reproduce the new E/N to 0.002 ft, one `mv` log entry, cursor `move`, still `is3D`; Ctrl+Z now restores E/N **and** HA/SD exactly; a drag off a point still orbits; a control point is selected but never moved. 3D PAN moves `orbit.ox/oy` by exactly the mouse delta with `az`/`el` untouched, and Shift-drag rotates without panning by the delta while the pivot retarget keeps a real point's screen position to 0.01 px. 2D PAN, 2D MOVE and 2D move-undo all still correct; ⬠ POLY still forces plan view; build 165's suites (SEL stays in 3D, ▣ 2D round-trip, real 3D click-select-and-edit) and build 104's orbit zoom-to-point all still pass. Help → Tools (✦ MOVE, ✋ PAN, ▣ 2D, ⟲ 3D rows), Getting Started and the Inspector's 3D note updated. Zero page errors. `index.html`'s inline script still parses clean (`node --check`). |
| 167 | 🍑 PEACH | **the City of Saint Paul 2026 code list and its CAD symbols are built in** — owner: "add the code list and symbols from the Saint Paul code list from art[i]fact". Taken straight from the city's own kit (the `St Paul Survey Codes` artifact), not retyped: `SP_CODES` holds all **208** codes with description, point/line type, category, NCS CAD layer, Trimble controller groups and the Civil 3D label format (code register + the `DescriptionKeys`/`PointStyles` sheets of `StPaul_Civil3D_CodeList_2026.xlsx`), and `SP_SYMN`/`SP_SYMP` hold the **90 point-symbol blocks** of `StPaul_Point_Blocks_2026.dxf` — read with `ezdxf`, nested `INSERT`s expanded, wipeout masks dropped, arcs/bulges/ellipses tessellated, Douglas-Peucker simplified, and scaled so each block's own **insertion point (the shot) stays at (0,0)** (scale by the largest |x|,|y| rather than re-centring on the bounding box, so a symbol drawn off its insertion point — e.g. `V-TOPO-SIGN`, a sign head above the post base — keeps that offset) and the drawing fits in [-1,1]; 40 KB of primitives (`l` polyline / `f` filled polygon / `c` circle / `t` text with the DXF align codes). **On the canvas:** `drawPtSymbol` now looks the point's first code token up first — a **point** code with a block of its own draws that real city symbol around the dot (half-size `r+9` px, coloured by the code's category via `SP_CAT_COL`), behind the same `p.kind==='ctrl'||view.s>3||hot` visibility gate build 55 already used, so symbols still declutter when zoomed out. A code whose city point style is only a plain marker (`m_X`/`_DotSmall`/`AeccTickTriangle` — ground shots, REF, FFE, building lines: 93 of the 208) is deliberately **left to build 55's existing fallbacks**, so a file of ordinary ground shots doesn't gain an X on every dot; the marker is still shown in the Help list, so the register stays complete. Deliberate behaviour change: `TCTR`/`TDTR` now draw the city's real conifer/deciduous tree blocks instead of the 🌲 emoji, and `CP`/`CHK`/`CIP`/`CMN`/… draw their real monument symbols instead of the generic orange "code starts with C" triangle — the emoji/triangle fallbacks still fire for any code *not* in the city list (legend updated to say so). **In the app:** a new searchable **St Paul Codes** tab in ❓ Help lists all 208 rows — rendered symbol, code, description, type, CAD layer, controller group — built once (208 small DPR-aware canvases) and filtered by code/description/layer/group; the single-point Inspector gains a **St Paul code** row naming the code's description, type and CAD layer whenever a point carries one. Verified in a real headless browser: all 208 codes and 90 blocks load, every one of the 208 Help canvases actually paints pixels, the filter narrows to 12 rows for "manhole" and 7 for "pull box" and restores to 208 when cleared, Esc closes Help; a synthetic file of 37 real codes renders the right symbol per point in a screenshot (manholes double circles with their letters, boxes/pull boxes/pedestals square/rectangle/chamfered, hydrant, wheelchair `THC`, mailbox, conifer vs deciduous trees), the Inspector reads "SANITARY MANHOLE · point · V-NODE-SSWR-SYMB" for a `SNMH` point, and a regression file (figures, `exportFBK`, `exportDXF`, `applyKnockdown`, unknown codes falling through to the old fallbacks) runs unchanged with zero page errors. `index.html`'s inline script still parses clean (`node --check`). |
| 168 | 🍒 CHERRY | **new ⊛ REF3 Center tool — a vertical object shot from both sides gets a point in the middle** — owner's rule: REF adjusts the flow line, REF1 the edge of traveled way, **REF3 centres a point between two shots**; never swap them. You can't stand the rod in the middle of a tree trunk, so the crew shoots the object from both sides: one side carries the real code and size (`TDTR 12`), the opposite side is shot `REF3`, either one first. New toolbar button opens a review (nothing is written until Apply, same contract as 🧭 UGW→CPN): every REF3 point is pre-paired with the **nearest coded vertical object within 3 ft** (`REF3_OBJ_CODES` — trees, poles, posts, signs, hydrants, wells …; a tie within half a foot goes to whichever shot sits next to it in the file, since the pair is normally shot back to back), each row editable by typing a point number, **📍** picking it on canvas (2D or 3D, looping gold ring on the REF3 origin while picking, Esc cancels) or **⌖** zooming to it, blank = skip. Apply writes a new `NEZ` point at the exact midpoint (`Z` = average of the two) carrying the object's own full description, placed right after whichever source shot comes last in the file (`posAfter`, the build-38 export anchor); **both originals become plain `REF3` and are commented out on export** with the build-135 `Deleted-` marker — they stay live in the app, so they can still be checked, and `parse()` strips the marker back off and re-tags the point (`refCmt`) so the file round-trips. Also fixed by rule: `findRefPoints()` excluded only `REF1`, so a `REF3` shot was being treated as a flow-line reference by Knockdown — both are now excluded (`REF_RESERVED`). And `parse()` no longer flips the global “comment out every REF-only line” checkbox for a `REF3`-only commented line, so loading a job that used this tool doesn't silently comment out every other REF in it. **A real bug found and fixed during testing:** re-running the tool paired each already-centred REF3 shot with the centre point the previous run had just created (it carries the object's code and sits half the pair spacing away — a perfect-looking partner), making a duplicate every run; a REF3 shot that has been centred is now excluded (`ref3Used`: the `Deleted-` tag, which survives export and reload, plus an in-session flag), a centre point is never the object half of another pair, and the review says how many were left out. Verified end-to-end in a real headless browser with real button/canvas clicks on a synthetic job (a tree pair shot as `F1 VA` observations, a pole pair shot as `NEZ` with the REF3 side first, a lone REF3 far from anything, a REF3 next to a *ground* shot, and a REF + REF3 both next to the same RBCB point): centres land on the exact midpoint with the right code (`TDTR 12`, `UPP`), the ground shot is correctly not grabbed, `findRefPoints()` returns only the real `REF`, re-running creates nothing and reports “4 already centred, left out”, Undo restores both descriptions and removes the centres (Redo re-applies), export → reload → re-export is **byte-identical** with the `refCmt` flags restored and the global checkbox still off, a hand-typed target overrides the automation (even to a code that isn't on the vertical-object list), a bad/REF-only/self target is reported instead of applied, two rows aimed at one object warn, picking works in 3D orbit without leaving 3D, Esc/Cancel change nothing, and an export with the tool never run is byte-identical to the source file. Zero page errors. `index.html`'s inline script still parses clean (`node --check`). |
| 169 | 🥝 KIWI | **Nearmap as an extra aerial source, and a 🛰 Aerial dialog to choose which imagery is used** — owner: "add extra aerial option … paste the URL to access the imagery", with an API key of their own. New **🛰 Aerial** toolbar button opens `#aerScrim`: paste the Nearmap **API key** or the whole URL (`https://api.nearmap.com/wms/v1/latest/apikey/<APIKEY>` — `nmParseKey` also accepts `?apikey=` or a bare key), pick the **layer** (Nearmap · Nearmap WMS · Country Latest · Satellite) and set which source the 🗺 MAP background tries first (Auto = Nearmap when a key is set → county → Esri → NAIP; Nearmap only; the old county chain; Esri → NAIP). The key lives in `localStorage` (`fbkNmKey`/`fbkNmLayer`/`fbkMapPref`) — never in the job file — and the dialog shows a **GetCapabilities** link built from it so the real layer names can be checked. Nearmap is asked for as **WMS 1.1.1 GetMap in EPSG:3857** (1.1.1, not 1.3.0, because its `SRS` axis order is unambiguously x,y and matches the Web Mercator bbox the Esri/NAIP path already builds) — so it drops straight into the existing single-tile mercator branch of `fetchMapTiles` and into `aerTileReq`, meaning 🎨 **Colour from aerial photo** gets Nearmap too (new option in its source list, enabled only once a key is set; Auto now follows the same chain). The hard-coded esri→naip fallback was replaced by `mapChain()`/`mapNext()`, so any source that is blocked falls through to the next one and the error banner names the whole chain. **With no key saved nothing changes at all** — `mapChain()` returns the old `['ramsey','esri','naip']`. Verified in a real headless browser with real clicks: badge reads build 169; with no key the Nearmap photo-source option is disabled and the chain is byte-identical to before; pasting the full URL stores just the key (`ABC-123_xyz`), `KEY2`/`KEY3` parse from the two URL shapes; after Save the chain is `nearmap,ramsey,esri,naip`, the photo-source option enables, and toggling 🗺 MAP really does request the Nearmap GetMap URL **first** (intercepted) before falling through the rest of the chain (every host is blocked from this sandbox, which exercised the whole fallback); reopening shows the saved key/layer and a live capabilities link; Esc and the backdrop close it; a letter key (`o`) while it is open no longer switches tools; Clear key + Save returns to the old chain and re-disables the option; zero page errors. `node --check` passes. **Unverified from here:** the sandbox blocks `api.nearmap.com`, so the real server has never answered — the owner should paste their key and confirm the imagery draws; if a layer name is refused, open the capabilities link and pick the name it lists. |
| 170 | 🍋 LEMON | **new ◎ Sewer check — side-load the city sewer ZIP and verify manhole codes** — owner: "add sewer zip side load to fbk checker app to verify mh shoot that correct code was used". Compares SNMH/STMH/SCBMH/UMH/UAMH shots with the GIS pipe ends within 10 ft; see the dedicated section below. The sewer data is never committed here. |
| 171 | 🍌 BANANA | **RT/X chain visual aid — a numbered, sign-colored badge per leg, matched between the line editor and the map** — owner: "ADD VISUAL AID ON THE RT COMOND ADD SMALL NUMER AT AT EVERY SPACE AND SOWN THE SAME NUMBER ON PLAN SO IT CAN HELP TO FIX NECTIVE AND POSTIVE VALUE BECATION WITH MEASUSE THE WIETH I EASLY LOOSE TRACK OF MY TURN" — a long `RT`/`X` chain on one point (build 44) is several values in a row, each turning off whatever direction the PREVIOUS leg ended facing, and nothing on screen ever showed which typed number produced which actual turn — so a sign mistake (right vs left, extend vs short) was only found by trial and error. `figurePolylineFromVerts` (the one already-verified function that walks a chain into actual drawn points, shared by rendering and the snap engine — see build 107) now also collects a `jogMarks` array alongside its point list: one entry per leg actually drawn, `{E,N,Z,vi,leg,val,type}` — `leg` is 1-based within THIS point's own chain, in the same order `v.jogs` is defined in, so it can't drift from what's actually rendered. **On the map:** `drawSelFig` (already the one place that highlights the currently-inspected line, with its own existing 1/2/3… draw-order numbers at each real vertex) now also drops a small filled circle at every `jogMarks` position with that leg's own number inside it, colored by the sign of its value — cyan for positive (RT: right · X: extend) and pink for negative (RT: left · X: short) via a new shared `jogLegColor(v)` — so it only shows while that line is selected, not cluttering every figure on screen. **In the line editor:** `inspectFig`'s vertex row for the point that carries the chain gets a new `.jogaid` strip right under its raw FBK text — the same numbered, same-colored badge per leg (`jogLegsHtml`, reusing `jogLegColor` so the two can't disagree), each followed by its type/value and the plain-English direction (`RT 6 (right)`, `RT -12.2 (left)`, `X -3 (short)`) — so the number in the text and the number on the map are the literal same leg, and the sign-to-direction mapping is spelled out instead of having to remember it. Verified end-to-end through the real `figures()`/`inspectFig`/`drawSelFig` pipeline in a real headless browser (not poked state) on a synthetic `RBCB1 B` → `RBCB1 RT 6 -12.2 -5 -12.2 E` chain: `figurePolyline(f).jogMarks` returns the 4 legs in order with the exact world positions the existing (unchanged) chain math already produces; the vertex row renders exactly `① RT 6 (right)  ② RT -12.2 (left)  ③ RT -5 (left)  ④ RT -12.2 (left)`, with badge ① cyan and ②-④ pink; a zoomed screenshot of the map shows the identical 4 numbered, matching-colored badges sitting exactly on the 4 turn points of the drawn jog loop, distinct from (and not overlapping in meaning with) the existing gold per-vertex draw-order numbers. `index.html`'s inline script still parses clean (`node --check`). |
| 172 | 🍇 GRAPE | **RT/X jog badges on the plan are now clickable — click the numbered dot to flip its sign** — owner, right after build 171 shipped: "OK NOW ADD THAT ON PLAN THAT I CAN PICK THE NUMBER ON PLAN TO CHANGE DRICTION." Build 171 only drew the numbered, sign-colored badges — matching a leg's number in the vertex-row legend to the turn point on the map — but changing a turn still meant typing a new value into the raw FBK text. Each badge is now a live pick target: `figureVerts` (the filtered vertex list `figurePolylineFromVerts`/`strokeFigureMain` share, build 107/171) carries the vertex's own real `PTS` index (`i:v.i`) through, so every `jogMarks` entry `figurePolylineFromVerts` already builds now also records which point it came from (`pt:v.i`, alongside its existing 1-based `leg`); `drawSelFig` stores each badge's on-screen position into a new global `jogHits` list (`{sx,sy,pt,leg}`, rebuilt every draw while a figure is selected, emptied otherwise) and gives the one currently under the cursor a soft highlight ring (`jogHoverIdx`, tracked on `pointermove`). A click within 10px of a badge (`pickJogHit`, checked early in `pointerdown` — after every exclusive pick-tool's own check, so COGO/UGW/circle-center/etc. picking is never stolen, but before the is3D orbit-drag/2D-tool dispatch, and not gated to `mode==='sel'` since entering 3D orbit leaves `mode` at `'orbit'` while a line stays selected, build 83/104) calls `flipJogLeg(pt,leg)`: a new `findJogToken(toks,targetCode,legIdx)` mirrors `parseDesc`'s own `pend`/`inJog` state machine just far enough to find which ORIGINAL token (glued `RT6`/`X10.1`, or the separate numeric token after a bare `RT`/`X`, or a bare mid-chain number) produced that exact leg of that exact marker segment — so a point carrying more than one marker (`RBCB1`... `RWLK1`...) or more than one legitimate bare-number source never gets the wrong token touched — and `negateJogToken` flips just that token's own number, keeping any `RT`/`X` letter prefix and every other token on the line untouched. The edit lands through the same path as any other description change (`saveState`/`logEdit`/`p.desc=`/`buildLinework`/`flagDirty`, mirroring `applyDesc`), so Ctrl+Z undoes a flip and the line editor's `jogLegsHtml` strip (build 171) re-renders with the new value/direction immediately — canvas and text can never show two different answers for the same leg, since both read the live `p.desc`. Clicking empty canvas, or a point that isn't a badge, is unaffected (`pickJogHit` returns -1, falls through to the normal pick/figure-select/drag logic unchanged). Verified end-to-end through the real, registered `cv` `pointerdown`/`pointermove` listeners in a real headless browser (real `PointerEvent`s dispatched at the exact badge screen coordinates `jogHits` itself reported, not poked state) on the build-171 vendor-doc chain (`"BLD1 RT X10.1 5 -12.2 -5 -12.2 E"`): each of the 5 legs flips independently and round-trips back (`X10.1↔X-10.1`, `5↔-5`, etc.), the vertex row's `.jogaid` legend updates to match every time, a click on empty canvas changes nothing, and the same click-to-flip works identically in 3D orbit view (`mode==='orbit'`) once the line is selected there. `index.html`'s inline script still parses clean (`node --check`). |
| 173 | 🍍 PINEAPPLE | **Codes re-synced to the Dec 23 2026 kit, Check codes converts old codes, code suggestions while typing, top bar grouped into menus** — owner: "sync the fbk checker code with st paul code and symbol, update code checker, convert all old to updated code, predictive code when typing on all tools, top tool is crowded." See the section below. |
  - Suggested next fruits to rotate through:
    🍎 APPLE, 🍓 STRAWBERRY, 🍒 CHERRY.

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

## BC..EC curve linework (`sampleCurve`/`sampleArcFit`, build 24-29, build 49)

- A **BC..EC** span (`PC`/`PT` are aliases) renders as a **constant-radius
  arc that passes exactly through every shot** — not an arbitrary wiggly
  spline, and not a curve that only approximates the shots. `circleFitLS`
  does a least-squares (Kåsa) circle fit through every shot's N/E in the span
  to get the one **design radius** for the whole run (matches how a real
  curve is staked in the field). Then `sampleArcFit` walks the span pair by
  pair: for each consecutive real shot P→Q, `circleThroughChordR` solves the
  *specific* circle of (as close as possible to) that design radius that
  passes through **both** P and Q exactly, picking whichever of the two
  solutions sits on the same side as the overall fit (so direction stays
  consistent run to run, out-of-order/CW/CCW included), then arcs the shorter
  way around from P to Q. Elevation is linear between each real P.Z/Q.Z, so
  every shot's Z is hit exactly too.
  - **Build 26 fix:** build 24/25 sampled points straight off the single
    least-squares circle (`c.E+c.r*cos(angle)`), which only lies exactly on a
    real shot when that shot happens to sit exactly on the fitted circle —
    real (noisy) shots don't, so the drawn curve quietly drifted off the
    actual point positions. Solving a per-segment circle through the real
    P/Q pair (this section) fixes that: the curve now passes through every
    point, always, not just approximately.
  - If a chord is longer than the fitted diameter (a sparse/outlier shot),
    `circleThroughChordR` widens just enough for that one segment (semicircle
    limit) rather than failing — verified this still lands exactly on both
    endpoints.
  - If the points are effectively collinear (no meaningful circle fits, or the
    fitted radius is unrealistically huge), `circleFitLS` returns `null` and
    `sampleCurve` **falls back to the old spline** (which also interpolates
    every point exactly) rather than drawing garbage.
  - `circleFitLS` recenters points on their local centroid before fitting,
    then shifts the solved center back to world coords — real N/E are
    county/state-plane coords (100,000s-1,000,000s of ft), and fitting
    directly on raw values that large loses too much double-precision
    (catastrophic cancellation) in the normal-equations determinant. Always
    test this code with realistic large coordinates, not small ones near the
    origin — small coords hide that class of bug.
  - A 2-point BC..EC span (no interior shots) has no unique circle — stays a
    straight line, same as before.
  - **Build 27:** the curb cross-section offset **lane lines** in `drawOffsets`
    now curve through a BC..EC run too (previously always chorded straight
    vertex-to-vertex regardless of the base line — a curb offset line looked
    faceted next to the now-curved base line it was standing off). For each
    lane, `drawOffsets` still computes each vertex's offset point via
    `offsetAt` (see build 28 below), but when the base line's vertex range
    for that stretch is a BC..EC run, it now calls the *same* `sampleCurve`
    used for the base line on that lane's own run of offset points — an
    independent least-squares circle fit through the offset points
    themselves, guaranteed to pass through every one of them exactly (same
    guarantee as the base curve), and it naturally tracks the base curve's
    center/radius since the offset points are geometrically a parallel copy
    of it. Falls back to the old straight vertex-to-vertex connector if any
    point in that lane's run is missing (a gap from `SO`/an uncoded point).
    `collectOffsetSegments` (used for the OSNAP endpoint/intersection engine)
    is intentionally left as straight vertex-to-vertex chords — same
    approximation the main figure's own snap segments (`collectSegments`)
    already use for a curved base line, so this isn't a regression, just
    consistent with the existing snap tradeoff.
  - **Build 28 fix — mitered/extended corners (`offsetAt`):** at an interior
    vertex, `offsetAt` used to offset perpendicular to the AVERAGED
    prev→next secant direction — at a sharp corner (e.g. a rectangle/RECT
    turn, or any real curb corner) that pinches the corner in short instead
    of extending it: a 1.0 ft offset on a 90° corner landed only 1.0 ft from
    the true corner, when the correct mitered/extended distance (what every
    CAD OFFSET command draws by default — `OFFSETGAPTYPE=0`) is `1.0·√2 ≈
    1.4142` ft. `offsetAt` now offsets the incoming and outgoing segments
    individually (each parallel to its own segment, at distance `h`) and
    intersects those two offset lines (`lineIntersect`) to get the corner —
    verified this reproduces the exact √2 ratio on a 90° corner, leaves a
    straight run untouched (no false miter when there's no turn — parallel
    offset lines fall back to the plain perpendicular), and stays finite
    (no crash/NaN) even on a near-180° reversal. First/last vertex (no
    opposite neighbor) still gets a plain single-segment perpendicular, same
    as before. This feeds every offset consumer — the dashed cross-section
    ribs, the build-27 curving lane lines, and (unchanged) the straight
    `collectOffsetSegments` snap chords all sit on the corrected corners now.
  - **Build 29 — PCC (compound curve) / PRC (reverse curve), and offsets tied
    to the base radius:**
    - A single `circleFitLS` over an ENTIRE BC..EC run assumes it's all one
      constant-radius arc. Real roadway geometry often isn't: a **compound
      curve** changes radius (same turn direction) at a **PCC**, and a
      **reverse curve** flips turn direction at a **PRC** — either way, one
      least-squares circle over both pieces produces a meaningless average
      (verified: a true 300ft-radius arc joined to a true 150ft-radius arc
      fit, as one span, to a nonsense ~237ft circle that matches neither).
    - Put **`PCC`** or **`PRC`** on the point where the curve's radius or
      direction changes — same token style as `BC`/`EC`/`OC`. It does not
      end the run (no new `B`/`E`, still one figure) — `parseDesc` just sets
      a flag (`map[cur].pcc`/`.prc`) that rides the vertex through `figures()`
      into `f.verts[].pcc/.prc`, same plumbing as `bc`/`ec`.
    - `breakIndices`/`splitAtBreaks` cut a BC..EC span into sub-spans at every
      interior `PCC`/`PRC` (the marker point is shared as both the last point
      of one sub-span and the first of the next, so there's no gap). Both
      `strokeFigure` (the base line) and `drawOffsets` (the offset lane
      lines) run `sampleCurve`/the curved-offset logic **per sub-span**
      instead of over the whole run, so each piece gets its own independent
      circle fit — verified this recovers the true 300ft/150ft radii (a
      compound curve) and two true ~200ft arcs of opposite curvature (a
      reverse curve/S-curve) respectively, in both cases still passing
      through every real shot exactly, with no code needed to special-case
      "compound" vs "reverse" — an independent least-squares fit per
      sub-span naturally finds whichever radius and turn direction the real
      points describe.
    - **Offset radius now explicitly tied to the base curve, not
      independently re-fit:** build 27 fit a separate least-squares circle to
      the lane's OWN offset points, which tracked the base curve closely
      but only approximately (~0.2 ft off on a real test case) since it
      didn't know the base radius at all. `curvedOffsetPts` (replacing that
      approach) instead reuses `arcSegmentsForSpan` on the BASE points to get
      each segment's own already-solved `{center,R,sweep}`, then computes
      that lane's target radius as `R ± h` — outward (`+h`) when the base
      segment sweeps CCW, inward (`-h`) when CW (`dirSign = sweep>=0?1:-1`),
      matching which side "right of travel" (the `offsetAt`/CAD offset
      convention) falls on for a circle. `circleThroughChordR` then solves
      the *specific* circle at that exact target radius through the two real
      offset points — verified every segment's solved radius matches
      `R±h` to float precision (e.g. base R=250, h=8.5 → offset segment R is
      exactly 258.5, every segment, every time), while still passing through
      every real offset point exactly, same as before. PCC/PRC splits apply
      here too (`curvedOffsetPts` calls `breakIndices` on the base sub-span
      first) — verified end-to-end through a compound curve's offset run.
    - **Build 34 fix — spurious double line when the BC point itself carried
      a curb code:** `strokeFigure`'s bc-branch had a leftover `activeSteps`
      variable that tracked whichever vertex's `steps` (the `H`/`V` cross-
      section offsets `expandCurb` attaches to the currently-active figure
      code) were most recently seen, and — **only inside the curve-sample
      loop, nowhere else** — nudged every sampled curve point sideways by
      `activeSteps[0].h` (and up/down by `.v`) if that list was non-empty.
      A BC point coded like `"RBCB B BC R624"` expands `R624` to its
      `CURB_BOC` steps (`H-0.5 V0.0 H-0.67 V-0.5 H-2.67 V-0.38`) attached to
      the still-active `RBCB` figure code, so `activeSteps[0]` was
      `{h:-0.5,v:0}` right as the curve started — every sample along the
      curve got silently shifted 0.5 ft sideways off the real shots, while
      the straight segments immediately before/after the curve (rendered via
      the plain `put(v.E,v.N,v.Z)` branch, which never consulted
      `activeSteps`) stayed at true position. The result: a curve that
      visibly ran parallel to, and offset from, its own straight lead-in/
      lead-out — the reported "two curbs, one from CAD, one from the FBK
      app" — and the arc no longer even passed through its own coded
      vertices (5520/5521/5522 in the reported job), contradicting the
      build-24-29 guarantee that the fitted arc always hits every real shot.
      Reproduced numerically against the reported job's real data (RBCB run
      5519 BC R624 → 5523 EC): the old code's curve samples sat exactly
      0.5 ft off the true point positions at every sample (matching R624's
      first `H` step precisely), while removing `activeSteps` entirely made
      every sample land exactly on the real coordinates again — confirmed
      sample-for-sample before applying the fix. `activeSteps` was always
      vestigial: curb cross-sections are correctly handled by two completely
      separate, already-correct systems — the explicit user-triggered
      `applyKnockdown()` (bakes a curb code's cross-section into real point
      coordinates) and the automatic `drawOffsets`/`curvedOffsetPts` green
      offset lane lines (build 27-29) — neither of which touches
      `strokeFigure`'s local `activeSteps` at all. Fix: deleted the
      `activeSteps` declaration, the `if(v.steps)activeSteps=v.steps;`
      tracking line, the nudge block inside the curve-sample `forEach`
      (curve samples now just `put(s.E,s.N,s.Z)` directly, same as every
      other vertex), and the now-dead `if(v.so)activeSteps=null;` resets in
      both the bc-branch and the plain-vertex branch. The base figure line
      now renders through raw/true point positions for curved sections
      exactly like it already did for straight ones — matching CAD.
    - **Build 35 fix — `circleFitLS` accepted a genuinely bad fit instead of
      falling back to the spline:** the owner reported build 34 didn't
      actually fix the double-line they were seeing on this same curve, and
      pointed at the real Civil3D drawing as the source of truth. Since
      `help.autodesk.com` is blocked from this sandbox, the owner ran
      Civil3D's own `LIST` command on their curb polyline and pasted the raw
      output — segment-by-segment length/radius/radius-point/course for
      every vertex. Matching those segments' end coordinates against the
      FBK's real shots confirmed every 2nd segment lands exactly on a real
      coded point (5520/5521/5522/5523), but Civil3D's polyline has an
      **extra vertex between every pair of real shots that isn't in the FBK
      data at all**, and the radii of these six segments (56.05, 13.84,
      9.44, 7.67, 1.34, 3.41 ft) swing wildly with no consistent design
      radius — a dead giveaway that Civil3D's own curve here isn't a single
      circular arc either; it's a smooth spline-like fit that got exported
      as a polyline with a short independent bulge per segment.
      `circleFitLS`'s validity check only ever caught the DEGENERATE cases
      (near-infinite radius from collinear points) — it never checked
      whether the fitted circle was actually a good match for real,
      messy/non-circular data like this. For this exact span, the
      least-squares circle came back "valid" (r≈8.14 ft) but individual
      shots deviated from it by up to **4.1 ft — literally half the
      radius**; forcing a per-segment arc through consecutive pairs at that
      fake shared design radius produced a curve that swung up to 1.04 ft
      off Civil3D's actual path in the middle of the span (verified against
      the real `LIST` output's un-shot intermediate vertices) — the visible
      "double line". `circleFitLS` now computes the max residual of every
      input point against the fitted circle and returns `null` (the
      existing `sampleCurve` fallback path) whenever that residual exceeds
      12% of the solved radius, so `sampleCurve` correctly drops to the
      cubic spline instead — which, on the same real data, tracks Civil3D's
      un-shot intermediate vertices to within 0.04-0.13 ft (an 8-25× better
      match) while still hitting every real shot exactly, same guarantee as
      before. Scanned every BC..EC sub-span in the owner's real job file
      (55 total) with this new threshold: only this one gets rejected — the
      other 54 genuinely circular curves fit essentially exactly (near-zero
      residual) and are unaffected, so this is a targeted fix for
      non-circular data, not a behavior change for real curves. Also
      verified against synthetic true circles (a 300 ft radius arc and a
      small 8 ft radius arc with ~0.01 ft noise) that the 12% threshold
      still accepts a genuine constant-radius curve without regression.
    - **Build 36 fix — the offset lane lines stopped curving on the same
      span:** the owner confirmed build 35's base-line fix worked (screenshot
      showed the orange RBCB line curving cleanly through the corner), but
      flagged that the green curb offset lane lines through that exact same
      corner were now going straight/faceted instead of following the
      curve. Cause: `curvedOffsetPts` (build 27/29) gets each lane segment's
      geometry from `arcSegmentsForSpan(baseP)` — the BASE line's own
      circle fit — and its existing `if(!segs){...}` branch (for "doesn't
      fit a circle") fell back to a **straight** vertex-to-vertex chord for
      that piece. That branch used to only fire for genuinely near-collinear
      spans (where a straight fallback is correct — there's no curve to
      draw). Since build 35 made `circleFitLS`/`arcSegmentsForSpan` also
      return `null` for a span that fits a circle badly (this exact
      non-circular curve), that same branch now also fires here — but this
      span very much has curvature, so chording it straight was wrong.
      Fixed by giving that branch the same fallback the base line itself
      already uses: run `sampleCurve` directly on the lane's own offset
      points (`opP`) — the same cubic spline `strokeFigure` falls back to —
      instead of a straight chord, only falling further back to straight
      points if that also fails (e.g. fewer than 2 points). Verified against
      the real job's 5519-5523 span with a synthetic offset lane: the old
      code produced 4 straight chord points (one per original vertex); the
      fixed code produces 67 smooth curve samples, matching the base line's
      own spline fallback in spirit and point count.
    - **Build 49 fix — a real compound curve with NO marker gets forced into
      ONE meaningless average radius:** the owner's screenshot showed a
      genuinely tangled/crossing mess between an `RBCB1` curb curve and an
      independently-coded `RWLK` walkway curve running alongside it. A full
      Civil3D `LIST` dump (its start point matched real shot 9754 to the
      hundredth of a foot, confirming it described this exact curve)
      showed `RBCB1`'s `BC..EC` span (9791→9809, 7 shots) actually covers
      TWO different curvature regimes — a tight ~30 ft curve through the
      first 4 shots, then a much flatter run (Civil3D radii up to 514 ft)
      through the last 3 — while `RWLK`'s OWN independently-coded
      `BC..EC` happens to end exactly at that regime change (point 9800)
      and gets a correspondingly tighter, more accurate ~31 ft fit for the
      same physical corner. `circleFitLS`'s single least-squares radius
      over `RBCB1`'s whole 7-point span came out to a compromise 51.4 ft
      that matches neither regime — putting its curve visibly out of step
      with `RWLK`'s better-localized curve over identical ground, which is
      what produced the crossing/tangled appearance.
    - This is exactly what `PCC`/`PRC` (build 29, above) exist to mark —
      except the owner confirmed **`PCC`/`PRC` are curve-engineering
      terms, not codes any crew ever actually types into a field book** —
      so there is no marker in real data to split on, and any fix has to
      be fully automatic. Two different automatic "does this span's
      curvature look internally consistent?" checks were tried — comparing
      each interior point's own local 3-point circumradius, and comparing
      a first-half-vs-second-half least-squares fit — and both were
      calibrated against every `BC..EC` span in both real job files (93
      spans). Neither threshold could separate this genuinely-bad span
      from several already-verified-good ones without also flagging them
      (e.g. previously-good spans showed local-radius ratios up to 5.6,
      well past this span's 2.87) — so no accept/reject threshold change
      was made; guessing at a split point the data itself doesn't mark is
      exactly the class of change build 40/47 already declined for a
      different reason (an unclosed run's implicit end), and the same
      caution applies here.
    - Fix: rather than deciding UP FRONT whether the WHOLE span needs
      splitting, `arcSegmentsForSpan` now gives every individual segment
      its own **locally-fitted radius** — each consecutive shot pair's
      circle now comes from a least-squares fit over a small window
      centered on it (that pair plus one shot on each side, clamped at the
      span's own ends: up to 4 points) instead of always reusing the one
      whole-span design radius. A real compound curve's true radius drifts
      continuously along the run as this window slides past it, with no
      marker needed to say where the "break" is; a genuinely
      constant-radius run keeps agreeing with itself window to window
      (every overlapping local fit lands close to the same radius, so
      nothing meaningfully changes for those). The whole-span `circleFitLS`
      call is still made first and still gates accept-vs-fall-back-to-
      spline exactly as before (build 35's 12% residual threshold,
      completely untouched) and still supplies the side-of-chord tie-break
      reference (`ref`) for every segment's `circleThroughChordR` call —
      this change only affects what RADIUS a segment reaches for once the
      span has already passed that unchanged gate.
    - Verified against the real Civil3D `LIST` ground truth for the exact
      reported span: the worst deviation of our curve from CAD's own
      un-shot intermediate vertices dropped from **0.60 ft** (old, one
      shared 51.4 ft radius) to **0.21 ft** (new, per-segment radii of
      30.9→29.6→31.3→45.1→80.8→84.3 ft — visibly tracking the real
      tight-to-flat progression along the run), and every other checked
      point improved too. Then re-rendered every `BC..EC` figure in BOTH
      real job files (58 curve figures total) old vs. new and
      Hausdorff-compared the sample clouds: the reported span changed by
      exactly the targeted 0.60 ft, 19 other spans shifted by small
      amounts (all ≤0.30 ft — spot-checked Dale's `RBCB2@1621`, a 4-point
      span whose overlapping 3-point windows shift smoothly 14.1→11.8→8.6
      ft, a plausible real local drift rather than a degenerate result),
      consistent with ordinary shot noise rather than a regression, and
      the remaining ~38 spans were unaffected. Total figure counts stayed
      exactly the same (99 Hamline, 161 Dale — no span gained or lost),
      and the curb offset lane rendering (`curvedOffsetPts`, which reads
      each segment's already-solved `{center,R}` and so inherits the new
      locally-varying radii for free, with no code change of its own)
      still renders every offset lane in both files without error. And
      confirmed visually in a real browser: `RBCB1` and `RWLK`'s two
      independently-coded curves over the same physical corner now track
      each other closely instead of visibly splaying apart and crossing.
    - **Build 50 fix — build 49's own local-window fit produced a tight
      self-crossing loop on a DIFFERENT curve:** the owner's very next
      message ("FIX THIS CURVED MESS") showed a real, different `RBCB`
      curve (points 9649-9658) rendering as a tangled loop instead of the
      clean curve their CAD shows — a genuine regression from build 49's
      own local-window radius fitting, shipped the same day.
    - Root cause: build 49's per-segment `circleFitLS` fits a least-squares
      circle over a small ~4-point window sliding along the span. That fit
      is numerically ill-conditioned when the real shots inside one window
      happen to sit unusually close together — three of this span's real
      shots (9655/9656/9657/9658) are packed within ~1-2 ft of each other.
      A Kåsa circle fit through near-coincident points can return a wildly
      tiny "radius" that still passes its OWN internal residual check (the
      points really do sit close to that absurd circle) while being
      nowhere near the run's actual curvature. Confirmed directly against
      the real data: this span's local windows came back with radii of
      **3.16, 1.43, 1.12 ft** against a whole-span design radius of
      **59.96 ft** — forcing per-segment arcs at those bogus tiny radii is
      exactly what drew the tight self-crossing loop the owner
      screenshotted.
    - First fix attempt: a per-segment sanity guard — reject one segment's
      local fit (falling that ONE segment back to the whole-span radius)
      whenever its ratio to the whole-span radius fell outside a band.
      Scanned every `BC..EC` span in both real job files to calibrate the
      band: every currently-good span's local/global ratio stayed within
      `[0.28,3.7]×`, so `[0.15,6]×` was picked as a safe margin with room
      on both sides. This did fix the loop.
    - But the owner then supplied a much richer, 30-segment Civil3D `LIST`
      dump — its start point matched this exact figure's real coordinates
      (N158865.06' / E558343.56') to the hundredth of a foot, confirming
      it describes this precise run — and that ground truth proved the
      per-segment-patch approach, while no longer looping, still wasn't a
      great match: this span isn't a compound curve with one bad segment,
      it's a genuinely **non-circular, spline-like** real path. The
      `LIST`'s own true sub-segment radii swing from 86.52 down to 0.76 up
      to 4388.91 ft within a handful of real shots — the same "short
      independent bulge per segment" signature build 35 first identified
      and already handles by falling back to the cubic spline. Direct
      nearest-point comparison against the `LIST`'s own un-shot
      intermediate vertices confirmed the plain spline fallback (already
      used elsewhere for non-circular spans) tracks this true path far
      better — **0.60 ft** max deviation — than forcing even a
      locally-patched circular arc through it — **1.41 ft** max deviation.
      Patching just the one flagged-bad segment isn't enough once the
      underlying data isn't circular at all; the other, still-"in-band"
      segments were themselves part of the same non-circular path.
    - Final fix: `arcSegmentsForSpan` now computes every segment's
      local-window ratio FIRST, in a separate pass, before building any
      arcs. If ANY segment's ratio falls outside the `[0.15,6]×` band, the
      function returns `null` for the WHOLE span (not just that one
      segment) — the same signal `sampleCurve` already uses to fall back
      to the spline for a span that fails the whole-span circularity gate,
      so an out-of-band local ratio now falls back the entire run to the
      spline instead of forcing part of it into a circle that doesn't fit.
      The whole-span `circleFitLS` accept/reject gate (build 35's
      12%-of-radius residual threshold) is completely untouched — this
      only adds a second, independent way a span can be rejected to the
      spline, and it only ever rejects further, never accepts a span the
      old gate would already have rejected.
    - Verified with a full before/after scan of every `BC..EC` span in
      both real job files (94 total, old build-49 logic vs. this fix):
      exactly **one** span changed — the reported 9649-9658 loop, now
      correctly returning `null` (spline fallback) — and every other span
      is completely unaffected, including the two closest-to-the-band
      cases on file that this fix could plausibly have caught by mistake:
      Hamline `RBCB@427` (local/global ratio 0.275, just inside the old
      `[0.28,3.7]` observed range) and Dale `RBCB@560` (ratio 3.711) —
      both still pass through with byte-identical radii to build 49.
      Confirmed the rendered base-line path for the fixed span is now
      strictly monotonic (E increases continuously through the entire
      9649-9658 window with no reversal) — the loop is gone. Confirmed
      `drawOffsets`/`curvedOffsetPts` (the green curb offset lane lines)
      still run end-to-end with no error now that this span's
      `arcSegmentsForSpan` returns `null` — it falls back to the existing
      build-27/36 spline-on-offset-points path, the same one any other
      non-circular span already uses.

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

## SO (stop offset) — offset span boundaries (`offsetAt`/`spanAdj`, build 66, real gap fixed build 67, false-break regression fixed build 68, mid-run value-change jog fixed build 94, per-lane lane-count changes fixed build 95, drawing-loop early-exit fixed build 96, over-eager V-only break fixed build 97, H treated the same as V build 98, a dropped lane bridges straight across instead of gapping build 99, a capped BC..EC endpoint can curve-fit build 100)

- `SO` on a point stops the currently-active curb cross-section offset
  **after that point** (`parseDesc`: `else if(T==='SO'){if(cur)map[cur].so
  =true;}`) — it stops the auxiliary green offset lane/rib rendering only,
  never the base line itself, which keeps going through whatever real
  shots follow. A later point with its own fresh `H<v> V<v>` template
  restarts the offset from there.
- **The bug:** every offset point is placed by `offsetAt(all,k,h,v)`,
  which decides whether vertex `k` is a true interior corner (needing a
  2-line miter) purely from **physical array adjacency** — `k>0`/`k<n-1`,
  i.e. "does SOME neighboring vertex exist in this figure at all" — with
  no idea whether that neighbor's offset is part of the SAME continuous
  span. At an `SO` stop point the base line's NEXT vertex still physically
  exists (SO doesn't end the figure, just the offset), so the old code
  mitered the end-cap using that next segment anyway, even though no
  offset is drawn along it — and the base line is free to turn sharply
  right at that point (a curb corner, a driveway transition — exactly
  where a crew would naturally place `SO`), so the "miter" could aim
  wildly off from a proper perpendicular cap. The mirror-image bug hit the
  START of every offset run too: the very first offset point (right after
  `startK`, or right after a fresh restart following an earlier `SO`)
  mitered against the PRECEDING "dead" segment the same way.
- **Ground truth:** the owner's first-attached file (`TOPO ARUNDEL`) didn't
  match their screenshots at all — grepped it for the screenshots' point
  IDs and for literal `SO` tokens and found neither, so no code was
  touched until they supplied the correct file, `TOPO RAVOUX` (confirmed:
  contains every point ID from all 4 screenshots, and the real `SO`
  usage). Ravoux's `RDRC` figure has 5 real `SO` points (1097, 1101, 1115,
  1136, 1140), each riding along a driveway curb with real `H-0.5 V0`
  offset templates. At point 1140 (`"RDRC EC SO RBCB1 B H-0.5 V0"`), the
  real segment 1139→1140 turns **98.7°** into the real segment 1140→1141
  (a genuine corner in the shot data — 1141 just carries no offset,
  nothing wrong with the survey) — the old mitered corner at 1140 landed
  **0.58 ft** off a proper end-cap, more than the 0.5 ft offset distance
  itself. Rendered, this showed up as a spurious dashed diagonal spike
  jutting off the clean offset lane at every one of Ravoux's 5 real `SO`
  points and at the curve's own natural offset-start point (1082) —
  exactly the tangled mess in the owner's screenshots, next to their CAD
  reference showing a clean perpendicular end-cap tick at the same spot.
- **Fix:** `offsetAt(all,k,h,v,contPrev,contNext)` now takes two optional
  continuity flags saying whether the offset is ACTUALLY continuous into
  each neighbor (same active template, not stopped by `SO` in between) —
  omitting both keeps the old physical-adjacency-only behavior (so any
  future caller that doesn't track span continuity, e.g. a plain
  non-stepped figure, is unaffected). A new `spanAdj(per,k)` derives real
  continuity for free from the `per[]` "active template" array
  `drawOffsets`/`collectOffsetSegments` already build:
  `per[k-1]===per[k]` (object-reference equality) is true exactly when no
  restart/stop happened between them, since `active` is only ever
  reassigned at a fresh `stepsAt` entry — a restart always produces a
  distinct array instance even when its H/V values happen to match the
  previous template's (as they do throughout Ravoux's RDRC run), so this
  check can't be fooled by "same numbers, different template." Interior
  mitering now requires BOTH physical adjacency AND continuity on both
  sides; a one-sided boundary (start/end of a span) uses a plain
  single-segment perpendicular off whichever side IS continuous, falling
  back to whatever's physically there only for a fully isolated
  single-point offset (so `offsetAt` never crashes on a missing far
  neighbor at a span boundary — an early version of this fix threw
  exactly that on Hamline before the physical/continuity distinction was
  split apart correctly). Applied to all 3 places `offsetAt` is called:
  `drawOffsets`'s dashed cross-section ribs, its solid lane lines
  (including the BC..EC-curve and OC-tangent-arc tie-in points, which
  reuse the same per-k `op[]` array so they inherit the fix for free), and
  `collectOffsetSegments` (the OSNAP snap-segment rebuild, build 32/57).
- **Verified:** all 5 real job files (Pascal/Hamline/Dale/Ravoux/Arundel)
  load and redraw with unchanged figure counts (70/99/161/36/43) and zero
  console errors, including a direct call to `collectOffsetSegments()`/
  `collectSegments()` on each (OSNAP isn't exercised by a plain redraw).
  Numerically, the new offset at point 1140 lands exactly on the plain
  single-segment perpendicular (0.0 ft deviation, vs. 0.58 ft old). Direct
  before/after screenshots at all 4 of Ravoux's real `SO` points (1097,
  1101, 1115, 1136) and at the curve's own natural offset-start point
  (1082) each show the spurious dashed spike completely gone, replaced by
  a clean perpendicular end-cap tracking the base curve — matching the
  owner's CAD reference screenshots.
- **Build 67 fix — `SO` still didn't actually DISABLE the offset, it just
  got the corner angle right:** the owner tested build 66 and reported it
  in their own words: "when SO is applied it should disable the offset
  leaving that node and resume when the H/V callout is called later down
  the line" — implying a real, visible gap in the drawn line, not merely a
  corrected corner. Build 66 only fixed what angle `offsetAt` computes AT
  a boundary point — it never touched whether the LANE-LINE CONNECTING
  LOOP actually breaks the drawn path there. That loop (`drawOffsets`'s
  lane-line pass, and the matching one in `collectOffsetSegments`) decides
  `lineTo` (connect) vs. a fresh subpath purely from whether `op[k]` — the
  computed offset point — is non-`null`; it never checked whether `op[k-1]`
  and `op[k]` belong to the SAME active template. Ravoux's real `SO` usage
  always has the next `H/V` restart on the IMMEDIATELY FOLLOWING point
  (`"...SO"` then `"...H-0.5 V0"` right after — 1097→1098, 1136→1137) — so
  `op[]` never actually goes `null` in between, and the loop just drew one
  uninterrupted connected line straight through the boundary: the offset
  never visibly "disabled," it only got a correctly-angled corner at that
  point. Reproduced directly with a synthetic figure (`SO` on point 3, a
  fresh `H-0.5 V0` template on the very next point 4) — confirmed the old
  code (even with build 66's fix) drew one continuous unbroken green line
  from point 1 all the way to point 5, no visible break at 3 anywhere.
  - Fix: `drawOffsets`'s lane-line loop and `collectOffsetSegments` both
    now track a parallel `contPrev[]` array alongside `op[]` — the same
    `spanAdj(per,k).hasPrev` build 66 already computes for the corner
    math, just also kept around here instead of being discarded — and
    treat `!contPrev[k]` as a hard break (a fresh `moveTo` / `prev=null`)
    exactly like a `null` gap, even when `op[k-1]` and `op[k]` are both
    non-`null` and physically adjacent. "Disabled" now means an actual
    visual gap in the drawn line, not just a corrected angle at a corner
    that's still connected end-to-end.
  - Verified: the same synthetic repro now draws two genuinely separate
    green segments (points 1-2-3, and 4-5) with a real gap between them —
    confirmed at a normal zoom (visibly two disconnected pieces) and at a
    tight zoom on just the 4-5 segment (confirms that second piece renders
    correctly on its own — a real point-level check, not just "didn't
    crash"). Re-verified against the real Ravoux `RDRC` figure: a
    point-by-point `per`/`contPrev`/`op` dump for the `1096→1097→1098`
    transition confirms `contPrev` is `true` between 1096 and 1097 (same
    template — both still draw connected, correct, since `SO` includes its
    own point per the "stops AFTER this point" rule) and `false` at 1098
    (the fresh restart — correctly breaks). A tight screenshot centered on
    1096/1097 shows the green offset running continuously through both;
    a screenshot of the 1097→1098 base-line segment shows no offset at all
    alongside it (the real gap); a screenshot of 1098 onward shows a fresh
    offset lane starting there with its own clean perpendicular start-cap
    (build 66's fix, still intact). All 5 real job files re-verified after
    this change: figure counts still unchanged (70/99/161/36/43), zero
    console errors on load/draw/`collectOffsetSegments()`/`collectSegments()`;
    total offset-segment counts dropped slightly on every file (e.g. Ravoux
    134→102) — expected, since spurious connector segments across template
    boundaries are exactly what this fix removes, not a sign of any real
    offset line being lost (the base line, and every place `per[k]` is
    genuinely truthy, is completely untouched).
- **Build 68 fix — build 67's `contPrev` check was too strict, killing real
  curve offsets that had no `SO` anywhere near them:** the owner tested
  build 67 and reported "the curved corner stopped rendering the offset at
  curved section," with a screenshot of Dale's `RBCB@1485` curve (points
  6398-6403) — the green offset lane through that rounded corner was
  simply gone, base line unaffected. Cause: build 67's continuity check
  used **object-reference equality** (`per[k-1]===per[k]`) — but a
  curb-code shorthand like `R612`/`R006` re-**expands** to a brand-new
  steps array **every time it's re-stated** (`expandCurb` hands back a
  fresh array on each call), even when it's the exact same code repeated
  redundantly on consecutive points of the same curve with **no `SO`
  anywhere nearby**. Confirmed on the reported case: Dale's 6398
  (`"RBCB BC"`) → 6399 (`"RBCB R612"`) — 6399's `R612` re-declares the same
  curb template that was already active, but as a NEW array instance the
  old reference check couldn't recognize as "the same," so it read as a
  hard break even though nothing ever stopped the offset. A repo-wide scan
  (checking, for every `bcAt[k-1]` curve-start position, whether `cont[k]`
  was true) found this false-break pattern on **14 real curves across 4 of
  the 5 job files** (3 Hamline, 8 Dale — including the reported 6398/6399
  — 1 Ravoux, 1 Arundel) — a common, not isolated, real-data pattern.
  - Fix: replaced the reference-equality check with a real semantic one.
    A new shared `offsetPerCont(all,stepsAt,stopAt,startK)` builds `per[]`
    exactly as before, plus a parallel `cont[]` where `cont[k] = k>0 &&
    per[k-1]!=null && !stopAt[k-1]` — continuity into `k` depends ONLY on
    whether the PRIOR point actually carried an `SO` (`stopAt[k-1]`), never
    on whether `k` happens to restate its own `H/V`/curb-code template. A
    repeated-but-uninterrupted template is correctly continuous again
    (restoring pre-build-66 behavior for that case); a genuine `SO` still
    breaks the line exactly as build 67 intended — the two fixes are no
    longer in tension, since "was there really an `SO`" is now the only
    signal either one uses. `spanAdj(cont,k)` replaces the old
    `spanAdj(per,k)` (now reads `cont[k]`/`cont[k+1]` directly instead of
    comparing object identity); all 3 call sites (`drawOffsets`'s ribs and
    lane lines, `collectOffsetSegments`) now call `offsetPerCont` to get
    both `per` and `cont` in one pass.
  - Verified: the same repo-wide scan that found 14 false breaks now finds
    **zero** across all 5 files. Offset-segment counts are back at (or,
    for Ravoux, within 2 of) the original build-66 baseline — Pascal 385,
    Hamline 431, Dale 803, Arundel 181 (byte-identical to build 66); Ravoux
    132 vs. 134, the remaining 2-segment difference being the real `SO`
    breaks that are SUPPOSED to still be there. Figure counts unchanged
    (70/99/161/36/43), zero console errors. Re-ran build 67's own synthetic
    SO repro and the real Ravoux `1096→1097→1098` point-by-point check —
    both still show the correct genuine gap at the real `SO` boundary,
    confirming this fix narrowed build 67's trigger to what it was
    actually meant to catch, without undoing it. A direct screenshot of
    the reported Dale curve (6398-6403) now shows the full 3-lane `RBCB1`
    cross-section curving cleanly and continuously through the whole
    corner, matching its pre-regression appearance.
- **Build 94 fix — a genuine mid-run VALUE CHANGE (no `SO`) drew a diagonal
  jog instead of "old lane ends here, new lane starts here":** the owner,
  in their own words: "when new call out HV the line should draw from the
  previous call out to that point and new call out should start leaving
  from that point." Builds 66-68 correctly distinguish a real `SO` gap
  (build 66/67) from a harmless SAME-value redundant restatement (build
  68, since a curb-code shorthand re-expands to a fresh array every time
  it's re-stated even with identical numbers) — but neither one ever asked
  whether the restated value was actually DIFFERENT. A point that restates
  its own `H/V` (or switches to a different curb code) with a genuinely new
  number, with no `SO` in between, still had `cont[k]=true` (nothing ever
  stopped it) — so `offsetAt` mitered that vertex's corner using ONLY the
  NEW value on both adjacent legs, and the segment connecting back to the
  previous (OLD-value) offset point silently jogged diagonally across the
  gap between the two different offset distances instead of forming a
  clean transition. Confirmed this is a common real pattern, not a rare
  edge case: scanning the real combined bug file (the same
  `TOPO_COMBINED_-_EDITED-BUG.fbk` builds 92/93 fixed) found **113** such
  genuine value-change points.
  - `offsetPerCont` now also returns `changed[k]` — true only when
    `stepsAt[k]`'s H/V values genuinely differ (compared by VALUE, via a
    new `sameTemplate(a,b)`, never by object reference — reusing the exact
    lesson build 68 already learned the hard way) from whatever template
    was active going into vertex `k`. A same-value restatement still reads
    `changed=false` (build 68's behavior is untouched), and a resume point
    right after a real `SO` also reads `changed=false` (the template
    coming in is `null` there — nothing to differ from — so this is still
    correctly left to the pre-existing `cont`/gap mechanism, no
    double-handling of the same boundary).
  - A new shared `laneOffsetArrays(all,per,cont,changed,L)` (now used by
    both `drawOffsets` and `collectOffsetSegments`, replacing their
    previously near-duplicated per-lane loops) computes, at a
    `changed[k]&&hasPrev` vertex, TWO offset points instead of one: an
    `oldCap` — the OLD lane's own end-cap at `k`, using the PRIOR
    template's h/v with `offsetAt(...,true,false)` (a one-sided cap along
    the incoming `k-1→k` direction) — and `op[k]` itself forced to a
    NEW-lane start-cap, `offsetAt(...,false,hasNext)` (a one-sided cap
    along the outgoing `k→k+1` direction, at the NEW value). `contPrev[k]`
    is forced `false` at that vertex, so both drawing loops break there
    instead of connecting the two mismatched points directly; the old
    lane's own line gets one extra `lineTo(oldCap[k])` immediately before
    that break, so it visibly reaches vertex `k` at its own (old) offset
    distance, and the new lane picks up fresh from the same vertex at its
    own (new) distance — exactly "draw from the previous callout to that
    point, and the new callout starts leaving from that point," with no
    diagonal segment bridging the two. `collectOffsetSegments` (the
    OSNAP-facing rebuild of the same lines) got the identical treatment so
    snap targets stay consistent with what's actually drawn.
  - Verified with a synthetic 3-case check: (A) a genuine value change with
    no `SO` correctly flags `changed` at the change vertex, forces
    `contPrev` false there, and produces an `oldCap` at the OLD offset
    distance plus an `op` at the NEW offset distance with nothing
    connecting them; (B) a same-value redundant restatement stays fully
    continuous (`changed` all false, `oldCap` all null) — byte-identical to
    build 68; (C) a real `SO`-gap-then-different-value-restart is correctly
    NOT flagged `changed` (handled by the existing gap mechanism instead).
    Re-ran the complete existing Knockdown/Un-Knockdown regression battery
    (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/
    `test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/
    `test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`)
    — every one byte-identical, since this change only touches offset
    LANE-LINE drawing, never `applyKnockdown` itself. Confirmed
    `collectOffsetSegments()` and a full `draw()` pass run with zero errors
    on both the pre-existing regression file and the real combined bug file
    (614 figures, 3087 offset segments), and screenshotted a real
    occurrence (point 7276, a genuine mid-run H-value change) before and
    after the fix to confirm the rendered output actually changed.
- **Build 95 fix — build 94's `changed[k]` was whole-template, not per-lane,
  so a callout that changes the LANE COUNT (not just a lane's value) still
  had two real gaps:** the owner sent a sketch plus a real point range
  (`7497`-`7502` on the bug file) describing it directly: "if there is call
  out making 3 offset line then next call out is making on 2 offset
  line[,] the 3rd line end[s] or wait[s] till the next call out with 3
  offset and rejoin[s] with that." Build 94's `changed[k]` fires whenever
  the WHOLE template differs (`sameTemplate` checks both length and every
  value) and every lane at that vertex was treated identically — correct
  for the simple "same lane count, one value changed" case build 94
  targeted, but wrong once a callout drops or re-adds a lane entirely (a
  real 3-step `H-1 V0.0 H-1.17 V-0.5 H-2.17 V-0.44` template shrinking to a
  2-step `H-1 V0.0 H-1.17 V-0.5` one — confirmed 9 real occurrences of
  exactly this shape in the bug file, on the `TBW`/`TTW` codes): (1) the
  DISAPPEARING lane got no end-cap at all — `laneOffsetArrays` checked
  `L<s.length` against the NEW (shorter) template first and bailed straight
  to `null`, so it just stopped one vertex too early with no clean
  perpendicular cap at the real transition point; and (2) EVERY lane —
  including the ones whose own h/v never changed — got a spurious break
  anyway, since `changed[k]` fires on a length mismatch with no per-lane
  awareness that some lanes' own numbers didn't move at all.
  - Fix: `laneOffsetArrays` no longer uses the coarse per-vertex `changed[k]`
    as its actual break decision — it now compares THIS LANE's own step
    (`prevStep` vs `curStep`, by `h`/`v` value) directly into a per-lane
    `laneChanged`, true only when this exact lane's value genuinely
    differs, or the lane appears/disappears here; `changed[k]` is kept only
    as a cheap first gate (nothing to compare at all when the whole
    template didn't change). A disappearing lane now gets its own `oldCap`
    (old-value end-cap, right at the transition vertex) even though it has
    no `op` there; a reappearing lane gets a fresh `op` start-cap with no
    `oldCap` (nothing to close, since it didn't exist a moment ago) — this
    is the literal "3rd line ends, or waits till the next callout with 3
    offset and rejoins with that": a clean stop, a real gap through the
    reduced-lane stretch, a fresh pickup once the callout restores the
    dropped lane, and the OTHER lanes staying completely unbroken the whole
    time since their own values never moved.
  - Verified with a new synthetic 3→2→3-lane repro (`test_lane_drop.js`)
    mirroring the real `TBW` shape: the persisting lanes show `contPrev`
    staying `true` throughout with zero `oldCap` entries (confirming build
    94's spurious-break bug is gone); the dropped 3rd lane draws normally
    through the 3-lane stretch, gets a real `oldCap` exactly at the drop
    point, goes `null` through the 2-lane stretch, then gets a fresh `op`
    start-cap exactly where the callout restores 3 lanes, with `contPrev`
    correctly `false` at both transitions (no jog either direction).
    Re-ran build 94's own 3-case regression (`test_offset_change.js`)
    unchanged — byte-identical, confirming the refined per-lane logic still
    produces the same result for the simple same-lane-count case build 94
    targeted. Re-ran the complete existing Knockdown/Un-Knockdown
    regression battery (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/
    `test_kd_lines.js`/`test_kd_conflict.js`/`test_kd_flip.js`/
    `test_kd_bulk.js`/`test_noside_bulk.js`/`test_unkd_bulk.js`/
    `test_unkd_clear_and_restore.js`) — every one byte-identical. Confirmed
    `collectOffsetSegments()`/a full `draw()` pass still run with zero
    errors and unchanged figure/segment counts on both `job.fbk` and the
    real combined bug file; found and dumped 9 real lane-count-change
    points in the bug file (`TBW`/`TTW` codes) confirming this is a real,
    not just synthetic, pattern.
- **Build 96 fix — build 95 computed the right data but neither drawing
  loop ever actually rendered it:** the owner uploaded the real job file
  (`TOPO LEXINGTON-EDITED.fbk`) their original sketch and point range
  (`7497`-`7502`) actually came from and reported "It not behaving like I
  showd you." `laneOffsetArrays` (build 95) correctly computes `oldCap[k]`
  — the disappearing lane's own old-value end-cap — at a vertex where a
  callout drops a lane. But both places that actually consume that data,
  `drawOffsets`'s lane-line loop and `collectOffsetSegments`, checked
  `op[k]` FIRST (`if(!op[k]){started=false;...}` / `if(!o){prev=null;
  return;}`) and bailed out before ever reaching the `oldCap[k]` check
  below it. At exactly the vertex where a lane disappears, `op[k]` IS
  correctly `null` (no new point for that lane there) — which is exactly
  the vertex whose `oldCap[k]` needed to be drawn — so the early exit
  skipped past it every single time. Net effect: the disappearing lane
  simply stopped one real vertex too early with no closing segment
  drawn at all, instead of the clean end-cap the owner's sketch showed —
  a real rendering bug build 95's own unit tests never caught, since they
  only checked `laneOffsetArrays`'s return values, never that the drawing
  loops actually consumed `oldCap` correctly.
  - Confirmed directly against the owner's real Lexington file: point
    7497 (`"RBCB1 H-1 V0.0 H-1.17 V-0.5"`) drops from 7443's 3-lane
    `H-1/H-1.17/H-2.17` template to just 2 — exactly the reported case.
    `oldCap` for the dropped 3rd lane computed correctly at 7497
    (`{E:561270.697,N:159061.145}`, ~2.17 ft from the base point, matching
    the dropped `H-2.17` lane's own magnitude) but was never rendered.
  - Fix: moved the `if(started&&oldCap[k]){...lineTo...}` check in
    `drawOffsets` to run BEFORE the `if(!op[k]){started=false;...}` early
    exit, so it fires even when this lane has no new point at `k`; made
    the identical reordering in `collectOffsetSegments` (`if(prev&&
    oldCap[k])` now runs before `if(!o){prev=null;return;}`). Both changes
    are pure reordering — no new conditions, no changed math — so every
    already-correct case (same-lane-count value changes, redundant
    same-value restatements, real `SO` gaps) is untouched; only the
    "lane disappears entirely" case, which previously could never reach
    the `oldCap` branch at all, now does.
  - Verified against the owner's real file: a screenshot centered on 7497
    now shows the 3rd green offset line ending in a clean, isolated
    segment stopping exactly at the transition point (previously it just
    vanished one vertex early with no visible end); a screenshot at 7502
    shows the 3rd lane starting fresh there, no diagonal connecting back
    across the 2-lane gap — both match the owner's own sketch shape-for-
    shape. `collectOffsetSegments()` re-checked directly: it now emits a
    segment ending exactly at the same `{561270.70,159061.15}` point the
    draw path uses, confirming OSNAP and the visible canvas agree. Re-ran
    build 95's own synthetic 3→2→3-lane test (`test_lane_drop.js`) and
    build 94's 3-case test (`test_offset_change.js`) — both byte-identical
    (this fix is in the DRAW consumers, not the data-producing
    `laneOffsetArrays`, so their outputs are unaffected). Re-ran the
    complete existing Knockdown/Un-Knockdown regression battery
    (`test_kd.js`/`test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/
    `test_kd_conflict.js`/`test_kd_flip.js`/`test_kd_bulk.js`/
    `test_noside_bulk.js`/`test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`)
    — every one byte-identical. Confirmed `collectOffsetSegments()`/a full
    `draw()` pass still run with zero errors on both `job.fbk` and the
    combined bug file; offset-segment counts rose slightly on both
    (job.fbk 3033→3077, bug file 3087→3090) — expected and correct, since
    these are exactly the previously-missing closing segments this fix
    now draws, not a sign of anything spurious.
- **Build 97 fix — builds 94-96's own "genuine value change" detection was
  over-firing on ordinary V-only variation, breaking lines that should have
  flowed:** the owner, right after confirming build 96: "the offset [lines]
  are showing breaking and not flowing to the transition like [a] build
  ago," clarified as happening "on regular curb code and when applying the
  ref vertical adjustment." Builds 94-96's `laneChanged` check compared a
  lane's `h` AND `v` for exact equality — correct for a genuine new distance
  callout (build 94's own target case), but wrong for the far more common
  case of a V-only difference: a real curb's own vertical reveal legitimately
  varies shot to shot along one continuous run at the SAME offset distance,
  whether it's ordinary crew-typed `H<v> V<v>` text (confirmed on the real
  combined bug file, point 3916→3917: `H0.5 V0.0 H0.67 V-0.5 H2.67 V-0.38` →
  `H0.5 V0.0 H0.67 V-0.02 H2.67 V0.1` — same 3 H values, V drifting up to
  0.48 ft) or, even more so, Knockdown's own **REF-derived reveal**
  (`refKdTmpl`, see the Knockdown section above) — which by design computes
  a genuinely unique V from each point's own nearby REF geometry, so two
  adjacent REF-baked points on the very same curb code will almost always
  differ in V even though nothing about the callout itself changed. A
  real-Knockdown sweep of the combined bug file found **231 of 345 (67%)**
  of every `changed[k]`-flagged transition were exactly this same-H/
  different-V shape, every one of them getting a spurious break instead of
  flowing through. Fix: `laneOffsetArrays`'s `laneChanged` now compares
  ONLY `h`, dropping the `v` half of the equality entirely — H is which
  physical offset distance/lane this is (a real H change still breaks,
  unchanged); V is just that lane's own vertical reveal at one point, and
  `offsetAt` already only ever uses THIS vertex's own `h`/`v` (never the
  previous point's) to compute the miter, so letting a same-H/different-V
  vertex flow through the ordinary continuous branch produces exactly the
  right thing — same offset distance, normal corner mitering, Z simply
  following the new V, the same way the base line itself already flows
  through varying real Z without breaking. `changed[k]`/`sameTemplate` (the
  coarse whole-template gate) were left untouched; a lane appearing/
  disappearing (build 95) is unaffected, since that's decided by
  `prevStep`/`curStep` being `null`, not by this comparison. Verified: of
  every `changed[k]` event in the real combined bug file, **732 same-H
  lane-vertex instances now correctly flow continuously, zero exceptions;
  235 genuinely-different-H instances still correctly break, zero
  exceptions** — a perfect split. Re-ran build 96's own real Lexington
  7497→7502 lane-drop verification unchanged (still correct — a presence
  check, not a value comparison), build 94's 3-case test and build 95's
  3→2→3-lane test both byte-identical (neither synthetic scenario happened
  to be a same-H/different-V case), and the complete Knockdown/Un-Knockdown
  regression battery byte-identical. `collectOffsetSegments()`/a full
  `draw()` pass and a real Knockdown-apply pass still run with zero errors
  on `job.fbk` (612 figures), the combined bug file (614 figures), and the
  real Lexington file (114 figures). `index.html`'s inline script still
  parses clean (`node --check`).
- **Build 98 fix — H needed the exact same treatment as V:** the owner,
  right after confirming build 97: "That's better. But you should treat
  the horizontal the same way you did the vertical. Let's try this again."
  Build 97 stopped a same-H/different-V restatement from breaking, but a
  same-V/different-H restatement (or one where BOTH differ) still forced a
  break — the same reasoning that justified letting V flow (a real curb's
  own number legitimately varies point to point along one continuous run,
  and isn't "a new lane") applies just as directly to H: a real offset
  distance can genuinely widen or narrow gradually shot to shot (a
  driveway apron, a widening walk) without being a brand-new, disconnected
  line, and `offsetAt` already mitres purely off THIS vertex's own `h`/`v`
  and its real neighboring points' directions — never the previous point's
  `h` — so a changing H flows through the same ordinary continuous branch
  build 97 already proved safe for V, tracking the new distance smoothly
  instead of jogging to a disconnected fresh start. Fix:
  `laneOffsetArrays`'s `laneChanged` dropped the `prevStep.h===curStep.h`
  comparison entirely — `!(prevStep&&curStep)` — so a lane now only breaks
  when it genuinely **appears or disappears** (one side has no step for
  this lane at all, build 95's lane-count-change case); as long as the
  lane exists on both sides, it flows continuously regardless of what its
  own H or V numbers do. Verified against the real combined bug file:
  **977 lane-vertex instances where the lane exists on both sides now flow
  continuously, zero exceptions** (up from build 97's 732, now also
  covering the 235 different-H cases build 97 still broke); **10 genuine
  appear/disappear instances still correctly break, zero exceptions**.
  Re-ran build 96's own real Lexington 7497→7502 lane-drop verification
  unchanged (byte-identical — a presence check, untouched by this value-
  comparison relaxation) and build 94's own 3-case test: case A (a
  synthetic `h:-1→h:-2` genuine distance change, previously the very
  example that justified breaking) now correctly flows (`A_contPrev=
  [false,true,true,true]`, `A_oldCap` all null) — the deliberate, requested
  behavior change; cases B/C unaffected. Re-ran the complete existing
  Knockdown/Un-Knockdown regression battery plus `test_lane_drop.js` — all
  exit clean, since this change is scoped entirely to offset lane-line
  continuity, never `applyKnockdown` itself. Confirmed
  `collectOffsetSegments()`/a full `draw()` pass and a real Knockdown-apply
  pass still run with zero errors on `job.fbk` (612 figures), the combined
  bug file (614 figures), and the real Lexington file (114 figures),
  figure counts unchanged from build 97. `index.html`'s inline script
  still parses clean (`node --check`).
- **Build 99 — a dropped lane now bridges STRAIGHT across to wherever it
  next reappears, instead of a clean end-cap and a real visible gap:** the
  owner, with a concrete real example: "example 7497 to 7502 on the
  Lexington file... make it there the 3rd out most line piot 7497 connect
  to 7502 sipping 7498,7499,7500." Builds 95/96 deliberately gave a
  dropped lane a perpendicular end-cap, a real gap through the
  reduced-lane stretch, and a fresh start-cap where the callout restored
  it (the owner's own build-95 wording, "the 3rd line ends, or waits till
  the next callout... and rejoins with that"). This build asks for
  something different: no gap — the outermost lane should run straight
  from its last real point to its next one, skipping whatever's in
  between, the way a real curb line wouldn't show a hole just because a
  callout omitted that lane for a few shots. `laneOffsetArrays` now tracks
  `lastStep` (this lane's own most recently seen value, cleared only by a
  real SO or the start of the run) — a vertex with no step of its own but
  a live `lastStep` gets a one-sided cap placed AT that real vertex using
  the OLD value (tagged `real:false`, so the line still visibly reaches
  it), and every vertex deeper into the drop is left `null`. Both drawing
  consumers now treat a `null` as a **soft skip** — `started`/`prev` only
  resets when `cont[k]` says an actual `SO` broke it there; otherwise they
  skip straight through, so when the lane's value resumes, a plain
  `lineTo` bridges directly from the cap to the new point, cutting across
  the gap with no jog, no moveTo, no visible break. Build 94-98's
  `changed[]`/`oldCap` machinery (the "compare values, break on any
  change" model) is gone — `laneOffsetArrays` now only distinguishes "does
  this lane have a step here" from "did an SO actually stop it" (still
  purely `cont[]`-driven, unchanged); `offsetPerCont`'s `sameTemplate`/
  `changed[]` were dead code once nothing consumed them and were deleted.
  **A real bug caught while implementing this:** the BC..EC curve-fitting
  branch gated on `op.slice(k-1,j+1).every(Boolean)` to check every
  vertex in a span had a real per-vertex h/v — with drop-caps now able to
  make `op[k]` non-null even when `per[k]` doesn't carry the lane, that
  check would read a cap as a genuine step and crash reading
  `per[m][L].h` on a vertex with no such entry; added a `real[]` array
  (true only for a genuine step) and switched that check to
  `real.slice(k-1,j+1).every(Boolean)` — caught by a real crash in
  headless testing first. Verified: the exact reported Lexington case
  (`RBCB1`, points 7493-7507) now shows lane 2's `op` as
  `[…,7497:CAP(E=561270.697,N=159061.145 — the same value build 96
  already ground-truthed),7498:null,7499:null,7500:null,7502:{…,
  contPrev:true},…]` — exactly "7497 connects to 7502, skipping
  7498/7499/7500," zero console errors. A new whole-file invariant check
  (`test_build99_verify.js`) confirms across `job.fbk` (3433 drawable
  lane-points), `bugfile.fbk` (3384), and `lexington.fbk` (783):
  **`contPrev[k]` equals `cont[k]` at every single drawable point, zero
  exceptions** — a gap can now ONLY come from a genuine SO, never from a
  value change or a lane merely dropping in and out — and real bridged
  gaps are genuinely exercised on real data (17/1/26 respectively on the
  3 files), not just the synthetic case. Re-ran the complete existing
  Knockdown/Un-Knockdown regression battery — all pass, unaffected.
  `test_lane_drop.js`/`test_offset_change.js` (builds 95/94's own
  synthetic scenarios) were updated in place to the new
  `{op,contPrev,real}` shape and the new bridging expectations — the only
  intentional assertion changes, matching exactly what this build
  changes; `test_fix98_verify.js`'s build-98-specific "appear/disappear
  always breaks" assertion is superseded outright by `test_build99_verify.js`.
  Confirmed `collectOffsetSegments()`/a full `draw()` pass and a real
  Knockdown-apply pass still run with zero errors on `job.fbk` (612
  figures), the combined bug file (614 figures), and the real Lexington
  file (114 figures). `index.html`'s inline script still parses clean
  (`node --check`).
- **Build 100 — a capped BC..EC endpoint couldn't curve-fit, so a real
  curved span stopped curving the moment its OWN callout dropped a lane
  right at the curve's `EC`:** the owner, immediately after confirming
  build 99: "next I want you to fix that outer most line is not curving
  7502 to 7512 on Lexington file." Root-caused directly against the real
  file: point 7502 (`"RBCB1 BC H-1 V0.0 H-1.17 V-0.5 H-2.17 V-0.44"`, 3
  lanes) starts a genuine curved run through 7504/7507/7508/7510 to its
  `EC` at 7512 — but 7512's own callout (`"RBCB1 EC H-1 V0.0 H-1.17
  V-0.5"`) only restates 2 lanes, not 3 (a real, ordinary EC callout that
  simply doesn't re-state the outermost lane's value right at the curve's
  own end). For lane 2 (the outermost), that's exactly build 99's "lane
  drop" case — `laneOffsetArrays` correctly gives 7512 a one-sided **cap**
  there (borrowing lane 2's last real value from 7510), tagged `real:
  false` since it's a borrowed value, not a fresh one. But `drawOffsets`'s
  BC..EC curve-fit eligibility check, `real.slice(k-1,j+1).every(Boolean)`
  (added in build 99 specifically to avoid sampling a curve through a true
  gap), couldn't tell "a perfectly good capped position" apart from "no
  position at all" — it saw 7512's `real:false` and rejected the WHOLE
  7502-7512 span, falling through to the plain per-vertex straight
  `lineTo` for that entire lane. Confirmed directly: dumping `lane2_real`
  across the real span read `true` at every vertex except `false` at
  exactly 7512 (the EC point) — matching "not curving" precisely.
  Fix: `laneOffsetArrays` now also returns `hv[]` — the `{h,v}` that
  actually produced `op[k]`, whether from a genuine step or a cap's
  borrowed value — and the eligibility check switched from
  `real.slice(...).every(Boolean)` to `op.slice(...).every(Boolean)` (any
  drawable point, real or capped, is a valid curve endpoint; only a true
  `null` gap still disqualifies the span), with the curve fit's `hSub`
  built from `hv[m].h` instead of reaching into `per[m][L].h` directly —
  which sidesteps the exact crash build 99 originally guarded against
  (`per[m]` has no entry at index `L` for a capped vertex) by carrying the
  effective h/v alongside `op` instead of re-deriving it from `per`.
  Verified against the real Lexington file: the eligibility check for
  lane 2's 7502-7512 span now reads `true` (was `false`), `curvedOffsetPts`
  returns 40 smooth curve samples along the real fitted arc (was 0,
  falling to the straight per-point path), and a real headless-browser
  screenshot centered on the 7502-7512 hairpin shows all 3 green offset
  lanes curving smoothly and concentrically with the magenta base line
  through the whole turn, matching the base curve's shape with no facet.
  Re-ran the complete existing regression battery (`test_kd.js`/
  `test_kd2.js`/`test_kd3.js`/`test_kd_lines.js`/`test_kd_conflict.js`/
  `test_kd_flip.js`/`test_kd_bulk.js`/`test_noside_bulk.js`/
  `test_unkd_bulk.js`/`test_unkd_clear_and_restore.js`/
  `test_offset_change.js`/`test_lane_drop.js`/`test_build99_verify.js`) —
  every one still passes unchanged, including `test_build99_verify.js`'s
  own `contPrev[k]===cont[k]` invariant (zero violations, same 26 real
  bridged gaps on the Lexington file) — confirming this fix only widens
  which points a curve-fit may sample from, without touching the SO/gap/
  bridging behavior those tests check. `index.html`'s inline script still
  parses clean (`node --check`).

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

## ◎ Sewer GIS code check (`openSewer`/`swLoad`/`swJudge`/`swApply`, build 170)

- **THE SEWER DATA IS PROTECTED — never commit it, host it or upload it.** It is
  side-loaded and kept only in this browser (IndexedDB `fbkSewer`) until Remove.
- **Reads:** the raw city shapefile ZIP (`sewers_jh.zip`), the area ZIP from
  MHGIS.lsp / MH GIS (`Sewer_A1.xml` … `Sewer_E4.xml`), one area ZIP, or an XML.
  ZIP reading is built in (`DecompressionStream`), no library. `*_rims.xml` is
  refused: it was made from the crew's own codes, so it would check itself.
- **`SW_GRID` must match MH Capture, MH GIS and MHGIS.lsp.** Only the areas the
  job's points fall in are read.
- **What it can prove:** the GIS has pipes only → sanitary / storm / abandoned.
  Never manhole vs catch basin; the UI says so. Don't let it claim more.
- **Verdicts (`swJudge`):** `fix` = only the other sewer type is within range
  (or UMH and the GIS knows); `look` = both types there and the wrong one is over
  2 ft closer, abandoned/active conflict, or another utility's manhole within 3 ft
  of a sewer pipe end; `ok`; `none` = no GIS there, or that GIS point is already
  explained by a closer, correctly coded shot; `out` = area not in the ZIP.
- **Apply** swaps only the matched code token (size, notes, line codes stay),
  for face-1/face-2 repeats together, with undo and an edit-log line.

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
- **Nearmap (build 169, optional, off until a key is pasted).** `🛰 Aerial`
  (top toolbar) → paste the API key or the whole
  `https://api.nearmap.com/wms/v1/latest/apikey/<APIKEY>` URL (`nmParseKey`
  takes either, or `?apikey=`), pick the layer (`NM_LAYERS`: Nearmap ·
  Nearmap WMS · Country Latest · Satellite) and which source the MAP
  background tries first. Stored in `localStorage` (`fbkNmKey`/`fbkNmLayer`/
  `fbkMapPref`) — **never** written into a job file. `nmGetMap` builds a
  **WMS 1.1.1 GetMap in EPSG:3857**: 1.1.1 rather than 1.3.0 because its
  `SRS` axis order is unambiguously x,y, so the Web Mercator bbox the
  Esri/NAIP path already computes can be reused as-is — which is why
  Nearmap drops into the same single-tile branch of `fetchMapTiles` and into
  `aerTileReq` (so 🎨 Colour from aerial photo gets it too; that needs CORS
  on Nearmap's side, unconfirmed).
- The old hard-coded `esri → naip` fallback is now `mapChain()`/`mapNext()`
  — the chain depends on `mapPref` and whether a Nearmap key exists. With no
  key, `mapChain()` is exactly the old `['ramsey','esri','naip']`, so nothing
  about the MAP background changes until a key is saved.
- **Unverified:** `api.nearmap.com` is blocked from this sandbox, so no real
  Nearmap response has ever been seen — the layer names come from the owner's
  own documentation, not from a live GetCapabilities. The dialog shows a
  GetCapabilities link built from the saved key so the real names can be
  checked if a layer is refused.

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

## RT / X / RECT — right-turn, extend, rectangle (`parseDesc`/`strokeFigure`, build 42-46; numbered visual aid build 171; click-to-flip build 172)

- **Build 171 — select the line to see each chain leg numbered and sign-colored,
  matched between the text and the map:** a long `RT`/`X` chain is hard to keep
  straight by reading the description alone, since each leg turns off whatever
  direction the PREVIOUS leg ended facing (build 43/44) and a sign mistake only
  shows up as a wrong-looking shape. `figurePolylineFromVerts` now also returns
  `jogMarks` — one entry per leg actually drawn, `{E,N,Z,vi,leg,val,type}` — and
  while a figure with a chain is selected, `drawSelFig` drops a small numbered
  circle on the map at every leg's own point (cyan = positive/right-or-extend,
  pink = negative/left-or-short, via shared `jogLegColor(v)`), while `inspectFig`
  shows the identical numbered, identically-colored badges in a `.jogaid` strip
  under that point's raw FBK line (`jogLegsHtml`), each spelled out in plain
  English (`RT 6 (right)`, `X -3 (short)`). Same leg, same number, same color, in
  both places — see the version-history table (build 171) for the full writeup
  and verification.
- **Build 172 — click a badge on the map to flip its sign:** each `jogMarks`
  badge build 171 draws is now a live pick target (`jogHits`, screen-space,
  rebuilt every draw while a figure is selected). Clicking one (anywhere a
  figure is selected, 2D or 3D) calls `flipJogLeg(pt,leg)`, which uses
  `findJogToken` (a parallel state machine to `parseDesc`'s own `pend`/`inJog`
  handling) to find the exact original token that leg's value came from —
  glued (`RT6`), the separate number after a bare `RT`/`X`, or a bare
  mid-chain number — and negates just that token (`negateJogToken`), leaving
  every other token on the line untouched. Goes through the same
  `saveState`/`logEdit`/`buildLinework` path as any other description edit,
  so Ctrl+Z undoes it and the `.jogaid` legend updates immediately. See the
  version-history table (build 172) for the full writeup and verification.
- Vendor (Trimble/Carlson-style) description-key codes for inserting computed
  vertices without shooting every corner:
  - **`X<value>`** (Extend) extends the *current* segment (prev→this point)
    straight through this point by `value` — positive extends further ahead,
    negative falls short of the point actually shot.
  - **`RT<value>`** (Right Turn) turns 90° off the current travel direction at
    this point and draws a perpendicular segment of `value` — positive jogs
    right (of travel), negative jogs left.
  - **`RECT<value>`** (Rectangle) closes an `RT` jog into a full closed
    rectangle: from the `RT` endpoint, turn another 90° (back parallel to the
    original segment) and close back to it — the two far corners are the
    *perpendicular offset* of both the current point and the previous one,
    connected back to the previous point and this one (`offsetAt`-style
    corner math, not a re-fit).
  - All three can carry the number either glued (`RT6`) or spaced (`RT 6`).
- **Build 42 fix — bare `RECT` (no value of its own) after `RT` was silently
  dropped:** the real, documented usage is `"CODE RT <d> RECT"` — `RT`
  establishes the jog distance, and a **bare** `RECT` (no number following it)
  means "close the rectangle at that same distance" — the vendor spec calls
  this "using the Rectangle code to complete the Right turn code, closing
  back to the starting segment as a perpendicular/perpendicular line
  intersection." `parseDesc` handled `RECT` exactly like `RT`/`X`: it always
  expected its OWN number (glued or spaced) and left `rect` at its default
  `null` if none ever came — since the closing `RECT` in real usage never has
  its own number (it's meant to reuse `RT`'s), `rect` silently stayed `null`
  forever and `strokeFigure`'s render logic (`if(v.rect!=null){...draw closed
  box...}else if(v.rt!=null){...draw one open jog point...}`) fell through to
  the single-dangling-tick path instead of the intended closed rectangle.
  Confirmed on the real job file's only `RT` occurrence (point 5301,
  `"MISCL RT 6 RECT"`): `rect` came back `null` before the fix, and the
  rendered shape was one perpendicular tick off the 5300→5301 segment with
  no closing side.
- Fix: `parseDesc` now flags `rectSeen=true` the moment a `RECT` token is
  seen (regardless of whether a value follows), and in a small post-pass
  after tokenizing the whole description, any code where `rectSeen` is true
  but `rect` is still `null` (no explicit value was ever given) defaults
  `rect` to that same code's `rt` value. This only fires when `RECT` truly
  had no number of its own — a standalone `"CODE RECT 5"` (no `RT` at all,
  or `RECT` given its own distinct value) is completely unaffected, since
  `rect` is already non-null in that case and the post-pass is a no-op.
  Verified against the real job file: point 5301 now resolves `rect=6`
  (matching `rt=6`) and renders as a full closed rectangle between points
  5300 and 5301, confirmed visually in a real browser at high zoom.
- **Build 43 fix — wrong turn direction on a CHAIN of consecutive `RT`s:**
  build 42's real example had exactly one `RT` on one point. A second real
  job (Hamline) showed the FAR more common usage: `"CODE RT <d>"` repeated
  on many consecutive real shots in a straight-ish run (e.g. a wall the crew
  couldn't shoot directly, corrected by a constant perpendicular offset on
  every point). The owner's screenshot of our render showed a lopsided
  zigzag; their CAD showed a clean repeating sawtooth. `strokeFigure`
  computed each jog's "incoming direction" as `vs[k]-vs[k-1]` — the vector
  between the two REAL vertices — which is only correct for the FIRST `RT`
  in a chain. For every `RT` after the first, the actual incoming segment
  is from the PRECEDING point's own jog endpoint (a synthetic point) back to
  this point — not from the real prior vertex, which the jog already carried
  the pen away from. The owner then supplied a Civil3D `LIST` dump of the
  real, correct BLD1 polyline (every segment's course/length), which let this
  be checked exactly: segment 6 in that dump (the "return" leg into point
  9633, course S18°42'49"W) plus 90° equals segment 7's course (the NEXT jog
  out of 9633, N71°17'11"W) to 5 decimal places — confirming the jog
  direction must derive from the return leg just drawn, not from a fresh
  vertex-to-vertex vector. Recomputing the old (vertex-to-vertex) direction
  for that same jog gives an azimuth ~70° off, which is exactly what produced
  the lopsided zigzag in the screenshot.
  - Fix: `strokeFigure` now tracks `lastE/lastN/lastZ` — the TRUE last-drawn
    pen position — updated after every `put()` call in the loop (a plain
    vertex, a `BC..EC` curve span's endpoint, an `OC` tangent arc's endpoint,
    and every `RT`/`X`/`RECT` synthetic point), and RT/X/RECT's "incoming
    direction" is computed from `lastE/lastN` to the current vertex, not from
    `vs[k-1]`. The two coincide for an isolated single `RT` (build 42's
    verified case — re-checked, byte-identical output after this change) and
    only diverge when a PRECEDING vertex had its own unclosed jog, which is
    exactly the chain case this fixes.
  - Verified two ways against the real Hamline job: (1) replayed the exact
    real point sequence (9627..9640, 7 consecutive `"BLD1 RT 9.52"` shots)
    through both the old and fixed logic and compared every resulting vertex
    against the owner's real Civil3D `LIST` dump — the fixed version matches
    every segment endpoint to within **0.008 ft**; the old logic was off by
    up to **11.5 ft**. (2) Re-verified the build-42 single-`RT`+`RECT` case
    (point 5301, different job) produces the identical closed rectangle as
    before — this change doesn't touch that path's numbers at all.
- **Build 44 fix — `RECT` only ever handled ONE `RT`/`X` value, silently
  dropping a whole documented feature:** the owner pointed at the actual
  Autodesk Civil3D vendor doc page for these codes (pasted in full, since
  `docs.autodesk.com`/`help.autodesk.com` are both blocked from this sandbox)
  and it gives its own worked example: `"BLD1 RT X10.1 5 -12.2 -5 -12.2"` —
  "Continues an active figure BLD1 to the current point, extends the current
  segment 10.1 units, and then draws perpendicular segments **for each
  value**." That's a **chain**: one `X` extend leg followed by *four more*
  perpendicular jog legs (`5`, `-12.2`, `-5`, `-12.2`), all off ONE point's
  description. `parseDesc`'s tokenizer only ever kept a single scalar
  `rt`/`x`/`rect` per code (`map[cur][key]=+rx[2]`, overwritten on repeat) and
  had no rule at all for a BARE number with no `RT`/`X`/`RECT` prefix — so
  every value after the first was silently discarded. Confirmed directly:
  parsing that exact doc sentence with the pre-build-44 code returned only
  `rt=5`; `X10.1`, `-12.2`, `-5`, and the second `-12.2` all vanished with no
  error. No real job file on hand happens to use a multi-value chain (both
  real `RT` examples — Dale point 5301 and the Hamline run — use exactly one
  value per point), so this was undetectable from job-file testing alone;
  it only surfaced once the actual vendor spec was read.
  - Fix, parsing: `rt`/`x` scalars replaced with a `jogs:[]` array. `RT`
    still opens the chain (glued or spaced), but now sets `inJog=true`, and
    while `inJog` is set, every subsequent **bare number** token (no letter
    prefix at all — previously matched nothing and vanished) is pushed as
    another `{t:'rt',v}` leg instead of being dropped; an `X<value>` token
    appearing mid-chain (exactly like the doc's own example) is pushed as a
    `{t:'x',v}` leg in the same array, in order. Any other real token (a new
    code word, `H`/`V`, `BC`, `RECT`, end of description, …) clears `inJog`,
    so chaining is strictly an `RT`-chain concept — a standalone `X<value>`
    with no `RT` still behaves exactly as before (one extend, not a chain).
    `rectSeen`'s post-pass now defaults a valueless closing `RECT` to the
    *last* `rt`-type leg in the chain (was: the single `rt` scalar — same
    result when there's only one, which is every real case on file).
  - Fix, rendering (`strokeFigure`): the old code special-cased exactly one
    `rt` value then one `x` value. It's now a loop over `v.jogs` starting
    from the real point (`pos=v`, `dir=`the segment actually just drawn,
    same `lastE/lastN` pen-tracking build 43 already verified): an `x` leg
    extends `pos` along the CURRENT `dir` by its value (direction unchanged);
    an `rt` leg turns `dir` 90° (sign of the value picks left/right, exactly
    build 43's already-proven turn formula) and moves `pos` along the new
    perpendicular. This is the same math as the build-43 cross-point chain,
    just applied to several synthetic legs off ONE point instead of several
    real points — no new formula, just no longer capped at one leg.
  - Fix, `RECT` closing a chain: the doc calls this "closing back to the
    starting segment as a perpendicular/perpendicular line intersection from
    the current figure line segment" — a real geometric intersection, not
    "reuse the same distance," which only happened to be equivalent for a
    single-leg chain (proven algebraically: with exactly one `rt` leg, the
    intersection of [a line through the chain's endpoint, parallel to the
    base segment] and [a line through the prior point, perpendicular to the
    base segment] reduces exactly to `prior + perp·rt` — the old formula).
    For a general chain the two lines aren't parallel-degenerate, so it's
    computed directly: project the chain's final endpoint onto the base
    segment's own perpendicular axis through the prior point (`d = dot(pos
    − prior, perp)`, `corner = prior + perp·d`) — closed-form equivalent of
    intersecting those two fixed lines, and it no longer depends on which
    leg types (extend vs. turn) built the chain, matching the doc's language
    that this is a computed intersection, not a re-specified distance.
  - Verified with zero regression by running the ACTUAL `index.html`
    `parseDesc`/`buildLinework`/`figures`/`strokeFigure` (not a standalone
    reimplementation) against both real jobs end-to-end: point 5301's
    `"MISCL RT 6 RECT"` still produces the byte-identical closed rectangle
    off points 5300/5301, and the Hamline `BLD1` 9627–9640 chain still
    produces the identical previously-`LIST`-verified sawtooth coordinates,
    both through the live parse→figures→render pipeline. Then verified the
    new chain support itself: parsing the doc's own example now keeps all 5
    legs (`x10.1, rt5, rt-12.2, rt-5, rt-12.2`, none dropped), and a
    synthetic multi-leg-chain + a standalone `RT 6 RECT` figure both
    rendered correctly (clean closed box for the simple case, a sensible
    zigzag with a closing notch for the chain) in a real headless browser
    with no console errors.
  - **Unrelated pre-existing issue found, NOT touched:** point 5301's figure
    in the real Dale job (`MISCL@369`) is the same run build 40's notes
    already flag as never closing (`5300 B...5304` has no `E`/`CLS`) and
    swallowing a later `5580 CIR/5581/5582` cluster into one run — that
    merged run also picks up `.circle=true` (since ANY vertex in it, 5302,
    carries a `CIR` flag) and `strokeFigure`'s circle branch draws a full
    circle through the run's first 3 vertices and returns immediately,
    before ever reaching the RT/RECT jog code. So in the live app, THIS
    SPECIFIC real figure renders as a circle, not a rectangle, regardless of
    the RT/RECT fix — a separate, already-documented, deliberately-untouched
    bug (fixing it means guessing when an unclosed run should implicitly
    end, per build 40's own notes). Confirmed the RT/RECT code itself is
    correct by testing it in isolation (a standalone 2-vertex figure built
    from those same real points' real coordinates, bypassing the unrelated
    merge) — see verification above.
    **Update, build 47:** this is now actually fixed, as a side effect of
    the "CIR doesn't need a B" section's build-47 fix (`figures()` pulling a
    `CIR` cluster fully out of whatever host run it interrupts, instead of
    the host run swallowing it) — `MISCL@369` now correctly splits into its
    own clean 2-vertex `[5300,5301]` line (so this `"RT 6 RECT"` box finally
    renders as intended) plus two separate proper circles. See the CIR
    section above for the full writeup; not re-verified twice here.
- **Build 45 fix — bare `RECT` closing a plain 3-shot L with NO `RT` at all:**
  the owner sent a CAD screenshot (a clean closed rectangle box around a
  circle) next to the app's own render of the SAME area (an open dead-ending
  line, no box) as proof build 44 still wasn't right. The actual figure:
  `"RCED B"` (9878) → `"RCED"` (9879) → `"RCED E RECT"` (9880) — **three real
  corner shots, no `RT` anywhere in the whole figure**. Checked the real
  coordinates: the angle between segment 9878→9879 and segment 9879→9880 is
  88.7° and the two side lengths are nearly equal (4.417 ft / 4.434 ft) —
  this is a genuine field survey pattern crews use for a small rectangular
  feature (a curb box, a pad corner): shoot 3 of the 4 actual corners, then
  `RECT` (with no number at all — there's no distance to give, the box's
  size is already fully determined by the 3 real shots) closes the missing
  4th corner and the loop. This is a DIFFERENT, and in practice probably far
  more common, usage than build 42-44's "`RT <d> ... RECT`" case — no
  distance value ever appears in the description at all.
  - Build 44's fix only widened the trigger to `v.jogs.length||v.rect!=null`
    — with zero `rt`/`x` legs and no explicit/inherited `rect` value (nothing
    to default from — there's no `rt` leg anywhere to borrow a distance
    from), that condition is `false` and the entire `RECT` was silently a
    no-op, exactly reproducing the owner's screenshot (open line, no box).
  - Fix: `parseDesc`'s post-pass now sets a new flag `closeL:true` when
    `rectSeen` is true, `rect` is still `null`, AND `jogs` is completely
    empty (no `rt` to borrow a distance from, no `x` either) — i.e. `RECT`
    appeared totally bare with nothing before it to build a jog from.
    `strokeFigure` closes this case by computing the missing 4th corner
    directly from the plain geometry of the run's own last 3 real vertices
    (`vs[k-2]`=p1, the tracked prior pen position=p2, current=p3): a
    rectangle's (or any parallelogram's) 4th corner is always
    `p1 + (p3 − p2)` — the standard "complete the parallelogram" vector sum,
    needing no assumed distance or angle at all, just the 3 points already
    shot. This is a THIRD, mutually exclusive `RECT` branch alongside the
    existing two (`v.jogs.length` → close a chain per build 44;
    `v.rect!=null` → old standalone jog+close per build 42): `closeL` only
    ever fires when there's truly nothing else to go on.
  - Verified: the real 9878/9879/9880 data produces a 4th corner
    (558582.661, 158864.092) whose four side vectors are exact negations of
    their opposite sides (a true closed parallelogram/rectangle, not an
    approximation), and a real headless-browser screenshot of this exact
    figure in the live app now shows the identical closed box — with the
    nearby `MISCL` circle (9881/9882/9883, a separate figure) sitting inside
    it — matching the owner's Civil3D screenshot shape-for-shape. Re-ran
    both of build 44's regression cases (Dale `5300/5301` `"RT 6 RECT"`,
    Hamline `BLD1` `RT`-chain) through the same real pipeline afterward:
    byte-identical output, confirming `closeL` is additive and never fires
    on either existing case (both still have non-empty `jogs`, so the new
    branch is skipped for them).
- **Build 46 fix — build 45's own closing side drew a spurious diagonal:**
  the owner confirmed the box now closes but flagged a straight diagonal
  line cutting across it (a screenshot showed the line running from `9878`
  directly to `9880`, splitting the box in two). Build 45's `closeL` branch
  ended with `put(corner);put(p1);put(v)` — that trailing `put(v)` was meant
  to leave the pen "back on the real current point" for continuity, copying
  the pattern the OTHER two `RECT` branches already use (`v.jogs.length` and
  `v.rect!=null` both end the same way: `put(corner);put(prior);put(v)`).
  But in those two branches that final leg retraces `prior→v` — the plain
  base segment that was ALREADY drawn just before entering the branch, so
  it's an overlap, not a new line. `closeL`'s retrace used `p1` (`vs[k-2]`,
  two vertices back), not `prior` — the original path was the L-shape
  `p1→prior→v`, which never contained a direct `p1→v` chord, so
  `put(p1);put(v)` drew a brand-new straight diagonal across the box that
  had no reason to exist.
  - Fix: dropped the trailing `put(v.E,v.N,v.Z)` — the path now simply
    stops at `p1` after the closing corner (`9878→9879→9880→corner→9878`,
    4 sides, no 5th line), while still setting `lastE/lastN/lastZ=v` so any
    vertex after this one (not present in real data, but for consistency)
    still computes its own incoming direction from the real point, not from
    `p1`.
  - Verified: the real 9878/9879/9880 put-sequence now ends exactly at the
    closing corner point with no trailing segment, and a real headless-
    browser screenshot of the same figure shows the closed box with no
    diagonal — matching the owner's Civil3D screenshot exactly. The other
    two `RECT` branches were re-checked and don't share this bug (their
    retrace target is genuinely the immediately-prior vertex, so it only
    ever re-draws an existing line).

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

## Street View (build 51-53) — embedded panorama with the line's points overlaid

- A **📷 Street View** button gets you a real-world, ground-level view of the
  linework, to eyeball it against reality — the point-in-the-field equivalent
  of the app's existing "compare against a Civil3D `LIST` dump" workflow, but
  for looking at the actual curb/curve instead of a CAD drawing. Two entry
  points, unchanged since build 51: the single-point inspector (`inspect()`)
  gets a **📷 Street View** button (`svOpenForPoint(i)`); every vertex row in
  the figure/line editor (`inspectFig()`) gets a small **📷** button next to
  the existing **⌖** zoom button.
- **Builds 51-52 (superseded by 53, kept here for history):** without a
  Google Maps API key, this opened Google's own Maps *website* in a new/
  reused browser tab at the point's lat/lon (a plain deep-link URL, no key
  needed) — build 52 added Walk/Prev/Next controls to step through a whole
  line's vertices, re-navigating one shared tab instead of spawning a new
  one per click (see the git history for the `noopener`-drop fix that made
  tab-reuse actually work, and the ratio/heading verification from build 51
  — both still apply to the coordinate/heading math below, unchanged).
- **Build 53 — the owner supplied a real Google Maps JavaScript API key, so
  Street View is now a live, embedded, interactive panorama right in the
  app**, not a tab-opening link — a proper Street View panorama in a modal
  (`#svScrim`/`#svPanoDiv`), with **every point of the line overlaid as a
  numbered marker directly on the panorama** (a `Marker`'s `.map` set to a
  `StreetViewPanorama` instead of a plain `Map` — a real, documented
  capability of the classic `Marker` class, whose `map` property type is
  `Map|StreetViewPanorama|null`, and it renders anchored at street level in
  the pano). **Correction, build 59:** this section originally cited
  Google's own `streetview-overlays` sample as the source for that
  technique — that citation was wrong; see build 59 below for what that
  sample actually shows and what changed as a result (obtaining the
  panorama itself, not the marker-overlay technique, which is unaffected).
  This is a strict upgrade, not an alternate
  mode — the old tab-opening `openStreetView` is gone (the embedded panorama
  needs the same `surveyToLL` coordinate transform anyway and is simply
  better once a key exists), but `streetViewURL` itself lives on as an
  automatic fallback: if the panorama never loads (bad/quota'd key, no
  network), `openSvModal` swaps the modal's content for a plain
  `streetViewURL` link the user can open in a new tab instead of a dead,
  permanently-loading modal.
  - **No keyless path exists for this API** (unlike the deep-link URL
    builds 51/52 used) — `google.maps.StreetViewPanorama` only loads via
    `<script src="https://maps.googleapis.com/maps/api/js?key=...">`, a
    real Google Cloud Maps JavaScript API key with billing enabled. The key
    is embedded directly in `index.html`'s closing `<script async
    src=".../js?key=AIzaSy...">` tag — this is normal/expected for this API
    (Maps JS keys are meant to be restricted by **HTTP referrer**, not kept
    secret; they're visible in every page's source by design). If you
    (the owner) ever rotate this key, that's the one line to update.
  - **Core pieces:** `ensureGMaps(cb)` polls (every 150ms, up to ~22s) until
    `google.maps.StreetViewPanorama` exists before doing anything with it —
    handles the async script tag's load race with the user clicking a
    Street View button before it's ready. `svLatLng(p)` wraps `surveyToLL`
    in a `google.maps.LatLng`. `svShowMarkers(vs)` clears any previous
    markers and drops one numbered marker per vertex of the CURRENT line
    onto the panorama. `svGoto(idx)` moves the live panorama's position +
    heading (`setPosition`/`setPov`, reusing the same `headingAt` compass
    math from build 51) and updates the `pt <id> · <k>/<n>` label and the
    modal's own Prev/Next `disabled` state at both ends. `openSvModal(vs,
    idx)` is the one entry point both `svOpenForPoint` (single-point
    inspector, a 1-vertex "line") and the figure inspector's **📷 Walk line
    in Street View** button / per-vertex **📷** buttons call — always
    passing the relevant line's own vertex list, so Prev/Next in the modal
    step through that same line's real vertex order.
  - **A real bug found and fixed along the way:** clicking the modal's
    Prev/Next before the async Maps script had actually finished loading
    threw `Cannot read properties of null (reading 'setPosition')` —
    `svPano` (the panorama object) only gets created inside `ensureGMaps`'s
    callback, so a click landing before that resolved called `svGoto` on a
    still-`null` panorama. Fixed two ways: `svGoto` now no-ops entirely if
    `svPano` isn't ready yet (`if(!svPano||!svCtx)return;`), and
    `openSvModal` explicitly disables both nav buttons the moment the modal
    opens (before `ensureGMaps` even starts polling), only re-enabling them
    once `svGoto` actually runs for the first time — so the loading state is
    also visually obvious (`"Loading Street View…"` placeholder text stays
    in `#svPanoDiv` until the panorama constructor replaces it), not just
    silently unresponsive.
  - **A real, disclosed verification gap:** this sandbox's own network
    policy blocks outbound connections to Google's domains entirely —
    confirmed directly via the agent-proxy's own status endpoint, which
    logged repeated `403 policy denial` (on `www.google.com`,
    `android.clients.google.com`, `redirector.gvt1.com`) and
    `tunnel closed (code 1006)` failures specifically against
    `maps.googleapis.com` and `accounts.google.com` while testing this
    build — a plain `curl` to the bare `maps.api.js` URL had returned 200
    (misleadingly, since that's a different, simpler connection than what
    Chromium's full page-load actually triggers). Per this sandbox's own
    "don't retry policy denials" rule, live end-to-end verification of the
    ACTUAL panorama imagery + marker rendering was not possible from here.
    Everything that WAS reachable from this sandbox was verified: the
    inline script still parses; the modal opens and closes cleanly from
    both entry points with no stray DOM/state left over; Prev/Next/Close
    never throw, including the premature-click race above; and a full
    sweep clicking **every** Street View entry point (the figure-level Walk
    button plus every per-vertex 📷 button) across the first 30 figures of
    BOTH real job files — 241 clicks on Hamline, 215 on Dale — produced
    zero console errors. **The owner still needs to confirm, in a real
    browser with actual internet access, that the panorama image and
    numbered point markers actually render and that Prev/Next visibly move
    the view** — that part of this build is unverified by me.
  - The one part of this THAT WAS fully end-to-end verifiable despite the
    blocked network is the fallback path itself, since `ensureGMaps` giving
    up after ~22s is exactly what this sandbox's Google block triggers on
    every attempt: waited it out for real and confirmed `openSvModal` swaps
    in the exact right `streetViewURL` fallback link (same lat/lon/heading
    the old build-51/52 tab-opener would have used) with zero errors. This
    surfaced a real, separate layout bug: the fallback message and link
    landed on the SAME visual line, `<br>` ignored — `#svPanoDiv` is a flex
    container (`display:flex`, for centering the "Loading…" placeholder),
    and a `<br>` between two DIRECT flex-item children doesn't force a line
    break the way it does in normal block flow. Fixed by wrapping the
    fallback content in its own nested block `<div>` (a single flex item,
    behaving as ordinary block content internally) instead of two bare
    text/`<br>`/`<a>` nodes as direct flex children — confirmed fixed with
    a real screenshot, message and link now stack on separate lines.
  - **A second caveat for local testing specifically:** if the API key is
    restricted to specific HTTP referrers (the standard/recommended setup)
    and you test by double-clicking `index.html` locally, it will likely
    fail to load — a `file://` page sends no `Referer` header at all, so it
    can't match any referrer restriction. Local testing needs either a
    temporary unrestricted (or `file://`-inclusive, if Google's console
    supports that) key, or serving the page from an actual domain the key's
    restriction allows.
  - **Build 54 fix — inverted panorama colors:** the owner's first real
    (non-sandboxed) test of build 53 confirmed the panorama and markers DO
    render, but the photo's colors came back inverted — a negative — while
    nothing else in the app looked wrong. That asymmetry (only the
    panorama, not the rest of an otherwise-normal page) points at Chrome's
    own "Force Dark Mode for Web Content" heuristic (or a Dark-Reader-style
    extension doing the same thing): it tries to auto-darken pages for
    users who want dark mode everywhere, and it recognizes plain `<img>`
    photos well enough to leave them alone, but a Maps `StreetViewPanorama`
    renders its imagery through WebGL/canvas, which that heuristic can't
    reliably identify as "already a photo" — so it inverts it like it would
    invert a plain white background, while the rest of our page (ordinary
    HTML/CSS) gets recolored correctly and looks fine. Fixed by adding
    `color-scheme:light;forced-color-adjust:none` directly to `#svPanoDiv` —
    both properties tell the browser this element is deliberately
    light-themed content that its automatic dark-mode/forced-colors
    machinery shouldn't touch. Verified via computed style in a real
    headless browser that both properties land as set with no console
    errors (the sandbox's Google-domain block still prevented seeing the
    actual before/after photo, so the owner should confirm the panorama
    now renders in true color).
  - **Marker alignment — still open, intentionally not touched yet:** the
    owner also reported the markers don't line up well with the real curb.
    Deliberately not guessing at a fix here without seeing it first — this
    could be a real bug in our coordinate math, OR it could be ordinary
    Street View camera-vs-curb parallax (the panorama photo is taken from
    wherever Google's imagery car actually drove down the street, which is
    essentially never the exact curb line a marker sits on a few feet away
    — a well-known, unavoidable characteristic of Street View, not
    something fixable in our code). Waiting on a screenshot before touching
    `svLatLng`/`svShowMarkers`/the `surveyToLL` transform.
  - **Build 58 — ↗ New tab button:** after the owner found a Dark Reader
    regression report (`darkreader/darkreader#14919`) confirming that
    extension can independently invert Street View/Maps imagery it's
    supposed to leave alone — a bug in the extension itself, separate from
    and not fixable by anything in build 54's `color-scheme`/
    `forced-color-adjust` fix, which only targets Chrome's own native
    forced-dark-mode heuristic — the modal header got a small **↗ New tab**
    button next to Close. It opens the real Google Maps site (in a fresh
    tab, `noopener`) at the CURRENT point (`svCtx.idx`, tracked by Prev/
    Next) via the same `streetViewURL`/`headingAt` deep-link math builds
    51/52 used before the embedded panorama existed — that code was never
    removed, just relegated to the build-53 no-panorama fallback, and now
    has a second, always-available entry point. Since `svCtx` is set
    synchronously in `openSvModal` before the async Maps script even starts
    loading, this button works immediately, even if the embedded panorama
    never loads at all (e.g. this sandbox's own Google-domain block).
    Verified via a real headless-browser test on both real job files:
    opened a mid-line vertex and a plain control point through the actual
    UI, intercepted `window.open`, confirmed the URL/target/`noopener`
    exactly match `streetViewURL`/`headingAt` computed independently for
    that same point — zero console errors.
  - **Build 59 — panorama now obtained via `map.getStreetView()`, matching
    Google's real sample:** the owner pointed at the actual
    `streetview-overlays` example on `developers.google.com` to double-check
    our marker-overlay approach against. `developers.google.com` is blocked
    from this sandbox exactly like `maps.googleapis.com`, but the identical
    sample source lives in the public `googlemaps/js-samples` GitHub repo
    (`samples/streetview-overlays/index.ts`) and IS fetchable — reading the
    real, current file there showed it does something different from what
    this section (and build 53's original writeup) claimed: it places
    markers on a plain `google.maps.Map`, then toggles a **separate**
    Street View panorama obtained via `map.getStreetView()` visible/
    invisible over that same div — it never assigns a marker's `.map` to a
    panorama at all. Copying that literally would have dropped every
    vertex marker from the panorama (a `Map`'s own markers don't appear
    once its panorama takes over the div) — exactly the opposite of what
    this feature exists for, so a straight copy was rejected. Fix instead
    adopts the ONE piece of that sample that's genuinely an improvement —
    obtaining the panorama via `new google.maps.Map($('svPanoDiv'),
    {center,zoom,streetViewControl:false})` → `.getStreetView()` →
    `.setOptions({...})` → `.setVisible(true)`, in place of build 53's
    direct `new google.maps.StreetViewPanorama(...)` (a construction this
    sample never uses) — while leaving the marker-overlay piece completely
    untouched: `svShowMarkers` still does `new google.maps.Marker({...,
    map:svPano})`, unchanged since build 53. `svPano` caching (`if(!svPano)`
    guards the whole Map/getStreetView setup) is unchanged, so the second
    and later modal opens still just reuse it. Verified structurally with a
    mocked `google.maps` (`Marker`/`Map`/`Panorama` faked, `StreetViewPanorama`
    rigged to throw if ever called directly): the real call order on first
    open is `Map ctor → getStreetView → pano.setOptions → pano.setVisible
    (true) → one Marker({map:pano}) per vertex → pano.setPosition/setPov`,
    with the direct-constructor path never invoked; Prev/Next still only
    calls `setPosition`/`setPov` on the cached pano; the build-58 New-tab
    button is unaffected; opening the modal again for a different figure
    correctly skips rebuilding the Map and reuses the cached panorama — all
    confirmed on both real job files, zero console errors. The genuine,
    real-browser rendering of markers directly on a `StreetViewPanorama`
    (a documented Marker-class capability, independent of this specific
    sample) is still unverified from this sandbox, same standing caveat as
    build 53 — this fix only changes how the panorama itself is obtained.
  - **Build 72 (🍇 GRAPE) — UNVERIFIED, on its own branch
    (`claude/streetview-color-test`), NOT merged to main:** the owner pasted
    a third-party ("AI-generated") suggested fix for the inverted-colors
    issue, claiming `index.html`'s script was truncated and needed a
    restored `openCogoDialog`/`handleCogoInsert` block, plus dropping
    `color-scheme:light;forced-color-adjust:none` off `#svPanoDiv` in favor
    of a `filter:none` rule. Checked both claims against the real file
    before touching anything: the script is NOT truncated (`node --check`
    passes, and `openCogoDialog`/`insertCogoPoint` already exist, fully
    implemented, further down the same file — including the B/E-token-move
    logic on the figure's endpoint this pasted snippet's `handleCogoInsert`
    doesn't do at all, a real functional regression had it been pasted in
    verbatim) — so that whole "restore the missing code" premise was
    rejected outright, and the JS block was NOT applied. Also declined to
    remove `color-scheme`/`forced-color-adjust` from `#svPanoDiv`, since
    that's the exact property build 54 already verified (via computed
    style in a real headless browser) stops Chrome's own forced-dark-mode
    heuristic from inverting the panorama — removing it would undo a
    confirmed fix on the strength of an unverified suggestion.
  - The one piece worth actually trying: **adding** (not replacing)
    `filter:none!important` to `#svPanoDiv`, alongside the existing
    `color-scheme`/`forced-color-adjust` properties — a low-risk, purely
    additive CSS change that can't regress anything already working, in
    case some other browser/extension path inverts via a CSS `filter`
    rather than the forced-dark-mode heuristic build 54 already covers.
    Put on its own branch specifically because it's UNTESTED: this
    sandbox's own network policy blocks Google's domains entirely (the
    same standing limitation documented under build 53/58 above), so
    there is still no way to visually confirm from here whether this
    changes anything — a separate branch means it can't accidentally reach
    `main` before the owner has actually looked at it in a real browser.
    **If the owner still sees inverted colors after pulling this branch,
    check with any Dark Reader / forced-dark-mode browser extension
    disabled for the page first** — build 58 already traced a real, linked
    upstream bug (`darkreader/darkreader#14919`) in that exact extension
    independently inverting Street View/Maps imagery, which no CSS on our
    side can fix. Only merge this branch into `claude/street-view-linework`/
    `main` once the owner confirms in their own browser that it actually
    helps — do not merge on the strength of this write-up alone.
  - **Build 73 (🍓 STRAWBERRY) — still UNVERIFIED, same branch
    (`claude/streetview-color-test`), still NOT merged to main:** the
    owner asked specifically to try a **pre-invert** on `#svPanoDiv`
    instead — the standard workaround for content that's getting
    color-inverted by something outside our control (a browser's forced-
    dark heuristic, or a dark-mode extension in "filter" mode): apply our
    OWN `invert(1)` (plus `hue-rotate(180deg)`, needed alongside `invert()`
    to land back on the original hue rather than a color-rotated version —
    the same pairing Dark Reader's own "Filter" mode and most manual
    dark-mode counter-invert tricks use) to the panorama's container, so
    that if something else inverts it a second time on top, the two
    cancel out and the photo reads correctly again. Replaced build 72's
    `filter:none!important` (a no-op once nothing else is inverting)
    with `filter:invert(1) hue-rotate(180deg)` on `#svPanoDiv` — still
    additive to, not a removal of, the build-54 `color-scheme`/
    `forced-color-adjust` properties, which stay untouched.
  - **Real tradeoff to flag, not hidden in the diff:** this is a genuine
    double-edged change, unlike build 72's inert `filter:none`. If
    something really is externally inverting the panorama, this should
    cancel it back to normal. But if the owner's browser ISN'T inverting
    it (build 54 alone already fixed it, or their setup never triggered
    the issue at all), this filter would make the photo wrong on its own
    — visibly inverted where it wasn't before. There's no way to tell
    which case applies from this sandbox (still blocked from Google's
    domains, so the actual panorama pixels are unverifiable from here
    either way) — this is exactly why it's a separate, unmerged branch:
    the owner needs to look at it in a real browser and report back
    whether colors are now correct, still off, or newly wrong, before
    any of this lands on `main`.
  - Verified only what's checkable without seeing Google's servers: the
    inline script still parses (`node --check`), the computed
    `filter:invert(1) hue-rotate(180deg)` lands on `#svPanoDiv` exactly as
    written, and a redraw of all 3 original real job files (figure counts
    70/99/161, unchanged) produces zero console errors beyond the
    pre-existing, already-documented map-tile network block.
  - **Build 74 (🍒 CHERRY) — replaces build 73's speculative pre-invert,
    still on `claude/streetview-color-test` only, still NOT merged:** the
    owner uploaded a fix a DIFFERENT AI had produced against this same
    repo (`index_streetview_color_fixed.html`) and asked to check whether
    it actually resolves the color issue. Diffed it directly against the
    real file first (`diff`, not a description) — unlike the earlier
    pasted third-party suggestion (declined, see the build-72 entry
    above), this one turned out to be a small, real, purely-additive CSS
    diff with no fabricated/duplicated JS and nothing removed: ~20 new
    lines of stylesheet plus a few extra inline properties on `#svPanoDiv`
    itself, everything else byte-identical.
  - **What it does differently from build 72/73's attempts:** rather than
    a blind `filter:none` (build 72) or a blind pre-invert (build 73), it
    neutralizes filter/blend-mode effects on `#svPanoDiv` **and everything
    Google's own JS mounts inside it** — its `.gm-style` wrapper, any
    `canvas`, any `img` — via a new stylesheet block
    (`#svPanoDiv,#svPanoDiv *{filter:none!important;mix-blend-mode:
    normal!important;forced-color-adjust:none!important}` plus a
    `.gm-style`/`canvas`/`img`-specific rule with the same properties),
    and adds `isolation:isolate` to give `#svPanoDiv` its own stacking
    context — relevant because a `mix-blend-mode`-based "smart invert"
    (some dark-mode implementations apply `mix-blend-mode:difference`
    against a full-page overlay, a mechanism build 54's `color-scheme`/
    `forced-color-adjust` fix was never aimed at, since that only covers
    Chrome's own forced-dark heuristic) can't composite through an
    isolated stacking context the same way. Also upgrades
    `color-scheme:light` to **`color-scheme:light only`** — the `only`
    keyword is a stronger signal per spec, telling the browser never to
    render this element as dark even under forced-colors, not just
    "prefer light."
  - **One piece of the uploaded fix deliberately NOT kept:** it also set
    `background:#fff!important` on `#svPanoDiv`. Checked what that does to
    the "Loading Street View…" placeholder and the no-panorama fallback
    link — both use `color:var(--mut)` (`#8a99b8`, a medium blue-gray)
    inline on the div, chosen for contrast against the div's own dark
    `#0a1426` background; forcing white would leave that same gray text
    sitting on white with materially worse contrast for as long as the
    placeholder/fallback is showing (which, per build 53, can be the
    ~22s `ensureGMaps` timeout or longer on a bad connection — not just a
    one-frame flash). Not needed for the actual anti-inversion mechanism
    either (`filter`/`mix-blend-mode`/`isolation` are unrelated to the
    container's own background color) — so it was dropped, keeping the
    original `#0a1426` background, confirmed via computed style
    (`backgroundColor: rgb(10,20,38)`, i.e. `#0a1426`, unchanged) and a
    real screenshot showing the loading placeholder still reads clearly.
  - **Real tradeoff, still disclosed honestly:** this REPLACES build 73's
    filter (a live `google.maps.Map`/panorama mount will now render with
    whatever colors Google's own imagery actually has, no correction
    applied) rather than layering on top of it — the two are mutually
    exclusive (one resets to neutral, the other actively inverts) so only
    one can be live at a time, and this one was judged the more
    defensible bet: it targets the SPECIFIC DOM structure Google Maps
    actually mounts (`.gm-style`, `canvas`, `img`) instead of guessing at
    a blanket transform, and it can only help or do nothing — unlike
    build 73's pre-invert, it has no failure mode where it makes a
    correctly-rendering photo wrong. Still fundamentally unverifiable
    from this sandbox (same standing Google-domain network block as every
    Street View build since 53) — needs the owner to check in a real
    browser before merging anywhere.
  - Verified everything checkable without live Google imagery: `node
    --check` on the extracted script; the computed style on `#svPanoDiv`
    shows every targeted property landing exactly as written
    (`color-scheme:"light only"`, `filter:"none"`, `mix-blend-mode:
    "normal"`, `isolation:"isolate"`, background unchanged at `#0a1426`)
    across all 3 original real job files, unchanged figure counts
    (70/99/161), zero new console errors; and a real-UI open of the
    Street View modal (via `svOpenForPoint`) on a real point shows the
    modal, header, New tab/Close buttons, and the (still-loading, since
    this sandbox can't reach Google) placeholder all rendering normally
    with the expected dark background and readable placeholder text.
  - **Build 75 (🥝 KIWI) — real regression found in build 74, fixed, still
    on `claude/streetview-color-test` only, still NOT merged:** the owner
    pulled build 74 into a real browser and confirmed the colors ARE
    fixed, but reported a new problem: orbiting/panning inside the live
    Street View panorama makes it go black. Build 74's stylesheet had two
    rules touching every descendant of `#svPanoDiv`, not just the
    container: `#svPanoDiv,#svPanoDiv *{filter:none!important;
    mix-blend-mode:normal!important;forced-color-adjust:none!important}`
    and a second rule forcing the same on `.gm-style`/`canvas`/`img`
    specifically, plus `opacity:1`. That `mix-blend-mode:normal!important`
    landing on EVERY element inside the live panorama — including
    whatever internal layers Google's own renderer uses to cross-fade or
    stitch newly-loading tiles together as the view moves — is almost
    certainly what broke it: a panorama tile mid-load/mid-blend needs its
    OWN blend mode (screen/lighten/whatever Google's renderer actually
    uses for that transition) to composite correctly, and a page-level
    `!important` rule reaching into Google's own DOM and force-resetting
    it to `normal` on every element would show up exactly as described —
    fine once everything's settled, black while new tiles are actively
    loading/blending during a pan or orbit.
  - **The actual fix only ever needed to touch the CONTAINER, never its
    descendants:** `isolation:isolate` on `#svPanoDiv` alone is what
    blocks an ancestor's blend-mode-based invert trick from compositing
    through in the first place (it gives the element its own stacking
    context, so nothing outside that subtree can blend against anything
    inside it) — forcing `mix-blend-mode:normal`/`opacity:1` on every
    descendant was never necessary to achieve that, and is exactly what
    broke Google's own tile compositing. Removed BOTH build-74 rules
    entirely (`#svPanoDiv,#svPanoDiv *{...}` and the `.gm-style`/`canvas`/
    `img`-specific one) and replaced them with a single container-only
    rule: `#svPanoDiv{color-scheme:light only!important;isolation:isolate;
    filter:none!important;forced-color-adjust:none!important}` — no `*`
    selector, no `mix-blend-mode` anywhere, nothing targeting anything
    inside `#svPanoDiv` at all. Also dropped the matching
    `mix-blend-mode:normal!important` build 74 had added to `#svPanoDiv`'s
    own inline style (the container's inline style still keeps
    `filter:none!important`/`isolation:isolate` — only the blend-mode
    piece was removed, everywhere).
  - Verified the fix actually stops touching descendants: appended a
    synthetic child `<div>` inside `#svPanoDiv` with its own
    `mix-blend-mode:screen` set directly, then read its COMPUTED style —
    it correctly comes back `screen`, not forced to `normal`, confirming
    nothing in our CSS reaches into the panorama's own DOM anymore, while
    the container itself still shows the intended `filter:"none"`,
    `isolation:"isolate"`, `color-scheme:"light only"`. Re-ran across all
    3 original real job files: figure counts unchanged (70/99/161), zero
    new console errors, and a real-UI open of the Street View modal still
    renders normally (modal, header, buttons, placeholder). Still can't
    verify the ACTUAL live-panorama pan/orbit behavior from this sandbox
    (same standing Google-domain block) — the owner needs to confirm in
    their own browser that orbiting no longer goes black before this
    merges anywhere.
  - **Build 76 (🍑 PEACH) — build 75 overcorrected, real color regression
    reported, fixed narrower, still on `claude/streetview-color-test`
    only, still NOT merged:** the owner pulled build 75 and reported the
    inversion is BACK. That's a genuinely useful data point, not just
    "still broken": it means build 74's descendant-level reset wasn't
    purely redundant with the container's `isolation:isolate` after all —
    something (a browser/extension "smart invert" heuristic) applies its
    own counter-invert filter **directly to the panorama's own `<canvas>`/
    `<img>` leaf elements**, not as a blend coming from OUTSIDE
    `#svPanoDiv`. `isolation:isolate` on the container only blocks an
    ANCESTOR's blend-mode effect from compositing INTO the isolated
    subtree from outside it — it does nothing to stop an effect applied
    directly to an element that's already inside that subtree, which is
    exactly what build 75 left unguarded once it removed every
    descendant-targeting rule.
  - **The real distinction build 74 never made:** build 74's mistake
    wasn't resetting `canvas`/`img` — that part was doing real work and
    build 75 was wrong to remove it. The mistake was resetting `.gm-style`
    and, worse, EVERY `.gm-style>div` and EVERY `#svPanoDiv *` alongside
    it — the plain wrapper `<div>` layers Google's own renderer uses to
    cross-fade/stitch tiles together while panning, which is what
    actually broke orbiting. Fix: put back a `filter`/`mix-blend-mode`
    reset scoped ONLY to `#svPanoDiv canvas,#svPanoDiv img` — the two leaf
    element types that actually render pixels and are the plausible
    target of a per-element counter-invert heuristic — while leaving every
    generic `<div>` (`.gm-style` included) completely untouched, so
    nothing in Google's own tile-blending layers gets interfered with.
    The container-level rule from build 75 (`isolation:isolate;
    filter:none!important;forced-color-adjust:none!important;
    color-scheme:light only!important`) is unchanged — this build only
    adds back the narrower leaf-element rule.
  - Verified the split holds exactly as intended: appended 3 synthetic
    elements inside `#svPanoDiv` — a plain `<div>` with its own
    `mix-blend-mode:screen` (simulating a Google tile-wrapper layer), and
    a `<canvas>`/`<img>` each with an injected `mix-blend-mode:screen` AND
    `filter:invert(1)` (simulating a counter-invert landing directly on
    them) — then read all 3 back via computed style. The plain `<div>`
    correctly KEEPS `mix-blend-mode:screen` untouched (confirms orbiting
    stays fixed); the `<canvas>` and `<img>` both correctly come back
    `filter:"none"`/`mix-blend-mode:"normal"` (confirms the counter-invert
    gets cancelled). Container-level properties unchanged from build 75.
    Re-ran across all 3 original real job files: figure counts unchanged
    (70/99/161), zero new console errors, Street View modal still opens
    normally through the real UI. Still fundamentally unverifiable from
    this sandbox (same standing Google-domain block) — needs the owner to
    confirm BOTH things at once in a real browser (correct colors AND
    smooth orbiting) before this merges anywhere.
  - **Build 77 (🍍 PINEAPPLE) — a pattern finally emerged across 3 real
    reports, still on `claude/streetview-color-test` only, still NOT
    merged:** the owner pulled build 76 and reported it worked briefly,
    then the viewer went black specifically when the numbered markers
    appeared — a THIRD distinct trigger (not orbit this time) for the same
    "goes black" symptom. Lined up all 3 real-browser reports so far:
    - Build 74 (reset `canvas`+`img`+every wrapper `<div>`) → black on
      **orbit**.
    - Build 75 (reset **nothing**, container only) → color regression,
      but **never** went black.
    - Build 76 (reset `canvas`+`img` only, no `<div>`s) → black on
      **markers appearing**.
    The one thing every black-out build has in common is resetting
    `<canvas>`; the one build that never touched `<canvas>` never went
    black either, regardless of what else was reset. That's the real
    signal, not "orbit" vs "markers" specifically — both are just
    different moments Google's own script re-touches the live panorama's
    rendering state (a fresh tile reload on pan, mounting overlay DOM for
    markers), and apparently BOTH moments involve Google legitimately
    restyling its own `<canvas>` — which our `!important` reset was
    fighting either way, with the black-out surfacing at whichever moment
    happened to trigger it first in each build.
  - **Working theory, now better-supported:** Street View likely still
    uses (at least in part) a classic DOM `<img>`-tile-mosaic rendering
    path, not purely WebGL-canvas — so `<img>` is plausibly where the
    real counter-invert actually lands, and `<canvas>` was never needed
    for the color fix at all; it's a separate element Google's own script
    manages for its own purposes at exactly the moments that were going
    black. Fix: dropped `canvas` from the reset selector entirely — now
    only `#svPanoDiv img{filter:none!important;mix-blend-mode:
    normal!important}`, leaving BOTH `<canvas>` and every wrapper `<div>`
    completely untouched (previously only `<div>` was spared).
  - Verified with the same synthetic-element technique as build 76, one
    step further: a plain `<div>` AND a `<canvas>`, each given their own
    injected `filter:invert(1)`/`mix-blend-mode:screen`, BOTH now survive
    completely untouched (computed style still reads back `invert(1)`/
    `screen` on both) — confirming nothing in our CSS reaches `<canvas>`
    anymore, not even indirectly; only a synthetic `<img>` with the same
    injected properties gets correctly reset to `filter:"none"`/
    `mix-blend-mode:"normal"`. Figure counts unchanged (70/99/161) across
    all 3 real job files, zero new console errors, Street View modal still
    opens normally. **This is now the 4th CSS-only iteration and still
    unverifiable from this sandbox** — if this build still goes black at
    some interaction, the useful next piece of information isn't another
    guess, it's the actual browser console output at the moment it turns
    black (any error Google's own script throws) and which extensions are
    active, since blind CSS iteration is reaching the point of diminishing
    returns without that.
- **THE REAL ROOT CAUSE, FINALLY FOUND — builds 72-77's whole CSS chase
  was solving the wrong problem.** The owner pulled the actual browser
  console output at last, and it contains the real answer, buried under
  a harmless `google.maps.Marker` deprecation warning (noise, not the
  cause — that API still works fine, just discouraged in favor of
  `AdvancedMarkerElement`):
  ```
  You must enable Billing on the Google Cloud Project at
  https://console.cloud.google.com/project/_/billing/enable
  ```
  This is a hard failure from Google's Maps JS API itself: **the API
  key's Google Cloud project has no billing account enabled**, so the
  Street View service can't actually load/render properly at all. This
  is not a CSS bug, was never a CSS bug, and no CSS on our side can fix
  it — it's an account-level setting on Google's side, outside the
  codebase entirely.
- **This retroactively explains every symptom chased across builds
  72-77:** without billing enabled, the panorama service degrades or
  errors out, and whatever broken/fallback rendering state results from
  that is inherently unstable — which of our CSS filter/blend-mode
  tweaks happened to be active at the time could easily make that
  already-broken output LOOK inverted one moment and black the next,
  purely as a side effect, without any of it ever being a genuine
  "correct colors vs. broken rendering" tradeoff in the first place. The
  entire build 72→77 sequence (`filter:none`, then `invert()`, then
  neutralize-everything, then narrow to canvas+img, then drop canvas,
  then owner reports colors reverted) was pattern-matching against a
  moving target that was never going to converge, because the actual
  cause was never in scope for a CSS fix to begin with.
- **The fix is entirely outside this repo:** the owner needs to enable
  billing on the Google Cloud project tied to the Street View API key
  (`console.cloud.google.com` → select the project → enable billing —
  Google Maps includes a monthly free credit, so light use like this
  typically stays free, but a payment method has to be on file
  regardless of usage level for the API to function past its free
  trial/dev-mode restrictions).
- **Next step, deliberately NOT another CSS push:** once billing is
  enabled, the owner should retest Street View on the CLEAN, pre-chase
  baseline — `claude/street-view-linework` (build 71, before any of
  builds 72-77's filter/mix-blend-mode changes) — to see the real,
  unmodified behavior with a properly-functioning API. If it renders
  correctly on its own with billing enabled and zero CSS hacks, every
  build on `claude/streetview-color-test` (72-77) was solving a phantom
  and should be discarded rather than merged — there is no reason to
  carry speculative, already-proven-unstable CSS overrides for a
  problem billing alone resolves. If something is still genuinely wrong
  once billing is confirmed enabled, THAT would be the first real signal
  worth chasing, since it would no longer be confounded by an API
  that's failing to load in the first place.
- **Build 78 — independent invert overlay, instead of a 5th round of direct
  CSS on `#svPanoDiv`:** the owner asked to add a color-inverting filter
  "on top, independent from the app" rather than resume touching
  `#svPanoDiv`'s own properties. Builds 74-77 all set `filter`/
  `mix-blend-mode` directly on `#svPanoDiv` or its descendants (`canvas`/
  `img`), and every one of those attempts risked fighting Google's own
  dynamic style updates on those SAME elements (the orbit/marker black-out
  regressions build 75-77 chased) — even though the root cause turned out
  to be billing, not CSS, the underlying risk of touching Google-managed
  elements directly is real and worth avoiding regardless.
  - `#svPanoDiv` is now wrapped in `#svPanoWrap` (`position:relative`), and
    a brand-new sibling `<div id="svInvertOverlay">` — never a child of
    `#svPanoDiv`, never touching anything inside it — sits absolutely
    positioned over it (`inset:0`) with `mix-blend-mode:difference` against
    a white `background`. Blending white in `difference` mode against
    whatever's underneath produces a full color inversion of everything
    the overlay covers, achieved entirely by the overlay's OWN properties —
    zero properties are set on `#svPanoDiv` or any element Google's script
    manages. `pointer-events:none` on the overlay means it never blocks
    dragging/clicking to look around inside the actual panorama.
  - Because it's a sibling, not a child, it's immune to BOTH ways
    `#svPanoDiv`'s content changes: `new google.maps.Map($('svPanoDiv'),...)`
    mounting the panorama, and the no-key/no-network fallback path's
    `$('svPanoDiv').innerHTML=...` swap — neither can wipe out or interact
    with the overlay, since it was never inside `#svPanoDiv` to begin with.
  - A new **Invert colors** checkbox (`#svInvertChk`) in the Street View
    modal's header toggles `svInvertOn` (a plain global, default `true` per
    the owner's request) and calls `syncSvInvertOverlay()`, which just
    toggles the overlay's `.on` class (`display:block`/`none`) and the
    checkbox's `checked` state to match. `openSvModal` calls
    `syncSvInvertOverlay()` every time it opens, so the toggle's state
    (which persists across opens/closes for the session, same pattern as
    `labelShow`/`snapEnabled`) is always reflected correctly the moment the
    modal shows, regardless of which point/line it's opened for.
  - All of build 74-77's direct `filter`/`mix-blend-mode` resets on
    `#svPanoDiv img` are removed — the CSS comment block above `#svPanoDiv`
    now explains why. Build 54's `color-scheme:light only`/
    `forced-color-adjust:none` on `#svPanoDiv` itself is kept exactly as-is
    — that's a real, separately-confirmed fix for a genuinely different
    problem (Chrome's forced-dark-mode heuristic misreading the panorama's
    canvas as needing auto-inversion), not part of the builds-74-77 chase,
    and not something this overlay approach has any reason to touch.
  - Verified end-to-end through the real UI in a real headless browser (the
    actual `openSvModal` call path, real DOM clicks on `#svInvertChk`, not
    poked state): overlay/wrapper/checkbox all present; opening the modal
    syncs the overlay to visible (`display:block`, computed
    `mix-blend-mode:difference`, white background) and the checkbox to
    checked (default ON); a real click un-checks both the checkbox and the
    overlay's `on` class; a second real click re-checks both; closing and
    reopening the modal for a different point preserves the ON state
    (confirming the session-persistent toggle); `#svPanoDiv`'s own computed
    style now shows plain unforced browser defaults (`filter:"none"`,
    `mix-blend-mode:"normal"`) alongside the still-intact `color-scheme:
    "light only"`; script parses (`node --check`); zero console errors
    beyond the pre-existing, already-documented Google-domain network
    block that every Street View section in this project already discloses
    (this sandbox still can't load the real Maps JS script or reach
    `cbk0.google.com`, so the actual live panorama imagery — whether the
    invert genuinely looks right now, and whether it's even still needed
    post-billing-fix — is unverified from here, same standing caveat as
    every build since 51).
  - **Still on `claude/streetview-color-test` only, still not merged.** The
    owner should test this with billing now enabled (per the section
    above) and decide: if Street View already renders correctly with the
    invert toggled OFF, this whole branch (72-78) may no longer be needed
    at all and the clean `claude/street-view-linework` baseline (build 71)
    is probably the better one to keep using; if the invert genuinely still
    helps, this build at least makes it a deliberate, safe, independent
    toggle instead of another guess baked directly into Google's own
    elements.
- **Build 79 — the overlay follows the panorama into real (native)
  fullscreen:** the owner confirmed build 78's overlay works, then clicked
  Google's own native fullscreen control on the panorama and asked for the
  invert to keep applying there too. The real browser Fullscreen API only
  ever paints DESCENDANTS of the element `requestFullscreen()` was called
  on — build 78's overlay is deliberately a SIBLING of `#svPanoDiv` (so it
  can't fight Google's own style updates on that element), which means
  once the panorama actually goes fullscreen, the overlay — sitting
  outside that subtree — stops being painted at all, even though its own
  `.on`/display state never changed.
  - `svSyncOverlayFullscreen()`, wired to `fullscreenchange` (and the
    `webkit`-prefixed variant), checks `document.fullscreenElement`
    against `#svPanoDiv` three ways — equal to it, a descendant of it, or
    an ancestor containing it — since Google's own fullscreen control
    could plausibly target `#svPanoDiv` itself or some internal wrapper it
    creates in/around it, and this doesn't need to know which. When the
    browser is fullscreen on any of those, the overlay is reparented
    directly INTO the fullscreen element (`appendChild`, safely a no-op if
    already there) and switched to `position:fixed` (so `inset:0` covers
    the real fullscreen viewport rather than `#svPanoWrap`'s now-irrelevant
    box) with a max z-index so it stacks above whatever Google renders
    there. Leaving fullscreen reparents it straight back into
    `#svPanoWrap` at `position:absolute` — build 78's exact baseline.
    `pointer-events:none` is unchanged, so the overlay never blocks the
    native exit-fullscreen control.
  - **Verification is split, honestly:** this sandbox's headless Chromium
    can't reliably fire a REAL `requestFullscreen()` without a genuine
    user gesture the automated test can't produce, so `svSyncOverlayFullscreen`
    itself was tested directly against a mocked `document.fullscreenElement`
    (`Object.defineProperty`) — confirming the function's own logic is
    correct in all 3 fullscreen-target cases (on `#svPanoDiv` itself, on a
    synthetic descendant simulating an internal Google wrapper, and back
    to normal on exit), and that the Invert-colors checkbox still toggles
    correctly afterward. What's NOT verified from here is whether the
    browser's real `fullscreenchange` event actually fires at the right
    moment when the owner clicks Google's real fullscreen button — that
    needs a real browser to confirm.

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

## Old codes, code check, suggestions and top-bar menus (build 173)

- **Source of truth:** the "St Paul Survey Codes" kit (codes.json + Civil 3D code list + point blocks DXF). `SP_CODES` = 210 codes (SCO dropped; SNCO, STCO, UVLT added). Re-sync all three constants together (`SP_SYMN`, `SP_SYMP`, `SP_CODES`). TBCH uses block V-TOPO-BENCH2, which is not in the kit's DXF, so it keeps the plain marker.
- **`SP_OLD`** = the kit's Change Notice (renamed / retired). `pick` = no single replacement (UHH, SCO), `box` = old box LINE codes, now one point; neither is ticked by default. When the kit retires a code, add it here.
- `spBase()` looks a numbered figure (RBCB1) up by its base code.
- **Check codes** (`findCodeIssues`, one row per code): old, not in list, point/line mix-up, UMH meaning. Only old codes and spacing errors stop an export. `codeRenameMap` numbers a renamed line (REP → RCED1) when the target line overlaps it in file order, so two lines never fuse. `applyDescChanges` also renames figure ids and `kdInfo.orig`.
- **Suggestions:** any box matching `AC_SEL`. A NEW CODE INPUT MUST BE ADDED THERE. Tab / tap accepts; Enter keeps the box's own action unless ↓ was used.
- **Top bar:** tools live in `.mPanel` menus (File, Check, Curbs, Points, View, Export) with their old ids. Put a new tool in a menu, not on the bar.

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
- Curb template databases live both inline in `index.html` (`CURB_BOC`,
  `CURB_FL`, `CURB_KD`) and as text files in `data/`.

## Workflow

- Develop on branch `claude/ecstatic-mendel-4ngsu9`; owner also wants pushes
  reflected on `main`. Keep the two in sync.
- Verify inline script parses before pushing (e.g. extract `<script>` and
  `new Function(...)` it with node).
