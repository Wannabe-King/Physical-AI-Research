## Task: Draft half-page "Physical AI in 5 minutes" summary from Days 1–4 logs.

---

### Physical AI in 5 Minutes

**What it is:** AI that lets machines sense, decide, and act in the physical world. Unlike digital AI, errors aren't just wrong text — they involve gravity, messy sites, strict latency (millisecond balance/safety limits), and real-world damage (`T3` explainer framing + `T2` engineering reality).

**How a system works (5 connected parts):**
`Practice Field (Sim)` trains & tests → `Body` + `Senses` act and perceive → `Brain` decides → `Control Room` coordinates & rescues.
- **Practice Field:** Virtual 3D testing with varied conditions before hardware runs (e.g., Atlas rehearsing a fridge lift across millions of sim hours; `T2` method / `T3` demo).
- **Body:** The physical machine (e.g., Agility's Digit moving 100,000+ totes at GXO; `T1` company-reported).
- **Senses:** Cameras, force sensors, and onboard compute (e.g., Amazon Vulcan using touch + vision to handle ~75% of item types; `T1`/`T2` Amazon-reported).
- **Brain:** Layered AI, not one giant model — on Atlas's Hyundai trial: **System 2** (~1/3 Hz Gemini ER planner) → **System 1** (5 Hz action model) → **System 0** (50 Hz RL balance controller) (`T1`/`T2`).
- **Control Room:** Fleet software + human backup when the Brain gets stuck — e.g., Waymo Fleet Response advising vehicles stopped in a safe fallback state (`MRC`), or Agility Arc managing Digit fleets (`T1`/`T2`).

**What is real vs. still early:**
- **Real at scale today:** Traditional industrial robots (5M+ installed globally; 600,000+ added in 2025, China at 59% share, India +15%; `T1`) and **narrow, single-job machines** like Stretch unloading boxes (50M+ reported; `T1` buyer + `T3` total), ANYmal inspecting a Swiss cement plant (33,000+ checks; `T1` site), and Gecko crawling boiler walls (25.3M readings on one unit; `T1` report).
- **Still early:** General-purpose humanoids. Digit has real repeat orders (Toyota Canada: 3 → +7 more; `T1`), yet GXO's CEO noted humanoids haven't paid back yet (`T1`). Atlas hit 98% completion at Hyundai Georgia, but at ~30 vs. 60 parts/hr target, with ~20 min human prompts, 2% manual rescue, and ~400 hrs of task-specific post-training (`T1`/`T2`).
- **Key architecture rule:** Traditional automation is *"deterministic but blind"*; AI is *"intelligent but unpredictable."* Production requires both — split across **on-robot** (fast/safe), **edge** (local servers), and **cloud** (fleet/training) (`T2`, Intel Ep. 273).

**3 clues: real product vs. staged demo:**
1. **Named-site output + disclosed failure rate** (cycle time, uptime, human intervention rate — not cherry-picked clips).
2. **The unglamorous wrapper** (safety certification, Wi-Fi/IT/WMS integration, maintenance, remote rescue).
3. **Buyer economics & repeat orders** (vs. PR and funding — e.g., Enchanted Tools raised €60M yet hit liquidation with tiny revenue vs. burn; `T1`/`T3`).

**Who the main players are (`Ritesh/Day 4`):**
- **Robot makers:** Agility Robotics, Figure AI, Unitree, Boston Dynamics (Hyundai-owned).
- **Chip / platform giants:** NVIDIA, Qualcomm, Google DeepMind, Intel.
- **AI brain labs:** Physical Intelligence, Skild AI, Generalist AI, Field AI *(multi-billion valuations far ahead of verified deployments)*.
- **Control-room / software startups:** InOrbit, Formant, Foxglove *(key risk: robot makers building tools in-house)*.

**What kills startups (`Priyanshu/Day 4`, `T1`/`T2`):**
Hardware isn't commoditized, and AI can't replace mechanical safety. **K-Scale Labs** ($4M seed) skipped physical end stops and underestimated custom supply chains; **Anki** ($182.5M raised, ~$100M peak rev) collapsed under thin hardware gross margins, fixed studio costs, zero recurring revenue, and IP-backed debt; **Attabotics** (~$194M raised) failed from customer concentration, a flagship site fire/lawsuit, and ~$73.5M in debt. All three died at the **financing cliff** — no self-sustaining margin when one funding or bridge round fell through.

**Open question entering Week 2:** Incumbents can absorb slow payback, bad pilots, and custom hardware. Which industries have real paying deployments *today*, and where is there a software-first wedge that doesn't get crushed by hardware margins, debt, or one anchor buyer?

---

*Glossary companion: See [Ritesh/Day 5.md](../Ritesh/Day%205.md) (18 core terms). Optional additions worth considering in sync: `deterministic control`, `MRC`, `gross margin`, `customer concentration`, and `large model chauvinism` (already defined in Days 2–4 logs).*
