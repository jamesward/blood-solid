This is a Blood workspace: `blood-solid`, packages for making 3D-printable solids and their files.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the MCP servers in `.mcp.json`. Read the relevant ones before working.

## MCP

`skills` and `blood-skill`, in `.mcp.json` (enabled in `.claude/settings.json`) and `.kiro/settings/mcp.json`. In Claude Code their tools may be deferred: load them with ToolSearch.

## Build and test

```bash
blood pkg fetch && blood check && blood lint && blood test
```

## Layout

- `solid/`: the modelling library. `boolean.blood` combines solids, `mesh.blood` makes triangles, `sketch.blood` has the 2D shapes, and `shapes.blood`, `text.blood` and `thread.blood` the rest.
- `flat/`: polygons in whole micrometres (`flat.Region`: union, offset, triangles). `solid`'s sketches are built on it.
- `stl/`, `threemf/`: the file formats. `stl.Triangle` is what other packages take.

## Rules

- Every package keeps `caps: []`: programs run them on untrusted input, and in WebAssembly.
- `blood-cad` and `bloodletter` depend on these packages, and every model written for `blood-cad` calls `solid`. Renaming or removing a public function breaks them.
- A solid's triangles share every edge with exactly one other. New shapes get a test for that, as in `solid/solid_tests.blood`.
- The outlines of a `flat.Region` never cross or lose their direction (inside on the left). New geometry gets a test against points or areas, as in `flat/region_tests.blood`.
- The README's example has its test in `solid/readme_tests.blood`.
- Keep `blood lint` free of findings.

## Exceptions

What stays ours though Blood has something close (compared with Blood 0.0.30's `std.sig` and `pkg.sig`):

- `stl.Point` stays rather than `math.Vec3`: `stl` and `threemf` sort and match edges by its `std.Ord`, and `stl.Gap` and `stl.Report` show it (`std.Show`); `math.Vec3` has neither.
- `flat.Pt` stays: `math` has no integer vectors, and `flat` works in whole micrometres (`i64`).
- `stl.closest` measures with its own triangle and segment distances and boxes: `math.closest_seg_seg` and `math.Aabb` are `f32`, and it measures in `f64`.
- `solid`'s rotations keep `turn`: it's exact at quarter turns, which `math`'s matrices and quaternions aren't.
- `solid.text` keeps its own stroke letters rather than `text.font`: `text.font` reads the filled outlines of a TrueType or CFF font file, and `solid.text` draws round-ended strokes that need no font file. Its marked letters come from `std.text.decompose`.
- `threemf` writes its XML itself rather than with `xml.Writer`: its markup is fixed and only the name is text from outside, which `xml.escape_attr` escapes and drops what XML can't hold; `xml.Writer` fails on such a name instead, and on a model past its `max_bytes`, so `model_xml` would have to fail.

## Hostile input

Files, outlines, text and numbers may come from anyone. Keep these when changing the code:

- `stl.decode` allocates only after the triangle count matches the file's length.
- What grows with the square of the input has a budget or a search: `HOLLOW_LOOKS` (`stl.parts`), `LOOKS` and `MEASURES` (`stl.closest`), and the sorted search in `threemf`'s `joined`. The `@timeout` tests hold them.
- `threemf` writes at most `NAME` characters of the name, and no triangle with a corner that isn't a number.
- `flat.resolve` and `Region.offset` hold coordinates and distances within `flat.FAR`; `ARC_STEPS` caps an arc. `flat.turn`, `twice_area`, `contains` and `triangles` hold points too, and `twice_area` wraps.
- `flat.resolve` finds crossings in a grid of cells no smaller than the average piece (`gridded`), and counts windings with a sweep (`windings`), so pieces side by side cost about n log n. Crossings themselves can't be avoided: every operation on regions has a budget of work. Those ending in `_within` take a `flat.Work` and fail with `flat.TooLarge`; the others get `flat.WORK` each and trap past it. Programs that take outlines from anyone use the `_within` ones. Memory is paid for as it's taken: each piece costs `PIECE` at each stage that keeps it (input, each pass of the grid, each split as it's found, each sweep), so a call that fails has taken at most a few bytes per step; a test holds that.
- An offset that needs more than `TRY` is done in two halves, since the first takes rags away.
- `triangles` bridges holes by a ray cast through cells and finds ears in cells.
- In `solid`, sizes that aren't above 0 make nothing and counts are clamped: nothing traps on a number. `solid.FACES` lowers counts and steps whose product would make more faces, and `solid.TEXT` caps text. `union_all` joins neighbours first, and solids whose boxes are apart aren't cut. A solid's partition (`boolean.blood`) is chains of planes, each with a tree of bounds, so a face is tested only against the planes it isn't surely behind; a convex solid is one chain. Booleans have a budget of work too: `union_within`, `subtract_within`, `intersect_within` and `union_all_within` take a `flat.Work` and fail with `flat.TooLarge`; the others (and `row`, `around`) get `flat.WORK` each and trap past it. Faces with a corner that isn't a number are left out.
- These limits don't bound the whole cost: a program that runs untrusted models still needs limits of its own on input size, time and memory. Booleans of many solids that overlap closely make many faces, and take much of their budget.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.
