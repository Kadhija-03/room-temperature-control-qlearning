# Room Temperature Control using Q-Learning

## Overview
This project implements a Reinforcement Learning based room temperature control system using Q-Learning.

The agent learns to maintain room temperature within a comfortable range by selecting actions such as:
- Increase Temperature
- Maintain Temperature
- Decrease Temperature

## Technologies Used
- Python
- Reinforcement Learning
- Q-Learning
- NumPy
- Matplotlib

## State Space
- Too Cold
- Comfortable
- Too Hot

## Action Space
- Increase
- Maintain
- Decrease

## Reward Function
- +10 for comfortable state
- -5 for uncomfortable states
- -1 for wrong maintenance action

## Results
The agent successfully learned the optimal policy:
- Too Cold → Increase
- Comfortable → Maintain
- Too Hot → Decrease
