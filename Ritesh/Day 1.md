## Task: Read the Physical AI explainer; note what it is, how it works, where it is used, and what is still hard.

---

### 1. What is Physical AI?

- **In plain English:** AI that lets machines such as factory robots and robotaxis sense their surroundings, work out what is happening and act in the real world.
- **How it differs from digital AI:** It has to handle space, changing conditions and physical rules, not just digital information.
- **Inputs it can use:** Images, video, language, speech and sensor data.
- **Building blocks:** AI models, real-world data, simulation and accelerated computing.

### 2. Three-Computer Framework

| Stage | What happens |
|---|---|
| **Train** | Models for perception, reasoning, planning and action are trained and fine-tuned on real and synthetic data. Open models make them easier to inspect and customise. |
| **Simulate and validate** | Systems are tested in physics-based virtual environments, including rare or unsafe cases. Results feed back into training. |
| **Run** | The robot or vehicle processes sensor data and makes decisions in real time. |

Safety checks, monitoring and evidence apply across all three stages.

### 3. Applications — Robotics

- **Warehouse mobile robots:** Navigate around obstacles and workers using onboard sensors.
- **Robot arms:** Adjust grip position and strength to how an object is lying on a conveyor.
- **Surgical robots:** Can learn delicate tasks such as threading needles and stitching.
- **Humanoids:** Need large and fine motor skills, plus perception, reasoning and movement.

### 4. Applications — Robotaxis and Autonomous Vehicles

- **What job it does:** Reads sensor data, understands road conditions and plans actions.
- **Key technique:** Reasoning vision-language-action (VLA) models link perception, planning and action.
- **Why simulation matters:** Dangerous or rare road situations are hard to reproduce on public roads.

### 5. Applications — Industrial AI and Manufacturing

- **What job it does:** Improves safety and efficiency where people, vehicles and robots share space.
- **How:** Fixed cameras track activity, video analytics agents flag anomalies, and digital twins test layouts and routes before real changes are made.

### 6. Benefits

- Safer work between people and machines.
- Better adaptation to new tasks and unexpected problems.
- More accurate and responsive task performance.
- Cheaper, safer and faster data collection through simulation and synthetic data.

### 7. Challenges and Solutions

| Challenge | Solutions |
|---|---|
| **Data coverage and quality:** real data misses rare cases, and synthetic data must match real conditions. | Generate variations in simulation; compare with real examples, curate and annotate; evaluate on both to find gaps. |
| **Safe deployment:** good results in simulation may not hold in the real world. | Test rare cases in simulation and controlled settings; compare with real tests; build in monitoring and validation throughout. |

### 8. Evidence Check

- **Evidence Tier:** T3. This is a general explainer that reads like vendor material, with no customer sites, deployment numbers or buyer quotes.
- **Catch or limit:** The benefits are claimed, not measured, in this text.

### 9. Unfamiliar Terms

- **Accelerated computing:** Using specialised chips such as GPUs to speed up heavy calculations.
- **Multimodal:** Handling several kinds of input, such as images and speech.
- **Post-training:** Further training of an already trained model for a specific domain or task.
- **Synthetic data:** Artificially generated data used for training or testing.
- **World model:** A model that predicts how an environment behaves and changes.
- **Digital twin:** A virtual copy of a real machine or space.
- **Reinforcement learning:** Learning by trial and error using rewards.
- **Imitation learning:** Learning by copying demonstrations.
- **VLA model:** A model that takes in what it sees and reads, then outputs actions.
- **Manipulator:** A robot arm that handles objects.