# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Stanford STATS 305C final project: an applied Bayesian statistics project following Box's Loop. The goal is to solve a real-world problem using probabilistic modeling, not to develop new methods.

Key requirements:
- Real-world problem with real data (applications-first, not methods-first)
- Bayesian probabilistic modeling with MCMC inference
- At least one alternative inference method (frequentist, ML, VI, sequential MCMC)
- Honest model criticism and comparison (simpler methods like linear regression/PCA are valid conclusions)
- "Responsible agent use" section documenting LLM/agent best practices and verification

## Tech Stack

- **Language**: Python
- **Notebooks**: Jupyter
- **Linting**: Ruff
- **Testing**: pytest

## Project Phases (Box's Loop)

1. Problem formulation and real data collection
2. Exploratory data analysis (EDA)
3. Bayesian model building
4. MCMC inference (with parallelization)
5. Alternative inference method
6. Posterior analysis and model criticism
7. Algorithm analysis and improvement
8. Final write-up (AI stats template, publication quality)
