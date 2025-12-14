Autonomous Defense Simulation (NetLogo v13.0)
This repository contains the final, executable NetLogo code (v13.0) developed for Experiment 2: Proactive, Autonomous Defense in a cyber-physical System-of-Systems (SoS) setting.
The simulation explores how intelligent agents can autonomously contain cyber threats in a heterogeneous network by combining proactive and reactive defense strategies. It features three agent types: adversaries, defenders, and system nodes. Attackers move through the network, seeking and breaching targets, while defenders patrol and neutralize threats. Healthy nodes employ local heuristics to proactively isolate from infected neighbors, implementing behavior-triggered micro-segmentation.
Core Features
Autonomous Node Logic: Nodes evaluate neighbor health and quarantine links if infection is detected, simulating distributed trust evaluation.
Adaptive Adversary Behavior: Configurable attacker strategies (e.g., Prefer-Weakest, Prefer-Connected, Random-Mover).
Defensive Agents: Optional defender agents use three detection models: Omniscient, Local-Aware, and SIEM-Delayed.
Heterogeneous Network Setup: Nodes are initialized with varying security levels (Legacy, Standard, Hardened).
Dynamic Topology: Link churn simulates evolving dependencies and unstable architectures.
Outcome Metrics: The simulation logs five key indicators:
Peak infection level
Time to detection
Time to breach (of critical asset)
Time to exfiltration
Time to full recovery
Application
The model supports controlled experimentation with different defensive postures, detection capabilities, and network topologies. It is particularly useful for analyzing mission resilience, zero-trust architectures, and cyber risk propagation in federated systems.
Execution
This code runs in the NetLogo environment. Parameters such as number of nodes, detection delays, defender speed, and quarantine thresholds can be adjusted through the interface or via batch runs using BehaviorSpace.
This version was used to generate key results in the study’s second experiment and is suitable for replication or extension by other researchers studying autonomous cyber defense.
