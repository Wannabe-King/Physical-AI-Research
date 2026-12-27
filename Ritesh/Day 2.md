# Day 2: The 5 System Parts (Ritesh)

**Task:** Find 1 concrete real-world example each for Body, Senses and Practice Field (simulation).

**Evidence tiers** (as used in Priyanshu's notes): T1 = pilot or deployment results, T2 = engineering detail, T3 = announcements and demos.

---

## 1. Body (the physical machine): Agility Robotics Digit

**Source:** [The Robot Report](https://www.therobotreport.com/agility-gxo-logistics-plan-expanded-deployment-digit-humanoid/)

**Plain English:** A humanoid robot. Its legs move it around the warehouse and its arms lift totes (storage bins).

**Where it runs:** GXO's warehouse in Flowery Branch, Georgia, first deployed in late 2023. It moves totes onto conveyors alongside existing automation.

**Proof it's real:** More than 100,000 totes moved. An expansion to more GXO sites is expected to begin in early 2027.

**Evidence tier:** T1 for the tote count (company-reported). T3 for the expansion plan.

**Catch / limit:** In August 2026, GXO's CEO said humanoids had not yet paid back their cost and estimated that was "a couple of years away."

**Unfamiliar terms:** humanoid, tote, RaaS (Robots-as-a-Service: paying for robots as a subscription).

---

## 2. Senses (how it perceives): Amazon Vulcan

**Source:** [About Amazon](https://aboutamazon.com/news/operations/amazon-vulcan-robot-pick-stow-touch)

**Plain English:** A warehouse robot with a sense of touch. Force sensors tell it how hard it is pushing or gripping, and cameras help it choose and check what to grab.

**Where it runs:** Amazon sites in Spokane, Washington, and Hamburg, Germany (as announced in May 2025).

**Proof it's real:** Amazon says it can pick and stow about 75% of the item types it stores, at speeds comparable to front-line employees.

**Evidence tier:** T1 for the live deployment, T2 for the sensor design. Performance figures are Amazon's own.

**Catch / limit:** It cannot handle every item. When it can't move one, it asks a human to step in.

**Unfamiliar terms:** force feedback sensor, stereo vision, pick and stow.

---

## 3. Practice Field (simulation): Boston Dynamics Atlas

**Source:** [Boston Dynamics blog](https://bostondynamics.com/blog/training-a-humanoid-robot-for-hard-work/)

**Plain English:** A virtual world where the robot practises by trial and error before trying the task for real.

**What happened:** Atlas rehearsed moving a fridge for millions of hours across many parallel simulations. Training varied the fridge weight, floor friction and motor strength so the skill would cope with real-world differences.

**Proof it's real:** The physical robot moved a loaded fridge weighing over 100 lb (about 45 kg), although training covered 50–70 lb.

**Evidence tier:** T2 for the training method, T3 for the demo itself. This is not a commercial deployment.

**Catch / limit:** Simulation never perfectly matches reality. Boston Dynamics says the gap may never fully close, though it is very small for this Atlas.

**Unfamiliar terms:** reinforcement learning, domain randomization (varying the virtual conditions), sim-to-real gap.

---

## How these connect to Priyanshu's parts

Practice Field trains the skill → Body and Senses act in and perceive the world → Brain decides the next action → Control Room monitors the fleet and calls a human when needed.

The three examples here come from different robots, so this is a map of the parts, not one working system.