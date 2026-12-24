## Task: Browse _The Robot Report_ and _IEEE Spectrum Robotics_ recent stories; note 4-5 real-world deployments mentioned.

### 1. [Robot / Company Name] — [Industry]

- **Source:** [Article title + URL]
- **Who is using it (Customer/Site):**
- **What job it actually does:** (1–2 lines, plain English)
- **Scale / proof it's real:** (e.g., "50 units across 3 warehouses", "running 24/7 since...")
- **Evidence Tier:** T1 (hard deployment data/buyer quote) / T2 (engineering detail) / T3 (vendor PR only)
- **Any catch or limit mentioned?** (e.g., "needs human help when...", "pilot only", "special setup required")
- **Unfamiliar terms:**

### 1. Agility's Digit Humonoid — Logistics

- **Source:** https://www.therobotreport.com/agility-gxo-logistics-plan-expanded-deployment-digit-humanoid/
- **Who is using it (Customer/Site):** GXO Logistics, Logistic Sites at Flowery Branch, Georgia. Expanding to Statesville, North Carolina, and Lebanon, Tennessee.
- **What job it actually does:** Working alongside existing automation to move totes/bins(reusable container) and place them onto conveyors.
- **Scale / proof it's real:** First deployed in late 2023; moved more than 100,000 totes at the Flowery Branch site. Agility reports over 65,000 hours of real-world operation overall and runs Digit on its **Agility Arc** cloud fleet management platform.
- **Evidence Tier:** T1 (real tote counts + signed multi-site expansion) + T3 (Agility's self-reported 65,000 hrs / Agility Arc marketing claims).
- **Any catch or limit mentioned?** Production usecase is limited and broader humanoid implementations are still largely in pilot phases as they work toward full return on investment.
- **Unfamiliar terms:** Robotics-as-a-service (RaaS), Fleet management

### 2. Agility's Digit Humonoid — Automotive Manufacturing

- **Source:** https://www.therobotreport.com/toyota-motor-manufacturing-canada-deploys-agility-robotics-digit-humanoids/
- **Who is using it (Customer/Site):** Toyota Motor Manufacturing Canada Inc.(TMMC)
- **What job it actually does:** To load and unload totes from an automated tugger.
- **Scale / proof it's real:** TMMC, after a successful year-long pilot(with 3 Digits) said it will be deploy 7 more Digits.
- **Evidence Tier:** T1 (hard deployment data/buyer quote)
- **Any catch or limit mentioned?** Very Small Scale deployment only 3(pilot) + 7(new deployed)
- **Unfamiliar terms:** Cooperatively safe humanoid robot , Continually learn tasks and Adaption to new workflows

### 3. Boston Dynamics Atlas — Automotive

- **Source:** https://www.therobotreport.com/boston-dynamics-targets-2x-speed-improvement-after-atlas-pilot/
- **Who is using it (Customer/Site):** Hyundai’s Georgia facility
- **What job it actually does:** End-to-end automotive parts-sequencing
- **Scale / proof it's real:** Atlas humanoid robot completed 98% of an end-to-end automotive parts-sequencing trial at Hyundai’s Georgia facility during a week-long test.

  The 2% are the situations where Atlas couldn’t complete the job, and a remote intervention wasn’t sufficient either. In these cases, a person had to manually intervene. For example, a part ended up under a container in a way Atlas couldn’t recover it.

- **Evidence Tier:** T1 + T2 — the week-long pilot numbers (98% completion, 30 vs. 60 parts/hr, intervention rate) are T1 real-world trial data, and the System 0/1/2 + post-training breakdown is T2 engineering truth.
- **Any catch or limit mentioned:** It ran twice too slowly and needed human help.
  Exposing the practical gaps that remain before factory deployment:
  - **Workflow and performance**: Across a week-long trial Atlas handled end-to-end automotive parts sequencing reaching 98% sequence completion at 1 to 2 minutes per part (about half the required production pace) with human prompts roughly every 20 minutes.
  - **Three-tier control stack**: Boston Dynamics pairs a 50 Hz reinforcement-learning whole-body controller (System 0) and a 5 Hz unified manipulation-and-locomotion action model (System 1) with a ~1/3 Hz reasoning planner (System 2) built on failure-tuned Gemini ER.
  - **AI scaling lessons**: The company argues real factory work cannot rely on rigid, discrete skills or raw data scale alone, pointing to the “success-starvation paradox” (fewer rare failures during high-reliability runs starve data-heavy post-training) and prioritizing steerability, compositionality, and regression testing.
  - **Target**: Car manufacturing plants produce cars at roughly one per minute, so they need at least 60 parts per hour. In this deployment, we averaged ~30 per hour. We are pretty confident we can get there and beyond. Atlas is designed to move fast and precisely; the hardware is clearly not a limitation. 
  - **Data Collection**: Our data operations team collected this data, mostly at RMAC. How long it takes isn’t the most important part; it can take more or less depending on how much data-collection bandwidth you allocate. The total raw hours of data collection are the more important variable; they give you a sense of the effort needed, which is proportional to the cost.
  We run a large data collection operation, distributed across different data farms, and we allocate that bandwidth depending on the needs of the day, distributed between:
    1. Data diversity for model pre-training. We allocate a portion of our data collection bandwidth to collect demonstrations on a large variety of industrial tasks. This helps create a pre-trained model with general capability across physical tasks.
    2. In-distribution data for model post-training. This is the data we collect to increase performance on a particular application. Much of this data focuses on failure modes. For this deployment, we collected ~400 hours distributed across the breadth of physical behavior.
    3. Evaluations. We dedicate some of the data operations team’s bandwidth to evaluating model performance on the tasks that matter.
  - **Deployment Challenges**:  We track how many post-training hours are needed to bring a task up to 90%, 95%, 99% reliability. To deliver on the value proposition of humanoids as a multi-task platform, the lower that number, the better.

    In practice, however, the real cost of deploying a new application includes many other factors, like figuring out how to work with a new customer’s IT department to integrate with the factory network, or working with the legal team to satisfy data privacy and security requirements. Those things take much longer. We benefit from having other products, Spot and Stretch, that have already addressed those deployment challenges with many customers. 

- **Unfamiliar terms:** Sequencing job, Reinforcement-learning whole-body controller(System 0), unified manipulation-and-locomotion single-action model(System 1), reasoning planner (System 2) , Success-Starvation paradox, steerability, compositionality, and regression testing, Types of interventions(remote vs manual), Robotics Metaplant Application Center (RMAC), Pause system, Data Collection Operations, Teleoperation interventions


### 4. Robotic Adoption

- **Source:** https://www.ieee-ras.org/robots-in-society-business-and-culture-september-2026/
- **Who is using it (Customer/Site):** IEEE Robotics & Automation Society
- **What job it actually does:** (1–2 lines, plain English)
- **Scale / proof it's real:** 5 million plus industrial robots installled worldwide. Factories installed more than 600,000 industrial robots during 2025, an increase of 11% on the previous year. The global operational stock grew by 9%.
    1. China is the biggest market, Its factories installed 354,000 robots, accounting for 59% of the global total. Chinese manufacturers supplied 55% of their domestic market.
    2. United States is second largest with 38,500 installation
    3. India increased by 15% to 10,500 installations
    4.  Europe moved in the opposite direction: installations fell by 8% in Germany, 11% in Italy, 8% in France and 15% in Spain.
    5. IFR forecasts that worldwide installations will reach 655,000 units in 2026 and 806,000 in 2029.
    6.  Toyota told investors that modernizing factories operated by the company, its group businesses and major suppliers could require around 400,000 robots(including replacement, new ones, and others types).
    7. Universal Robots unveils Gen 7, a redesigned cobot platform built around greater computing power, tool-flange connectivity, sensor integration, support for AI-assisted applications and safe deployments. https://www.universal-robots.com/news-and-media/news-center/universal-robots-unveils-gen-7-new-platform-industrial-automation-physical-ai/
    8. In Rajasthan, India, women(between 20,000 and 30,000 people) are being paid to record household activities(cooking, cleaning and folding clothes) from cameras worn on their heads, according to an investigation by Decode.
- **Evidence Tier:** T1 (hard deployment data/buyer quote) and T3 (vendor PR only)
- **Unfamiliar terms:** Tool Flange, Core controller, Robot Operating System, Teach Pendant, Control Box, Physical AI Ecosystem(Like Gen 7 by Universal Robots)
    1. Distributive fairness concerns whether the robot’s decision or its consequences appear fair.
    2. Informational fairness concerns whether the robot provides an adequate explanation for that decision.