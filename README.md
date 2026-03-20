# Multi-Agent Sequence AI

## Overview
This project develops an AI agent for the board game *Sequence* in a multi-agent, partially observable environment.

## Project Context
This project was developed as part of a university team assignment.

My primary role focused on:
- Designing and implementing the **A* search agent**
- Conducting experiments to evaluate multiple approaches
- Analyzing results to identify the most effective strategy

## Demo (Key Behavior)
![Minimax Defensive Play](docs/images/minimax.gif)

The final agent demonstrates strong defensive and risk-aware behavior by anticipating opponent threats and making safe, strategic decisions.

## Key Contribution
Through systematic experimentation, we found that the **Minimax + Heuristic Greedy agent** achieved the most stable and effective performance.

My contribution includes:
- Implementing the A* approach and identifying its limitations
- Designing evaluation experiments across multiple agents
- Providing empirical evidence to support the final design decision

## Key Insight
- A* is computationally expensive and unsuitable for dynamic multi-agent gameplay  
- MCTS struggles with hidden information and short-term threats  
- DQN suffers from instability due to large state-action space  
- **Minimax + heuristic evaluation provides stable and reliable decision-making**

## Techniques
- A* Search (implemented)
- Minimax (depth-limited search)
- Heuristic evaluation
- Monte Carlo Tree Search (MCTS)
- Deep Q-Network (DQN)

## Documentation
- [Project Overview](docs/project_overview.md)
- [Approaches](docs/approaches.md)
- [Experiments](docs/experiments.md)