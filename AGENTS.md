# AGENTS.md

## What this repo is

Atelier is the estate's media MCP: a standalone Rust MCP server that
generates image, video, and music. It drives ComfyUI through a backend
trait, so the engine stays swappable and no tool surface changes when
it is.

Three lanes, one per model in the estate roster:

- **Iris** — image (Illustrious XL; txt2img and img2img)
- **Vera** — video (LTX-Video)
- **Aria** — music (ACE-Step)

## Lane profiles

One server, two profiles, selected by the running instance's
configuration. A caller cannot switch profiles per request.

- `qompass` — SFW work; Qompass output roots and logs; the
  fleet-facing profile.
- `ntranch` — adult work; NTRanch output roots and logs.

The profiles' input, output, and log destinations are disjoint and
non-nested; configuration canonicalizes paths and fails closed on
overlap. Every result, provenance manifest, and log line carries its
profile stamp.

## Lifecycle and GPU policy

Atelier owns the engine lifecycle. Jobs are serialized; ComfyUI
starts on demand, pinned to the RTX A6000, loopback only; a free-VRAM
admission check runs before each job; atelier stops only the engine
it started, after the job. It never stops, restarts, or reconfigures
rose, which shares the GPU.

## Stage state (from README.md)

- **S1 (image lane)** — brief written; S1 ships four tools
  (`atelier_status`, `atelier_models`, `atelier_txt2img`,
  `atelier_img2img`) and admits Iris only.
- **S2 (video)** and **S3 (music)** — planned; Vera and Aria are not
  reported as available until their stages land.
- Acceptance for S1 is operational (see README.md); aesthetic
  acceptance stays with the reviewer, not the worker.

## Layout and documents

- `README.md` — the description above and the S1 acceptance terms.
- `BRIEF-S1.md`, `PROGRAM.md`, `STUDY.md`, `COMPLIANCE.md` — stage
  brief, programme, study, and compliance documents.
- `flake.nix` — fleet-pinned reproducible dev environment; its
  devShell provides `git` and is exposed as a flake check. No other
  build, test, or run entry point is shown in the evidence.
- Licence in `LICENSE` (see that file for its terms).

## Conventions

- Do not report Vera or Aria as available until S2 / S3 land.
- Keep the two profiles' destinations disjoint; configuration fails
  closed on overlap — do not weaken that.
- No `.agents/memory/` or skills directory is shown in this repo's
  root listing; check before assuming one exists.
