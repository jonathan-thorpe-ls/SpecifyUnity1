---
description: "Task list for Basic Robot Balance and Standing feature implementation"
---

# Tasks: Basic Robot Balance and Standing

**Input**: Design documents from `specs/001-basic-balance/`
**Prerequisites**: plan.md ✅, spec.md ✅, research.md ❌, data-model.md ❌, contracts/ ❌

**Tests**: Test tasks are included for Unity PlayMode testing as this is a training system requiring validation.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each training scenario.

## Format: `- [ ] [ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

Unity project structure: `Assets/RoboWalker/` for source code, `Assets/Tests/` for tests, `Assets/ML-Training/` for Python training scripts.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization, Unity configuration, and ML-Agents integration

- [ ] T001 Create Unity project (2022.3 LTS) and initialize Git repository if not exists
- [ ] T002 Install Unity ML-Agents package via Package Manager (com.unity.ml-agents 3.0+)
- [ ] T003 [P] Configure deterministic physics in ProjectSettings/DynamicsManager (fixed timestep, deterministic mode)
- [ ] T004 [P] Create Assets/RoboWalker folder structure (Agents/, Environment/, Rewards/, Configuration/, Models/, Scenes/, Visualization/)
- [ ] T005 [P] Create Assets/Tests folder structure (PlayMode/, EditMode/)
- [ ] T006 [P] Create Assets/ML-Training folder structure (config/, models/checkpoints/, results/tensorboard/, scripts/)
- [ ] T007 [P] Set up Python virtual environment and install ML-Agents Python package (mlagents==3.0+)
- [ ] T008 Create .gitignore for Unity project (Library/, Temp/, Logs/, UserSettings/, .vs/)
- [ ] T009 [P] Configure Git LFS for .fbx, .onnx, and model checkpoint files
- [ ] T010 [P] Create BalanceTrainingConfig ScriptableObject definition in Assets/RoboWalker/Configuration/BalanceTrainingConfig.cs

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T011 Create basic robot prefab with ArticulationBody components in Assets/RoboWalker/Models/RobotPrefabs/BasicBiped.prefab
- [ ] T012 Configure robot colliders, rigidbodies, and joint limits (hips, knees, ankles) in BasicBiped prefab
- [ ] T013 Create TrainingGround scene (flat plane, lighting, camera) in Assets/RoboWalker/Scenes/BalanceTraining.unity
- [ ] T014 Implement EpisodeManager.cs in Assets/RoboWalker/Environment/ (episode start/end, timeout detection)
- [ ] T015 Implement base observation collection classes in Assets/RoboWalker/Agents/Observations/ (JointObserver.cs, BalanceObserver.cs)
- [ ] T016 Create base ML-Agents trainer config in Assets/ML-Training/config/balance_training.yaml (network architecture, hyperparameters)
- [ ] T017 Implement DebugDrawer.cs in Assets/RoboWalker/Visualization/ (COM visualization, joint force vectors)
- [ ] T018 Create PlayMode test infrastructure in Assets/Tests/PlayMode/TestHelpers.cs (agent spawning, episode helpers)

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Maintain Standing Posture (Priority: P1) 🎯 MVP

**Goal**: Robot agent learns to remain upright in standing position without falling, applying physics-based joint forces to maintain balance.

**Independent Test**: Spawn robot in standing pose, measure time-to-fall and posture deviation over 30-second episodes.

### Tests for User Story 1 (TDD Approach) ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T019 [P] [US1] Write PlayMode test for standing posture maintenance in Assets/Tests/PlayMode/BalanceAgentTests.cs (spawn, run episode, assert upright >5 seconds)
- [ ] T020 [P] [US1] Write PlayMode test for fall detection in Assets/Tests/PlayMode/BalanceAgentTests.cs (tilt robot >45 degrees, assert episode terminates)
- [ ] T021 [P] [US1] Write unit test for reward calculation in Assets/Tests/PlayMode/RewardTests.cs (upright pose returns positive reward, fallen returns negative)

### Implementation for User Story 1

- [ ] T022 [P] [US1] Implement BalanceAgent.cs in Assets/RoboWalker/Agents/ (inherit Unity.MLAgents.Agent, OnEpisodeBegin, CollectObservations)
- [ ] T023 [P] [US1] Implement PostureReward.cs in Assets/RoboWalker/Rewards/ (calculate reward based on torso vertical alignment)
- [ ] T024 [P] [US1] Implement BalanceReward.cs in Assets/RoboWalker/Rewards/ (reward for center of mass over support polygon)
- [ ] T025 [US1] Integrate observation collection in BalanceAgent (call JointObserver and BalanceObserver, populate observation vector)
- [ ] T026 [US1] Implement OnActionReceived in BalanceAgent.cs (map ML actions to joint torques, apply forces via ArticulationBody)
- [ ] T027 [US1] Implement fall detection logic in BalanceAgent.cs (check torso angle, head ground contact, call EndEpisode)
- [ ] T028 [US1] Configure standing pose spawn in EpisodeManager.cs (set initial joint positions for upright standing)
- [ ] T029 [US1] Integrate reward components in BalanceAgent.cs (combine PostureReward + BalanceReward, call AddReward)
- [ ] T030 [US1] Add episode timeout (60 seconds) to EpisodeManager.cs and BalanceAgent
- [ ] T031 [US1] Create training configuration instance in Assets/RoboWalker/Configuration/ (BalanceTrainingConfig asset with standing parameters)
- [ ] T032 [US1] Set up BalanceAgent in BalanceTraining scene (attach to BasicBiped prefab, configure behavior parameters)
- [ ] T033 [US1] Configure ML-Agents training parameters in balance_training.yaml for US1 (learning rate, batch size, buffer size)
- [ ] T034 [US1] Run initial training (500k steps) and verify learning curve shows improvement
- [ ] T035 [US1] Validate SC-001: Test trained agent maintains standing 30+ seconds in 85% of evaluation episodes

**Checkpoint**: User Story 1 complete - Agent can stand without falling

---

## Phase 4: User Story 2 - Recover from Crouched Position (Priority: P2)

**Goal**: Robot transitions from crouched starting position to stable standing, learning controlled joint extension while maintaining balance.

**Independent Test**: Spawn robot in crouch (45-degree flex), measure success rate achieving standing pose within 10 seconds.

### Tests for User Story 2 (TDD Approach) ⚠️

- [ ] T036 [P] [US2] Write PlayMode test for crouch-to-stand transition in Assets/Tests/PlayMode/BalanceAgentTests.cs (spawn crouched, assert standing achieved)
- [ ] T037 [P] [US2] Write PlayMode test for transition stability in Assets/Tests/PlayMode/BalanceAgentTests.cs (assert no fall during extension)

### Implementation for User Story 2

- [ ] T038 [P] [US2] Add crouch pose configuration to BalanceTrainingConfig.cs (45-degree joint flex parameters)
- [ ] T039 [US2] Implement pose randomization in EpisodeManager.cs (select standing or crouched at episode start based on config)
- [ ] T040 [US2] Add transition stability reward component to BalanceReward.cs (penalize sudden acceleration, reward smooth movement)
- [ ] T041 [US2] Create curriculum config in Assets/ML-Training/config/curriculum.yaml (stage 1: standing only, stage 2: add crouch recovery)
- [ ] T042 [US2] Update balance_training.yaml with curriculum reference for staged progression
- [ ] T043 [US2] Tune reward weights for crouch-to-stand (balance transition stability vs speed)
- [ ] T044 [US2] Run training with crouch curriculum (additional 1M steps from US1 checkpoint)
- [ ] T045 [US2] Validate SC-002: Test agent recovers from crouch in 90% of episodes within 10 seconds

**Checkpoint**: User Story 2 complete - Agent can stand up from crouch

---

## Phase 5: User Story 3 - Balance Under External Forces (Priority: P3)

**Goal**: Robot maintains standing while experiencing external forces (pushes, wind), learning active stabilization through reactive joint adjustments.

**Independent Test**: Apply randomized forces during standing, measure fall rate versus baseline.

### Tests for User Story 3 (TDD Approach) ⚠️

- [ ] T046 [P] [US3] Write PlayMode test for force resistance in Assets/Tests/PlayMode/BalanceAgentTests.cs (apply 30N force, assert no fall)
- [ ] T047 [P] [US3] Write PlayMode test for recovery time in Assets/Tests/PlayMode/BalanceAgentTests.cs (measure COM recovery after push)

### Implementation for User Story 3

- [ ] T048 [P] [US3] Implement ExternalForceApplicator.cs in Assets/RoboWalker/Environment/ (apply forces at intervals, configurable magnitude/direction)
- [ ] T049 [US3] Add force event configuration to BalanceTrainingConfig.cs (force range 10-50N, frequency, application points)
- [ ] T050 [US3] Integrate ExternalForceApplicator with EpisodeManager.cs (trigger forces during training episodes)
- [ ] T051 [US3] Add anticipatory reward component to BalanceReward.cs (reward proactive balance adjustments before disturbance)
- [ ] T052 [US3] Update curriculum.yaml stage 3 (add external forces with progressive difficulty)
- [ ] T053 [US3] Implement force magnitude progression in curriculum (start 10N, increase to 50N over training)
- [ ] T054 [US3] Run training with force curriculum (additional 1.5M steps from US2 checkpoint)
- [ ] T055 [US3] Validate SC-003: Test agent withstands 5 consecutive 30N forces with <20% fall rate

**Checkpoint**: User Story 3 complete - Agent can balance under disturbances

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Finalization, generalization testing, reproducibility validation, and documentation

- [ ] T056 [P] Create robot variants in Assets/RoboWalker/Models/RobotPrefabs/ (HeavyVariant.prefab +20% mass, LightVariant.prefab -20% mass)
- [ ] T057 [P] Implement MetricsDisplay.cs in Assets/RoboWalker/Visualization/ (on-screen training stats: reward, episode length, fall count)
- [ ] T058 [P] Create evaluation scene in Assets/RoboWalker/Scenes/BalanceEvaluation.unity (separate from training, fixed seeds)
- [ ] T059 [P] Implement Python evaluation script in Assets/ML-Training/scripts/evaluate.py (run 200 test episodes, calculate success rates)
- [ ] T060 [P] Implement Python reproducibility validation script in Assets/ML-Training/scripts/reproduce.py (run 3 identical training runs, compare results)
- [ ] T061 Implement EnergyPenalty.cs in Assets/RoboWalker/Rewards/ (penalize excessive joint torques for energy efficiency)
- [ ] T062 Integrate EnergyPenalty into BalanceAgent reward calculation
- [ ] T063 Add TensorBoard metric logging to BalanceAgent.cs (episode reward, duration, fall count to Academy.Instance.StatsRecorder)
- [ ] T064 Configure checkpoint saving in balance_training.yaml (every 500k steps, include config snapshot)
- [ ] T065 Run full training pipeline from scratch with deterministic seed (validate 5M timestep completion per SC-004)
- [ ] T066 Validate SC-005: Run reproducibility.py, confirm <5% policy variance across identical seed runs
- [ ] T067 Validate SC-006: Test trained policy on HeavyVariant and LightVariant, confirm generalization
- [ ] T068 Validate SC-007: Verify average episode reward increases >200% from initialization to trained policy
- [ ] T069 Validate SC-008: Confirm checkpoints include complete config and enable state reproduction
- [ ] T070 Document training results in specs/001-basic-balance/training-results.md (performance metrics, hyperparameters, lessons learned)
- [ ] T071 Create quickstart guide in specs/001-basic-balance/quickstart.md (setup, training, evaluation instructions)
- [ ] T072 Run all PlayMode tests and verify 100% pass rate
- [ ] T073 Final constitution compliance review (verify all Principles I-V satisfied)

---

## Dependencies

### User Story Completion Order

1. **Phase 1-2**: Must complete first (setup and foundation)
2. **Phase 3 (US1)**: Can begin after Phase 2 ✅
3. **Phase 4 (US2)**: Depends on US1 completion (builds on standing capability)
4. **Phase 5 (US3)**: Depends on US1 completion (can run parallel with US2 if desired, but sequential recommended for curriculum)
5. **Phase 6**: Depends on all user stories complete

### Task Dependencies (Critical Path)

```
T001-T010 (Setup) → T011-T018 (Foundation)
                   ↓
            T019-T021 (US1 Tests) → T022-T035 (US1 Implementation)
                                   ↓
                            T036-T037 (US2 Tests) → T038-T045 (US2 Implementation)
                                                   ↓
                                            T046-T047 (US3 Tests) → T048-T055 (US3 Implementation)
                                                                   ↓
                                                            T056-T073 (Polish & Validation)
```

### Parallel Execution Opportunities

**Phase 1 (Setup)**: T003, T004, T005, T006, T007, T009, T010 can run parallel after T001-T002

**Phase 2 (Foundation)**: T011-T012 (robot setup) parallel with T017 (visualization) and T018 (test infrastructure)

**Phase 3 (US1 Tests)**: T019, T020, T021 can all run parallel (independent test files)

**Phase 3 (US1 Implementation)**: T022, T023, T024 can run parallel (different files, no dependencies)

**Phase 4 (US2 Tests)**: T036, T037 can run parallel

**Phase 4 (US2 Implementation)**: T038, T040 can run parallel (config and reward files independent)

**Phase 5 (US3 Tests)**: T046, T047 can run parallel

**Phase 5 (US3 Implementation)**: T048, T051 can run parallel (force applicator and reward component independent)

**Phase 6 (Polish)**: T056, T057, T058, T059, T060 can all run parallel initially (different files)

---

## Implementation Strategy

### MVP First (Phase 3 - US1 Only)

The absolute minimum viable product is **User Story 1** (Maintain Standing Posture). This delivers:
- Functional ML training pipeline
- Robot that can stand without falling
- Validates physics-based learning approach
- Demonstrates constitution compliance
- Provides baseline for iteration

**Recommended Checkpoint**: Complete Phases 1-3, validate SC-001, then decide whether to continue with US2/US3 or iterate on standing quality.

### Incremental Delivery

Each user story is independently deliverable:
- **After US1**: Can demo standing robot, validate training pipeline
- **After US2**: Can demo recovery from non-ideal poses, show robustness
- **After US3**: Can demo disturbance rejection, show production-ready behavior

### Parallel Development (If Multiple Developers)

- **Developer A**: Focus on US1 → US2 sequential implementation
- **Developer B**: Focus on visualization (T017, T057) and evaluation infrastructure (T058-T060) in parallel
- **Integration point**: After US1 complete, merge visualization and continue with US2

---

## Summary

**Total Tasks**: 73  
**Setup & Foundation**: 18 tasks (T001-T018)  
**User Story 1 (P1 - MVP)**: 17 tasks (T019-T035)  
**User Story 2 (P2)**: 10 tasks (T036-T045)  
**User Story 3 (P3)**: 10 tasks (T046-T055)  
**Polish & Validation**: 18 tasks (T056-T073)

**Parallel Opportunities**: ~25 tasks can run in parallel (marked with [P])

**Critical Path Length**: ~48 sequential tasks (when parallelization optimized)

**Estimated Effort**: 
- Setup & Foundation: 3-5 days
- US1 (MVP): 5-7 days (including training time)
- US2: 2-3 days
- US3: 2-3 days  
- Polish & Validation: 3-4 days
- **Total**: ~15-22 days (varies with training convergence and developer experience)

**MVP Scope**: Phases 1-3 (T001-T035) = 35 tasks, ~8-12 days

**Format Validation**: ✅ All tasks follow `- [ ] [ID] [P?] [Story?] Description with file path` format
