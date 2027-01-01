## Task: Research factories / manufacturing (auto assembly, electronics, cobots, humanoids); note 2 paying deployments, what machines do all day, and 1 catch/limit each.

---

### 1. Raymath — Universal Robots (`UR10e`) Cobots *(Metal Fabrication / High-Mix Manufacturing)*

- **Source:** [Case Study: Cobots boost production 200% on welding and 600% on machine tending](https://ifr.org/case-studies/cobots-boost-production-200-on-welding-and-600-on-machine-tending) *(IFR — International Federation of Robotics)*
- **Evidence Tier:** **T1** (named paying buyer, repeat cells, real shop-floor deployment) + **T3** (headline "200% / 600%" productivity percentages come from a vendor/industry-body showcase without full baseline cost breakdown)
- **Who is using it (Customer/Site):** Raymath, Ohio-based metal fabricator
- **What does the machine actually do all day?:** TIG/MIG welding and CNC machine tending applications
- **Who actually paid (repeat rollout or a one-plant pilot)?:** Raymath (repeat rollouts in short orders)
- **What's the unglamorous catch?:** Still relies heavily on **rigid custom fixtures, part trays, and cell integration partners** (e.g., THG Automation for welding, EasyRobotics `ProFeeder` carts for Hurco CNCs) — not plug-and-play AI. Payload/reach is bounded (`UR10e`: 12.5 kg payload, 1,300 mm reach), and headline productivity gains assume operators keep parts fixtured/staged and accept cobot safety-force/speed limits.
- **Where does software / fleet orchestration show up?:** **Single-cell software, not mixed-fleet orchestration.** Programming runs on Universal Robots' `PolyScope` interface plus partner plug-ins (`URCaps` like THG's welding plugin and EasyRobotics' `EASY+` software) — operators program new parts in hours (e.g., 20 weld points in ~4 hrs), with no third-party multi-vendor fleet manager involved.

**Key Facts:**
- Raymath is an Ohio-based metal fabricator using Universal Robots (`UR10e`) cobots for high-mix, low-volume production *(finished cut-off note; added context below)*.
- Reported **200% higher welding output** (2–6× faster than manual TIG/MIG) and **600% higher CNC machine-tending output** (enabling unattended / "lights-out" runs).
- Achieved **payback (ROI) in under 12 months**, illustrating why narrow cobot cells are real, repeat-purchase factory automation today.
- **Quick comparison — Centerline Brackets (UR welding case study, `T3` vendor marketing):** Heavy-duty bracket fabricator reporting `<3 month` payback and 1M+ welds, though integration/fixturing and prep costs aren't broken out.

---

### 2. BMW Group Plant Spartanburg — Figure AI (`Figure 02` → `Figure 03`) *(Auto Assembly Humanoid)*

- **Sources:**
  - BMW Group press release (coverage via `press.bmwgroup.com` / `bmwgroup.com`)
  - Figure AI deployment summary (`figure.ai`)
  - *The Robot Report* coverage (`therobotreport.com`)
- **Evidence Tier:** **T1** (named multi-month factory line run with published operational metrics) + **T3** (exact financial payback, contract value, unit count, and human intervention rate are **not** publicly disclosed; framing comes from partner releases)
- **Who is using it (Customer/Site):** BMW Group Plant Spartanburg, South Carolina (USA) , **cross-check of Ritesh's Day 4 note** ("90,000+ parts")
- **What does the machine actually do all day?:**
  - **`Figure 02` (completed 11-month run):** Loaded thin-walled sheet-metal parts into welding fixtures inside the body shop — narrow, repetitive pick-and-place running **10-hour shifts, Monday–Friday**.
  - **`Figure 03` (follow-on phase):** Shifted to logistics **sequencing** — sorting unsorted parts from bulk containers into trolleys for just-in-sequence delivery to the assembly line.
- **Who actually paid (repeat rollout or a one-plant pilot)?:** Commercial/industrial plant integration moving into a second hardware generation (`Figure 02` → `Figure 03`), **not** yet proven as a multi-plant paid fleet rollout — BMW and Figure do not disclose purchase/RaaS pricing, payback period, or exact unit count.
- **Scale / proof it's real (`Figure 02` Spartanburg run):**
  - **1,250+ operating hours** over ~11 months (10 months scaling to line integration)
  - **90,000+ sheet-metal parts** loaded, contributing to **30,000+ BMW X3 vehicles**
  - **1.2M+ steps** (~200+ miles) on the active line; **84-sec total cycle time** (37-sec load phase), **>99% placement accuracy** within **5 mm tolerance** per shift
- **What's the unglamorous catch?:**
  - **Narrow task & hardware turnover:** Still one structured job at a time (not general-purpose factory labor). Figure **retired the entire `Figure 02` fleet** after the Spartanburg run ("scratched, scuffed, battle-scarred" from industrial wear) to move to `Figure 03` — highlighting durability/lifecycle churn.
  - **Missing buyer-truth metrics:** Unlike `T1` engineering audits, neither release discloses **intervention/reset rate, downtime, total unit cost, battery swap overhead, or ROI payback**.
- **Where does software / fleet orchestration show up?:** Vertical/in-house — Figure ships its own AI stack (`Helix`) tightly coupled to its hardware, plugging into BMW's existing line schedules and fixtures rather than an independent third-party fleet-control layer.

---

### 3. Electronics & Software-First Factory Context

- **Intrinsic × Foxconn (AI-driven electronics workcells):**
  - **Source:** *The Robot Report* / Foxconn / Intrinsic (`T2` industry reporting + `T3` joint-venture framing)
  - **What they're building:** U.S.-based joint venture combining **Intrinsic's** software-first platform (`IntrinsicOS`, `Flowstate`, `Intrinsic Vision Model` — now under Google) with **Foxconn's** smart manufacturing lines to build modular, AI-powered robotic workcells for delicate, high-value electronics & AI server trays (historically hard to automate because rigid programming breaks on every new product generation).
  - **Why it matters for our study:** One of the clearest bets on **hardware-agnostic industrial AI software** (works with arms like FANUC) tackling **high-mix changeover pain** — without bipedal humanoid complexity.
- **Foxconn Houston (GB300 AI server humanoid pilot):**
  - **Source:** *Instrumental* / Foxconn–NVIDIA announcements (`T2` manufacturing perspective + `T3` roadmap)
  - **What's real vs. early:** Small pilot cohort (**fewer than 10 units** reported) targeting repeatable server-line tasks (material handling, part transfer, screw fastening), relying heavily on **digital twins** (`NVIDIA Omniverse` / `Isaac Sim` / `Isaac GR00T`) before floor rollout. Still firmly **pilot stage**, not scaled factory production.
- **Mercedes-Benz × Apptronik (`Apollo`) *(brief cross-check)*:**
  - Piloting intralogistics/kitting and quality checks inside Mercedes' **`MO360`** digital production ecosystem (Berlin-Marienfelde & Kecskemét), using teleoperation/data gloves to collect human motion data — shows legacy automakers already own the central factory software (`MO360`) and plug new robots into *it*.

---

### 4. Industry-Wide Catch: Safety Certification Still Lags Humanoids

- **Source:** *The Robot Report* coverage of `ISO 10218:2025`, `IEEE Humanoid Study Group`, and `ASTM` (`T1`/`T2` standards reporting)
- **Key shift:**
  - **`ISO 10218-1/2:2025`** (and US **`ANSI/A3 R15.06-2025`**) absorbed legacy cobot guidelines (`ISO/TS 15066`) and now certifies **the entire robotic application** (risk assessment + cybersecurity), not just the standalone arm.
  - **The humanoid gap:** Traditional "cut power / Safe Torque Off" rules can make a bipedal robot **collapse onto a worker**. Dedicated standards for dynamically stable walking robots (**`ISO/CD 25785-1`**) are still in draft committee — so ASTM (physical tests), IEEE (stability/classification/HRI metrics), and ISO (safety thresholds) are still catching up while pilots run under strict site controls.

---

### Factories Provisional Ranking & Software Wedge

- **Provisional ranking (split matters!):**
  - **Fixed industrial robots & cobots in factories (welding, CNC tending, palletizing):** **`Real Today`** — 5M+ installed globally (Day 1 `T1`), repeat purchases, `<12 month` payback (Raymath).
  - **Humanoids & AI-generalized electronics workcells:** **`Early Test`** — real multi-month plant trials (BMW `Figure 02` → `Figure 03`, Hyundai `Atlas`, Toyota Canada `Digit`, Foxconn `<10` units), **but** narrow tasks, fast hardware churn, missing ROI/intervention disclosures, and unfinished safety standards (`ISO/CD 25785-1`).
- **Where fleet / software tools show up:**
  - Factories already run heavy incumbent platforms (`MO360`, PLC/MES systems, OEM ecosystems like UR `PolyScope` / `URCaps`, FANUC/Siemens/Rockwell).
  - Emerging AI-software layer sits at the **skill/programming/changeover** layer (e.g., `IntrinsicOS` / `Flowstate`) — **not** obvious standalone multi-vendor fleet orchestration yet (contrast with Ritesh's warehouse/AMR notes in sync!).
- **Key question to compare with Ritesh:** *In warehouses, mobile AMRs move freely across floors so mixed-fleet orchestration shows up clearly. In factories, are robots locked inside single-vendor cells and incumbent MES systems — making factory fleet software harder to sell than warehouse software?*

---

### Unfamiliar Terms
- **High-mix, low-volume:** Making many different part designs in small batches (requires frequent changeovers, unlike making 1 million identical parts).
- **Lights-out manufacturing:** Running automated machines (like CNCs tended by cobots) unattended overnight or on weekends with minimal or no staff on-site.
- **Machine tending:** Loading raw parts into and unloading finished parts out of a production machine (e.g., a CNC mill or molding press).
- **Cycle time:** Total time required for a robot or station to finish one complete work step (e.g., 84 seconds per BMW sheet-metal cycle).
- **Tolerance:** Allowed margin of placement error (e.g., within `5 mm` so a part seats cleanly into a welding fixture).
- **`URCaps` / `PolyScope`:** Universal Robots' touchscreen programming software (`PolyScope`) and third-party plug-in ecosystem (`URCaps`) for welding, grippers, and vision tools.
- **`MO360`:** Mercedes-Benz's internal digital production platform linking factory machines, quality data, and shop-floor workflows across plants.
- **`ISO 10218:2025` / `ISO/CD 25785-1`:** Updated global industrial robot safety standard covering full robotic *applications* (absorbing `ISO/TS 15066` cobot rules); `ISO/CD 25785-1` is the still-in-draft safety standard specifically for dynamically balancing/walking robots like humanoids.
- **Safe Torque Off (STO):** Safety function that cuts power to a robot's motors during an emergency stop — safe for bolted-down arms, risky for balancing humanoids that could tip over and fall.