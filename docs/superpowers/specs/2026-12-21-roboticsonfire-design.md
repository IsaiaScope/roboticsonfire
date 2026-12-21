# roboticsonfire — design

## Intent

Public monorepo (sibling of `allonfire`, `ragonfire`, `musiconfire`) used to
learn robotics from zero. The user just bought a 3D printer and owns no other
hardware. End goal: a robot arm that solves jigsaw puzzles in their place.
The repo holds study notes first, code and CAD as the learning reaches them.

## Goals

- One repo for notes, firmware, simulation, robot code, CAD, hardware lists.
- Learning curriculum built from the user's 15 screenshots of sources.
- Governance defaults of the other `*onfire` repos (`/iso-init-repo`,
  `/iso-ai-init`, `/setup-matt-pocock-skills`).

## Non-goals / anti-goals

- No ROS 2 / Gazebo now (macOS friction, not needed for SO-101 + LeRobot).
- No Turborepo / pnpm / frontend until 2+ JS apps or 2+ cacheable projects exist.
- Not a copy of `allonfire`'s TypeScript toolchain.
- Anti-goal: empty scaffolding for hardware not yet reached.

## Constraints

- Public repo, MIT license, name `roboticsonfire`.
- Machine is macOS; Python tooling must install without ROS.
- No hardware besides the printer: curriculum starts in simulators and
  includes a gradual shopping list.

## Approaches considered

| Approach | Trade-off | Verdict |
|---|---|---|
| Folders by domain + `mise` + `uv` + PlatformIO | simple, fits LeRobot/MuJoCo/Genesis, polyglot via mise | **picked** |
| `pixi` as single env manager | one lockfile, ROS/Gazebo ready, heavier to learn now | upgrade path |
| Plain folders + `just` | minimal, no shared environments | rejected |
| pnpm + Turborepo like allonfire | Python/C++ second-class | rejected for now, reserved |

Sources: ROS Discourse repo-structure thread, mecha-blocks, cvra/robot-software,
uv+mise monorepo guides, PlatformIO/Memfault, Pixi for Robotics.

## Decided layout

```
roboticsonfire/
├── README.md  LICENSE(MIT)  mise.toml  pyproject.toml(uv workspace)  .gitignore
├── docs/{adr,agents}/
├── notes/{00-roadmap.md,01-electronics,02-microcontrollers,03-simulation,04-robot-learning}/
├── firmware/            one PlatformIO project per folder
├── sim/                 uv member: MuJoCo / Genesis scenes
├── robots/so101-puzzle/ uv member: lerobot, configs, puzzle code
├── cad/{so101,custom,slicer}/
├── hardware/            BOM, schemas, wiring photos
└── reserved, created only when needed: apps/, packages/,
    pnpm-workspace.yaml, turbo.json
```

Created at setup: README, LICENSE, `mise.toml`, `pyproject.toml`, `docs/`,
`notes/` with empty roadmap. Everything else appears when reached.

## Curriculum (step 2, from the screenshots)

1. Electronics base: Ohmie, The Organic Chemistry Tutor (Ohm, Kirchhoff,
   dividers), engineer4free.com, engineeringwithpalden DC circuit course,
   circuit symbols reel.
2. Microcontrollers: Ben Eater, Paul McWhorter Arduino lessons (32 h),
   Wokwi, book *Hands-on ESP32 with Arduino IDE* (Asim Zulfiqar, Packt).
3. Simulation: MuJoCo, Genesis. Gazebo last.
4. Robot learning: LeRobot (teleoperate, record, train, deploy), SO-101 arm.

## Learning support (added after the user's mid-brainstorm note)

Pace is slow, no robot build now. Skills and docs come only from official
vendor docs or GitHub repos with >= 1,000 stars (checked with `gh api`
on 2026-12-21). Accepted: `Jeffallan/claude-skills` (12.7k, embedded-systems,
cpp-pro, debugging-wizard), `huggingface/skills` (11.5k, level 4). Optional
official: `wokwi/skills` (3 stars). Rejected under the bar: ezrover ESP32 skill,
wedsamuel1230 arduino-skills, travisjneuman embedded-iot.

## Left to the builder / later

- Exact folder for the repo on disk (decided by the user: APFS disk image, not the exFAT drive where allonfire lives).
- Language of notes (assumed English: public repo; user chats in Italian).
- Per-topic note template and weekly pacing.
- `/grill-me` stress test: user will run it after this plan.
