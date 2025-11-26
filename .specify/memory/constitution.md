<!--
SYNC IMPACT REPORT
==================
Version Change: 0.0.0 → 1.0.0
Change Type: Initial ratification
Ratified: 2025-11-26

Principles Defined:
- I. Physics-Based Learning: ML agents learn through physics simulation and force application
- II. Modular Architecture: Separate concerns (physics, ML, visualization, configuration)
- III. Reproducibility (NON-NEGOTIABLE): Deterministic training and evaluation with seed control
- IV. Iterative Training: Curriculum-based learning from simple to complex behaviors
- V. Observable Behavior: Comprehensive logging, visualization, and metrics tracking

Templates Status:
✅ plan-template.md - Aligned (Unity project structure, ML training requirements)
✅ spec-template.md - Aligned (user stories approach works for training scenarios)
✅ tasks-template.md - Aligned (phase-based approach suits ML pipeline development)

Follow-up TODOs: None - all placeholders resolved
-->

# RoboWalker ML Constitution

## Core Principles

### I. Physics-Based Learning

All robot locomotion MUST be achieved through realistic physics simulation. Agents learn by applying forces to joints and responding to physical feedback (collisions, balance, momentum). No teleportation, no artificial movement shortcuts. Training environments MUST use Unity's physics engine with appropriate colliders, rigidbodies, and joint configurations. This ensures learned behaviors transfer to realistic scenarios and obey physical laws.

**Rationale**: Mimicking toddler learning requires authentic physics constraints. Shortcuts produce brittle, unrealistic behaviors that fail in novel situations.

### II. Modular Architecture

System components MUST be independently testable and loosely coupled:
- **Physics Layer**: Joint controllers, collider management, force application
- **ML Layer**: Agent policies, reward functions, observation processing
- **Visualization Layer**: Debug rendering, training metrics display
- **Configuration Layer**: Hyperparameters, model architectures, training scenarios

Each module MUST have clear interfaces and can be modified without cascading changes. New robot models MUST be addable without core system changes.

**Rationale**: Experimentation with different robot designs, training algorithms, and reward functions requires flexibility. Tight coupling prevents rapid iteration.

### III. Reproducibility (NON-NEGOTIABLE)

Every training run MUST be fully reproducible given the same seed and configuration. This requires:
- Explicit random seed control for Unity physics, ML-Agents, and all stochastic processes
- Version-locked dependencies (Unity version, ML-Agents version, model architecture)
- Serialized training configurations (YAML/JSON) stored with trained models
- Deterministic physics simulation settings

Training results MUST NOT vary between runs with identical seeds. Any non-determinism MUST be documented and justified.

**Rationale**: Scientific validity, debugging, and incremental improvements depend on isolating variables. Non-reproducible results waste resources and obscure progress.

### IV. Iterative Training

Robot training MUST follow curriculum-based progression:
1. **Foundation**: Basic balance and standing stability
2. **Simple Movement**: Forward stepping on flat terrain
3. **Directional Control**: Walking toward target positions
4. **Obstacle Avoidance**: Navigating around static obstacles
5. **Advanced**: Dynamic obstacles, uneven terrain, complex goals

Each stage MUST be validated before progressing. Agents MUST NOT train on complex tasks before mastering prerequisites. Curriculum parameters (difficulty, reward weights) MUST be configurable.

**Rationale**: Direct training on complex behaviors leads to local minima and unstable policies. Curriculum learning mirrors human motor skill development and produces robust behaviors.

### V. Observable Behavior

All training processes and agent behaviors MUST be observable and measurable:
- Real-time metrics display (reward, episode length, success rate)
- TensorBoard integration for loss curves and performance trends
- Visual debugging (joint forces, collision markers, target indicators)
- Structured logging of training hyperparameters and outcomes
- Saved checkpoints at configurable intervals

Metrics MUST enable objective comparison between training runs and model architectures.

**Rationale**: ML training is exploratory and requires continuous feedback. Opaque processes prevent diagnosis of failures and identification of improvements.

## Technology Stack

**Platform**: Unity 2022.3 LTS or newer (required for ML-Agents 3.0+ compatibility)  
**ML Framework**: Unity ML-Agents Toolkit (latest stable release)  
**Physics**: Unity PhysX engine with ArticulationBody components for robot joints  
**Languages**: C# for Unity scripts, Python 3.10+ for training orchestration  
**Version Control**: Git with Git LFS for model files and FBX assets  
**Data Format**: FBX for robot models, YAML for training configs, ONNX for trained policies

All dependencies MUST be specified in manifest files (Unity Packages/manifest.json, Python requirements.txt).

## Development Workflow

### Phase Gates

1. **Design Phase**: Robot model FBX prepared with rigged joints, validated in Unity scene
2. **Setup Phase**: Agent script, sensors, and reward function implemented
3. **Training Phase**: Curriculum stages completed with performance metrics documented
4. **Validation Phase**: Trained model tested in evaluation scenarios (separate from training)
5. **Documentation Phase**: Training configuration, performance results, and behavior analysis recorded

Each phase MUST have documented entry/exit criteria.

### Code Review Requirements

- All C# scripts MUST pass Unity's compilation without warnings
- Python training code MUST include type hints and pass linting (flake8/black)
- Reward functions MUST be reviewed for correctness (sign, magnitude, sparse vs dense)
- New robot models MUST demonstrate successful training on basic curriculum

### Quality Standards

- Training runs MUST save checkpoints every 500k steps minimum
- Performance metrics MUST show improvement over 5M training steps or iteration stopped
- Trained policies MUST maintain >70% success rate on validation scenarios
- Critical hyperparameters (learning rate, batch size, entropy coefficient) MUST be justified

## Governance

This constitution supersedes all other development practices. Changes to core principles require documented justification and impact analysis. All feature specifications and implementation plans MUST verify compliance with these principles before work begins.

Complexity in any component (network architecture, reward function, curriculum) MUST be justified by demonstrated improvement over simpler alternatives. Default to simplicity unless experiments prove otherwise.

**Version**: 1.0.0 | **Ratified**: 2025-11-26 | **Last Amended**: 2025-11-26
