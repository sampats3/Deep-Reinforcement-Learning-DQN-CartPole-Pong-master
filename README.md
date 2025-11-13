#  Deep Reinforcement Learning – DQN on CartPole & Pong

This project implements **Deep Q-Learning (DQN)** using **PyTorch** and **OpenAI Gym**, featuring a custom fine-grained **data logging framework** for analyzing agent behavior across training episodes.

<img width="851" height="570" alt="cartpole_learning_curve" src="https://github.com/user-attachments/assets/6f0a521a-0118-421b-bcc9-14cb2ea9e0ac" />
<img width="891" height="490" alt="pong_training_progress" src="https://github.com/user-attachments/assets/75fa644c-c52a-4e75-9a92-f65a68291510" />



---

##  Project Overview
- **CartPole-v1**: Low-dimensional control environment.
- **Pong-v5**: High-dimensional visual environment using CNNs.
- **Goal**: Measure how RL agents allocate time between understanding, exploration, and exploitation.

---

##  Features
- DQN with **Experience Replay** and **Target Network**
- Custom **event-driven data logging** (environment, action, learning, and reward events)
- Comparative analysis between **state-based** and **image-based** RL
- Quantitative behavior insights (exploration vs exploitation)

---

##  Results Summary
| Environment | Episodes | Avg Reward | Learning Time | Framework |
|--------------|-----------|-------------|----------------|------------|
| CartPole-v1 | 200 | 110 | ~3h 20m | Google Colab |
| Pong-v5 | 2 | -21 | — | Google Colab |

---

##  Paper
Full research paper: [`Dqn_learning_1_.pdf`](Dqn_learning_1_.pdf)

---

##  Requirements
```bash
pip install -r requirements.txt

