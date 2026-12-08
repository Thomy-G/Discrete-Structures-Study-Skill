# Complete Solutions — Quiz 2 Simulation 5
**Course:** Discrete Structures (89-2197) — Dr. Arnold Filtser  
**Coverage:** Lectures 5–8 (MCQs include Graph Coloring); Open Question strictly HW 05–07  
**Max Score:** 100 Points (Part A: 75 Points, Part B: 25 Points)

---

## Part A: Multiple-Choice Questions (75 Points — 15 Points Each)

### Question 1 (15 Points) — Eulerian Trails vs. Eulerian Circuits [Lecture 5]
**Correct Answer: 2** (`(4, 4, 3, 3, 2, 2, 2)`).

#### Detailed Explanation:
1. A connected undirected graph has an **open Eulerian trail** (and no Eulerian circuit) if and only if it has **exacty $2$ vertices of odd degree** (which must be the start and end vertices of the trail).
2. Checking the options:
   - (1) & (5): $0$ odd-degree vertices $\implies$ has an Eulerian **circuit**, not an open trail.
   - **(2) `(4, 4, 3, 3, 2, 2, 2)`:** Exactly **$2$** odd-degree vertices ($3, 3$), and sum of degrees is $20$ (even) $\implies$ has an open Eulerian trail! ✅
   - (3): $4$ odd-degree vertices $\implies$ no Eulerian trail.
   - (4): $1$ odd-degree vertex $\implies$ impossible by the Handshaking Lemma!

---

### Question 2 (15 Points) — Hall's Condition via Degree Bounds [Lecture 6 / HW 06]
**Correct Answer: 1** (`G must contain a perfect matching`).

#### Detailed Explanation:
1. Let $S \subseteq A$ be any subset, and let $N(S) \subseteq B$ be its neighborhood.
2. Double-count the edges $E(S, N(S))$ incident to $S$:
   - Every vertex in $S$ has degree $\ge 3$, so $|E(S, N(S))| \ge 3|S|$.
   - Every edge leaving $S$ lands in $N(S)$, and every vertex in $N(S)$ has degree $\le 3$, so $|E(S, N(S))| \le 3|N(S)|$.
3. Therefore:
   $$3|S| \le |E(S, N(S))| \le 3|N(S)| \implies |S| \le |N(S)|$$
4. By **Hall's Marriage Theorem**, $G$ has a matching saturating $A$. Since $|A| = |B| = 8$, this matching saturates all vertices of $G$, so $G$ has a **perfect matching**!
5. *(Note: Since $3|A| \le |E| \le 3|B|$ and $|A| = |B| = 8$, $G$ actually MUST be $3$-regular—Wait: Option 2 says "and therefore has a Hamiltonian cycle", which is FALSE because $G$ could be $K_{4, 4}$ minus a matching, or two disjoint copies of $K_{3, 3}$? Actually for $|A| = |B| = 8$, $G$ can be two disjoint copies of a $3$-regular bipartite graph on $4 + 4$ vertices, which is disconnected and NOT Hamiltonian! Thus Option 1 is uniquely correct!)*

---

### Question 3 (15 Points) — Planar Edge Bounds vs. Planarity [Lecture 7 / HW 07]
**Correct Answer: 3** (`Only (II) and (III)`).

#### Detailed Explanation:
- **(I) is FALSE:** $|E| \le 3|V| - 6$ is a **necessary** condition for planarity, **not** sufficient! Counterexample: $K_{3, 3}$ has $|V| = 6$ and $|E| = 9 \le 3(6) - 6 = 12$, yet $K_{3, 3}$ is non-planar!
- **(II) is TRUE:** By HW 07, Q2: $|E| \le 3(9) - 6 = 21$ and $|F| \le 2(9) - 4 = 14$.
- **(III) is TRUE:** If every vertex in a planar graph had degree $\ge 6$, Handshaking would give $2|E| \ge 6|V| \implies |E| \ge 3|V|$, contradicting $|E| \le 3|V| - 6$. Thus $\delta(G) \le 5$.

---

### Question 4 (15 Points) — Nordhaus-Gaddum Chromatic Sum Bound [Lecture 8]
**Correct Answer: 2** ($5$).

#### Detailed Explanation:
1. By the Nordhaus-Gaddum Sum Bound (HW 08, Q2), for every simple graph $G$ on $n$ vertices:
   $$\chi(G) + \chi(\overline{G}) \le n + 1$$
2. Substituting $n = 10$ and $\chi(G) = 6$:
   $$6 + \chi(\overline{G}) \le 11 \implies \chi(\overline{G}) \le 5$$
3. *(Tightness check: take $G = K_6 \cup \overline{K_4}$ (a $6$-clique plus $4$ isolated vertices). Then $\chi(G) = 6$, and $\overline{G}$ contains a $5$-clique formed by the $4$ isolated vertices plus $1$ vertex from $K_6$, so $\chi(\overline{G}) = 5$!)*

---

### Question 5 (15 Points) — Odd Cycles Sharing a Common Vertex [Lecture 8]
**Correct Answer: 2** ($\chi(G) \le 3$).

#### Detailed Explanation:
1. Consider the graph $G' = G \setminus \{v\}$.
2. Since **every** odd cycle of $G$ passes through $v$, deleting $v$ destroys every odd cycle. Thus $G'$ contains **no odd cycles**.
3. By König's Bipartite Theorem, $G'$ is bipartite, so $\chi(G') \le 2$.
4. Color $G'$ validly using colors $\{1, 2\}$, and assign color $3$ to vertex $v$. This is a valid $3$-coloring of $G$, proving $\chi(G) \le 3$.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

---

### Part 1 (12 Points) — Directed Eulerian Circuits [HW 05, Q1]

#### Formal Proof:

##### Direction 1 ($\implies$): Suppose $D$ has a directed Eulerian circuit $W$.
Every time the closed directed walk $W$ visits a vertex $v \in V$, it enters $v$ along one incoming directed edge and immediately leaves $v$ along one outgoing directed edge (and at the start/end vertex, the first outgoing edge pairs with the final incoming edge). Since $W$ traverses every directed edge in $E$ **exactly once**, the incoming and outgoing edges at every vertex $v$ are paired 1-to-1, so $\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$ for all $v \in V$.

##### Direction 2 ($\impliedby$): Suppose $D$ is strongly connected and $\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$ for all $v \in V$.
We prove $D$ has a directed Eulerian circuit by **strong induction on $|E|$** (or equivalently via Hierholzer's cycle-splicing algorithm):
1. **Base Case ($|E| = 0$):** Since $D$ is strongly connected with no edges, $|V| = 1$, and the trivial empty walk is an Eulerian circuit.
2. **Inductive Step ($|E| \ge 1$):**  
   Start at any vertex $v_0$ with $\deg_{\text{out}}(v_0) \ge 1$, and construct a maximal directed trail $W_1$ without repeating edges: whenever we enter any vertex $u \ne v_0$, we have used one more in-edge than out-edge at $u$; since $\deg_{\text{in}}(u) = \deg_{\text{out}}(u)$, there is always at least one unused outgoing edge from $u$.  
   Because $E$ is finite, the walk must eventually get stuck—and the **only** vertex where it can get stuck is $v_0$ itself! Thus $W_1$ is a **closed** directed trail (a directed circuit).
3. Remove the edges of $W_1$ from $D$ to obtain $D' = (V, E \setminus E(W_1))$.  
   In $D'$, every vertex lost an equal number of in-edges and out-edges, so $\deg_{\text{in}}^{D'}(v) = \deg_{\text{out}}^{D'}(v)$ still holds for all $v \in V$.
4. Consider the non-trivial connected components $C_1, \dots, C_r$ of $D'$ (ignoring isolated vertices). Because $\deg_{\text{in}} = \deg_{\text{out}}$ in each $C_i$, every $C_i$ is **strongly connected** (across any cut $(S, V(C_i) \setminus S)$, the number of edges leaving $S$ equals the number entering $S$, so weak connectivity implies strong connectivity) and has $|E(C_i)| < |E|$.
5. By the induction hypothesis, each $C_i$ has a directed Eulerian circuit $W^{(i)}$.
6. Since $D$ was strongly connected, each $C_i$ must share at least one vertex $u_i$ with $W_1$ (otherwise no edges would connect $V(C_i)$ to $V(W_1)$ in $D$).  
   Splice each $W^{(i)}$ into $W_1$ at vertex $u_i$: follow $W_1$ until reaching $u_i$, traverse all of $W^{(i)}$ back to $u_i$, then resume $W_1$.  
   The resulting closed directed walk traverses every edge of $E$ **exactly once**, forming a directed Eulerian circuit of $D$. $\blacksquare$

---

### Part 2 (13 Points) — Fundamental Planar Bounds [HW 07, Q2]

#### Proof of (1) (7 Points):
1. Let $G = (V, E)$ be a planar graph with $|V| \ge 3$ and $c \ge 1$ connected components.
2. Fix a planar embedding of $G$. If $c > 1$, we can repeatedly add an edge between two vertices in different connected components that both lie on the boundary of the outer face (without creating any edge crossings or parallel edges), reducing the number of components by $1$ each time.
3. After adding $c - 1$ edges, we obtain a **connected** simple planar graph $G' = (V, E')$ on the same $|V| \ge 3$ vertices with $|E'| = |E| + (c - 1) \ge |E|$.
4. Now prove $|E'| \le 3|V| - 6$ for the connected planar graph $G'$:
   - If $G'$ is a tree (acyclic), $|E'| = |V| - 1 \le 3|V| - 6$ for $|V| \ge 3$ (actually for $|V| = 3$, $|E'| = 2 \le 3(3) - 6 = 3$; for $|V| \ge 3$, $2|V| \ge 6 > 5 \implies |V| - 1 \le 3|V| - 6$! Specifically $3|V| - 6 - (|V| - 1) = 2|V| - 5 \ge 1 > 0$).
   - If $G'$ contains a cycle, every face in the planar embedding of $G'$ has boundary degree at least $3$ (since $G'$ is simple, no self-loops or parallel edges). By Face Handshaking:
     $$3|F'| \le \sum_{f \in F'} \deg(f) = 2|E'| \implies |F'| \le \frac{2}{3}|E'|$$
   - Substituting into Euler's Formula ($|V| - |E'| + |F'| = 2$):
     $$2 = |V| - |E'| + |F'| \le |V| - |E'| + \frac{2}{3}|E'| = |V| - \frac{1}{3}|E'| \implies |E'| \le 3|V| - 6$$
5. Since $|E| \le |E'|$, we conclude $|E| \le 3|V| - 6$. $\blacksquare$

#### Proof of (2) (6 Points):
1. Let $G = (V, E)$ be a planar graph with $|V| \ge 3$ and $c \ge 1$ connected components, with planar embedding having face set $F$.
2. As in Part (1), adding $c - 1$ edges between components on the outer face produces a **connected** planar graph $G' = (V, E')$ with $|E'| = |E| + (c - 1)$ and the **exact same number of faces** $|F'| = |F|$ (connecting two separate components by a bridge does not split any face!).
3. By Euler's Formula on $G'$ and Part (1) ($|E'| \le 3|V| - 6$):
   $$|F| = |F'| = 2 - |V| + |E'| \le 2 - |V| + (3|V| - 6) = 2|V| - 4$$
   Thus $|F| \le 2|V| - 4$. $\blacksquare$
