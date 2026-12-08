# Complete Solutions — Quiz 2 Simulation 2
**Course:** Discrete Structures (89-2197) — Dr. Arnold Filtser  
**Coverage:** Lectures 5–8 (MCQs include Graph Coloring); Open Question strictly from Homework 5–7 *(No HW 8 open questions)*  
**Max Score:** 100 Points (Part A: 75 Points, Part B: 25 Points)

---

## Part A: Multiple-Choice Questions (75 Points — 15 Points Each)

### Question 1 (15 Points) — Directed Eulerian Circuits [HW 05, Q1]
**Correct Answer: 1** (`Only (I)`).

#### Detailed Explanation:
- **(I) is TRUE:** If $\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$ for every vertex $v$, then for every cut $(S, V \setminus S)$ the number of edges leaving $S$ equals the number of edges entering $S$. Since the underlying undirected graph is connected, every non-trivial cut has at least one edge crossing it, so there must be at least one edge in **both** directions across every cut—which proves $D$ is strongly connected! By HW 05 Q1, a strongly connected digraph with $\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$ has a directed Eulerian circuit.
- **(II) is FALSE:** If $D$ consists of two disjoint directed cycles (weakly disconnected), then $\deg_{\text{in}}(v) = \deg_{\text{out}}(v) = 1$ everywhere, yet no single closed walk can traverse edges in both components.
- **(III) is FALSE:** Having even total degree does not imply $\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$. For example, a vertex can have $\deg_{\text{in}}(v) = 2$ and $\deg_{\text{out}}(v) = 0$ (sum $= 2$, even), or in a strongly connected digraph $\deg_{\text{in}}(v) = 3, \deg_{\text{out}}(v) = 1$ (sum $= 4$, even), which violates the necessary condition $\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$.

---

### Question 2 (15 Points) — Hypercube Graphs $Q_n$ [HW 05, Q5(d)]
**Correct Answer: 2** (`For all even n >= 2`).

#### Detailed Explanation:
1. **Hamiltonicity (HW 05, Q5d):** $Q_n$ contains a Hamiltonian cycle for **every** $n \ge 2$ (proved by induction using $Q_2 = C_4$ and $Q_n \cong Q_{n-1} \square K_2$, or Gray codes).
2. **Eulerian Circuit:** $Q_n$ is connected and $n$-regular (every vertex has degree $n$).  
   An undirected connected graph has an Eulerian circuit if and only if every vertex has **even** degree.  
   Therefore, $Q_n$ is Eulerian if and only if $n$ is **even**.
3. Combining both conditions: $Q_n$ is both Eulerian and Hamiltonian if and only if $n \ge 2$ is **even**.

---

### Question 3 (15 Points) — Tutte's Condition & Perfect Matchings in Trees [HW 06, Q4]
**Correct Answer: 3** (`T has no perfect matching, because o(T \ {u}) >= 2 > 1`).

#### Detailed Explanation:
1. Delete vertex $u$ from $T$. Since $v_1$ and $v_2$ are leaves whose **only** neighbor in $T$ is $u$, in $T \setminus \{u\}$ both $\{v_1\}$ and $\{v_2\}$ become isolated vertices (connected components of size $1$, which is **odd**).
2. Therefore, the number of odd connected components in $T \setminus \{u\}$ satisfies:
   $$o(T \setminus \{u\}) \ge 2 > 1 = |\{u\}|$$
3. By Tutte's Theorem (and HW 06, Q4), a necessary condition for $T$ to have a perfect matching is $o(T \setminus U) \le |U|$ for every $U \subseteq V$ (and specifically $o(T \setminus \{v\}) = 1$ for every vertex $v$).  
   Since $o(T \setminus \{u\}) \ge 2$, $T$ **cannot** have a perfect matching.  
   *(Intuitively, both $v_1$ and $v_2$ can only be matched to $u$, which is impossible in a matching. Also, since $|V(T \setminus \{u\})| = 9$ is odd, $o(T \setminus \{u\})$ is actually odd, ruling out Option 5).*

---

### Question 4 (15 Points) — König-Egerváry & Gallai's Theorem [HW 07, Q1]
**Correct Answer: 1** (`tau(G) = 9, and alpha(G) = 17`).

#### Detailed Explanation:
1. By the **König-Egerváry Theorem**, in any bipartite graph $G$, the size of a minimum vertex cover equals the size of a maximum matching:
   $$\tau(G) = \nu(G) = 9$$
2. By **Gallai's Theorem** (which holds for every graph without isolated requirements: the complement of a vertex cover is an independent set):
   $$\alpha(G) + \tau(G) = |V| \implies \alpha(G) = |V| - \tau(G) = 26 - 9 = 17$$
3. Thus, at most $17$ students can be seated simultaneously without cheating.

---

### Question 5 (15 Points) — Graph Coloring, Brooks' Theorem & Four-Color Theorem [Lecture 8]
**Correct Answer: 2** (`Only (I) and (II)`).

#### Detailed Explanation:
- **(I) is TRUE:** By **Brooks' Theorem**, for any connected simple graph $G$, $\chi(G) \le \Delta(G)$ unless $G$ is a complete graph $K_{\Delta+1}$ or an odd cycle (which has $\Delta = 2$). Since $\Delta(G) = 4 \ne 2$, $G$ cannot be an odd cycle. Thus, if $G \not\cong K_5$, Brooks' Theorem guarantees $\chi(G) \le 4$.
- **(II) is TRUE:** By the **Four-Color Theorem**, every planar graph is $4$-colorable, meaning its vertex set can be partitioned into $4$ independent sets (color classes): $V = V_1 \;\dot\cup\; V_2 \;\dot\cup\; V_3 \;\dot\cup\; V_4$. By the Pigeonhole Principle, at least one color class has size at least $\frac{|V|}{4} = \frac{40}{4} = 10$.
- **(III) is FALSE:** Being triangle-free ($\omega(G) \le 2$) does **not** imply $\chi(G) \le 2$. A graph is $2$-colorable if and only if it has **no odd cycles** (König's Theorem), not just no triangles. For example, an odd cycle $C_5$ (or a $4$-regular triangle-free non-bipartite graph) has no $K_3$ yet requires at least $3$ colors.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

---

### Part 1 (12 Points) — Edge Bound Forcing a Hamiltonian Cycle [HW 05, Q4]

#### Formal Proof:
1. **Recall Ore's Theorem:** If $G = (V, E)$ is a simple graph on $n \ge 3$ vertices such that for every pair of **non-adjacent** distinct vertices $u, v \in V$,
   $$\deg(u) + \deg(v) \ge n$$
   then $G$ contains a Hamiltonian cycle.
2. **Proof by Contradiction:**  
   Assume that $|E| > \binom{n - 1}{2} + 1$, yet $G$ does **not** satisfy Ore's condition.  
   Then there exist two distinct non-adjacent vertices $u, v \in V$ ($\{u, v\} \notin E$) such that:
   $$\deg(u) + \deg(v) \le n - 1$$
3. **Partitioning the Edge Set $E$:**  
   Every edge in $E$ falls into one of two disjoint categories:
   - Edges with at least one endpoint in $\{u, v\}$: since $\{u, v\} \notin E$, no edge has both endpoints in $\{u, v\}$, so the exact number of such edges is $\deg(u) + \deg(v) \le n - 1$.
   - Edges with both endpoints in $V \setminus \{u, v\}$: there are $n - 2$ vertices in $V \setminus \{u, v\}$, so the maximum possible number of edges among them is $\binom{n - 2}{2}$.
4. **Upper Bounding $|E|$:**  
   Summing the two bounds:
   $$|E| \le \binom{n - 2}{2} + (\deg(u) + \deg(v)) \le \binom{n - 2}{2} + (n - 1)$$
   Using Pascal's identity $\binom{n - 2}{2} + (n - 2) = \binom{n - 1}{2}$:
   $$\binom{n - 2}{2} + (n - 1) = \binom{n - 2}{2} + (n - 2) + 1 = \binom{n - 1}{2} + 1$$
   Thus $|E| \le \binom{n - 1}{2} + 1$.
5. **Contradiction:**  
   This directly contradicts the hypothesis that $|E| > \binom{n - 1}{2} + 1$.  
   Therefore, $G$ must satisfy Ore's condition for every non-adjacent pair $u, v$, and by Ore's Theorem $G$ contains a Hamiltonian cycle. $\blacksquare$

---

### Part 2 (13 Points) — 1-Factorization of $k$-Regular Bipartite Graphs [HW 06, Q1]

#### Formal Proof:
Let $G = (A \cup B, E)$ be a $k$-regular bipartite graph ($k \ge 1$).  
First, note that $|A| = |B|$: double-counting the edges gives $k|A| = |E| = k|B|$, and since $k \ge 1$, $|A| = |B|$.

We prove the theorem by **induction on $k \ge 1$**:

1. **Base Case ($k = 1$):**  
   If $G$ is $1$-regular, every vertex has degree $1$, meaning no two edges share a vertex and every vertex is covered by an edge. Thus $M_1 = E$ is itself a single perfect matching, giving $E = M_1$.

2. **Inductive Step:**  
   Assume the claim holds for every $(k - 1)$-regular bipartite graph (where $k \ge 2$).  
   Let $G = (A \cup B, E)$ be a $k$-regular bipartite graph.

   - **Step A: Proving $G$ has a perfect matching $M_k$ via Hall's Marriage Theorem.**  
     Let $S \subseteq A$ be an arbitrary subset, and let $N(S) \subseteq B$ be its neighborhood.  
     Count the set of edges $E(S, N(S))$ incident to $S$ in two ways:
     - Since every vertex in $S$ has degree $k$, there are **exactly** $k|S|$ edges leaving $S$.
     - Every edge leaving $S$ has its other endpoint in $N(S)$. Since every vertex in $N(S)$ has degree $k$ in $G$, the total number of edges incident to $N(S)$ is $k|N(S)|$.
     
     Therefore:
     $$k|S| = |E(S, N(S))| \le k|N(S)|$$
     Dividing by $k > 0$ yields $|S| \le |N(S)|$ for all $S \subseteq A$.  
     By Hall's Marriage Theorem, $G$ has a matching $M_k$ that saturates $A$. Since $|A| = |B|$, $M_k$ saturates all of $A \cup B$, so $M_k$ is a **perfect matching**.

   - **Step B: Removing $M_k$ and applying the Induction Hypothesis.**  
     Consider the subgraph $G' = (A \cup B, E \setminus M_k)$.  
     - $G'$ is still a bipartite graph with bipartition $(A, B)$.
     - Since $M_k$ is a perfect matching, it is incident to **exactly one** edge at every vertex $v \in V$. Hence:
       $$\deg_{G'}(v) = \deg_G(v) - 1 = k - 1 \quad \forall v \in V$$
     - Thus $G'$ is a $(k - 1)$-regular bipartite graph.
     
     By the induction hypothesis, $E \setminus M_k$ decomposes into $k - 1$ pairwise edge-disjoint perfect matchings:
     $$E \setminus M_k = M_1 \;\dot\cup\; M_2 \;\dot\cup\; \dots \;\dot\cup\; M_{k-1}$$
     Adding $M_k$ (which is disjoint from $E \setminus M_k$) gives:
     $$E = M_1 \;\dot\cup\; M_2 \;\dot\cup\; \dots \;\dot\cup\; M_{k-1} \;\dot\cup\; M_k$$
     completing the induction. $\blacksquare$
