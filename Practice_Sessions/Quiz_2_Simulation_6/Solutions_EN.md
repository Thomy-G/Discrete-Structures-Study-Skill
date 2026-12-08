# Complete Solutions — Quiz 2 Simulation 6
**Course:** Discrete Structures (89-2197) — Dr. Arnold Filtser  
**Coverage:** Lectures 5–8 (MCQs include Graph Coloring); Open Question strictly HW 05–07  
**Max Score:** 100 Points (Part A: 75 Points, Part B: 25 Points)

---

## Part A: Multiple-Choice Questions (75 Points — 15 Points Each)

### Question 1 (15 Points) — Cartesian Products: Eulerian & Hamiltonian [HW 05, Q5]
**Correct Answer: 2** (`|V(G)| = 24, every vertex has degree 8, and G is both Eulerian and Hamiltonian`).

#### Detailed Explanation:
1. **Vertex count:** $|V(K_4 \square K_6)| = |V(K_4)| \cdot |V(K_6)| = 4 \times 6 = 24$.
2. **Vertex degree:** Every vertex $(u, v)$ has degree $\deg_{K_4}(u) + \deg_{K_6}(v) = 3 + 5 = 8$.
3. **Eulerian:** Since $K_4$ and $K_6$ are connected, $G$ is connected (HW 05 Q5a). Since every vertex has even degree ($8$), $G$ contains an Eulerian circuit.
4. **Hamiltonian:** Both $K_4$ and $K_6$ contain Hamiltonian cycles, so by HW 05 Q5(c), $K_4 \square K_6$ contains a Hamiltonian cycle.

---

### Question 2 (15 Points) — Matchings & Vertex Covers in Non-Bipartite Graphs [Lecture 6 / HW 07]
**Correct Answer: 2** (`nu(C_7) = 3, tau(C_7) = 4, alpha(C_7) = 3`).

#### Detailed Explanation:
1. **Maximum matching $\nu(C_7)$:** Each edge uses $2$ vertices, so $\nu(C_7) \le \lfloor 7/2 \rfloor = 3$, easily achieved by picking $3$ alternating edges.
2. **Maximum independent set $\alpha(C_7)$:** No two adjacent vertices can be picked, so $\alpha(C_7) \le \lfloor 7/2 \rfloor = 3$ (e.g., vertices $1, 3, 5$).
3. **Minimum vertex cover $\tau(C_7)$:** By Gallai's Theorem (which holds for **all** graphs), $\tau(C_7) = |V| - \alpha(C_7) = 7 - 3 = 4$.  
   *(Notice $\tau(C_7) = 4 > 3 = \nu(C_7)$ — König-Egerváry equality $\tau = \nu$ does **not** hold for non-bipartite graphs!)*

---

### Question 3 (15 Points) — Graph Minors & Wagner's Theorem [Lecture 7 / HW 07, Q6]
**Correct Answer: 2** (`Only (I) and (II)`).

#### Detailed Explanation:
- **(I) is TRUE:** Definition of a graph minor (vertex deletions, edge deletions, and edge contractions).
- **(II) is TRUE:** Exact statement of **Wagner's Theorem**.
- **(III) is FALSE:** The Petersen graph is **non-planar**! Contracting the $5$ "spoke" edges connecting its outer $5$-cycle to its inner $5$-star yields $K_5$ as a minor. Having $|E| \le 3|V| - 6$ is only necessary, not sufficient, for planarity.

---

### Question 4 (15 Points) — Edge Chromatic Index of Prism Graphs [Lecture 8]
**Correct Answer: 1** (`Delta(G) = 5, and chi'(G) = 5`).

#### Detailed Explanation:
1. **Maximum degree:** $\Delta(K_5 \square K_2) = \Delta(K_5) + \Delta(K_2) = 4 + 1 = 5$.
2. **Edge chromatic index (HW 08, Q4b):** Every prism graph $H \square K_2$ is **Class 1**, meaning $\chi'(H \square K_2) = \Delta(H) + 1 = \Delta(H \square K_2)$!  
   *Quick proof:* By Vizing's Theorem, $K_5$ can be edge-colored with $\Delta(K_5) + 1 = 5$ colors. Color both copies of $K_5$ identically using $\{1, 2, 3, 4, 5\}$. Since each vertex $v \in V(K_5)$ has degree $4$, there is at least one color $c(v) \in \{1, 2, 3, 4, 5\}$ missing at $v$ in both copies. Color the vertical edge $\{(v, 1), (v, 2)\}$ with $c(v)$! That gives a valid $5$-edge-coloring, so $\chi'(K_5 \square K_2) = 5$.

---

### Question 5 (15 Points) — Chromatic Number of Wheel Graphs $W_n$ [Lecture 8]
**Correct Answer: 2** (`chi(W_7) = 4, and chi(W_8) = 3`).

#### Detailed Explanation:
The central hub vertex $v$ is adjacent to **every** vertex of $C_n$, so $v$ must receive a brand-new color that is not used anywhere on $C_n$. Therefore:
$$\chi(W_n) = \chi(C_n) + 1$$
- For $n = 7$ (odd cycle): $\chi(C_7) = 3 \implies \chi(W_7) = 3 + 1 = 4$.
- For $n = 8$ (even cycle): $\chi(C_8) = 2 \implies \chi(W_8) = 2 + 1 = 3$.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

---

### Part 1 (12 Points) — Augmenting Path Length Dynamics [HW 06, Q3]

#### Proof of (1) (5 Points):
1. Since $P$ is an $M$-augmenting path, $M' = M \oplus E(P)$ is a valid matching with $|M'| = |M| + 1$.
2. Since $P'$ is an $M'$-augmenting path, $N = M' \oplus E(P') = M \oplus E(P) \oplus E(P')$ is a valid matching with:
   $$|N| = |M'| + 1 = |M| + 2$$
3. Consider the symmetric difference subgraph $G' = (V, N \oplus M)$. Since both $N$ and $M$ are matchings, every vertex in $G'$ has degree at most $2$, so every connected component of $G'$ is an isolated vertex, an even alternating cycle, or an alternating path.
4. Only $M$-augmenting paths (odd alternating paths starting and ending with edges of $N$) have strictly more edges from $N$ than from $M$ (each contributing $+1$). Since $|N \setminus M| - |M \setminus N| = |N| - |M| = 2$, $G'$ must contain **at least $2$ distinct connected components** $P_1, P_2$ that are $M$-augmenting paths. Being distinct connected components, $P_1$ and $P_2$ are **vertex-disjoint** (and edge-disjoint). $\blacksquare$

#### Proof of (2) (7 Points):
1. Notice that by associativity and self-cancellation of symmetric difference ($\oplus$):
   $$N \oplus M = (M \oplus E(P) \oplus E(P')) \oplus M = E(P) \oplus E(P')$$
2. Since $P_1$ and $P_2$ are edge-disjoint subgraphs of $G' = (V, E(P) \oplus E(P'))$, we have:
   $$|E(P_1)| + |E(P_2)| \le |E(P) \oplus E(P')|$$
3. Because $P$ is a **shortest** $M$-augmenting path in $G$, and both $P_1$ and $P_2$ are $M$-augmenting paths in $G$:
   $$|E(P_1)| \ge |E(P)| \quad \text{and} \quad |E(P_2)| \ge |E(P)|$$
   Therefore:
   $$2|E(P)| \le |E(P_1)| + |E(P_2)| \le |E(P) \oplus E(P')|$$
4. Using the standard symmetric difference size identity $|A \oplus B| = |A| + |B| - 2|A \cap B|$:
   $$2|E(P)| \le |E(P)| + |E(P')| - 2|E(P) \cap E(P')|$$
5. Rearranging terms yields:
   $$|E(P')| \ge |E(P)| + 2|E(P) \cap E(P')| \quad \blacksquare$$

---

### Part 2 (13 Points) — Quadrilateral Faces in 3-Regular Bipartite Planar Graphs [HW 07, Q5]

#### Formal Proof:
1. Let $G = (V, E)$ be a connected, planar, bipartite, $3$-regular graph where every edge borders two distinct faces (so $G$ has no bridges, and every face boundary is a closed walk containing a cycle).
2. Because $G$ is **bipartite**, it contains **no odd cycles** (and no odd closed walks). Since $G$ is simple, every cycle has length at least $4$ and must be **even** ($4, 6, 8, \dots$).  
   Therefore, every face $f \in F$ has degree $\deg(f) \in \{4, 6, 8, \dots\}$ — in particular, either $\deg(f) = 4$ or $\deg(f) \ge 6$.
3. Let $f_4$ be the number of quadrilateral faces (faces of degree $4$). The remaining $|F| - f_4$ faces each have degree at least $6$.
4. By the **Face Handshaking Lemma** ($\sum_{f \in F} \deg(f) = 2|E|$):
   $$2|E| = \sum_{f \in F} \deg(f) \ge 4 f_4 + 6(|F| - f_4) = 6|F| - 2 f_4$$
5. On the other hand, since $G$ is **$3$-regular**, the Vertex Handshaking Lemma gives:
   $$3|V| = 2|E| \implies |V| = \frac{2}{3}|E|$$
6. Substitute $|V| = \frac{2}{3}|E|$ into **Euler's Formula** ($|V| - |E| + |F| = 2$):
   $$\frac{2}{3}|E| - |E| + |F| = 2 \implies |F| - \frac{1}{3}|E| = 2$$
   Multiplying both sides by $6$:
   $$6|F| - 2|E| = 12 \implies 2|E| = 6|F| - 12$$
7. Substitute $2|E| = 6|F| - 12$ into the inequality from Step 4:
   $$6|F| - 12 \ge 6|F| - 2 f_4$$
   Subtracting $6|F|$ from both sides:
   $$-12 \ge -2 f_4 \implies 2 f_4 \ge 12 \implies f_4 \ge 6$$
   Therefore, $G$ must have **at least $6$ quadrilateral faces**. $\blacksquare$
