# 🧠 FlappyBird-DQN-Agent

A Deep Reinforcement Learning project where an AI agent learns to play Flappy Bird using Deep Q-Networks (DQN) and PyTorch.

---

# 🚀 Project Overview

This project implements a Deep Q-Network (DQN) agent that learns how to play Flappy Bird through trial and error.

The agent:
- observes the game environment
- predicts Q-values using a neural network
- stores experiences in replay memory
- improves over time using reinforcement learning

After thousands of training interactions, the agent gradually learns survival strategies and improves gameplay performance.

---

# 🔥 Features

✅ Deep Q-Network (DQN)  
✅ Experience Replay Buffer  
✅ ε-Greedy Exploration Strategy  
✅ Target Network Synchronization  
✅ Reward Optimization  
✅ PyTorch Implementation  
✅ Configurable Hyperparameters using YAML  

---

# 🛠️ Technologies Used

- Python
- PyTorch
- Gymnasium
- flappy-bird-gymnasium
- NumPy

---

# 📂 Project Structure

```bash
agent.py                 # Main training/testing logic
DQN.py                   # Neural network architecture
experience_replay.py     # Replay memory implementation
parameter.yaml           # Hyperparameters configuration
game_flappy_birds.py     # Manual gameplay environment
