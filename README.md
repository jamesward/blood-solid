# blood-solid

Solid modelling for 3D printing in [Blood](https://github.com/anomalyco/blood): write a shape as
code, and get an STL or 3MF file.

| Package | |
| --- | --- |
| `solid` | Blocks, cylinders, threads, gears, text and more; union, subtract, intersect; sketches to extrude, revolve and twist |
| `flat` | Polygons in whole micrometres: union, offset, triangles |
| `stl` | Reading, writing and checking STL files, and finding loose parts and gaps |
| `threemf` | Writing 3MF files, with each loose part as an object of its own |

None of them needs access to anything (`caps: []`), so they run in WebAssembly too.

## Use it

Add the packages you use to `deps` in `package.blood`, then run `blood pkg lock`. What they're
built on comes along.

```blood
Dep { name: "solid", source: .Git { url: "https://github.com/jamesward/blood-solid", branch: "main", path: "solid" }, caps: [] }
```

```blood
/// A cube with a hole through it, as an STL file.
pub fn readme.part() -> std.bytes.Bytes {
    let part = solid.block(20.0, 20.0, 10.0).subtract(solid.cylinder(4.0, 30.0).translate(0.0, 0.0, -10.0))
    let point: fn(math.DVec3) -> stl.Point = { p => stl.Point { x: p.x.to_f32(), y: p.y.to_f32(), z: p.z.to_f32() } }
    stl.encode([stl.Triangle { a: point(t[0]), b: point(t[1]), c: point(t[2]) } for t in part.triangles()])
}
```

Lengths are millimetres and angles are degrees. Z is up, and shapes stand on z = 0. Points are
`math.DVec3`, from Blood's own `math` package: to name the type, add
`Dep { name: "math", source: .Blood, caps: [] }` too.
`blood map 'solid.*' --docs` lists every function. Sizes that make no shape give an empty one,
and counts out of range are clamped, so a model never traps on a number.

Operations on `flat` regions each do a bounded amount of work, `flat.WORK`, and trap past it.
A program that takes shapes from anyone can use the ones that end in `_within`, such as
`flat.resolve_within` and `Region.offset_within`: they take a `flat.Work` that a whole job
shares, and fail with `flat.TooLarge` when it runs out. Booleans of solids are bounded the same
way: `union`, `subtract`, `intersect` and `solid.union_all` have `_within` versions.

To turn a part into G-code, see [bloodletter](https://github.com/jamesward/bloodletter).

## Develop

```bash
blood pkg fetch && blood check && blood lint && blood test
```

Apache 2.0, see [LICENSE](LICENSE).
