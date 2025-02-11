# Training

## Overview

The repo uses different [bash scripts](https://github.com/bakethi/LAG-Missionplanning/tree/9062b4f72e8568d5625ce0fe45f3342e56c97832/scripts) to interact with [scripts/train/train_jsbsim.py](https://github.com/bakethi/LAG-Missionplanning/blob/9062b4f72e8568d5625ce0fe45f3342e56c97832/scripts/train/train_jsbsim.py). A [config.py](https://github.com/bakethi/LAG-Missionplanning/blob/9062b4f72e8568d5625ce0fe45f3342e56c97832/config.py) is used to setup a parser for the arguments. To get to know more about how train_jsbsim.py works, check out the [Development Page](https://github.com/bakethi/LAG-Missionplanning/wiki/Development)

## [config.py](https://github.com/bakethi/LAG-Missionplanning/blob/9062b4f72e8568d5625ce0fe45f3342e56c97832/config.py)

### **Detailed Explanation of the Python Script**

This script is a configuration parser for an AI training framework. It uses `argparse` to define command-line arguments related to **training, logging, evaluation, rendering**, and various **hyperparameters** for reinforcement learning (RL) algorithms like **PPO (Proximal Policy Optimization)** and **MAPPO (Multi-Agent PPO)**.

---

### **1. Purpose of the Script**
- Defines a function **`get_config()`** that initializes an `ArgumentParser` object.
- Adds different sets of command-line arguments by calling multiple helper functions (`_get_*_config`).
- When executed as a script (`__name__ == "__main__"`), it **parses the command-line arguments** into `all_args`.

---

### **2. Breakdown of the Script**

#### **2.1. Main Function: `get_config()`**
- Creates an argument parser.
- Calls multiple **helper functions** (`_get_*_config`) to add groups of arguments for different components of the training pipeline.
- Returns the **parser**.

#### **2.2. Helper Functions for Configuration**
Each `_get_*_config(parser)` function **adds a group of related hyperparameters** to the parser.

---

### **3. Configuration Groups and Their Parameters**

#### **3.1. General Training Setup (`_get_prepare_config`)**
Defines **general experiment settings** like:
- **Environment selection** (`--env-name`)
- **Algorithm selection** (`--algorithm-name`, e.g., PPO, MAPPO)
- **Experiment metadata** (`--experiment-name`, `--seed`)
- **Device selection** (`--cuda`)
- **Training parameters** (threads, steps, rollout settings)
- **Logging to Weights & Biases (wandb)** (`--use-wandb`, `--wandb-name`)

---

#### **3.2. Replay Buffer Settings (`_get_replaybuffer_config`)**
Defines **how experience is stored**:
- **Discount factor** (`--gamma`)
- **Buffer size** (`--buffer-size`)
- **Generalized Advantage Estimation (GAE)** (`--use-gae`, `--gae-lambda`)
- **Time limit handling** (`--use-proper-time-limits`)

---

#### **3.3. Network Architecture (`_get_network_config`)**
Defines **model structure**:
- **Hidden layer sizes** (`--hidden-size`, `--act-hidden-size`)
- **Activation function** (`--activation-id` → `0: Tanh`, `1: ReLU`, etc.)
- **Feature normalization** (`--use-feature-normalization`)
- **Prior knowledge usage** (`--use-prior` for missile shooting tasks)

---

#### **3.4. Recurrent Network Configuration (`_get_recurrent_config`)**
For **RNN-based policies**:
- **Enable recurrence** (`--use-recurrent-policy`)
- **Hidden state dimensions** (`--recurrent-hidden-size`)
- **Number of recurrent layers** (`--recurrent-hidden-layers`)
- **Chunk length for training** (`--data-chunk-length`)

---

#### **3.5. Optimizer Settings (`_get_optimizer_config`)**
- **Learning rate** (`--lr`)

---

#### **3.6. PPO-Specific Configuration (`_get_ppo_config`)**
Settings for **PPO**:
- **Number of PPO epochs** (`--ppo-epoch`)
- **Clipping parameter** (`--clip-param`)
- **Value loss coefficient** (`--value-loss-coef`)
- **Entropy coefficient** (`--entropy-coef`)
- **Gradient clipping** (`--max-grad-norm`)

---

#### **3.7. Self-Play Settings (`_get_selfplay_config`)**
For **training with self-play**:
- **Enable self-play** (`--use-selfplay`)
- **Algorithm choice** (`--selfplay-algorithm`)
- **Opponent selection** (`--n-choose-opponents`)
- **ELO rating initialization** (`--init-elo`)

---

#### **3.8. Save & Logging (`_get_save_config` and `_get_log_config`)**
- **Save interval** (`--save-interval`)
- **Logging interval** (`--log-interval`)

---

#### **3.9. Evaluation Settings (`_get_eval_config`)**
- **Enable evaluation** (`--use-eval`)
- **Parallel evaluation threads** (`--n-eval-rollout-threads`)
- **Evaluation frequency** (`--eval-interval`)
- **Number of episodes per evaluation** (`--eval-episodes`)

---

#### **3.10. Rendering Settings (`_get_render_config`)**
Render-specific settings for **policies and opponents**:
- **Render agent index** (`--render-index`)
- **Render opponent index** (`--render-opponent-index`)

---

### **4. Execution Flow (`if __name__ == "__main__"`)**
1. Calls **`get_config()`**, initializing the argument parser.
2. Parses command-line arguments (`all_args = parser.parse_args()`).
3. Stores parsed arguments in `all_args`, making them accessible for use in **training scripts**.

---

### **5. Summary**
#### **What It Does**  
This script provides a structured way to **configure a reinforcement learning training pipeline** via **command-line arguments**.

#### **Where It’s Used**  
- Likely part of a **larger AI training framework** where scripts like `train/<env>_runner.py` handle the actual training.

#### **Main Features**
✅ Defines **training parameters** (environment, algorithm, rollout settings).  
✅ Configures **network architecture** (MLP, RNN, activation functions).  
✅ Supports **self-play and PPO-specific settings**.  
✅ Manages **evaluation, logging, and model saving**.  

---

## [train_heading.sh](https://github.com/bakethi/LAG-Missionplanning/blob/9062b4f72e8568d5625ce0fe45f3342e56c97832/scripts/train_heading.sh)

```markdown
# Explanation of the Shell Script

This shell script is designed to run a reinforcement learning training process using the Proximal Policy Optimization (PPO) algorithm in a specific environment (`SingleControl`) within the JSBSim simulator. It configures various training parameters and runs the `train_jsbsim.py` script, which is responsible for executing the actual training.

## Script Breakdown

### 1. **Variable Initialization**
```bash
env="SingleControl"
scenario="1/heading"
algo="ppo"
exp="v1"
seed=5
```
- **env**: The environment to be used in the training process. In this case, the environment is set to `SingleControl`, which likely refers to a specific control configuration or task setup within the JSBSim simulation (possibly related to controlling a single aspect of the aircraft, like pitch or roll).
- **scenario**: Defines the specific task or scenario within the environment. The value `1/heading` suggests that the agent is tasked with controlling or optimizing the heading of the aircraft.
- **algo**: Specifies the reinforcement learning algorithm to use. Here, it is set to `ppo` (Proximal Policy Optimization), a popular algorithm for training reinforcement learning agents.
- **exp**: The name of the experiment. This can be used to organize and track different runs of the training process. In this case, the experiment is named `v1`.
- **seed**: A random seed value for ensuring the reproducibility of experiments. It is set to `5`, which ensures that the random initialization of weights and other stochastic elements during training will be consistent across runs with the same seed.

### 2. **Printing the Configuration**
```bash
echo "env is ${env}, scenario is ${scenario}, algo is ${algo}, exp is ${exp}, seed is ${seed}"
```
This line prints out the configuration settings for the current training run. It helps the user confirm that the script is using the correct parameters.

### 3. **Running the Python Script**
```bash
CUDA_VISIBLE_DEVICES=0 python train/train_jsbsim.py \
    --env-name ${env} --algorithm-name ${algo} --scenario-name ${scenario} --experiment-name ${exp} \
    --seed ${seed} --n-training-threads 1 --n-rollout-threads 32 --cuda \
    --log-interval 1 --save-interval 1 \
    --num-mini-batch 5 --buffer-size 3000 --num-env-steps 1e8 \
    --lr 3e-4 --gamma 0.99 --ppo-epoch 4 --clip-params 0.2 --max-grad-norm 2 --entropy-coef 1e-3 \
    --hidden-size "128 128" --act-hidden-size "128 128" --recurrent-hidden-size 128 --recurrent-hidden-layers 1 --data-chunk-length 8
```

This command executes the `train_jsbsim.py` script using Python, with several arguments passed to it. Here's a breakdown of the main arguments passed to `train_jsbsim.py`:

- **CUDA_VISIBLE_DEVICES=0**: This specifies that the training should use the first GPU device (device 0) for running the model, assuming a CUDA-compatible GPU is available.
- **python train/train_jsbsim.py**: This calls the Python script responsible for training the agent in the JSBSim environment. The script likely handles the logic for creating the environment, applying PPO, and managing the training process.
- **--env-name ${env}**: This argument passes the environment name (`SingleControl`) to the Python script. It tells the script which environment the agent will be interacting with during training.
- **--algorithm-name ${algo}**: This specifies the reinforcement learning algorithm to use (`ppo`), which will control how the agent learns from its interactions.
- **--scenario-name ${scenario}**: This defines the scenario to be used during training. The `1/heading` scenario likely represents a specific task related to controlling the heading of the aircraft in the JSBSim simulator.
- **--experiment-name ${exp}**: This sets the name of the experiment (`v1`) to help organize and track the results of the training.
- **--seed ${seed}**: Passes the random seed (`5`) to ensure reproducibility.
- **--n-training-threads 1**: This sets the number of threads used for training to 1.
- **--n-rollout-threads 32**: Specifies the number of threads used to collect experience from the environment. Higher values can speed up training by parallelizing experience collection.
- **--cuda**: This argument tells the script to use CUDA for GPU acceleration during training, provided a compatible GPU is available.
- **--log-interval 1**: This sets how often training statistics (such as rewards, loss) should be logged during training.
- **--save-interval 1**: This specifies how often the model should be saved during training.
- **--num-mini-batch 5**: This argument sets the number of mini-batches used for training at each step. PPO updates its policy using mini-batches of experience.
- **--buffer-size 3000**: Defines the size of the experience buffer, which holds past experiences collected during the training process.
- **--num-env-steps 1e8**: Specifies the total number of environment steps to be used during training. This is a measure of how many interactions the agent will have with the environment before the training finishes.
- **--lr 3e-4**: The learning rate for the PPO optimizer. It controls how much the model's parameters are updated during training.
- **--gamma 0.99**: The discount factor used for computing the value of future rewards. A value close to 1 means the agent will care more about long-term rewards.
- **--ppo-epoch 4**: The number of epochs PPO will run for each mini-batch of data.
- **--clip-params 0.2**: This is a hyperparameter for clipping in PPO, which controls how much the policy is allowed to change between updates.
- **--max-grad-norm 2**: This limits the gradient norm to 2 to prevent large updates that might destabilize training.
- **--entropy-coef 1e-3**: This coefficient controls the strength of the entropy regularization, encouraging exploration during training.
- **--hidden-size "128 128"**: Defines the size of the hidden layers in the neural network used by the PPO agent.
- **--act-hidden-size "128 128"**: Specifies the hidden layer sizes for the actor network, which is responsible for selecting actions.
- **--recurrent-hidden-size 128**: The size of the hidden state for recurrent layers if the agent uses a recurrent neural network (RNN).
- **--recurrent-hidden-layers 1**: The number of recurrent layers in the actor-critic model.
- **--data-chunk-length 8**: Defines the length of the chunks of data used in training (likely relevant to training efficiency).

## Interaction with `train_jsbsim.py`

- **`train_jsbsim.py`**: This Python script handles the core logic for training the agent within the JSBSim environment. It initializes the environment, implements the PPO algorithm, and manages the training loop.
    - The parameters passed via the command line (such as `env-name`, `algorithm-name`, `scenario-name`, etc.) will be received by the script and used to configure the environment, algorithm, and training process.
    - For example, the `env-name` will direct the script to use the `SingleControl` environment, and `algorithm-name` will set the agent to use PPO.
    - It likely interacts with other configurations defined within the Python script or imported modules, including `config.py`.

## Interaction with `config.py`

The `train_jsbsim.py` script is likely to import and use configuration settings from `config.py`. While the exact content of `config.py` is unknown, it's typical for such configuration files to define global settings for things like:
- **Environment configurations**: Default settings for environments used by the agent.
- **Algorithm parameters**: Default values for the reinforcement learning algorithm (PPO in this case).
- **Paths and directories**: Locations for saving models, logs, and data.
  
In essence, `config.py` might contain default values, while the shell script overrides or provides specific values for the current training run. The command-line arguments passed from the shell script will typically take precedence over any defaults in `config.py`.

## Conclusion

This shell script is used to launch the reinforcement learning training process with a set of specific parameters that dictate how the agent learns in a JSBSim environment. By using PPO, it trains the agent in a particular scenario (`1/heading`) and environment (`SingleControl`). The parameters are passed to `train_jsbsim.py`, which manages the interaction between the agent, the environment, and the training process, while the configuration in `config.py` provides default values that may be used throughout the script.
```