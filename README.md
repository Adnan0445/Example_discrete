# Example_discrete
Extremal elements of a partially ordered sets examples 1) Maximal 2) Minimal 3) Greatest 4) Least 5) Upper Bound 6) Lower Bound   Plus their combos
# Extremal Elements in Partially Ordered Sets

This repo contains examples of **extremal elements**:
1. Maximal  
2. Minimal  
3. Greatest  
4. Least  
5. Upper Bound  
6. Lower Bound  
+ their relationships (combos)

---

## Example 1: Divisibility on {1,2,3,6}

- **Maximal**: {2, 3, 6}  
- **Minimal**: {1, 2, 3}  
- **Greatest**: 6  
- **Least**: 1  
- **Upper bound of {2,3}**: 6  
- **Lower bound of {2,3}**: 1  

### Hasse Diagram (Mermaid)
```mermaid
graph TB
    1 --> 2
    1 --> 3
    2 --> 6
    3 --> 6
