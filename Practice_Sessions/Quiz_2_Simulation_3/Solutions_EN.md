# Complete Solutions — Quiz 2 Simulation 3
**Course:** Discrete Structures (89-2197) — Dr. Arnold Filtser  
**Coverage:** Lectures 5–8 (MCQs include Graph Coloring); Open Question strictly from Homework 5–7 *(No HW 8 open questions)*  
**Max Score:** 100 Points (Part A: 75 Points, Part B: 25 Points)

---

## Part A: Multiple-Choice Questions (75 Points — 15 Points Each)

### Question 1 (15 Points) — Cyclic Ordering & Dirac's Theorem [HW 05, Q3]
**Correct Answer: 1** (`deg_G(a) = 21, and YES — Dirac's Theorem applies since 21 >= 30/2 = 15`).

#### Detailed Explanation:
1. Fix an arbitrary element $a \in \{1, 2, \dots, 30\}$. Define:
   - $S_2 = \{b \in A \mid b \equiv a \pmod 2\} \implies |S_2| = \frac{30}{2} = 15$
   - $S_3 = \{b \in A \mid b \equiv a \pmod 3\} \implies |S_3| = \frac{30}{3} = 10$
   - $S_5 = \{b \in A \mid b \equiv a \pmod 5\} \implies |S_5| = \frac{30}{5} = 6$
2. Pairwise intersections (by CRT, since $2, 3, 5$ are pairwise coprime):
   - $|S_2 \cap S_3| = \frac{30}{6} = 5$
   - $|S_2 \cap S_5| = \frac{30}{10} = 3$
   - $|S_3 \cap S_5| = \frac{30}{15} = 2$
3. Triple intersection:
   - $|S_2 \cap S_3 \cap S_5| = \frac{30}{30} = 1$ (namely, $a$ itself).
4. By the **Principle of Inclusion-Exclusion**:
   $$|S_2 \cup S_3 \cup S_5| = 15 + 10 + 6 - (5 + 3 + 2) + 1 = 31 - 10 + 1 = 22$$
5. Since $G$ is a **simple** graph (no self-loops), we exclude $b = a$ itself:
   $$\deg_G(a) = 22 - 1 = 21$$
6. Since $n = 30 \ge 3$ and $\delta(G) = 21 \ge \frac{30}{2} = 15$, **Dirac's Theorem** immediately guarantees that $G$ contains a Hamiltonian cycle.

---

### Question 2 (15 Points) — Vertex Coloring & Edge Coloring (Vizing's Theorem) [Lecture 8]
**Correct Answer: 1** (`chi(G) = 4, and chi'(G) in {5, 6}`).

#### Detailed Explanation:
1. **Vertex Chromatic Number $\chi(C_5 \square K_4)$:**  
   - For any Cartesian product of graphs, $\chi(H_1 \square H_2) = \max\{\chi(H_1), \chi(H_2)\}$.
   - Since $C_5$ is an odd cycle, $\chi(C_5) = 3$. Since $K_4$ is a clique of size $4$, $\chi(K_4) = 4$.
   - Therefore, $\chi(C_5 \square K_4) = \max\{3, 4\} = 4$.
2. **Edge Chromatic Index $\chi'(C_5 \square K_4)$:**  
   - Every vertex $(u, v) \in V(C_5 \square K_4)$ has degree $\deg_{C_5}(u) + \deg_{K_4}(v) = 2 + 3 = 5$, so the maximum degree is $\Delta(G) = 5$.
   - By **Vizing's Theorem**, for every simple graph $G$, $\Delta(G) \le \chi'(G) \le \Delta(G) + 1$.
   - Thus $\chi'(G) \in \{5, 6\}$.

---

### Question 3 (15 Points) — Augmenting Path Length Dynamics [HW 06, Q3(b)]
**Correct Answer: 3** (`|E(P')| >= 9`).

#### Detailed Explanation:
1. By HW 06, Q3(b), if $P$ is a shortest $M$-augmenting path and $P'$ is an $M'$-augmenting path (where $M' = M \oplus E(P)$), then:
   $$|E(P')| \ge |E(P)| + 2|E(P) \cap E(P')|$$
2. Substituting $|E(P)| = 5$ and $|E(P) \cap E(P')| = 2$:
   $$|E(P')| \ge 5 + 2(2) = 9$$

---

### Question 4 (15 Points) — Euler's Formula for Disconnected Planar Graphs [HW 07, Q2]
**Correct Answer: 3** (`|F| = 7`).

#### Detailed Explanation:
1. For a planar graph with $c$ connected components, the generalized Euler's Formula is:
   $$|V| - |E| + |F| = 1 + c$$
   *(Equivalently, you can add $c - 1 = 2$ edges to connect the $3$ components into a single connected planar graph without creating any new faces: $|V| = 12$, $|E'| = 15 + 2 = 17$, and $|V| - |E'| + |F| = 2 \implies 12 - 17 + |F| = 2 \implies |F| = 7$).*
2. Direct substitution:
   $$12 - 15 + |F| = 1 + 3 = 4 \implies |F| = 7$$

---

### Question 5 (15 Points) — Faces in 3-Regular Bipartite Planar Graphs [HW 07, Q5]
**Correct Answer: 1** (`G must have exactly 6 quadrilateral faces (regardless of how many hexagonal faces it has)`).

#### Detailed Explanation:
1. Let $f_4$ be the number of quadrilateral faces (degree $4$) and $f_6$ be the number of hexagonal faces (degree $6$). Since all faces have degree $4$ or $6$:
   $$|F| = f_4 + f_6$$
2. Since every edge borders two distinct faces, the Face Handshaking Lemma gives:
   $$2|E| = \sum_{f \in F} \deg(f) = 4f_4 + 6f_6$$
3. Since $G$ is $3$-regular, the Vertex Handshaking Lemma gives:
   $$3|V| = 2|E| \implies |V| = \frac{2}{3}|E|$$
4. Substitute $|V| = \frac{2}{3}|E|$ into Euler's Formula ($|V| - |E| + |F| = 2$):
   $$\frac{2}{3}|E| - |E| + |F| = 2 \implies |F| - \frac{1}{3}|E| = 2 \implies 6|F| - 2|E| = 12$$
5. Now substitute $|F| = f_4 + f_6$ and $2|E| = 4f_4 + 6f_6$:
   $$6(f_4 + f_6) - (4f_4 + 6f_6) = 12 \implies 2f_4 = 12 \implies f_4 = 6$$
   Notice that $f_6$ cancels out completely! Thus $G$ has **exacty $6$ quadrilateral faces** regardless of $f_6$.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

---

### Part 1 (12 Points) — Short Augmenting Paths in Hopcroft-Karp [HW 06, Q2]

#### Formal Proof:
1. Consider the symmetric difference subgraph $H = (V, M \oplus M^*)$, where $M \oplus M^* = (M \setminus M^*) \cup (M^* \setminus M)$.
2. Because both $M$ and $M^*$ are matchings, every vertex $v \in V$ has $\deg_H(v) \le 2$.  
   Therefore, every connected component of $H$ is an isolated vertex, an even alternating cycle, or an alternating path.
3. Let $t$ be the number of connected components of $H$ that are **$M$-augmenting paths** (odd-length alternating paths starting and ending with edges from $M^*$).  
   In every even cycle and every even path, the number of edges from $M^*$ equals the number of edges from $M$. Only $M$-augmenting paths contain strictly more edges from $M^*$ than from $M$ (each having **1 more** edge from $M^*$ than from $M$).  
   Therefore:
   $$t \ge |M^* \setminus M| - |M \setminus M^*| = |M^*| - |M|$$
   Using $|M^*| = k$ and the given hypothesis $|M| < k - \sqrt{k}$:
   $$t \ge k - |M| > k - (k - \sqrt{k}) = \sqrt{k}$$
   Let $P_1, P_2, \dots, P_t$ be these $t > \sqrt{k}$ vertex-disjoint (hence edge-disjoint) $M$-augmenting paths in $H$.
4. **Upper bound on total edges in $H$:**  
   Since $M \oplus M^* \subseteq M \cup M^*$:
   $$|E(H)| = |M \oplus M^*| \le |M| + |M^*| < (k - \sqrt{k}) + k = 2k - \sqrt{k}$$
5. **Proof by Contradiction:**  
   Assume for contradiction that **every** $M$-augmenting path $P_i$ ($1 \le i \le t$) has length strictly greater than $2\sqrt{k} - 1$.  
   Since the paths $P_1, \dots, P_t$ are pairwise edge-disjoint subgraphs of $H$:
   $$|E(H)| \ge \sum_{i=1}^t |E(P_i)| > t \cdot (2\sqrt{k} - 1) > \sqrt{k} \cdot (2\sqrt{k} - 1) = 2k - \sqrt{k}$$
6. Combining steps 4 and 5 gives:
   $$2k - \sqrt{k} < |E(H)| < 2k - \sqrt{k}$$
   a contradiction!
7. Therefore, at least one $M$-augmenting path in $H$ (and hence in $G$) must have length at most $2\sqrt{k} - 1$. $\blacksquare$

---

### Part 2 (13 Points) — Complements and Unions of Planar Graphs [HW 07, Q4]

#### Proof of (1) (7 Points):
1. Let $G = (V, E)$ be a planar graph on $n = |V| > 10$ vertices (so $n \ge 11$).  
   Assume for contradiction that its complement $\overline{G} = (V, \overline{E})$ is also planar.
2. Since $n \ge 11 \ge 3$, by the fundamental planar edge bound (which holds for all planar graphs, connected or disconnected, HW 07 Q2a):
   $$|E| \le 3n - 6 \quad \text{and} \quad |\overline{E}| \le 3n - 6$$
3. On the other hand, $E$ and $\overline{E}$ partition the edge set of the complete graph $K_n$, so:
   $$|E| + |\overline{E}| = \binom{n}{2} = \frac{n(n - 1)}{2}$$
4. Combining the two relations:
   $$\frac{n(n - 1)}{2} \le (3n - 6) + (3n - 6) = 6n - 12$$
   Multiplying by $2$ and rearranging:
   $$n^2 - n \le 12n - 24 \implies n^2 - 13n + 24 \le 0$$
5. Evaluate $f(n) = n^2 - 13n + 24$ for $n \ge 11$:  
   Notice $f(n) = (n - \frac{13}{2})^2 - \frac{73}{4}$ is strictly increasing for $n \ge 7$.  
   At $n = 11$:
   $$f(11) = 11^2 - 13(11) + 24 = 121 - 143 + 24 = 2 > 0$$
   Therefore, for every $n \ge 11$, $n^2 - 13n + 24 \ge 2 > 0$, contradicting $n^2 - 13n + 24 \le 0$.  
   Hence, $\overline{G}$ is **non-planar**. $\blacksquare$

#### Proof of (2) (6 Points):
1. Let $n = |V|$. If $n \le 12$, every vertex in a simple graph on $n$ vertices has degree at most $n - 1 \le 11$, so $\delta(G \cup G') \le 11$ holds trivially.
2. Suppose $n \ge 13$ (in particular, $n \ge 3$). Since both $G$ and $G'$ are planar graphs on $n$ vertices:
   $$|E| \le 3n - 6 \quad \text{and} \quad |E'| \le 3n - 6$$
3. Therefore, the number of edges in the union $G \cup G' = (V, E \cup E')$ satisfies:
   $$|E \cup E'| \le |E| + |E'| \le (3n - 6) + (3n - 6) = 6n - 12$$
4. Assume for contradiction that $\delta(G \cup G') \ge 12$, i.e., $\deg_{G \cup G'}(v) \ge 12$ for every $v \in V$.  
   By the Handshaking Lemma:
   $$2|E \cup E'| = \sum_{v \in V} \deg_{G \cup G'}(v) \ge 12n \implies |E \cup E'| \ge 6n$$
5. This contradicts $|E \cup E'| \le 6n - 12 < 6n$.  
   Hence, there must exist at least one vertex of degree at most $11$: $\delta(G \cup G') \le 11$. $\blacksquare$
