# roboticsonfire Setup + Learning Base Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create the public `roboticsonfire` monorepo with governance, AI tooling and vetted learning support, then seed it with the study notes. No robot is built in this plan.

**Architecture:** Folders by domain (`notes/ firmware/ sim/ robots/ cad/ hardware/`), `mise` pins tools and runs tasks, `uv` workspace for Python, PlatformIO per firmware project. Only `notes/`, `docs/` and the root files exist at setup; every other folder is created when the learning reaches it.

**Tech Stack:** mise, uv, PlatformIO (later), GitHub (`gh`), the user's `iso-*` and `setup-matt-pocock-skills` skills.

**Spec:** `docs/superpowers/specs/2026-12-21-roboticsonfire-design.md`

## Global Constraints

- Repo name `roboticsonfire`, GitHub owner `IsaiaScope`, visibility **public**, license **MIT**.
- Repo path on disk: `/Volumes/Crucial-4T-APFS/roboticsonfire` on the APFS disk image (beside `alone-in-the-sky`), chosen by the user for +x bits and symlinks; if it is not mounted see the user's global CLAUDE.md "missing project disk" (`hdiutil attach /Volumes/Crucial-4T/repo/Crucial-4T-APFS.sparsebundle`).
- Learning first: **no robot, sim scene, firmware or CAD is built in this plan**. User owns only a 3D printer.
- Notes and docs in English (public repo).
- No ROS 2 / Gazebo, no Turborepo / pnpm / `apps/` yet.
- Skills and docs come only from reliable sources: official vendor docs, or GitHub repos with >= 1,000 stars. Exception: an official vendor repo below that bar is listed as *optional* and needs the user's yes.
- Never commit the 15 screenshots (phone UI, third-party handles). Transcribe into text.
- Commits via `/iso-commit`, pushes via `/iso-push`, never raw `git push`. No AI attribution in commits.

## Review Focus

- Public-repo leak: screenshots, attachment paths, tokens or the user's email in any committed file. Check: `git ls-files | grep -iE '\.(png|jpe?g|heic)$'` prints nothing; `grep -rEi '<email-local-part>|\.t3/userdata|/Users/' --exclude-dir=.git --exclude-dir=superpowers .` prints nothing.
- Scaffold commit reaching `main`/`prod` without the PR gate. Check: after Task 2 the scaffold is on `dev` and `prod`/`test`/`dev` are protected.
- `uv lock` rejecting the root workspace when `members` matches no folder yet. Check in Task 1; fallback inside the task.
- Python pin too new for LeRobot later. Pin `3.12`, re-check against LeRobot docs at level 4.
- Star counts and links going stale. `docs/references.md` carries an "as of 2026-12-21" date per table.
- A low-star third-party skill sneaking in. Task 4 lists accepted and rejected sources with counts.

---

### Task 1: Scaffold the repo locally

**Files:**
- Create (in `/Volumes/Crucial-4T-APFS/roboticsonfire/`): `README.md`, `LICENSE`, `.gitignore`, `mise.toml`, `pyproject.toml`, `docs/adr/.gitkeep`, `docs/superpowers/specs/2026-12-21-roboticsonfire-design.md`, `docs/superpowers/plans/2026-12-21-roboticsonfire-setup.md`

**Interfaces:**
- Produces: a git repo with one commit on `main`; `mise.toml` with `[tools] python = "3.12"`, `uv = "latest"`; root `pyproject.toml` that Task 6 and later tasks do not touch.

- [x] **Step 1:** `mkdir -p` the repo path, `git init -b main`, copy the spec and this plan from the scratch folder into `docs/superpowers/{specs,plans}/`.
- [x] **Step 2:** Write `LICENSE` as MIT with holder `Isaia Riva` and year 2026 (same holder line as `allonfire/package.json` author).
- [x] **Step 3:** Write `mise.toml`: `[tools]` python `"3.12"`, uv `"latest"`; one task `[tasks.check]` with `description = "Verify the toolchain"` and `run = "uv --version && python --version"`.
- [x] **Step 4:** Write root `pyproject.toml`: `[project] name = "roboticsonfire"`, `version = "0.0.0"`, `requires-python = ">=3.12"`, `dependencies = []`, plus `[tool.uv.workspace] members = []`. Per uv docs every directory matched by `members` needs its own `pyproject.toml`, so the list stays empty until `sim/` and `robots/so101-puzzle/` exist.
- [x] **Step 5:** Write `README.md`: what the repo is, the learning-first rule, the folder map from the spec (existing vs reserved), link to `notes/00-roadmap.md`. Write `.gitignore` for `.venv/`, `__pycache__/`, `.pio/`, `.DS_Store`, `*.log`.
- [x] **Step 6: Verify**

Run: `cd /Volumes/Crucial-4T-APFS/roboticsonfire && mise install && mise run check && uv lock`
Expected: versions printed, `uv lock` exits 0. If `uv lock` rejects `members = []`, delete the `[tool.uv.workspace]` table (add it when the first member appears) and rerun.

- [ ] **Step 7:** Stage and commit with `/iso-commit` (subject like `chore: scaffold roboticsonfire`).

### Task 2: Governance with `/iso-init-repo`

**Interfaces:**
- Consumes: Task 1 repo with its commit.
- Produces: GitHub repo `IsaiaScope/roboticsonfire`, public, branches `prod`, `test`, `dev` protected, branch-gate CI; `dev` is the default working base.

- [ ] **Step 1:** Run `/iso-init-repo` inside the repo; answer: public, MIT already present. Do not skip branch protection.
- [ ] **Step 2: Verify**

Run: `gh repo view IsaiaScope/roboticsonfire --json visibility,defaultBranchRef --jq '.visibility, .defaultBranchRef.name'`
Expected: `PUBLIC` then the dev branch name the skill documents.
Run: `git branch -r` — Expected: `origin/dev`, `origin/test`, `origin/prod`, and the Task 1 commit present on `origin/dev`.

### Task 3: AI defaults with `/iso-ai-init`

**Interfaces:**
- Consumes: Task 2 repo.
- Produces: caveman config, graphify wiring and shared agent layout as the skill defines.

- [ ] **Step 1:** Run `/iso-ai-init` in the repo; accept its defaults.
- [ ] **Step 2: Verify:** the skill's own final report lists every step done or skipped; `git status` shows only files the skill created. Commit them with `/iso-commit`, land with `/iso-push`.

### Task 4: Domain-doc setup with `/setup-matt-pocock-skills`

**Interfaces:**
- Consumes: Task 3 done.
- Produces: `docs/agents/domain.md` and the issue-tracker/label config. This is what makes `/iso-plan` pick `grill-with-docs` later instead of halting.

- [ ] **Step 1:** Run `/setup-matt-pocock-skills`. The user picks issue tracker and label vocabulary; do not choose for them.
- [ ] **Step 2: Verify**

Run: `test -f docs/agents/domain.md && echo setup-done`
Expected: `setup-done`.
- [ ] **Step 3:** Commit with `/iso-commit`, land with `/iso-push`.

### Task 5: Learning-support skills, only reliable sources

**Files:**
- Create: `docs/learning-skills.md` (accepted, rejected, optional, with star counts and date)

**Interfaces:**
- Produces: the installed skill set and the audit table that Task 6 links to.

Vetted 2026-12-21 via `gh api` (stars):

| Source | Stars | Why | Decision |
|---|---|---|---|
| `Jeffallan/claude-skills` (skills `embedded-systems`, `cpp-pro`, `debugging-wizard`) | 12,761 | firmware/C++ mistakes, debug method | **install** |
| `huggingface/skills` (`huggingface-trackio`, `huggingface-datasets`, `huggingface-vision-trainer`, `hf-cli`) | 11,543 | official HF; LeRobot training and datasets | **install at level 4**, not now |
| `anthropics/skills` | 210,394 | official, already covered by the user's setup | no action |
| `wokwi/skills` (official Wokwi, `wokwi-cli`) | 3 | official vendor but under the bar | **optional**, ask the user when level 2 starts |
| `ezrover/ESP32-AI-Agent-Skill` | 71 | under the bar | **rejected** |
| `wedsamuel1230/arduino-skills` | 37 | under the bar | **rejected** |
| `travisjneuman/.claude` (`embedded-iot`) | 119 | under the bar | **rejected** |

- [x] **Step 1:** Write `docs/learning-skills.md` with the table above, the as-of date, and the rule from Global Constraints.
- [ ] **Step 2:** Install the three Jeffallan skills using the install method in that repo's README (plugin marketplace or `npx skills add`; read the README first, do not guess the command). Scope: project-level so the repo documents what it expects.
- [ ] **Step 3: Verify:** the three skill names appear in the agent's skill list in a fresh session, and `docs/learning-skills.md` marks them installed.
- [ ] **Step 4:** Commit with `/iso-commit`, land with `/iso-push`.

### Task 6: Vetted reference library

**Files:**
- Create: `docs/references.md`

**Interfaces:**
- Produces: the single list of official docs and repos used by every later note.

Official docs and repos, stars as of 2026-12-21 (repos only; docs sites are vendor-official):

| Topic | Source | Stars |
|---|---|---|
| Python tooling | uv `docs.astral.sh/uv`, repo `astral-sh/uv` | 93,568 |
| Tool/task runner | mise `mise.jdx.dev`, repo `jdx/mise` | 37,257 |
| Arduino | `docs.arduino.cc`, `arduino/arduino-cli` | 5,122 |
| ESP32 | `docs.espressif.com` (arduino-esp32, ESP-IDF), `espressif/arduino-esp32` | 18,026 |
| Firmware build | PlatformIO `docs.platformio.org`, `platformio/platformio-core` | 9,715 |
| Simulation | MuJoCo `mujoco.readthedocs.io`, `google-deepmind/mujoco` | 19,135 |
| Simulation | Genesis, `Genesis-Embodied-AI/Genesis` | 30,498 |
| Robot learning | LeRobot `huggingface.co/docs/lerobot`, `huggingface/lerobot` | 29,612 |
| Robot arm | SO-ARM100/101 hardware, `TheRobotStudio/SO-ARM100` | 8,592 |
| CAD | OpenSCAD, `openscad/openscad` | 10,948 |
| Later | Gazebo `gazebosim.org`, `gazebosim/gz-sim` | 1,630 |
| Simulator (web) | Wokwi `docs.wokwi.com` | n/a (closed source site) |

- [x] **Step 1:** Write `docs/references.md` with the table, one line per source on what it is used for and at which roadmap level, and the as-of date.
- [x] **Step 2: Verify:** every URL answers: `grep -oE 'https?://[^ )>]+' docs/references.md | sort -u | xargs -n1 curl -sIo /dev/null -w '%{http_code} %{url}\n'` shows only 2xx or 3xx.
- [ ] **Step 3:** Commit with `/iso-commit`, land with `/iso-push`.

### Task 7: Study notes seed (not the full curriculum)

**Files:**
- Create: `notes/00-roadmap.md`, `notes/sources.md`, `notes/01-electronics/README.md`, `notes/02-microcontrollers/README.md`, `notes/03-simulation/README.md`, `notes/04-robot-learning/README.md`

**Interfaces:**
- Consumes: `docs/references.md` (Task 6).
- Produces: the level structure the follow-up curriculum session fills in.

- [x] **Step 1:** Write `notes/sources.md` transcribing the 15 screenshots as text: Ben Eater (YouTube, networking + breadboard computer), Ohmie (`ohmie.app`, "Duolingo for electronics"), The Organic Chemistry Tutor (circuits playlist: Ohm's law, Kirchhoff voltage/current, parallel resistors, voltage/current dividers), Paul McWhorter (Arduino Lessons 36 lessons, New Arduino Tutorials 68 lessons, ~32 h), Wokwi, book *Hands-on ESP32 with Arduino IDE* (Asim Zulfiqar, Packt), Gazebo, LeRobot, MuJoCo, Genesis, a circuit-symbols reel (resistor, capacitor, inductor, diode, LED, transistor, switch, battery, potentiometer, ground, VCC, IC), engineeringwithpalden "DC Circuit Course" and `engineer4free.com` (30+ lessons: Ohm, Kirchhoff, series/parallel). Table columns: source, level, kind (video/app/book/sim), link or channel name. Do not copy the screenshots or the social-media creators' handles.
- [x] **Step 2:** Write `notes/00-roadmap.md`: four levels (electronics base, microcontrollers, simulation, robot learning), each with an empty ☐ checklist, an "exit criterion" line left for the curriculum session, and the rule "slow pace, no robot build before level 4 is opened on purpose". Hardware shopping list stays empty: it is filled per level when hardware becomes necessary (user owns only the printer; levels 1 and 3 run on Ohmie, Wokwi and simulators).
- [x] **Step 3:** Each level README: scope in two lines, sources from `notes/sources.md` for that level, a note template section (`## Topic`, `### What I learned`, `### Exercises`, `### Mistakes made`).
- [x] **Step 4: Verify:** `git ls-files notes | wc -l` is 6; leak checks from Review Focus pass; every source in the screenshot inventory above appears in `notes/sources.md` (`grep -ciE 'ben eater|ohmie|organic chemistry|mcwhorter|wokwi|hands-on esp32|gazebo|lerobot|mujoco|genesis|palden|engineer4free'` is at least 11).
- [ ] **Step 5:** Commit with `/iso-commit`, land with `/iso-push`.

### Follow-up sessions (not tasks of this plan)

- `/grill-me` stress test of this plan: user will run it later (it cannot be model-invoked).
- Detailed curriculum design (order inside each level, pacing, exit criteria, per-level shopping list): the user wants to do this together as "step two" after the repo exists. Run `/iso-plan` again from the repo, where `grill-with-docs` is now available.
