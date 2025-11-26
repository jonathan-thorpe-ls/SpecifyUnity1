# Implementation Plan: Basic Robot Balance and Standing

**Branch**: `001-basic-balance` | **Date**: 2025-11-26 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `specs/001-basic-balance/spec.md`

## Summary

Implement the foundation curriculum stage for ML-based robot locomotion training. Robot agents learn to maintain upright standing posture using physics-based joint force application, transitioning from basic standing stability through crouch recovery to balance under external disturbances. This establishes the baseline capability required for all future locomotion behaviors per Constitution Principle IV (Iterative Training).

## Technical Context

**Language/Version**: C# 9.0+ (Unity scripts), Python 3.10+ (training orchestration)  
**Primary Dependencies**: Unity ML-Agents Toolkit 3.0+, Unity 2022.3 LTS, PyTorch (via ML-Agents)  
**Storage**: Local filesystem for training checkpoints, model weights (ONNX format), configuration files (YAML)  
**Testing**: Unity Test Framework (PlayMode tests), Python pytest for training scripts  
**Target Platform**: Unity Editor (training), Windows/Linux/macOS (development), potential deployment to standalone builds  
**Project Type**: Unity project with ML training pipeline  
**Performance Goals**: 60 FPS during training visualization, 100+ parallel training environments, <50ms inference time per agent decision  
**Constraints**: Deterministic physics simulation required (Constitution Principle III), training must complete within 5M timesteps, <5% policy variance across identical seeds  
**Scale/Scope**: Single robot model initially, 3 robot variants for generalization testing, ~2K lines C# agent code, ~500 lines Python training orchestration

## Constitution Check

*GATE: Must pass before implementation begins*

### ✅ Principle I: Physics-Based Learning
- All movement achieved through ArticulationBody joint forces
- No Transform.position manipulation or teleportation
- Unity PhysX engine with proper colliders and rigidbodies configured

### ✅ Principle II: Modular Architecture
- Agent behavior (C# script) separate from robot model (prefab)
- Reward function configurable without code changes
- Training configuration externalized to YAML files
- Robot models swappable via prefab references

### ✅ Principle III: Reproducibility (NON-NEGOTIABLE)
- Random seed control for Unity Random, ML-Agents, and physics
- Unity version locked (2022.3 LTS), ML-Agents version locked (3.0.x)
- Training configs versioned with checkpoints
- Deterministic physics timestep and solver iterations configured

### ✅ Principle IV: Iterative Training
- This feature IS the first curriculum stage (Foundation: Basic balance)
- Success criteria must be met before progressing to next stage
- Curriculum parameters defined in config files

### ✅ Principle V: Observable Behavior
- TensorBoard integration for training metrics
- Real-time debug visualization (joint forces, COM, balance indicators)
- Episode metrics logged (duration, reward, fall count)
- Checkpoints saved every 500k steps

## Project Structure

### Documentation (this feature)

```text
specs/001-basic-balance/
├── plan.md              # This file
├── spec.md              # Feature specification (completed)
├── checklists/
│   └── requirements.md  # Quality checklist (completed)
└── tasks.md             # Task breakdown (to be generated)
```

### Source Code (Unity project at repository root)

```text
Assets/
├── RoboWalker/
│   ├── Agents/
│   │   ├── BalanceAgent.cs           # Main ML-Agent behavior script
│   │   └── Observations/
│   │       ├── JointObserver.cs      # Joint angle/velocity observations
│   │       └── BalanceObserver.cs    # COM, torso orientation observations
│   ├── Environment/
│   │   ├── TrainingGround.cs         # Training arena manager
│   │   ├── EpisodeManager.cs         # Episode lifecycle control
│   │   └── ExternalForceApplicator.cs # Random force disturbances
│   ├── Rewards/
│   │   ├── PostureReward.cs          # Upright posture reward component
│   │   ├── BalanceReward.cs          # Stability reward component
│   │   └── EnergyPenalty.cs          # Energy efficiency penalty
│   ├── Configuration/
│   │   └── BalanceTrainingConfig.cs  # ScriptableObject for config
│   ├── Models/
│   │   └── RobotPrefabs/
│   │       ├── BasicBiped.prefab     # Primary training robot
│   │       ├── HeavyVariant.prefab   # +20% mass for generalization
│   │       └── LightVariant.prefab   # -20% mass for generalization
│   ├── Scenes/
│   │   ├── BalanceTraining.unity     # Main training scene
│   │   └── BalanceEvaluation.unity   # Evaluation/testing scene
│   └── Visualization/
│       ├── DebugDrawer.cs            # Real-time debug rendering
│       └── MetricsDisplay.cs         # On-screen training stats
├── Tests/
│   ├── PlayMode/
│   │   ├── BalanceAgentTests.cs      # Agent behavior tests
│   │   ├── RewardTests.cs            # Reward calculation tests
│   │   └── EpisodeTests.cs           # Episode lifecycle tests
│   └── EditMode/
│       └── ConfigurationTests.cs     # Config validation tests
└── ML-Training/
    ├── config/
    │   ├── balance_training.yaml     # ML-Agents trainer config
    │   └── curriculum.yaml           # Curriculum progression config
    ├── models/
    │   └── checkpoints/              # Training checkpoint storage
    ├── results/
    │   └── tensorboard/              # TensorBoard logs
    └── scripts/
        ├── train.py                  # Training orchestration script
        ├── evaluate.py               # Model evaluation script
        └── reproduce.py              # Reproducibility validation script

ProjectSettings/                      # Unity project settings (physics config)
Packages/
├── manifest.json                     # Unity package dependencies (ML-Agents)
└── packages-lock.json                # Locked dependency versions
```

**Structure Decision**: Unity game engine project structure with ML-Agents package integration. C# scripts in Assets/RoboWalker/ organize by architectural layer (Agents, Environment, Rewards, Configuration per Modular Architecture principle). Python training scripts in Assets/ML-Training/ separate training orchestration from Unity runtime code. Tests directory follows Unity Test Framework conventions.

## Implementation Phases

### Phase 0: Project Setup
- Initialize Unity project with ML-Agents package
- Configure deterministic physics settings
- Create project folder structure
- Set up Python virtual environment for training

### Phase 1: Core Agent & Environment (User Story 1 - P1)
- Implement BalanceAgent with observation collection
- Create training environment and episode management
- Implement basic reward function for standing
- Configure ML-Agents training parameters

### Phase 2: Crouch Recovery (User Story 2 - P2)
- Add pose randomization to episode start
- Extend reward function for transition stability
- Implement curriculum stage progression

### Phase 3: External Forces (User Story 3 - P3)
- Implement force application system
- Add robust balance reward components
- Tune difficulty progression

### Phase 4: Validation & Generalization
- Create evaluation scene and scripts
- Test with robot variants
- Validate reproducibility
- Document training results

## Complexity Tracking

No constitution violations requiring justification. All complexity is inherent to ML training systems:
- ML-Agents framework: Required for reinforcement learning training
- Curriculum learning: Mandated by Constitution Principle IV
- Multiple reward components: Necessary to shape complex balance behavior
- Deterministic physics config: Mandated by Constitution Principle III

## Dependencies & Assumptions

### External Dependencies
- Unity 2022.3 LTS (or newer) installed
- Unity ML-Agents Toolkit 3.0+ package available
- Python 3.10+ with pip for ML-Agents Python package
- Git LFS for storing model files and robot FBX assets

### Assumptions
- Robot FBX model with properly rigged joints exists or will be created
- Developer has basic Unity editor experience
- Training will run on machine with GPU support (CPU training feasible but slower)
- Training visualization acceptable at reduced quality/resolution for performance

### Risks & Mitigations
- **Risk**: Physics instability with complex joint configurations  
  **Mitigation**: Start with simple 2-3 joint robot, validate stability before adding complexity

- **Risk**: Reward function may not produce desired behavior  
  **Mitigation**: Iterative reward tuning with visual debugging, start with sparse rewards

- **Risk**: Training may not converge within 5M timesteps  
  **Mitigation**: Curriculum approach with incremental difficulty, hyperparameter tuning

- **Risk**: Reproducibility may fail due to floating-point variance  
  **Mitigation**: Unity deterministic physics mode, locked random seeds, validation tests

## Success Validation

Implementation complete when:
1. All acceptance scenarios from spec.md pass in evaluation episodes
2. Success criteria SC-001 through SC-008 are met
3. Constitution Principles I-V compliance verified
4. All Unity PlayMode tests pass
5. Training reproducibility validated with reproduce.py script
