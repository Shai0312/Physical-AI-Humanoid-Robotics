---
title: Skill Learning Approaches
---

# Skill Learning Approaches

This chapter explores various approaches to learning manipulation skills for humanoid robots, from classical programming to modern machine learning techniques.

## Classical Programming vs. Learning Approaches

### Traditional Programming
Classical approaches to manipulation programming involve explicit programming of every action:

```python
def pick_and_place_object(target_object):
    """Traditional programmed approach to pick and place"""
    # Move to pre-grasp position
    move_to_position(calculate_pre_grasp_position(target_object))

    # Approach object
    move_to_position(calculate_grasp_position(target_object))

    # Execute grasp
    close_gripper(target_object.grasp_width)

    # Lift object
    move_to_position(calculate_lift_position(target_object))

    # Transport to destination
    move_to_position(destination_position)

    # Release object
    open_gripper()

    # Return to neutral position
    move_to_position(neutral_position)
```

### Learning-Based Approaches
Learning approaches allow robots to acquire skills through experience:

- **Learning from Demonstration (LfD)**: Learning by observing human demonstrations
- **Reinforcement Learning (RL)**: Learning through trial and error with rewards
- **Imitation Learning**: Imitating expert behaviors
- **Self-Supervised Learning**: Learning without explicit supervision

## Learning from Demonstration (LfD)

### Kinesthetic Teaching
Physical demonstration of tasks:

```python
class KinestheticTeacher:
    def __init__(self, robot):
        self.robot = robot
        self.recorder = TrajectoryRecorder()
        self.low_stiffness_controller = LowStiffnessController()

    def record_demonstration(self, task_name):
        """Record human demonstration through physical guidance"""
        # Set robot to low stiffness mode
        self.low_stiffness_controller.enable()

        print(f"Please demonstrate: {task_name}")

        # Record joint positions during demonstration
        self.recorder.start_recording()
        input("Press Enter when demonstration is complete...")
        self.recorder.stop_recording()

        # Save demonstration for later learning
        demonstration = self.recorder.get_trajectory()
        self.save_demonstration(task_name, demonstration)

        # Return to normal stiffness
        self.low_stiffness_controller.disable()

        return demonstration
```

### Video-Based Learning
Learning from video demonstrations:

```python
import cv2
import torch

class VideoBasedLearner:
    def __init__(self):
        self.vision_model = VisionTransformer()
        self.action_predictor = ActionPredictionNetwork()

    def learn_from_video(self, video_path, task_description):
        """Learn manipulation skill from video demonstration"""
        # Extract frames from video
        frames = self.extract_frames(video_path)

        # Process frames through vision model
        visual_features = []
        for frame in frames:
            features = self.vision_model(frame)
            visual_features.append(features)

        # Learn mapping from visual features to actions
        self.action_predictor.train(visual_features, task_description)

        return self.action_predictor
```

## Reinforcement Learning for Manipulation

### Deep Q-Network (DQN) for Grasping
Using DQN for grasp selection:

```python
import torch
import torch.nn as nn
import numpy as np

class GraspDQN(nn.Module):
    def __init__(self, state_dim, action_dim):
        super().__init__()
        self.state_encoder = nn.Sequential(
            nn.Linear(state_dim, 256),
            nn.ReLU(),
            nn.Linear(256, 256),
            nn.ReLU(),
            nn.Linear(256, 128),
            nn.ReLU()
        )

        self.q_network = nn.Linear(128, action_dim)

    def forward(self, state):
        features = self.state_encoder(state)
        q_values = self.q_network(features)
        return q_values

class GraspRLAgent:
    def __init__(self, state_dim, action_dim):
        self.q_network = GraspDQN(state_dim, action_dim)
        self.target_network = GraspDQN(state_dim, action_dim)
        self.optimizer = torch.optim.Adam(self.q_network.parameters())
        self.replay_buffer = ReplayBuffer(capacity=100000)

    def select_action(self, state, epsilon=0.1):
        """Select grasp action using epsilon-greedy policy"""
        if np.random.random() < epsilon:
            return np.random.randint(0, self.action_dim)

        with torch.no_grad():
            q_values = self.q_network(torch.FloatTensor(state))
            return q_values.argmax().item()

    def train_step(self, batch_size=32):
        """Perform one training step"""
        if len(self.replay_buffer) < batch_size:
            return

        batch = self.replay_buffer.sample(batch_size)
        states, actions, rewards, next_states, dones = batch

        current_q_values = self.q_network(states).gather(1, actions.unsqueeze(1))

        with torch.no_grad():
            next_q_values = self.target_network(next_states).max(1)[0]
            target_q_values = rewards + (0.99 * next_q_values * (1 - dones))

        loss = nn.MSELoss()(current_q_values.squeeze(), target_q_values)

        self.optimizer.zero_grad()
        loss.backward()
        self.optimizer.step()
```

### Actor-Critic Methods
Using actor-critic for continuous control:

```python
class ActorCritic(nn.Module):
    def __init__(self, state_dim, action_dim):
        super().__init__()

        # Shared feature extractor
        self.feature_extractor = nn.Sequential(
            nn.Linear(state_dim, 256),
            nn.ReLU(),
            nn.Linear(256, 256),
            nn.ReLU()
        )

        # Actor network (policy)
        self.actor = nn.Sequential(
            nn.Linear(256, 256),
            nn.ReLU(),
            nn.Linear(256, action_dim),
            nn.Tanh()  # Actions in [-1, 1]
        )

        # Critic network (value function)
        self.critic = nn.Sequential(
            nn.Linear(256, 256),
            nn.ReLU(),
            nn.Linear(256, 1)
        )

    def forward(self, state):
        features = self.feature_extractor(state)
        action = self.actor(features)
        value = self.critic(features)
        return action, value

class ManipulationPPO:
    def __init__(self, state_dim, action_dim):
        self.actor_critic = ActorCritic(state_dim, action_dim)
        self.optimizer = torch.optim.Adam(self.actor_critic.parameters())

    def compute_loss(self, states, actions, advantages, old_log_probs):
        """Compute PPO loss"""
        new_actions, values = self.actor_critic(states)
        new_log_probs = self.compute_log_probs(new_actions, actions)

        # Policy loss
        ratio = torch.exp(new_log_probs - old_log_probs)
        surr1 = ratio * advantages
        surr2 = torch.clamp(ratio, 0.8, 1.2) * advantages
        policy_loss = -torch.min(surr1, surr2).mean()

        # Value loss
        value_loss = nn.MSELoss()(values.squeeze(), advantages)

        total_loss = policy_loss + 0.5 * value_loss
        return total_loss
```

## Imitation Learning

### Behavioral Cloning
Learning to imitate expert demonstrations:

```python
class BehavioralCloning:
    def __init__(self, state_dim, action_dim):
        self.policy_network = nn.Sequential(
            nn.Linear(state_dim, 256),
            nn.ReLU(),
            nn.Linear(256, 256),
            nn.ReLU(),
            nn.Linear(256, action_dim)
        )
        self.optimizer = torch.optim.Adam(self.policy_network.parameters())

    def train(self, expert_states, expert_actions):
        """Train policy to imitate expert actions"""
        for epoch in range(100):
            for batch_states, batch_actions in self.get_batches(expert_states, expert_actions):
                predicted_actions = self.policy_network(batch_states)
                loss = nn.MSELoss()(predicted_actions, batch_actions)

                self.optimizer.zero_grad()
                loss.backward()
                self.optimizer.step()

    def get_action(self, state):
        """Get action from learned policy"""
        with torch.no_grad():
            return self.policy_network(torch.FloatTensor(state))
```

### Generative Adversarial Imitation Learning (GAIL)
Learning from demonstrations without explicit reward signals:

```python
class GAILDiscriminator(nn.Module):
    def __init__(self, state_dim, action_dim):
        super().__init__()
        self.network = nn.Sequential(
            nn.Linear(state_dim + action_dim, 256),
            nn.ReLU(),
            nn.Linear(256, 256),
            nn.ReLU(),
            nn.Linear(256, 1),
            nn.Sigmoid()  # Probability that trajectory is expert-like
        )

    def forward(self, state, action):
        return self.network(torch.cat([state, action], dim=-1))

class GAILLearner:
    def __init__(self, state_dim, action_dim):
        self.policy = ActorCritic(state_dim, action_dim)
        self.discriminator = GAILDiscriminator(state_dim, action_dim)
        self.policy_optimizer = torch.optim.Adam(self.policy.parameters())
        self.discriminator_optimizer = torch.optim.Adam(self.discriminator.parameters())

    def compute_reward(self, state, action):
        """Compute reward based on discriminator output"""
        with torch.no_grad():
            prob_expert = self.discriminator(state, action)
            # Convert to reward (log probability)
            reward = torch.log(prob_expert + 1e-8) - torch.log(1 - prob_expert + 1e-8)
            return reward
```

## Few-Shot Learning for New Skills

### Meta-Learning Approaches
Learning to learn new manipulation skills quickly:

```python
class MAMLLearner:
    def __init__(self, state_dim, action_dim):
        self.policy = nn.Sequential(
            nn.Linear(state_dim, 256),
            nn.ReLU(),
            nn.Linear(256, action_dim)
        )

    def adapt_to_new_task(self, new_task_data, num_updates=5):
        """Adapt policy to new task with few examples"""
        # Inner loop: adapt to new task
        adapted_policy = copy.deepcopy(self.policy)
        optimizer = torch.optim.Adam(adapted_policy.parameters())

        for _ in range(num_updates):
            loss = self.compute_loss(adapted_policy, new_task_data)
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()

        return adapted_policy
```

### Transfer Learning
Transferring knowledge from learned skills to new tasks:

```python
class SkillTransfer:
    def __init__(self, pre_trained_skills):
        self.skills = pre_trained_skills
        self.skill_selector = SkillSelector()
        self.adaptation_network = SkillAdaptationNetwork()

    def solve_new_task(self, task_description):
        """Solve new task by adapting existing skills"""
        # Select most relevant skills
        relevant_skills = self.skill_selector.select(task_description)

        # Adapt selected skills to new task
        adapted_skills = []
        for skill in relevant_skills:
            adapted = self.adaptation_network.adapt(skill, task_description)
            adapted_skills.append(adapted)

        # Combine adapted skills to solve task
        return self.execute_skill_sequence(adapted_skills)
```

## Multi-Modal Learning

### Vision-Language-Action Integration
Integrating multiple modalities for skill learning:

```python
class VisionLanguageActionLearner:
    def __init__(self):
        self.vision_encoder = VisionTransformer()
        self.language_encoder = LanguageTransformer()
        self.action_decoder = ActionDecoder()
        self.fusion_network = MultiModalFusion()

    def learn_from_instruction(self, image, instruction):
        """Learn skill from visual input and natural language instruction"""
        # Encode visual input
        visual_features = self.vision_encoder(image)

        # Encode language instruction
        language_features = self.language_encoder(instruction)

        # Fuse modalities
        fused_features = self.fusion_network(visual_features, language_features)

        # Decode action sequence
        action_sequence = self.action_decoder(fused_features)

        return action_sequence
```

## Learning in Simulation to Reality

### Domain Randomization
Training in varied simulation environments:

```python
class DomainRandomization:
    def __init__(self, base_environment):
        self.base_env = base_environment
        self.randomization_params = {
            'object_size': (0.05, 0.2),
            'friction': (0.1, 1.0),
            'mass': (0.1, 2.0),
            'lighting': (0.1, 2.0)
        }

    def randomize_environment(self):
        """Randomize environment parameters"""
        random_params = {}
        for param, (min_val, max_val) in self.randomization_params.items():
            random_params[param] = np.random.uniform(min_val, max_val)

        return self.base_env.clone_with_params(random_params)
```

### Sim-to-Real Transfer Techniques
Methods to improve simulation-to-reality transfer:

```python
class SimToRealTransfer:
    def __init__(self):
        self.simulator = PhysicsSimulator()
        self.real_robot = RealRobot()
        self.system_id = SystemIdentifier()

    def improve_transfer(self):
        """Improve sim-to-real transfer through system identification"""
        # Collect data from real robot
        real_data = self.collect_real_data()

        # Identify system parameters
        params = self.system_id.identify(real_data)

        # Update simulator with identified parameters
        self.simulator.update_parameters(params)

        # Retrain policy in updated simulator
        self.train_policy_in_sim()
```

## Evaluation and Validation

### Skill Performance Metrics
Quantitative measures for learned skills:

```python
class SkillEvaluator:
    def __init__(self):
        self.success_rate = 0.0
        self.execution_time = 0.0
        self.energy_efficiency = 0.0
        self.safety_metrics = {}

    def evaluate_skill(self, learned_skill, test_tasks):
        """Evaluate learned skill on test tasks"""
        results = {
            'success_rate': 0,
            'average_time': 0,
            'efficiency': 0,
            'robustness': 0
        }

        total_success = 0
        total_time = 0

        for task in test_tasks:
            success, execution_time = self.execute_task(learned_skill, task)
            if success:
                total_success += 1
                total_time += execution_time

        results['success_rate'] = total_success / len(test_tasks)
        results['average_time'] = total_time / total_success if total_success > 0 else float('inf')

        return results
```

## Best Practices

1. **Curriculum Learning**: Start with simple tasks before complex ones
2. **Safety-First**: Implement safety constraints during learning
3. **Data Efficiency**: Use techniques to maximize learning from limited data
4. **Robustness**: Test learned skills under various conditions
5. **Human-in-the-Loop**: Incorporate human feedback during learning

## Next Steps

In the following chapter, we'll explore hardware integration, covering component selection, assembly procedures, and calibration techniques necessary for implementing learned skills on real humanoid robots.