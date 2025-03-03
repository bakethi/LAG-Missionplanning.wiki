# Development

## LAG Code Analysis

This section provides an in-depth analysis of the LAG code, outlining the architecture, key components, and important implementation details.

### Overview

LAG is controlled via different bash scripts that extract information from `.xml` config files and run experiments. The central component, `train_jsbsim.py`, orchestrates all elements for reinforcement learning (RL) training. The system is built from the following seven main components:

### Project Directory Structure

/LAG
│  
├── /envs  
│  
├── /tasks  
│  
├── /reward_functions  
│  
├── /runner  
│  
├── /termination_condition  
│  
├── /algorithms_utils  
│  
└── /JSBSim_core  



1. **envs**:  
   These represent various scenarios, including:
   - Heading
   - Single combat
   - Multi combat

2. **tasks**:  
   These aggregate different components into one unified use case.

3. **reward functions**:  
   These functions manipulate the behavior of the agent through reward shaping.

4. **runner**:  
   This component integrates the JSBSim core with an OpenAI RL training framework.

5. **termination condition**:  
   Ensures that training doesn't get stuck by setting up proper stopping conditions.

6. **algorithms/utils**:  
   Helper scripts that support neural network (NN) implementation.

7. **JSBSim/core**:  
   This is responsible for implementing high-fidelity aviation simulation.


### Lucidchart Diagram
Below is a link for the Lucidchart diagram that visually represents the structure or flow of the LAG code. You can also find detailed documentation of each file here: [Detailed_Code_Analysis.pdf](https://github.com/user-attachments/files/18734152/Detailed_Code_Analysis.pdf)


- **Link to Lucidchart Diagram**  
  [View Lucidchart Diagram](https://lucid.app/lucidchart/935c645e-e7ad-4b47-bac9-18ab1dae8696/edit?viewport_loc=-936%2C-1242%2C7904%2C4005%2C0_0&invitationId=inv_893e8473-4ca9-4742-9816-b6c80a48b06d)

- **LAG Code Flow Diagram**  
  <img src="https://github.com/user-attachments/assets/e073d7dc-e498-49a7-af73-747e47e3e06e" alt="LAG File Dependency" width="600" />


---

## Extension Planning

This section covers the planning for extending the functionality of the current repository. It includes ideas for future features and improvements, and a roadmap for how the extensions will be implemented.

### Overview
The repo will be extended to cover OpStories01, 02, 03 and 04. Alle Stories are considered complete when an Agent can be successfully trained to complete the mission and visualization is possible. After the Stories are implemented more Stressors can be added.

### Lucidchart Diagram
Below is a Lucidchart diagram that illustrates the design and planned flow of the extensions.

- **Link to Lucidchart Diagram**  
  [View Lucidchart Diagram](https://lucid.app/lucidchart/ccdc40c1-239a-458c-a87b-fb2f1e52679b/edit?invitationId=inv_4127f1d2-a153-436b-84a8-8169aaef75b1)

- **Extension Architecture** 

<img src="https://github.com/user-attachments/assets/bfa24834-5e63-4e5c-86ac-eb2d2377b853" alt="Task Extension" width="300" />
<img src="https://github.com/user-attachments/assets/7df0a00e-c8ed-4469-b7c5-cd96866e4c5b" alt="Environment Extension" width="300" />
<img src="https://github.com/user-attachments/assets/817ed3d4-cbfc-4d41-8447-f85307221597" alt="Reward Extension" width="300" />
<img src="https://github.com/user-attachments/assets/b784e3e7-e32a-42df-89d8-633d350ff737" alt="Stressors" width="600" />




### Feature Roadmap
Roadmap can be found here [Roadmap](https://github.com/users/bakethi/projects/1/views/1)

### Implementation Plan
| Milestone          | Description                          | Deadline       |
|--------------------|--------------------------------------|----------------|
| **OpStory01**    | Agent trained on OpStory01 and completes Mission successfully. Implementation passes all unit tests. Visualization visually pleasing.  | 31-03-2025     |
| **OpStory02**    | Agent trained on OpStory02 and completes Mission successfully. Implementation passes all unit tests. Visualization visually pleasing  | 30-04-2025     |
| **OpStory03**    | Agent trained on OpStory03 and completes Mission successfully. Implementation passes all unit tests. Visualization visually pleasing  | 30-04-2025     |
| **OpStory04**    | Agent trained on OpStory04 and completes Mission successfully. Implementation passes all unit tests. Visualization visually pleasing  | 19-05-2025     |


---

### Notes
Feel free to update these sections as the development progresses or as new diagrams are created. The Lucidchart diagrams will update automatically when the cloud-based diagram changes.
