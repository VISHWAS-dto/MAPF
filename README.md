# Multi-Agent Path Finding (MAPF)

This project implements **Multi-Agent Path Finding (MAPF)** using **A\*** search with **time-expanded constraints** and **prioritized planning**.

## Problem Statement
Given a grid environment with obstacles and multiple agents, each agent must navigate from its start position to its goal while:
- Avoiding obstacles
- Avoiding collisions with other agents
- Respecting time-step constraints
- Allowing wait actions when necessary

## Approach
- **A\*** is used for single-agent shortest path planning.
- **Prioritized Planning** plans agents sequentially.
- **Time-expanded constraints** prevent agents from occupying the same cell at the same time.
- Agents are allowed to **wait in place** to avoid conflicts.

## ▶️ How to Run
```bash
python mapf.py

