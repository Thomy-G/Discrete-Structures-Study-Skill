# Complete Solutions — Quiz 2 Simulation 2
**Course:** Discrete Structures (89-2197) — Dr. Arnold Filtser  
**Coverage:** Lectures 5–7, Recitations 5–7, and Homework 5–7 *(No HW 8)*  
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

### Question 5 (15 Points) — Complements & Unions of Planar Graphs [HW 07, Q4]
**Correct Answer: 3** (`Only (II) is true`).

#### Detailed Explanation:
- **(I) is FALSE:** By HW 07, Q4(a), for **every** planar graph $G_1$ with $|V| > 10$ (here $|V| = 12 > 10$), the complement $\overline{G_1}$ is **never planar**!  
  In fact, if $E_1 = \emptyset$, then $\overline{G_1} = K_{12}$, which has $\binom{12}{2} = 66 > 3(12) - 6 = 30$ edges and is wildly non-planar. In general, $|E_1| + |\overline{E_1}| = \binom{12}{2} = 66$, whereas two planar graphs on 12 vertices can have at most $30 + 30 = 60 < 66$ edges combined.
- **(II) is TRUE:** By HW 07, Q4(b), $|E_1 \cup E_2| \le |E_1| + |E_2| \le (3n - 6) + (3n - 6) = 6n - 12$.  
  By the Handshaking Lemma, the average degree is $\frac{2|E_1 \cup E_2|}{n} \le \frac{12n - 24}{n} = 12 - \frac{24}{n} < 12$.  
  Since degrees are integers, there must exist a vertex of degree at most $11$: $\delta(G_1 \cup G_2) \le 11$.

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
