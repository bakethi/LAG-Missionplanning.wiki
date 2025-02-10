# Development

## LAG Code Analysis

This section provides an in-depth analysis of the LAG code, outlining the architecture, key components, and important implementation details.

### Overview

LAG is controlled via different bash scripts that extract information from `.xml` config files and run experiments. The central component, `train_jsbsim.py`, orchestrates all elements for reinforcement learning (RL) training. The system is built from the following six main components:

### Project Directory Structure

/project-root  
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
   These functions shape the behavior of the agent through reward shaping.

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
     ![LAG File Dependency](https://github.com/user-attachments/assets/e073d7dc-e498-49a7-af73-747e47e3e06e)

### Key Code Components
- **LAG Manager**: This is responsible for aggregating the links and managing traffic across them.
- **Link Aggregation Control Protocol (LACP)**: Implements the protocol for automatic configuration and maintenance of the aggregated links.
  
Provide further details about each component here.

### Code Review & Optimization
- Review performance of key parts of the LAG code.
- Identify areas for code optimization and refactoring.
  
---

## Extension Planning

This section covers the planning for extending the functionality of the current repository. It includes ideas for future features and improvements, and a roadmap for how the extensions will be implemented.

### Overview
- List and describe potential extensions or features to be added.
- Identify the goals and requirements for each extension.

### Lucidchart Diagram
Below is a placeholder for the Lucidchart diagram that illustrates the design and planned flow of the extensions.

- **Link to Lucidchart Diagram**  
  [View Lucidchart Diagram](https://lucid.app/lucidchart/ccdc40c1-239a-458c-a87b-fb2f1e52679b/edit?viewport_loc=-5883%2C-4213%2C23203%2C11758%2C0_0&invitationId=inv_4127f1d2-a153-436b-84a8-8169aaef75b1)

   OR if you have an image:
   - **Extension Architecture**  
     ![Extension Architecture](https://path/to/your/extension-image.png)

### Feature Roadmap
- **Feature 1**: Describe the first extension and its expected impact.
- **Feature 2**: Describe the second extension and how it will improve the system.

### Implementation Plan
- Break down the steps needed to implement each extension.
- Provide a timeline or expected completion date.

---

### Notes
Feel free to update these sections as the development progresses or as new diagrams are created. The Lucidchart diagrams will update automatically when the cloud-based diagram changes.
