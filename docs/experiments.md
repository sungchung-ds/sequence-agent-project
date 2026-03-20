# Experiments and Analysis

## My Role
I conducted experiments to evaluate and compare different approaches, including A*, Greedy, MCTS, DQN, and Minimax-based methods.

The evaluation focused on:
- Win rate
- Stability
- Ability to handle opponent threats

---

## Experimental Setup
Agents were tested by playing multiple matches against each other under the same conditions.

---

## Key Observation

### MCTS Failure Example
![MCTS Failure](images/mcts_fail.gif)

MCTS fails to block an immediate threat due to insufficient short-term reasoning.

---

## Results

- Greedy performs well in simple scenarios but fails against stronger opponents
- A* is computationally expensive and unsuitable for real-time gameplay
- MCTS struggles with hidden information and immediate threats
- DQN is unstable due to the large state-action space
- **Minimax + Heuristic Greedy consistently achieves the best performance**

---

## Conclusion

The combination of **Minimax and heuristic evaluation** provides:
- Strong tactical awareness
- Effective threat blocking
- Stable decision-making

This approach achieves the best balance between performance and computational cost.

My contribution was to validate these findings through systematic experimentation and analysis.