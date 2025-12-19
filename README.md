# NeuralNav: Autonomous Driving with Deep Q-Networks

NeuralNav is a Python-based simulation that demonstrates autonomous navigation using Reinforcement Learning. It features a custom-built 2D physics engine, a ray-casting sensor system, and a Deep Q-Network (DQN) agent that learns to navigate complex city maps from scratch.

## 🌟 Features

*   **Deep Q-Learning Agent**: Uses a neural network with Experience Replay and Target Networks for stable learning.
*   **Ray-Casting Sensors**: The car "sees" its environment using 7 configurable LIDAR-like rays.
*   **Interactive Setup**: Click-to-place interface for defining start positions and navigation goals.
*   **Real-time Visualization**: Watch the agent learn, explore, and improve its pathfinding in real-time.
*   **Model Persistence**: Save and load your trained neural network models to resume training later.
*   **Performance Metrics**: Live plotting of reward history and epsilon decay.

## 🛠️ Installation

1.  **Prerequisites**: Python 3.8+
2.  **Install Dependencies**:
    ```bash
    pip install numpy torch PyQt6
    ```
    *(Note: If you have a GPU, install the appropriate version of PyTorch for CUDA/ROCm)*

## 🚀 How to Run

Execute the main navigation script:
```bash
python citymap_navigation.py
```

## 🎮 User Manual

### 1. Setup Phase
When you launch the app, you are in **Setup Mode**:
1.  **Place Car**: Left-click anywhere on the map to set the car's **Start Position**.
2.  **Place Targets**: Left-click to place one or more **Targets** (Goals).
    *   The car will learn to navigate to Target 1 -> Target 2 -> Target 3, etc.
3.  **Finish**: Right-click to finalize setup. The "START" button will become enabled.

### 2. Training Phase
*   Press **SPACE** or click **▶ START** to begin the simulation.
*   The car will start exploring (high randomness initially) and gradually learn to follow the road.
*   **Reset**: Click "↺ RESET ALL" to clear the map and start over.

### 3. Save & Load
*   **Save Model**: Saves the current brain (neural network weights), optimizer state, and current map configuration to `last_brain.pth`.
*   **Load Model**: Loads the saved brain and restores the car/targets to their saved positions.

## 🧠 Under the Hood

### System Architecture
The application is built using **PyQt6** for the GUI and **PyTorch** for the AI backend.

1.  **Sensors**: The car uses 7 rays spread across a 140° Field of View. Each ray measures the distance to obstacles (road vs wall).
2.  **State Vector (Inputs)**:
    *   7 Sensor readings (normalized 0-1)
    *   Angle to Target
    *   Distance to Target
3.  **Action Space (Outputs)**:
    *   0: Turn Left
    *   1: Go Straight
    *   2: Turn Right
    *   3: Sharp Left
    *   4: Sharp Right

### Reinforcement Learning Hyperparameters
The agent uses a **Double DQN** architecture with **Prioritized Experience Replay**.

| Parameter | Value | Description |
| :--- | :--- | :--- |
| **Gamma** | 0.98 | Discount factor (focus on long-term rewards) |
| **Batch Size** | 128 | Memories sampled per training step |
| **Learning Rate** | 0.001 | Optimizer step size (Adam) |
| **Tau** | 0.005 | Soft update rate for Target Network |
| **Epsilon Decay** | 0.9999 | Exploration decay rate |

### Physics Configuration
*   **Car Speed**: 5 pixels/frame
*   **Sensor Range**: 80 pixels
*   **Turn Speed**: 5 degrees/frame (Normal), 15 degrees/frame (Sharp)

## 📁 File Structure
*   `citymap_navigation.py`: Main application entry point, GUI, and Physics engine.
*   `ai.py`: (Legacy) Standalone DQN implementation reference.
*   `map.py`: (Legacy) Kivy-based implementation reference.
*   `city_map.png/jpg`: The training environment maps.
