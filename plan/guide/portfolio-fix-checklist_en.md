# Portfolio Fix Checklist: xiation.github.io

Audit date: 2026-10-09
Source: direct audit of 10 pages of the live site (Home, About, Projects, Links, and 6 project pages) plus the decisions discussed with Abyan.

This file is written so another session can use it with no extra context. Read section 0 before changing anything.

---

## 0. Required context

**Owner:** Abyan Raditya Raka Pasha, final-year Electronics and Instrumentation student, Universitas Gadjah Mada (UGM).
**Site:** https://xiation.github.io/ (Astro v6.2.1, Astro Theme Pure). GitHub: https://github.com/Xiation. Correct LinkedIn: https://www.linkedin.com/in/abyanradit
**Purpose:** the site is used to apply for jobs (targets: Robotics Application SWE at Movel AI, Software Research Engineer at Formulatrix, AI Application Engineer at GDP Labs, remote SWE in AI implementation). The link goes into applications and LinkedIn.

**Locked claim:**
Backend engineer with real-time, hardware-adjacent systems depth. Computer vision is an enabling layer, not the main identity.

**The one action:** the visitor contacts Abyan directly. GitHub and LinkedIn are supporting proof, not the destination.

**Target site structure (only this):** Landing, Work, About, Contact. No other pages unless they can be justified against the claim and the action.

**Writing rules (apply to all public text):**
- Direct. No em dashes.
- No marketing phrasing or anything that sounds AI-generated ("proven ability", "enterprise-grade", "give the system the ability to see", and similar).
- No comparative claims about other people ("better than most backend devs").
- Accuracy over impressive: write less than the claim you cannot defend under a follow-up question.
- Do not write numbers, dates, or technical claims Abyan has not confirmed. Mark them as questions, do not guess.

**Publication permissions (confirmed by Abyan):**
- BIMA: safe to publish, even though the patent is not filed yet.
- Tail-Sitter GCS: source code stays private. Keep the page high level. Do not write technical or architecture details of features intended for the patent.
- AUV: the NDA is held by the supervising lecturer. The lecturer said a clean, separate repo for the portfolio is fine. Model weights and dataset will be excluded. Team, competition, and campus names may be mentioned. (Keep the confirmation in writing, see E3.)

**Source of truth for project content:** the project markdown files in the site repo (frontmatter: title, description, techStack, links, status, order). Note: the VISION-LIVESTITCH source file says "Modular monolith", but the deployed site says "Microservices". The site was probably not redeployed after the edit.

**Time capacity:** in October Abyan's priorities are the ASAH bootcamp and the thesis proposal. Portfolio fixes must not displace either. Do A, B, C first (small, high impact). D and E can be done in stages. AUV goes last.

---

## Site map: current vs target

| Target | Current state | Gap |
|---|---|---|
| Landing | Name, location, generic blurb, project list, skill list | No claim, no action button |
| Work | Projects page, 6 entries | Wrong order, uneven depth |
| About | Exists | Repeats Home, has template leftovers |
| Contact | Missing | Email is only a footer icon |
| Not needed | Links, Search, Skills list, GitHub followers widget | Do not serve the claim or the action |

---

## A. Credibility bugs (do first: small but visible)

- [ ] **A1. Broken LinkedIn link in the footer.** The footer on every page contains `https://linkedin.com/in/YOUR_USERNAME`.
  - Fix: replace with `https://www.linkedin.com/in/abyanradit` in the template config (one change).
  - Done when: the footer on every page points to the same profile as the "LinkedIn Profile" button on Home.

- [ ] **A2. "portofolio" typo.** Appears in the site name, tab title, and og:site_name ("Abyan Raditya's portofolio").
  - Fix: change to "portfolio" in config and everywhere else. Also search the repo README.
  - Done when: the tab title reads "Abyan Raditya's portfolio".

- [ ] **A3. Generic meta description.** Every page uses "Stay hungry, stay foolish" for description, og:description, and twitter:description. That text shows up when the link is shared.
  - Fix: replace with the claim sentence (see C1). Write one description sentence per project page.
  - Check the contents of `social-card.png` (not seen during the audit). Replace it if it is only the template default.
  - Done when: link previews for Home and the top three case studies show the name and the claim.

- [ ] **A4. Links page contains template leftovers.** "Common Links" and "Special Links" say "No links yet". "Apply Links" has a demo entry (`astro-pure.js.org`) under the heading "Contact info (click to copy)", but the content is not Abyan's contact info.
  - Fix: remove it from the navigation and delete the route, or turn it into the Contact page (see C2).
  - Done when: no template content remains on the site.

- [ ] **A5. "Visit Site" button with no destination** on the Tail-Sitter GCS and AUV pages. The markdown source uses `type: confidential`, `href: '#'`.
  - Fix: remove the button for entries without a link. (For AUV, replace it with the GitHub link once the clean repo exists, see E3.)
  - Done when: no button points to `#` or is empty.

- [ ] **A6. Boilerplate on About.** The "About Blog" section ("This site is built with Astro and the Astro Theme Pure") and the "GitHub 9 followers" widget come with the template and do not help the claim.
  - Fix: remove both, along with their table-of-contents entries.

---

## B. Factual mismatches (these can become trap questions in an interview)

- [ ] **B1. MEVN (MongoDB).** About says "Proficient in the MEVN (MongoDB, Express.js, Vue.js, Node.js)", but the Warehouse project uses PostgreSQL + Sequelize. The resume also says "MEVN-stack".
  - Ask Abyan: has MongoDB been used in any other project? If not, write "Vue, Node.js, Express, PostgreSQL" in About, and fix the resume too (outside the site).

- [ ] **B2. "Microservices" vs "Modular monolith".** The VISION-LIVESTITCH page (section 5, the title and the sentence "A prototype microservices architecture") and About ("Building microservices") use the word microservices. The source file says "Modular monolith". The components (`service.py`, `receiver_socket.py`, `sender_socket_sim.py`) are one codebase.
  - Fix: use "Modular monolith" on the LIVESTITCH page and remove the word microservices from About. Redeploy and check consistency. Adjust the resume if needed.

- [ ] **B3. Laravel in Skills (Backend category).** Abyan's own profile says he is not proficient yet.
  - Fix: remove it, or label it "learning".

- [ ] **B4. Adjectives with no evidence.** Replace with facts or numbers, or delete. Locations found:
  - Home and About: "high-performance", "Proven ability", "scalable", "Proficient", "robust", "efficient, user-friendly".
  - About: the "Software Lifecycle Management: Applying Agile methodologies" item is filler.
  - Warehouse: "Enterprise-Grade Security", "Advanced Analytics Dashboard", "real-time stock visualization", "comprehensive".
  - coloGAMA: "Advanced", "precise", "comprehensive", "seamless".
  - LIVESTITCH: "drastic reduction in computational load" (needs a number), "true real-time" (needs a measured latency), "highly suitable".
  - Done when: every claim has evidence on the page or has been removed.

- [ ] **B5. Do not add AWS and Docker to Skills yet.**
  - Docker is not visible in any case study. Add it only if a project really uses it (confirm with Abyan).
  - AWS: Abyan's own plan says the AWS re/Start badge is not shown until the AWS remediation exercise is done (scheduled for January). Follow that.
  - Related: the line "cloud/deployment experience (AWS, Docker, Nginx, CI/CD)" in the Claude Project proof statement needs to be toned down.

- [ ] **B6. Sync numbers and dates between resume and site.** For example the number of drones in Swarm UAV (resume: 3 streams from 3 drones), and date ranges (resume: Swarm UAV Feb to Jun 2026, AUV May 2025 to May 2026).
  - Extra note: the resume says AWS re/Start "Jul 2023 - Present", while Abyan's profile says Jul 2026 to Sep 2026 and his plan records the program as finished on 18 Sep. Fix it on the resume.

---

## C. Structure: the claim and the one action

- [ ] **C1. Hero on Home.** Currently only name, location, and a generic About blurb. Add the claim, one supporting line, and a Contact button.
  - Draft material (needs Abyan's approval before it is final):
    - Headline: "Backend engineer for real-time, hardware-adjacent systems."
    - Supporting line: "When a system needs to understand its environment, I build the vision pipeline that makes that possible (detection, segmentation, real-time stitching) and the backend that turns it into something the rest of the system can act on."
  - Done when: within 10 seconds a visitor knows what Abyan is and how to contact him.

- [ ] **C2. Contact.** Not in the navigation. Email is only a footer icon.
  - Fix: add Contact to the navigation, a button in the hero, and a button at the bottom of each case study.
  - Email shown as text: abyanraditya.rkpash@gmail.com. GitHub and LinkedIn shown as supporting proof ("verify the work"), not as alternative destinations.
  - Implementation options: turn the `/links` page into `/contact`, or make it a section at the bottom of Home with a nav anchor. Decision in section F.

- [ ] **C3. Project order.** Currently on Home and Projects: Web GIS, Warehouse, LIVESTITCH, coloGAMA (coloGAMA does not even appear on Home).
  - Target order: VISION-LIVESTITCH, Warehouse, coloGAMA, Web GIS, then in-progress (Swarm UAV base station, Tail-Sitter GCS, AUV vision).
  - Home shows the top three: LIVESTITCH, Warehouse, coloGAMA.
  - Implementation: the site displays the `order` field ascending. Suggested: LIVESTITCH 1, Warehouse 2, coloGAMA 3, Web GIS 4, Swarm UAV 5, Tail-Sitter 6, AUV 7. Verify how the theme sorts before changing.
  - Tradeoff already discussed: demoting Web GIS makes the claim more focused, but the only thing a visitor can click and use right away leaves the top position. Mitigation: keep the live link clear in its case study.
  - The order of Warehouse vs coloGAMA still needs confirmation (section F).

- [ ] **C4. Skills list on Home.** A floating list contradicts the decision that skills are proven inside case studies.
  - Fix: remove it, or cut it down to one line of core stack. Decision in section F.

- [ ] **C5. Rewrite About.** The opening paragraph is identical to the Home blurb, and its five bold points are a skill list in prose.
  - Wanted content: a short pivot story. Who he is, the background in real-time and hardware-constrained systems (drone swarms, underwater vehicles, embedded vision), the claim in plain words, the focus: fullstack with a backend focus + AI as an enabler in applications + computer vision as a perception enabler for systems. End with a Contact prompt.
  - No comparative claims ("hardware gave me systems thinking that most backend devs lack").
  - Draft material (tighten and get Abyan's approval): "I build backend systems and use computer vision where perception is part of the problem. My background is in real-time, hardware-constrained environments (drone swarms, underwater vehicles, embedded vision), where backend and AI are part of the physical system rather than separate from it."
  - Do not repeat details already in Work.

- [ ] **C6. Labels.**
  - Home: "Website List" becomes "Selected Work" (LIVESTITCH and coloGAMA are not websites).
  - Projects: the "To Do" heading becomes "Status".

- [ ] **C7. Language consistency.** The site is in English (`en_US`). The Web GIS page is written in Indonesian. Pick one, or add an English summary.

- [ ] **C8. Pages not reviewed** (Search, Terms, RSS). Decide whether to keep or remove them. Low priority.

---

## D. Case study depth

Addition for all case studies: write one **Role** line and one **Team size** line, especially for team projects (Warehouse, Web GIS, BIMA).

- [ ] **D1. VISION-LIVESTITCH** (strongest project, its technical decision content is already good)
  - [ ] Problem-first opening, 2 sentences, for a non-vision reader: what the problem is and why it matters.
  - [ ] Measured numbers: stitch time per frame, fps, input resolution, test machine specs, test conditions. Ask Abyan. The "±80 ms on CPU" figure on the resume is used only if it really comes from this pipeline.
  - [ ] Visuals: an image of the resulting mosaic, and a diagram of the flow sender -> receiver -> watcher -> stitcher.
  - [ ] One tradeoff sentence: what is given up by not using bundle adjustment and by using affine first.
  - [ ] Change "Microservices" to "Modular monolith" (B2). Replace "drastic reduction" with a number (B4).
  - [ ] Keep the existing technical decision content: affine with homography fallback, local feather blending, chained matrices, optional IMU-based geometry correction.

- [ ] **D2. Warehouse Management System** (largest gap against the claim: this is the "pure backend" proof, but the page is only a feature list and tech stack)
  - [ ] ERD with 7 tables (image) plus a short explanation of the main relations.
  - [ ] Module or route map (the resume says 30+ routes across suppliers, inventory, transactions). Verify the count in the repo before writing a number.
  - [ ] Auth decisions: why access + refresh tokens, how Google OAuth connects to JWT.
  - [ ] How the inbound and outbound audit trail is modeled and mapped to physical asset labels.
  - [ ] Dashboard screenshots.
  - [ ] The button labeled "GitHub" points to GitLab. Change the label.
  - [ ] Prove or remove "Enterprise-Grade", "Advanced", "real-time" (B4).
  - [ ] Clear role: team project (Team CIHUY). State the backend parts Abyan did, if it was built from scratch as the resume says.

- [ ] **D3. coloGAMA**
  - [ ] Page title starts with the name: "coloGAMA: Colorimetry software for edge color analysis".
  - [ ] Move the resume numbers onto the page: 91% color accuracy (explain how it was measured: reference and sample count, because it will be asked) and the 25-second automated report (replacing manual write-up).
  - [ ] Add the Nginx reverse proxy and systemd auto-start. Right now systemd is one line and Nginx is not mentioned. The point: the app is reachable as soon as the device powers on, with no manual script.
  - [ ] Hardware photo, UI screenshots, sample PDF report.
  - [ ] Remove "Advanced", "precise", "comprehensive", "seamless" (B4).

- [ ] **D4. Web GIS Desa Rejoagung**
  - [ ] Language consistency (C7).
  - [ ] Screenshots for the 5 map modules and the dashboard.
  - [ ] Evidence of scale and use: how many schools, hamlets, and assets are mapped, and who uses it. The resume mentions 14 schools, 4 hamlets, 44 village assets. Use them only if that is the data shown in this platform, do not mix in other KKN work.
  - [ ] Keep the live link (`https://www.petarejoagung.com`) clearly visible.
  - [ ] Clear role: joint project with the Geodesy and IT team. State what Abyan built.

---

## E. In-progress entries

Pattern for all in-progress entries: one honest status sentence, the role and stack that may be mentioned, no implementation detail. Delete the filler sentence "under construction, or its details are confidential".

- [ ] **E1. Swarm UAV base station** (new entry, currently not on the site). Status: still in progress (confirmed by Abyan).
  - Draft: "Base station software for a swarm UAV mapping system, developed under the BIMA research grant with DIKE UGM. Processes image streams from multiple drones in parallel and serves them through a FastAPI backend to a multi-display dashboard. In active development; source code is not public yet."
  - Do not claim "core functionality is built" for this entry.
  - The 56 ms figure: Abyan's strongest real-time evidence, but use it only if it was measured on the current build and Abyan can answer "measured under what conditions". Write it as a test result, not a final claim. If it comes from a version that has since changed, do not use it.
  - Match "multiple" vs "three" with the resume.

- [ ] **E2. Tail-Sitter GCS.** Status: core is built, being cleaned up and integrated with features from separate repos (confirm with Abyan).
  - Draft: "Custom Ground Control Station for a Tail-Sitter UAV platform. Core functionality is built; currently in a cleanup phase and integrating features developed in separate repositories. Source code is not public yet."
  - Write "core functionality is built" only if it is true. If not, use "in active development".
  - If one of those separate repos is VISION-LIVESTITCH, link it (the LIVESTITCH page says it is being prepared as a backend for the GCS). Confirm first.
  - The patent is not filed: stay high level. Do not write architecture or feature details that will be patented. For more detail, ask whoever handles the patent first.

- [ ] **E3. AUV vision.** The most expensive item with the smallest impact on the backend claim. Do it last.
  1. [ ] Keep the supervising lecturer's confirmation in writing (a chat screenshot, or send one short confirmation message if the answer was verbal). The scope that needs to be clear: a clean separate repo containing only the vision submodule, weights and dataset excluded, team/competition/campus names allowed, plus questions about simulation assets and the GIF footage (see point 4).
  2. [ ] Create a new repo with no old history (history can carry other members' commits, configuration, or IP).
  3. [ ] Include only the vision submodule. No model weights, no dataset, no credentials or internal paths. Make sure the repo can be cloned and understood on its own.
  4. [ ] README: what it does, Abyan's role (vision programmer), how to use your own model, team credit, SAUVC Top 30 of 120+ teams (match the resume exactly).
     - Visual: a 5 to 10 second GIF from the simulation environment, with detected objects shown with bounding boxes or segmentation. Target under 5 MB (record as video, convert with ffmpeg, about 640 px wide, 10 to 15 fps). For the site page, a short muted autoplay MP4 can be lighter.
     - Mandatory caption: "Recorded in simulation".
     - Do not show a laptop FPS counter in the GIF. It would read as Jetson performance.
     - Make sure the simulation world and robot model visible in the frames are not owned by the NDA project or licensed by a third party.
  5. [ ] The 20+ FPS on the Jetson Orin Nano is written separately from the visual, with its conditions (model, resolution, device, how it was measured), as Abyan's own measurement. Nobody else can reproduce it without the weights, so do not present it as a claim anyone can verify.
  6. [ ] License: choose deliberately. If Ultralytics YOLO is used, note AGPL-3.0.
  7. [ ] Optional: a smoke test script with generic public weights, so the code is shown to run.
  8. [ ] The status "currently under development" on the AUV page may no longer be accurate if the competition ended. Match it to reality.
  9. [ ] Fallback if it ends up not being allowed: a page with no code, covering the problem, the high-level approach, and results that may be mentioned (Top 30 of 120+ teams, 20+ FPS with its conditions).

---

## F. Open decisions (do not assume them in another session, ask Abyan)

1. Warehouse vs coloGAMA order: the pressure test suggested Warehouse in position 2 and coloGAMA in position 3. Not explicitly confirmed.
2. Web GIS demoted to position 4. Agreed?
3. Contact: a `/contact` page (converted from `/links`) or a section on Home?
4. Skills list on Home: removed entirely or cut to one line?
5. Has MongoDB been used in any project? (B1)
6. Latency number for VISION-LIVESTITCH and its test conditions (D1).
7. The 56 ms Swarm UAV figure: use it or not, and on which build it was measured (E1).
8. Docker: which project actually uses it? (B5)
9. Tail-Sitter GCS: is "core functionality is built" true? (E2)
10. Is VISION-LIVESTITCH one of the separate repos being integrated into the GCS? (E2)
11. What is the real current status of the AUV project (competition finished or continuing)? (E3)

---

## G. Final verification (definition of done)

- [ ] Click every link on every page (footer, navigation, project buttons).
- [ ] Check light and dark mode, and mobile width.
- [ ] Check link previews (og) for Home and the top three case studies.
- [ ] Search the whole site and repo for the following strings. All must return zero: `YOUR_USERNAME`, `portofolio`, `Stay hungry`, `astro-pure`, `Microservices`, `MongoDB` (unless it is true), `Laravel` (unless labeled learning), `Enterprise-Grade`, `under construction`.
- [ ] Search all public text for em dashes. Must be zero.
- [ ] Re-read every claim and ask: could Abyan answer a follow-up about it in an interview?
- [ ] Test with someone unfamiliar: within 30 seconds, can they say what Abyan is and how to contact him?

---

## H. Not yet audited

The Search, Terms, and RSS pages. Image content on all pages (the audit only read text, so images may exist but not have been read). The content of `social-card.png`. Mobile layout. Performance and accessibility.

---

## I. Revisit triggers

- Entries E1 (Swarm UAV base station) and E2 (Tail-Sitter GCS) are temporary placeholders. Update them when the projects are tidy: replace the status sentence, add what is now allowed to be public, and ask Abyan for numbers and screenshots.
- Scheduled reminders in the originating session: 2026-11-02 and 2026-12-07 at 09:00 WIB. Basis: Abyan's plan has BIMA wrapping up in November, with the write-up done before it closes and finalized in December at the latest.
- Tail-Sitter stays high level until the patent situation is clear.
- Once the clean AUV repo exists, replace the AUV entry with the repo link and the simulation visual (A5, E3).
- Related documents: `case-study-framework.md` (structure for project pages) and `portfolio-rebuild-context.md` (context for a from-scratch rebuild).
