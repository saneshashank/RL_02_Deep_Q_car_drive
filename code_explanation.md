# Deep Dive: Autonomous Car Implementation

This document breaks down the architecture and logic of `citymap_assignment.py`. This is a complete **Deep Q-Network (DQN)** implementation coupled with a custom 2D physics engine.

## 1. System Architecture

The simulation is built on three main pillars: the **Interface (GUI)**, the **Agent (Brain)**, and the **Neural Network**.

```mermaid
graph TD
    subgraph "PyQt6 Application (NeuralNavApp)"
        GUI[Game Loop] -->|Trigger 60FPS| Step[Simulation Step]
        Step -->|Update| Visuals[Draw Car & Sensors]
    end

    subgraph "The Agent (CarBrain)"
        Step -->|1. Get State| Sensors[Ray Casting Logic]
        Step -->|2. Decide| Policy[Greedy Strategy]
        Step -->|3. Act| Physics[Update Position]
        Step -->|4. Learn| Optimize[Training Step]
    end

    subgraph "Neural Network (DrivingDQN)"
        Policy -->|State Vector| Model[Forward Pass]
        Model -->|Q-Values| Policy
        Optimize -->|Batch Data| Model
    end
```

## 2. The Physics of Perception (Inputs)

The most critical part of the autonomous agent is how it perceives the world. It does not "see" the image like a human; it "feels" the world through ray-casting.

### The Sensor Array (`get_state`)
The car emits **7 rays** spread across a specific arc. We optimized this from a narrow 120° to a wide **140°** field.

```mermaid
graph TD
    Car((Car)) -- "-70°" --> Ray1[Sensor 1]
    Car -- "-46°" --> Ray2[Sensor 2]
    Car -- "-23°" --> Ray3[Sensor 3]
    Car -- "  0°" --> Ray4[Sensor 4]
    Car -- "+23°" --> Ray5[Sensor 5]
    Car -- "+46°" --> Ray6[Sensor 6]
    Car -- "+70°" --> Ray7[Sensor 7]
    
    Ray1 -->|Pixel Brightness| Input[Input Vector]
    Ray4 -->|Pixel Brightness| Input
    Ray7 -->|Pixel Brightness| Input
    
    Target[Target Info] -->|Angle Diff| Input
    Target -->|Distance| Input
```

**The Input Vector (9 Values):**
1.  **Sensor 1 (Left)**: `0.0` (Wall) to `1.0` (Road)
2.  **Sensor 2**: ...
3.  **Sensor 3**: ...
4.  **Sensor 4 (Center)**: Look-ahead
5.  **Sensor 5**: ...
6.  **Sensor 6**: ...
7.  **Sensor 7 (Right)**: ...
8.  **Orientation**: `(TargetAngle - CarAngle)` normalized.
9.  **Distance**: How far to the goal?

## 3. The Reinforcement Learning Loop

The agent uses a **Prioritized Experience Replay** mechanism. It doesn't just remember everything equally; it specifically remembers "successes" to learn faster.

```mermaid
sequenceDiagram
    participant Car as Car (Agent)
    participant Mem as Memory (Buffer)
    participant Net as Policy Net
    participant Target as Target Net

    Note over Car, Net: Interaction Step
    Car->>Net: Current State
    Net-->>Car: Predicted Best Action (Q-Value)
    Car->>Car: Execute Action (Move)
    Car->>Car: Calculate Reward (+/-)
    
    alt Reward > 0 (Success)
        Car->>Mem: Store in Priority Queue
    else Reward <= 0 (Routine)
        Car->>Mem: Store in Normal Queue
    end

    Note over Car, Net: Optimization Step
    Car->>Mem: Sample Batch (More successes!)
    Mem-->>Car: 128 Experiences
    Car->>Net: Calculate Loss vs Targets
    Car->>Net: Backpropagate (Update Weights)
    
    Note over Net, Target: Soft Update
    Net->>Target: Transfer 0.5% of weights (Tau)
```

### Key Parameter Tweaks
We modified these values to stabilize training:
*   **`SENSOR_DIST` (20 -> 80)**: The rays are now long enough to detect corners well before the car hits them.
*   **`GAMMA` (0.9 -> 0.98)**: The "discount factor". A higher value makes the car care more about the *final* destination than immediate small rewards.
*   **`BATCH_SIZE` (64 -> 128)**: The brain now reflects on more past memories at once, smoothing out the learning curve.

## 4. The Brain (Neural Network)

The underlying "brain" is a simple but effective Multi-Layer Perceptron (MLP).

*   **Input Layer (9)**: The 9 sensor/state values.
*   **Hidden 1 (128)**: Feature extraction (e.g., "Wall on left AND Target on right").
*   **Hidden 2 (256)**: Complex reasoning.
*   **Hidden 3 (128)**: High-level strategy.
*   **Output Layer (5)**: The 5 possible actions.

Every frame, the network outputs 5 scores. If `Output[0]` is the highest, the car turns Left.
