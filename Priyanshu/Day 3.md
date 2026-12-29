## Task: Listen to 1 episode (or 40 min) of The Robot Report Podcast or Sense Think Act covering real deployments.
---

> **Research note:** Because this log was prepared from published show notes and companion coverage rather than direct audio playback, exact verbatim quotes are omitted. To complete the listening habit, play **Episode 273** (~40+ min) on Apple Podcasts / Spotify / YouTube and add any personal takeaways below.

### Primary Episode — *The Robot Report Podcast*, Episode 273: "Put the right intelligence in the right place" (Dec 4, 2026)

- **Show / Hosts:** *The Robot Report Podcast* (Mike Oitzman & Steve Crowe) — [therobotreport.com](https://www.therobotreport.com/)
- **Main Guest:** **Nagesh Puppala**, General Manager / VP of Physical AI & Robotics at Intel Corporation [https://www.therobotreport.com/put-the-right-intelligence-in-the-right-place/](https://www.therobotreport.com/put-the-right-intelligence-in-the-right-place/)
- **Episode Breakdown (from show notes):**
  - `08:21` — Building safety into the robot from Day 1 according to the Lawyers. Maintaining it throughout its lifecycle and being prepared for rapidly changing regulations.
  - `09:35` - Instead of Human Centric Data Capture approch to build model(which is primary bottleneck of Physical AI) maybe a inefficient concept and an Agentic approch might become a better alternative to move past those hurdles.
  - `13:27` — Cielix - Products they have are 1. Ceiling mounted AMR and 2. Humanoid Harnessing System - Follows the Humanoid around while its Traning in Labs and save them from expensive Fall damage.
  - `24:00` —  Sunday Robotic's Memo - Humanoid for household chores In Beta Phase(20 Deployment- Done 1800 Garments and 120 Folding Missions without help of a Teleoperator control 98% of the time).
  - `30:50` — Featured interview with Nagesh Puppala (Intel)

---

### Key Takeaways (Tagged by Evidence Tier)

#### 1. Moving from demos to deployments is an engineering & lifecycle problem, not just a model problem
- Puppala argues the industry has plenty of impressive AI demos; the real bottleneck is **integration, lifecycle management, safety certification, and reliability** in messy real-world sites.
- **Core trade-off framed:** Traditional automation is *"deterministic but blind"* (reliable and repeatable inside rigid setups, breaks on surprises), while modern AI is *"intelligent but unpredictable"* (handles variation, harder to guarantee safety and uptime).
- Production robotics requires **fusing both**: AI handles high-level perception/decisions, while **deterministic real-time control** guarantees safe, millisecond-level execution.
- **Evidence Tier:** **T2** (architecture/engineering reality from a chip/platform GM) + **T3** (Intel's own toolkits — *Robotics AI Suite*, *Physical AI Studio*, *OpenVINO Physical AI Framework* — are vendor positioning).

#### 2. "Right intelligence in the right place" (distributed compute, not one giant model)
- Rather than running one massive model everywhere, workloads split across:
  - **On-robot:** Perception and low-latency whole-body / safety-critical control (millisecond response times).
  - **Edge (on-site servers):** Local coordination, heavy vision/inference without relying on unstable internet.
  - **Cloud:** Fleet management, updates, analytics, and training.
  - `42:30` — Nagesh thinks that there will be Agentic Orchestration of specialized models and skills.
- Connects directly to our **Day 2 System 0 / 1 / 2** breakdown on Atlas (50 Hz reflex / 5 Hz action / ~1/3 Hz reasoning planner).
- **Evidence Tier:** **T2** (practical deployment architecture constraint).

---

### Unfamiliar Terms
- `AMR(Autonomus Mobile Robotics)`, `deterministic control`, `real-time determinism`, `safety certification`, `lifecycle management`, `edge compute`, `OpenVINO`, `judicial liquidation`, `burn rate / unit economics`, `learning by demonstration`, `WebRTC`.

---

### 3 Clues That Separate a Working Product from a Staged Demo

1. **Repeatable real-site output + failure rate:**
   - *Working:* Reports sustained customer-site volume *and* its honest failure/intervention rate (e.g., Digit moving 100,000+ totes at GXO; Vulcan picking ~75% of item types and calling a human for the rest; Atlas disclosing 98% completion, 2× slower than target, 2% manual rescue).
   - *Demo:* One clean video with no cycle time, no uptime %, no mention of how often a human resets it, and no customer site named.
2. **Evidence of the unglamorous wrapper (IT, safety, networking, edge cases):**
   - *Working:* Talks about safety certification, Wi-Fi dropouts, elevator/WMS/WES integration, sensor dust/glare, maintenance, and remote human rescue (e.g., Waymo Fleet Response, Savioke/Transitive, Dexory, Intel Ep. 273).
   - *Demo:* Only talks about the AI model or flashy hardware motion, skipping installation, safety rules, and what happens when something breaks.
3. **Buyer economics & repeat orders (not pilot counts or PR applause):**
   - *Working:* Named buyers expand after a multi-month trial (e.g., Toyota Canada going from 3 → 7 more Digits; GXO expanding sites) and openly weigh payback time (GXO CEO noting humanoids haven't paid back yet in Aug 2026).
   - *Demo:* Heavy funding/press + dozens of paid pilots, yet tiny revenue vs. burn (e.g., Enchanted Tools: €60M raised, ~50 pilot/customer units, €1.69M revenue vs. €15.37M operating loss → liquidation).