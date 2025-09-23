# Tilted Walking

## Overview
This project implements a reinforcement learning environment where an AI agent learns to balance on a tightrope while being subjected to random wind forces.

## Components

### Physics Engine (Walker Class)
- Simulates a box-shaped walker with realistic physics
- Models gravity, center of mass shifts, and angular momentum
- Responds to wind forces that create destabilizing torque
- Falls when tilt angle exceeds 90 degrees

### Environment (TightropeEnv)
- Gymnasium-compatible RL environment
- **State Space**: Walker's angle, angular velocity, and center of mass position
- **Action Space**: 3 discrete actions (lean left, center, lean right)
- **Rewards**: +1 for each step survived, -100 for falling

### Learning Agent (QLearningAgent)
- Uses Q-learning algorithm with discretized state space
- Features exploration-exploitation balance with decaying epsilon
- Learns optimal balance strategies through trial and error
- Discretizes continuous state into manageable bins for tabular learning

## Training Process
The agent trains for 20,000 episodes, gradually learning to:
1. Counteract wind forces by shifting its center of mass
2. Maintain stable angular velocity
3. Make quick corrective actions to prevent falling
4. Survive for increasingly longer periods on the tightrope

## Results
After training, the agent demonstrates learned balancing behavior and can survive significantly longer than random actions, showcasing effective reinforcement learning in a physics-based environment.
