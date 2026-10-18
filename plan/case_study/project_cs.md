# Project Case Studies — Abyan Raditya Raka Pasha

Final-year Electronics & Instrumentation student, Universitas Gadjah Mada.
abyanraditya.rkpash@gmail.com | linkedin.com/in/abyanradit | Bontang, Indonesia

---

## National Research — Autonomous UAV Tail-Sitter for Long-Endurance Mapping

*BIMA Research Grant (Kemdiktisaintek), with DIKE UGM & PT STECHOQ Robotika Indonesia — Jul 2025 – Dec 2025*
**Group project · Software Researcher & Developer — Computer Vision & Ground Control Station Systems**

**The Problem:** Palm plantations need long-endurance aerial mapping, but most sites have **no runway for fixed-wing aircraft**.

**The Approach:** The airframe itself solved the runway problem — vertical takeoff, horizontal cruise — so my job was making that airframe usable in the field:
- Built a **palm-health detection vision system** to run in real time on limited onboard hardware
- Designed a **low-latency telemetry link** between the UAV and a live ground control station, prioritizing zero data loss over raw speed

**The Result:** The vision system reached **70% accuracy**, and the telemetry link held **50ms latency with zero data loss**, letting operators watch live stitched maps during flight instead of waiting on post-mission logs.

*[Images: vision output screenshots, GCS dashboard]*

---

## National Research — Swarm UAV for Accelerated Multi-Drone Mapping

*BIMA Research Grant (Kemdiktisaintek), with DIKE UGM & PT STECHOQ Robotika Indonesia — Feb 2026 – Jun 2026*
**Group project · Software Developer Intern — Backend Architecture & Swarm Communication Systems**

**The Problem:** One drone could map a plantation reliably — but one drone meant one flight time. The real question was whether that same reliability would hold once **three drones worked at once**.

**The Approach:** Rather than design a new system from scratch, I chose to **extend the existing single-drone architecture**, treating the original guarantees as a constraint I wasn't allowed to break while scaling up:
- Re-architected the backend to **synchronize telemetry across 3 drones** on one shared ground-control system
- Kept the **zero-data-loss guarantee** non-negotiable even as throughput tripled

**The Result:** Synchronized 3 concurrent drones with **zero data loss**, holding **56ms mapping latency** and **20–40ms GCS transmission** — proof the single-drone system could scale without compromising its core guarantee.

*[Images: multi-display dashboard, swarm coordination diagram]*

---

## coloGAMA — Real-Time Colorimetric Chemical Analysis

*Departemen Kimia, Universitas Gadjah Mada — 2024–2026*
**Departmental collaboration · Software Programmer — sole developer of the entire software stack**

**The Problem:** Colorimetric identification worked, but every reading still ended with a lab technician **manually writing up results** — a slow step that added no analytical value.

**The Approach:** Building on **existing lab hardware**, I made the call to own the entire software stack myself rather than split it across a team, so nothing got lost in translation between layers:
- Built a **Python/OpenCV vision pipeline** for real-time color identification
- Closed the loop with a **FastAPI backend and React interface**, automating the reporting step end-to-end
- Configured **zero-config deployment**, so the system was usable the moment the device powered on

**The Result:** Reached **91% color-identification accuracy** and cut result turnaround from a manual write-up to **25 seconds**.

*[Images: device photo, report interface screenshot]*

---

## Web GIS Desa Rejoagung

*KKN-PPM UGM, Banyuwangi — 2026*
**Group project (KKN-PPM) · GIS Developer**

**The Problem:** Rejoagung village had **no centralized record** of its own infrastructure — accessibility, land potential, and assets existed only informally, making planning guesswork rather than data-driven.

**The Approach:** Before writing any code, I worked with the program's **Social Sciences cluster** to define what data actually mattered to village officials, then built the platform around that instead of whatever was technically easiest to map:
- Built a **web-based GIS platform** consolidating infrastructure and asset data
- Structured the data model around **planning use cases**, not just raw geographic coordinates

**The Result:** Mapped **14 schools' accessibility**, land potential across **4 hamlets**, and **44 village assets** in total — giving officials a structured reference for planning decisions.

*[Images: GIS interface screenshots, map visualizations]*

---

## Autonomous Underwater Vehicle — Narwhal (SAUVC)

*SAUVC International Team, Elins Research Club, UGM — May 2025 – May 2026*
**Group project (international competition) · Head Programmer, leading a 3-person software team**

**The Problem:** A teammate proposed competing internationally and appointed me technical lead. We started with **zero funding, zero underwater-robotics experience**, and no GPS or reliable visibility to rely on — up against **120+ university teams** who'd built toward this for years.

**The Approach:** With no prior experience to build from, the priority was choosing tools the team could actually get working reliably under pressure, not the most sophisticated option on paper:
- Designed the **computer-vision system** myself
- Proposed the **navigation approach** the team then built out together
- Wired a **Pixhawk 4 to a Jetson Orin Nano over ArduSub**, and pushed a **YOLO-based vision model** onto hardware never built for it

**The Result:** Held **20+ FPS** underwater object detection on constrained hardware, and competed **fully autonomously** at SAUVC, held that year in **Sanya, China** (in partnership with Harbin Institute of Technology) — an international stage among **120+ teams**.

*[Images: Narwhal before/after photos, team with Indonesia/UGM flags]*

---

## Origin — Humanoid Robot Soccer Team (GMRT)

*Universitas Gadjah Mada — Aug 2024 – Sep 2025*

This is where the journey started: as a **member** of GMRT's vision division during a national competition run, before stepping up afterward to lead it as **Head Division, Vision Programmer**. Built and later directed the computer vision system for ball, object, and field detection powering the team's humanoid soccer robot — work that contributed to a **Juara Harapan Regional** finish at Kontes Robot Indonesia (KRI) 2024.

*[Images: GMRT team/competition photos]*