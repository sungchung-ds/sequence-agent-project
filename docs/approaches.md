# Approaches

## 1. Greedy
A simple heuristic-based agent that selects moves based on immediate board evaluation.

### Strengths
- Fast and efficient
- Easy to implement

### Limitations
- No lookahead
- Cannot anticipate opponent strategies

---

## 2. A* Search (My Contribution)

I designed and implemented an A* search agent to explore optimal action sequences.

### Key Idea
- Uses heuristic-guided search to find optimal moves

### Strengths
- Structured and goal-directed search
- Effective in controlled scenarios

### Limitations
- High computational cost
- Not suitable for real-time decision-making
- Struggles in dynamic multi-agent environments

---

## 3. Monte Carlo Tree Search (MCTS)

Uses simulations to evaluate possible actions.

### Key Idea
- Random rollouts to estimate action values

### Limitations
- Struggles with hidden information
- Weak in handling immediate threats

---

## 4. Deep Q-Network (DQN)

Uses reinforcement learning to approximate optimal policies.

### Challenges
- Very large state-action space
- Training instability
- Requires extensive tuning

---

## 5. Final Approach: Minimax + Heuristic Greedy

### Motivation
Other approaches failed to provide stable and reliable performance across different scenarios.

### Design
- Depth-limited Minimax (e.g., depth=2)
- Heuristic evaluation:
  - Sequence potential
  - Blocking opponent threats
  - Board control

### Why it works
- Minimax provides lookahead
- Heuristic evaluation ensures efficiency

### Strengths
- Strong defensive behavior
- Risk-aware decision-making
- Stable performance under uncertainty