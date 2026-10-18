# Case Study Framework: Presenting the Work

Owner: Abyan Raditya Raka Pasha
Last updated: 2026-10-09

## Purpose

One repeatable structure for every project in the Work section, so each page does the same job: support the claim ("backend engineer with real-time, hardware-adjacent systems depth, vision as an enabling layer") for a technical reader in under a minute, and reward a deeper read.

The structure follows four blocks: the case study (context), the technical part, the output and results, and the tech stack.

## Principles

1. **Lead with the outcome, not the tech list.** A reader should know what the project did and what came out of it before they see a single library name.
2. **Decisions over features.** A feature list says what exists. A decision says what you chose, what you rejected, and what it cost.
3. **Every claim has evidence on the page.** A number with its conditions, a diagram, a screenshot, or a repo link. If there is no evidence, cut the claim.
4. **Say what is yours.** Role and scope on every page, especially for team projects.
5. **Plain words.** No marketing adjectives. No comparative claims about other people.
6. **Layered reading.** 30 seconds (header, summary, key result), 3 minutes (the full page), deep dive (repo, diagrams).
7. **Honest status.** Say what is done, what is in progress, and what is not public and why.

## Page structure (in this order)

### 0. Header (the 30-second layer)

- Title
- One-sentence summary: what it does and for whom, with a result if you have one
- Role / Team size / Timeline / Status (Done, In active development, In cleanup and integration)
- Links: repo, live demo, writeup
- Key result line: one number with its condition (for example "X ms per frame on [device], [resolution]")

### 1. Case study (context)

- **Problem:** what was broken or manual, who it affected, why it mattered. 2 to 4 sentences, no jargon a non-specialist cannot follow.
- **Constraints:** the real limits (latency budget, CPU only, no network, hardware, deadline, team size).
- **My role and scope:** what you owned, and what others did.
- **Approach in brief:** 2 to 3 sentences describing the shape of the solution.

### 2. Technical

- **Architecture:** one diagram plus 3 to 5 sentences. Name the components and the data flow.
- **Key decisions (2 to 4):** for each one write: Decision, Alternatives considered, Why, Tradeoff accepted. A table or short blocks both work.
- **Hardest problem:** what it was, what you tried, what worked.
- **Failure handling:** what happens when things go wrong (fallback, retries, bad input). This is the strongest backend signal.
- **What I would change:** 1 to 3 honest sentences.

For patent or NDA projects, stay at the decision level and do not describe protected internals.

### 3. Output and results

- **Results table:**

| Metric | Value | How it was measured (device, input, sample size) | Comparison (optional) |
|---|---|---|---|

- **Visuals:** screenshot, GIF (5 to 10 seconds, labeled if it comes from a simulation), hardware photo, sample output (for example a generated PDF).
- **Demo or reproduction:** a live link, or the steps to run it.
- **Impact:** who uses it, and at what scale. Use counts only if they come from this project's own data.
- **Limits:** what it does not do, and what was not measured.

### 4. Tech stack

Group by role, and say what each item is used for. Do not write a bare list.

- Format: "FastAPI: serves the stitching jobs and telemetry endpoints"
- Groups to use as needed: Language and runtime, Backend, Data, Vision and ML, Hardware and edge, Infra and deploy, Testing and tooling
- Cap at about 8 to 12 items. List only what you actually used.

### 5. Links and credits

Repo, demo, collaborators or team, organization or grant (for example BIMA, DIKE UGM), license.

## Length and layout targets

- Header, summary, and key result visible without scrolling.
- Page body about 600 to 1000 words.
- At least one diagram or visual in or right after the technical section.
- One or two numbers visible on the first screen.

## Variants by project type

- **Backend-heavy (Warehouse):** emphasize the data model (ERD), API surface (modules and routes), auth flow, and audit trail. Results: number of tables, endpoints, tests if they exist, plus screenshots.
- **Real-time or vision pipeline (VISION-LIVESTITCH):** emphasize the latency budget, a pipeline diagram, the fallback logic, and measured per-frame time with its conditions.
- **Hardware plus software (coloGAMA):** hardware photo, system diagram, ops decisions (systemd, Nginx), and how accuracy was measured.
- **No-backend, community use (Web GIS):** the problem and the users, the client-side tradeoff (zero backend), the data flow, and the live demo.
- **In progress or confidential:** use the short format below.

## Short format: in progress or confidential

Keep it to a few lines:

- Status sentence (what exists now, honestly)
- Role
- Stack that may be mentioned
- One clause on why it is not public (NDA, patent, cleanup)
- What will be added when it is ready
- No implementation detail

Template sentence:

> [What it is]. [Current state: core is built and being cleaned up / in active development]. Source code is not public yet.

Rules: do not claim "built" for something that is only in development. Do not use "under construction, or confidential" (it reads as undecided). For patent items, stay high level.

## Quality gate (check before publishing any case study)

- [ ] A stranger can say what it does after reading only the summary.
- [ ] Role and team size are stated.
- [ ] At least one number with its conditions, or an explicit "not measured yet".
- [ ] At least one diagram or visual.
- [ ] At least one decision with its tradeoff.
- [ ] Every adjective is removed or backed by evidence.
- [ ] No claim is bigger than the evidence.
- [ ] All links work.
- [ ] Confidential or patent material has been cleared.
- [ ] The tech stack explains what each item was used for.
- [ ] No em dashes, no comparative claims.

## Copy-paste template (markdown with frontmatter)

```md
---
title: "<Project name>: <short descriptor>"
summary: "<One sentence: what it does, for whom, key result>"
role: "<Your role>"
team: "<Team size or solo>"
timeline: "<Start to end or ongoing>"
status: "<done | in-development | cleanup>"
order: <number>
links:
  - type: github
    href: "<repo url>"
  - type: demo
    href: "<live url>"
stack:
  - name: "<Tool>"
    use: "<what it is used for>"
---

## Problem
<2 to 4 sentences>

## Constraints
<bullets>

## My role and scope
<what you owned, what others did>

## Approach
<2 to 3 sentences>

## Architecture
<diagram + 3 to 5 sentences>

## Key decisions
| Decision | Alternatives | Why | Tradeoff |
|---|---|---|---|

## Hardest problem
<what, tried, worked>

## Failure handling
<fallbacks, retries, bad input>

## What I would change
<1 to 3 sentences>

## Results
| Metric | Value | How measured | Comparison |
|---|---|---|---|

<visuals, demo link, impact, limits>

## Credits
<team, organization, license>
```

## Worked skeleton: VISION-LIVESTITCH

Built only from what the live page already states. Everything marked TODO needs input from Abyan. Do not fill TODOs with guesses.

**Header**
- Title: VISION-LIVESTITCH: real-time aerial image stitching
- Summary: Real-time aerial image stitching for live drone-to-ground-station orthomosaic transmission. [TODO: add the key result with its condition]
- Role: [TODO] / Team: [TODO] / Timeline: [TODO] / Status: [TODO]
- Links: repo (github.com/BIMA-TAIL-SITTER/VISION-LIVESTITCH)

**Problem** [TODO, 2 sentences from Abyan. Draft to confirm: a drone mapping an area needs stitched imagery to reach the ground station fast enough to be useful while it is still flying.]

**Constraints** [TODO: latency target, compute available on the edge and ground side, link type]

**Approach in brief**: Frame-to-frame stitching with SIFT features, a fast affine transform by default with a homography fallback, and blending computed only over the overlapping regions, fed by a socket link from the edge node.

**Architecture**: a backend API and watcher that stitches newly arrived images in background tasks (FastAPI), a socket receiver that accepts image packets from the airborne device, and a simulated socket sender for testing. It is a modular monolith. [TODO: diagram sender -> receiver -> watcher -> stitcher]

**Key decisions** (from the page, tradeoffs to confirm)

| Decision | Alternative | Why | Tradeoff |
|---|---|---|---|
| Affine transform first, homography fallback when affine fails | Always homography, or global optimization | Fast and stable computation for constant camera angle changes | [TODO: what accuracy is given up] |
| Chain transformation matrices chronologically | Bundle adjustment | Avoids heavy global optimization | [TODO: drift over long runs?] |
| Feather blending only over overlapping regions | Global blending arrays | Lower compute load | [TODO: number] |
| Use IMU data to correct pitch, roll, and yaw when present; fall back to visual computation when absent | Require IMU | Works with or without telemetry | [TODO] |

**Failure handling**: affine failure triggers the homography fallback; missing IMU data triggers the visual-only path. [TODO: other cases, such as dropped frames or bad matches]

**Results** [TODO, all of it. No number goes in without its conditions.]

| Metric | Value | How measured | Comparison |
|---|---|---|---|
| Stitch time per frame | [TODO] | [device, resolution] | [TODO] |
| Throughput (fps) | [TODO] | [device, resolution] | [TODO] |
| End-to-end latency, edge to GCS | [TODO] | [link, setup] | [TODO] |

Visuals: [TODO: output mosaic image, short GIF]

**Tech stack**
- Python: core language for the pipeline and service
- FastAPI: backend API and background stitching tasks
- OpenCV with SIFT: feature detection and matching between frames
- Sockets: transport of image packets from the edge device to the ground station

**What I would change** [TODO, honest, 1 to 3 sentences]

**Credits**: BIMA research grant with DIKE UGM. [TODO: collaborators]
