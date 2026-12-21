# roboticsonfire

A public monorepo for learning robotics from zero, at a slow pace. The long-term
goal is a robot arm that solves jigsaw puzzles. Nothing is built before it is
understood: notes come first, firmware, simulation, robot code and CAD appear
as the learning reaches them.

## Learning first

- No robot build until level 4 of the roadmap is opened on purpose.
- Every topic gets a note: what I learned, exercises, mistakes made.
- Sources are official documentation or well-established projects, listed in
  `docs/references.md`.

Start here: [`notes/00-roadmap.md`](notes/00-roadmap.md).

## Layout

Folders that exist today:

| Folder | Purpose |
|---|---|
| `notes/` | Study notes, one folder per level (electronics, microcontrollers, simulation, robot learning) |
| `docs/` | Decisions (`adr/`), vetted references, plans and specs |

Folders created only when the learning reaches them:

| Folder | Purpose |
|---|---|
| `firmware/` | One PlatformIO project per folder (Arduino, ESP32) |
| `sim/` | MuJoCo and Genesis scenes (uv workspace member) |
| `robots/` | One folder per robot, first `so101-puzzle/` (uv workspace member) |
| `cad/` | 3D-printable parts and slicer profiles |
| `hardware/` | Bill of materials, schematics, wiring photos |
| `apps/`, `packages/` | Web dashboard and shared JS, only if a front end is ever needed |

## Tooling

[`mise`](https://mise.jdx.dev) pins Python 3.12 and `uv` and runs tasks:

```bash
mise install
mise run check
```

## License

MIT, see [`LICENSE`](LICENSE).
