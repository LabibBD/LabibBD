# Quazi Mostahid Labib

**Electrical Engineering & Automation undergraduate at Tsinghua University | Class of 2029**

I build software at the intersection of **ML systems, software infrastructure, and robotics**, with a focus on efficient inference, reproducible evaluation, and autonomous systems. I care about implementation, testing, and measurable results.

## Research engineering

Alongside my independent engineering projects, I work on research in autonomous systems, reinforcement learning, and robotics at Tsinghua University.

| Research group | Role and technical focus |
| --- | --- |
| **[THU LEAD Research](https://github.com/LabibBD/THU-Lead-research) (Tsinghua University)** | Undergraduate researcher working on LiDAR-based 3D perception, terrain traversability estimation, cost mapping, and vehicle-constrained autonomous path planning in unstructured off-road environments. |
| **[Reinforcement Learning Research](https://github.com/LabibBD/multi-agent-rl-research) (Department of Automation, Tsinghua University)** | Undergraduate research assistant working on hierarchical reinforcement learning, quadruped locomotion, GPU-accelerated policy evaluation, and simulation-to-real engineering within a broader MARL research direction. |
| **[Z-BOT Research](https://github.com/Z-BOT-Research) (iCenter, Tsinghua University)** | Student research team lead working on robotic locomotion, control, ROS 2 integration, and physics-based simulation. |
| **[LLM systems research collaboration](https://github.com/PrashastiShar/edge-llm-latency-harness)** | Early-stage collaborative research planning focused on reproducible evaluation and systems-level experimentation. |

Research descriptions are limited to high-level technical scope. Lab-owned implementations, unpublished results, and manuscripts are not shared here without appropriate authorization.

## Selected independent engineering projects

| Project | Engineering highlights |
| --- | --- |
| **[NEXUS](https://github.com/LabibBD/nexus)** | Distributed asynchronous task processing platform with FastAPI, PostgreSQL transactional outboxes, SQS-compatible messaging, DynamoDB audit history and fault recovery. Across 66 local benchmark trials, verified 19,800 job results; achieved 3.7× throughput on a benchmark-only CPU workload with four workers and reduced median duplicate-delivery drain time by 49%. All 128 local regression tests passed (97% statement coverage). [Benchmark methodology and limitations](https://github.com/LabibBD/nexus/blob/main/benchmarks/REPORT.md). |
| **[VORTEX](https://github.com/LabibBD/vortex-inference)** | C++17/CUDA neural-network inference runtime with GPU memory reuse, graph execution, transformer operators, ONNX conversion and profiling. Passed 30/30 C++/CUDA tests on RTX 5060 Ti; measured 5.1× lower median latency than PyTorch CUDA eager on a defined small FP32 transformer workload ([benchmark conditions and limitations](https://github.com/LabibBD/vortex-inference/blob/main/docs/rtx5060ti_lab_benchmark_2026-11-21.md)). |
| **[FORGE-CI](https://github.com/LabibBD/forge-ci)** | Python CLI and CI toolkit for reproducible robot-learning evaluation, regression gating, failure analysis, six-dimensional disturbance testing, and automated HTML reporting. Includes a reproducible one-command regression demo and GitHub Actions automation. |
| **[ARES](https://github.com/LabibBD/ARES)** | ROS 2 autonomous exploration system integrating Nav2, LiDAR-based SLAM, risk-aware frontier selection, and mission evaluation in simulation. A documented single mission achieved 74.37% map coverage and 7/7 successful navigation goals. |
| **[HELIOS](https://github.com/LabibBD/helios-vla)** | Experimental SmolVLA outcome verification and stochastic retry framework. In one 30-episode LIBERO simulation experiment, oracle-guided retries increased success from 20/30 to 26/30 with up to three attempts; not an equal-compute comparison. |

## Open-source contributions

**[Hugging Face LeRobot](https://github.com/huggingface/lerobot)**

- [PR #4224](https://github.com/huggingface/lerobot/pull/4224): proposed deterministic LIBERO initial-state allocation using episode indices, with regression tests for reset and termination behavior.
- [PR #5501](https://github.com/huggingface/lerobot/pull/5501): proposed per-episode initial-state metrics for reproducible, paired evaluation comparisons; 80 relevant local tests passed after rebasing.
- [Review of PR #5447](https://github.com/huggingface/lerobot/pull/5447#pullrequestreview-6046693884): independently ran evaluator and vector-environment tests (30 passed, 2 skipped) and reproduced an edge case where a missing simulator metric was indistinguishable from a genuine zero.

See the linked pull requests for current upstream review status.

## Technical toolkit

- **Languages:** C++, Python, CUDA
- **ML and systems:** PyTorch, ONNX, GPU inference, profiling, numerical validation and benchmarking
- **Robotics:** ROS 2, Gazebo, MuJoCo, Nav2, SLAM
- **Backend and infrastructure:** FastAPI, PostgreSQL, SQLAlchemy, SQS-compatible messaging, DynamoDB Local, Docker Compose, Prometheus
- **Software engineering:** Linux, Git, GitHub Actions, automated testing, CI and reproducible experiments

## Opportunities and contact

Open to internships, undergraduate research, and engineering collaborations in ML systems, software infrastructure, and robotics/autonomy.

- **Email:** [qmostahid@gmail.com](mailto:qmostahid@gmail.com)
- **LinkedIn:** [Quazi Mostahid Labib](https://www.linkedin.com/in/quazi-mostahid-labib-14ba7b272/)
