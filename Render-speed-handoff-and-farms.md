# Render speed, handoff and farms

*New in 1.4.*

Three tools for renders that leave this machine or take too long on it:

| You ask | The tool |
|---|---|
| *"Why does this render slowly? Speed it up only where the picture stays identical."* | `ae_render_profile` |
| *"Package this project for the client and prove it renders the same."* | `ae_handoff_package` |
| *"Split the render across 3 processes and prove every frame is there."* | `ae_farm` |

For the render queue and background renders, see [Rendering](Rendering).

## Render profile

After Effects' own profiler shows one frame. `ae_render_profile` shows where a comp's render time goes over the whole
timeline, and keeps a speed-up only when the picture is proven unchanged.

**`measure`**

- Times sampled frames: by default 24 across the work area, with the image cache purged before each render, and the
  median of 3 renders counted. They are shown as a text heat map with the slowest ranges.
- At the slowest frames, it switches each layer and effect off in turn and times the difference (cost in ms and %).
- Findings come with their evidence: invisible layers that still cost time, 32 bpc where 16 bpc is proven to give the
  same picture, expressions recomputed under motion blur, oversized precomps, hidden costs.
- Each finding is marked **can apply** (`optimize` can apply and prove it), **advice** (you decide) or **unknown** (for
  example Multi-Frame Rendering support, which scripting can't read).
- `timeBudgetSeconds` (default 300) stops new measurements; the report says what was measured.

**The project is left as it was.** Every switch is put back and read back, and the result says "Project unchanged".
The switches still show as steps in **Edit › Undo** history that cancel each other, and After Effects may mark the
project as having unsaved changes. In Read-only mode only the frame times are measured.

**`optimize`** applies the findings you choose, one at a time, after a [checkpoint](Checkpoints). Each is proven with
[`ae_prove_identical`](Proven-edits) at the default tolerance; one that isn't identical is put back automatically.
The result reports the time saved on the measured frames.

Profiles are kept in `~/.surehand/ae/profiles` for 7 days (30 at most).

## Handoff package

`ae_handoff_package` collects a project into a folder you choose, with the layout of **File › Dependencies › Collect
Files**: the project, and the footage it uses in `(Footage)/<Project panel folders>/`, each image sequence in a folder
of its own, proxies included. The project in the package is a copy relinked to the collected files. `collect: "all"`
copies unused footage too; `reduce: true` leaves unused items out of the copy.

Next to the project it writes `handoff.json` (for tools) and `HANDOFF.txt` (for people):

- the fonts and the layers using each one;
- every effect by match name, with its display name, category and the version After Effects reports, where it does;
- the After Effects version, bit depth, colour settings (working space, OCIO config and colour spaces, linearize,
  blending) and expressions engine;
- each footage item's specs and where it went;
- what is missing (footage, placeholders, fonts, plug-ins), and the total size.

The first line says **Opens clean** and what the recipient needs (fonts, third-party plug-ins with their versions, an
OCIO config), or what doesn't open clean: missing items, footage still pointing outside the package, unused footage
that would show as missing, expression errors.

**`verify: true`** proves the package renders the same as your project. aerender renders sample frames (default 5 per
comp across the work area) from a copy of your project and from the package's copy, each in a process of its own,
and the frames are compared pixel by pixel. The verdict is **IDENTICAL**, **DIFFERS** (frames, area and a difference
image) or **NOT VERIFIED** with the reason. It takes minutes: aerender starts its own After Effects twice.

**Your project.** It is never edited, but scripts can't save a copy of a project without opening it: the package is
made with Save As, and your project is opened again from disk at the end. So the project must be saved (a project
with unsaved changes is refused), its undo history starts fresh, and the result confirms the file on disk is unchanged
(size, date and SHA-256). Files already in the folder are never replaced without `overwrite: true`.

## Render farm

A render that works here can fail on a farm node or a colleague's machine: a plug-in or font that isn't installed
there, footage on a path only this machine sees, another After Effects version, an OCIO config that isn't there.
`ae_farm` measures what a render needs instead of guessing, and splits long renders into chunks whose result is proven
complete. Your own render queue items and output modules are the source of truth. It never runs anything on another
machine: other machines get a manifest to check against and scripts to run there.

| Action | What it does |
|---|---|
| `manifest` | Exactly what a node needs for the queued items: After Effects version and build, bit depth, colour settings, expressions engine, every effect (third-party ones marked), the fonts the render reaches, and every file it pulls in (image sequence ranges and gaps, proxies), each marked local to this machine or on a share. Output folders: exist and writable? `save: true` writes `<project>.farm-manifest.json` and `.txt` next to the project. |
| `check` | A machine against a manifest: After Effects and aerender, the project, every footage frame, proxies, OCIO config, output folders, fonts, third-party plug-ins and the expressions engine. |
| `plan` | One render queue item split into frame ranges for several `processes` here or named `machines`, with an aerender command per chunk and a `.command` (macOS) or `.bat` (Windows) script per machine, written with `farm-plan.json` next to the project. |
| `run_local` | The chunks as parallel aerender processes on this machine, as background-render jobs with logs, progress and cancel. |
| `status` | Each chunk's progress and time per frame. Only reports: it never starts or retries a render. |
| `verify` | Proof of the result, wherever the chunks ran. |

**Checking a node without After Effects open:**

```bash
surehand-ae farm check <manifest.json> [--map /Volumes/Jobs=J:\Jobs] [--ae <install folder>] [--json]
```

Exit code 0 means ready, 1 something is missing or different, 3 not everything could be checked.

**Plans.** `-s` / `-e` are the frame numbers After Effects shows, counted from the comp's start frame (90000–90099 for
a 4-second comp at 25 fps that starts at 01:00:00:00). Image sequences: every chunk writes into the same sequence; a
plan is refused when the output module numbers files from "Starting #" (every chunk would overwrite the same files).
Movies: each chunk writes its own file, plus the ffmpeg step that joins them; the plan says when joining isn't
lossless (H.264, AAC audio…) and recommends an image sequence instead. Refused: several output modules on one item,
render settings with their own frame rate, audio-only output.

**Local runs.** At most as many chunks at once as the cores and memory allow. On Windows each starts once the one
before has rendered its first frame (two aerender processes started at the same moment collide there); a chunk whose
aerender ends before its first frame is started again once. Renders keep going when the AI app reloads the server:
`status` finds the run again from its files. A run whose chunks were still waiting when the server stopped is
reported as interrupted, with the commands of what is left; `run_local` with its `run` resumes it, within 6 hours of
its start and while the project is unchanged since its plan.

**Verify.** Sequences: every frame present once, no extras, no empty or cut-off files, with the exact missing frames
and the `-s` / `-e` ranges to render again. Frames that are all the same flat picture fail. With After Effects open on
the project, 2 sampled frames are compared with its own render of them (small anti-aliasing differences at text edges
are a note, not a failure). Movies: each part's frame count and duration, then the joined file against the comp and
output module; `join: true` joins the parts when that is lossless. The verdict is **PASS**, **FAIL (n)** or
**INCOMPLETE** with what couldn't be checked.

## Honest limits

- Profiles and proofs sample frames: frames between the samples are estimates, and layer and effect costs overlap
  (mattes, adjustment layers, expressions), so they don't add up.
- The handoff proof checks this machine only: fonts and plug-ins on the recipient's machine aren't checked, and
  neither are audio or the times between samples.
- aerender (installed with After Effects) is needed for the handoff proof and local farm runs; ffmpeg for movie chunks.
- Plug-in versions are the ones After Effects reports, which isn't always the version in a plug-in's About box.
