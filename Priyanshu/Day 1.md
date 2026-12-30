## Task: Browse _The Robot Report_ and _IEEE Spectrum Robotics_ recent stories; note 4-5 real-world deployments mentioned.

---

### 1. Agility's Digit Humonoid — Logistics

- **Source:** https://www.therobotreport.com/agility-gxo-logistics-plan-expanded-deployment-digit-humanoid/
- **Who is using it (Customer/Site):** GXO Logistics, Logistic Sites at Flowery Branch, Georgia. Expanding to Statesville, North Carolina, and Lebanon, Tennessee.
- **What job it actually does:** Working alongside existing automation to move totes/bins(reusable container) and place them onto conveyors.
- **Scale / proof it's real:** First deployed in late 2023; moved more than 100,000 totes at the Flowery Branch site. Agility reports over 65,000 hours of real-world operation overall and runs Digit on its **Agility Arc** cloud fleet management platform.
- **Evidence Tier:** T1 (real tote counts + signed multi-site expansion) + T3 (Agility's self-reported 65,000 hrs / Agility Arc marketing claims).
- **Any catch or limit mentioned?** Production usecase is limited and broader humanoid implementations are still largely in pilot phases as they work toward full return on investment.
- **Unfamiliar terms:**
  - **Robotics-as-a-Service (RaaS):** Subscription/rental pricing model where a customer pays a recurring fee per robot (or per hour/task) instead of buying the hardware upfront.
  - **Fleet management:** Software that monitors, schedules, dispatches, and maintains multiple robots operating together at a site.

### 2. Agility's Digit Humonoid — Automotive Manufacturing

- **Source:** https://www.therobotreport.com/toyota-motor-manufacturing-canada-deploys-agility-robotics-digit-humanoids/
- **Who is using it (Customer/Site):** Toyota Motor Manufacturing Canada Inc.(TMMC)
- **What job it actually does:** To load and unload totes from an automated tugger.
- **Scale / proof it's real:** TMMC, after a successful year-long pilot(with 3 Digits) said it will be deploy 7 more Digits.
- **Evidence Tier:** T1 (hard deployment data/buyer quote)
- **Any catch or limit mentioned?** Very Small Scale deployment only 3(pilot) + 7(new deployed)
- **Unfamiliar terms:**
  - **Cooperatively safe humanoid robot:** A humanoid designed with force limits, sensors, and safety controls to work directly near humans without physical cages.
  - **Continual learning (adapting to new workflows):** Updating a robot to handle new tasks or site changes without reprogramming everything or retraining from scratch.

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

- **Unfamiliar terms:**
  - **Sequencing job (parts sequencing):** Sorting and placing vehicle parts in the exact order needed on an assembly line so each car gets the right part at the right time.
  - **Reinforcement-learning whole-body controller (System 0):** Fast (~50 Hz) low-level controller trained by trial and error that handles balance, foot placement, and motor reflexes.
  - **Unified manipulation-and-locomotion action model (System 1):** Mid-level (~5 Hz) model that coordinates arm/hand movements and walking together as one combined action instead of separate modules.
  - **Reasoning planner (System 2):** Slow (~1/3 Hz) high-level AI model that plans multi-step tasks, checks progress, and decides how to recover when something goes wrong.
  - **Success-starvation paradox:** When a robot succeeds most of the time, it stops generating enough rare failure examples needed to train out the last few percent of errors.
  - **Steerability:** Ability for operators or planners to guide or correct a robot's behavior mid-task (e.g., via prompts or rules) without retraining the model.
  - **Compositionality:** Combining smaller learned skills (pick, walk, place) into new longer tasks without collecting brand-new data for every combination.
  - **Regression testing:** Re-running standard checks after a model or software update to make sure fixing one issue didn't break tasks that already worked.
  - **Remote vs. manual intervention:** Remote = a human sends instructions or steps in via a screen/network; manual = a human physically walks up to reset the robot or clear the part.
  - **Robotics Metaplant Application Center (RMAC):** Hyundai and Boston Dynamics' dedicated training and data-collection facility for testing robots on realistic factory tasks before live deployment.
  - **Pause system:** Safety/workflow mechanism allowing the robot or operator to safely halt a task and hold position until an issue is cleared.
  - **Data Collection Operations:** Dedicated teams and setups that systematically record real-world robot demonstrations (often via teleoperation) to train and evaluate AI models.
  - **Teleoperation interventions:** Moments when a human operator temporarily controls the robot remotely to get it unstuck or finish a step it couldn't complete autonomously.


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
- **Unfamiliar terms:**
  - **Tool flange:** Standardized mounting plate at the end of a robot arm where grippers, cameras, or tools bolt on (often routing power and data).
  - **Core controller:** Main computer inside a robot that turns commands into real-time joint movements and enforces safety limits.
  - **Robot Operating System (ROS / ROS 2):** Widely used open-source robotics software framework (middleware) connecting sensors, controllers, and AI — not a traditional OS like Windows or Linux.
  - **Teach pendant:** Handheld touchscreen/controller technicians use on the factory floor to jog a robot arm, record waypoints, or troubleshoot errors.
  - **Control box:** Protective cabinet wired to a robot arm housing power supplies, motor drives, I/O connections, and the core controller.
  - **Physical AI Ecosystem (e.g., UR Gen 7):** A platform bundling upgraded robot hardware, onboard compute, sensors, and developer interfaces so third-party AI apps can plug in more easily.
  - **Cobot (collaborative robot):** Robot arm designed to work safely beside human workers (typically force-limited, smaller, and easier to re-task than caged industrial arms).
  - **IFR (International Federation of Robotics):** Global industry association that publishes widely cited annual industrial robot installation statistics.
  1. Distributive fairness concerns whether the robot’s decision or its consequences appear fair.
  2. Informational fairness concerns whether the robot provides an adequate explanation for that decision.