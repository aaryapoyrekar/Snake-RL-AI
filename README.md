# 🐍 Snake Game with Reinforcement Learning (Deep Q-Learning)

This project implements the classic **Snake Game** 🐍 where the snake learns to play using **Reinforcement Learning** (Deep Q-Learning).  
It uses **PyTorch** for building and training the Q-network, and **Pygame** for rendering the game environment.

---

## 🎮 Features
- Classic Snake Game built in **Pygame**
- AI agent trained with **Deep Q-Learning**
- Dynamic reward system for survival, food, and collisions
- Snake grows in size when it eats food
- Training progress visualized with **Matplotlib** graphs
- Modular code:
  - `game.py` → Snake game environment  
  - `agent.py` → RL agent and training loop  
  - `model.py` → Neural network & Q-learning trainer  
  - `helper.py` → Plotting training scores  

---

## 🛠️ Tech Stack
- **Python 3.12**
- [PyTorch](https://pytorch.org/) (Neural Network & Q-learning)
- [Pygame](https://www.pygame.org/) (Game environment)
- [Matplotlib](https://matplotlib.org/) (Training graphs)
- [NumPy](https://numpy.org/)

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/aaryapoyrekar/Snake-RL-AI.git
   cd Snake-RL-AI
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Linux/Mac
   .venv\Scripts\activate      # On Windows
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the training:
   ```bash
   python agent.py
   ```

## 📊 Training Progress

During training, the agent’s score and mean score are plotted using Matplotlib:

- **Blue line** → Individual game score  
- **Orange line** → Mean score trend  

---

## 🏆 Results
- Snake learns to survive longer with each game  
- AI avoids collisions and actively seeks food  
- Performance improves as training progresses  

---

## 🤝 Contributing
Pull requests are welcome! Feel free to open issues for suggestions or improvements.


