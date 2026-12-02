# Complete Solutions — Quiz 2 Simulation 1
**Course:** Discrete Structures (89-2197) — Dr. Arnold Filtser  
**Coverage:** Lectures 5–7, Recitations 5–7, and Homework 5–7 *(No HW 8)*  
**Max Score:** 100 Points (Part A: 75 Points, Part B: 25 Points)

---

## Part A: Multiple-Choice Questions (75 Points — 15 Points Each)

### Question 1 (15 Points) — Eulerian Circuits & Cartesian Products [HW 05, Q5(b)]
**Correct Answer: 4** ($K_5 \square K_9$).

#### Detailed Explanation:
1. For $m, n > 1$, both $K_m$ and $K_n$ are connected, so $K_m \square K_n$ is connected (HW 05, Q5a).
2. An undirected connected graph has an Eulerian circuit if and only if **every vertex has even degree**.
3. Every vertex $(u, v) \in V(K_m \square K_n)$ has degree $(m - 1) + (n - 1) = m + n - 2$.
4. Thus $m + n - 2$ is even $\iff m + n$ is even $\iff m \equiv n \pmod 2$ (both even or both odd).
5. Checking the options:
   - $K_3 \square K_4$: $3 + 4 - 2 = 5$ (odd)
   - $K_5 \square K_6$: $5 + 6 - 2 = 9$ (odd)
   - $K_4 \square K_7$: $4 + 7 - 2 = 9$ (odd)
   - **$K_5 \square K_9$:** $5 + 9 - 2 = 12$ (**even**!) ✅
   - $K_2 \square K_5$: $2 + 5 - 2 = 5$ (odd)

---

### Question 2 (15 Points) — Edge Density Forcing Hamiltonian Cycles [HW 05, Q4]
**Correct Answer: 3** ($m = 23$).

#### Detailed Explanation:
1. By HW 05, Q4 (derived from Ore's Theorem), any simple graph on $n \ge 3$ vertices with:
   $$|E| > \binom{n - 1}{2} + 1$$
   is guaranteed to contain a Hamiltonian cycle.
2. For $n = 8$:
   $$\binom{8 - 1}{2} + 1 = \binom{7}{2} + 1 = \frac{7 \times 6}{2} + 1 = 21 + 1 = 22$$
3. Therefore, $|E| \ge 23$ strictly guarantees a Hamiltonian cycle.
4. *(Tightness check)*: With $m = 22$ edges, you can take $K_7$ (21 edges) and attach an 8th vertex with a single edge (1 edge, total 22 edges). That vertex has degree 1, so the graph has no Hamiltonian cycle! Thus $m = 23$ is the exact minimum.

---

### Question 3 (15 Points) — Hall's Marriage Theorem & Bipartite Matchings [HW 06, Q1]
**Correct Answer: 1** (`Only (I)`).

#### Detailed Explanation:
- **(I) is TRUE:** By HW 06, Q1, every $k$-regular bipartite graph ($k \ge 1$) has a 1-factorization into $k$ pairwise edge-disjoint perfect matchings (proved by induction using Hall's Marriage Theorem).
- **(II) is FALSE:** Consider $A = \{a_1, \dots, a_6\}$ and $B = \{b_1, \dots, b_6\}$. Connect $a_1, a_2, a_3$ only to $\{b_1, b_2\}$ (so $a_1, a_2, a_3$ each have degree 2, and $b_1, b_2$ each have degree 3). Then $|N(\{a_1, a_2, a_3\})| = 2 < 3$, violating Hall's condition! (You can connect $a_4, a_5, a_6$ to $b_3, b_4, b_5, b_6$ with degree 2 each). Thus no perfect matching exists.
- **(III) is FALSE:** Hall's condition must hold for **all** subsets $S \subseteq A$, not just those of size $\le 3$. For example, if $4$ vertices in $A$ only have $3$ total neighbors in $B$ (e.g., a $K_{4, 3}$ component plus a $K_{2, 3}$ component), every subset of size $\le 3$ has $|N(S)| \ge |S|$, yet for the subset $S$ of size $4$, $|N(S)| = 3 < 4$, so no perfect matching exists.

---

### Question 4 (15 Points) — Symmetric Difference & Berge's Lemma [HW 06, Q2 & Q3]
**Correct Answer: 2** (`H contains at least 4 vertex-disjoint M-augmenting paths`).

#### Detailed Explanation:
1. In $H = (V, M \oplus M^*)$, every vertex has degree at most 2 (at most one incident edge from $M$ and one from $M^*$). Therefore, every connected component of $H$ is either an isolated vertex, an even alternating cycle, or an alternating path.
2. In any even cycle or even-length path, the number of edges from $M^*$ equals the number of edges from $M$.
3. Only an $M$-augmenting path (an odd-length path starting and ending with edges from $M^*$) has strictly more edges from $M^*$ than from $M$—specifically, **exactly 1 more edge** from $M^*$ than from $M$.
4. Since $|M^* \setminus M| - |M \setminus M^*| = |M^*| - |M| = 10 - 6 = 4$, there must be **at least 4** connected components that are $M$-augmenting paths. Because they are distinct connected components, they are vertex-disjoint!
5. Why the other options fail:
   - (1) & (4) fail because $H$ can also contain even alternating cycles or $M^*$-augmenting paths (as long as the net difference is 4).
   - (3) fails because $M$ and $M^*$ may share edges, so $|M \oplus M^*| = |M| + |M^*| - 2|M \cap M^*| \le 16$.

---

### Question 5 (15 Points) — Planar Graphs, Euler's Formula & Girth [HW 07, Q2 & Q3]
**Correct Answer: 2** (`max |E| = 16, and |F| = 8`).

#### Detailed Explanation:
1. Since $G$ is triangle-free, its girth satisfies $d \ge 4$.
2. By HW 07, Q3(a), for a connected planar graph with girth $d \ge 4$:
   $$|E| \le \frac{4}{4 - 2}(|V| - 2) = 2|V| - 4$$
   For $|V| = 10$:
   $$\max |E| = 2(10) - 4 = 16$$
3. By Euler's Formula for connected planar graphs ($|V| - |E| + |F| = 2$):
   $$10 - 16 + |F| = 2 \implies |F| = 8$$

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

---

### Part 1 (12 Points) — The Union of Two Matchings is Bipartite [HW 05, Q2]

#### Formal Proof:
1. Let $G' = (V, M_1 \cup M_2)$, where $M_1$ and $M_2$ are matchings in $G$.
2. By definition of a matching, every vertex $v \in V$ is incident to at most $1$ edge in $M_1$ and at most $1$ edge in $M_2$.  
   Therefore, in $G'$:
   $$\deg_{G'}(v) \le 2 \quad \forall v \in V$$
3. By König's Theorem, a graph is bipartite if and only if it contains **no odd cycles**.  
   Let $C = (v_0, v_1, v_2, \dots, v_{k-1}, v_0)$ be any simple cycle of length $k \ge 3$ in $G'$.
4. Notice that no edge of $C$ can belong to **both** $M_1$ and $M_2$: if an edge $e = \{v_i, v_{i+1}\} \in M_1 \cap M_2$, then $v_i$ already uses its single allowed edge from $M_1$ and its single allowed edge from $M_2$ on $e$, meaning $\deg_{G'}(v_i) = 1$—impossible since every vertex on a cycle has degree $2$.  
   Thus, every edge on $C$ belongs exclusively to $M_1 \setminus M_2$ or exclusively to $M_2 \setminus M_1$.
5. Furthermore, two consecutive edges on $C$ share a vertex, so they **cannot** both belong to $M_1$ (nor both to $M_2$), because $M_1$ and $M_2$ are matchings.  
   Hence, the edges along the cycle $C$ must strictly **alternate** between $M_1$ and $M_2$.
6. Without loss of generality, suppose edge $e_0 = \{v_0, v_1\} \in M_1$. Then:
   - Edges with even indices ($e_0, e_2, e_4, \dots$) belong to $M_1$.
   - Edges with odd indices ($e_1, e_3, e_5, \dots$) belong to $M_2$.
   
   The last edge $e_{k-1} = \{v_{k-1}, v_0\}$ shares vertex $v_0$ with $e_0 \in M_1$, so $e_{k-1}$ must belong to $M_2$.  
   Therefore, $k - 1$ must be odd, which means the cycle length $k$ is **even**.
7. Since every cycle in $G'$ has even length, $G'$ contains no odd cycles. By König's Theorem, $G'$ is bipartite. $\blacksquare$

---

### Part 2 (13 Points) — Girth-Dependent Planar Edge Bound [HW 07, Q3]

#### Proof of (1) (9 Points):
1. Let $G = (V, E)$ be a connected planar graph with $|V| \ge 3$ and shortest simple cycle length (girth) $d \ge 3$.
2. Fix a planar embedding of $G$ with face set $F$.
   - If $G$ has no cycles (i.e., $G$ is a tree), then $|E| = |V| - 1$. Wait: the problem states its shortest simple cycle has length $d$, so $G$ contains at least one cycle, meaning $|F| \ge 2$.
3. Because every face boundary contains a simple cycle (or closed walk of length at least the girth $d$), the degree (number of boundary edges, counting bridges twice) of every face $f \in F$ satisfies:
   $$\deg(f) \ge d \quad \forall f \in F$$
4. Summing face degrees over all faces and using the Face Handshaking Lemma ($\sum_{f \in F} \deg(f) = 2|E|$, since each edge borders either two faces once or one face twice):
   $$d|F| \le \sum_{f \in F} \deg(f) = 2|E| \implies |F| \le \frac{2}{d}|E|$$
5. Since $G$ is connected and planar, Euler's Formula gives $|V| - |E| + |F| = 2$, so $|F| = 2 - |V| + |E|$. Substituting into the inequality above:
   $$2 - |V| + |E| \le \frac{2}{d}|E|$$
6. Rearranging terms:
   $$|E|\left(1 - \frac{2}{d}\right) \le |V| - 2 \implies |E|\left(\frac{d - 2}{d}\right) \le |V| - 2$$
   Since $d \ge 3$, we have $d - 2 > 0$, so multiplying by $\frac{d}{d - 2}$ preserves the inequality:
   $$|E| \le \frac{d}{d - 2}(|V| - 2) \quad \blacksquare$$

#### Proof of (2) (4 Points):
1. Let $G = (V, E)$ be a triangle-free planar graph. If $G$ is disconnected, we can consider a single connected component; if $|V| \le 3$, every vertex clearly has degree $\le 2 \le 3$.
2. Suppose $G$ is connected with $|V| \ge 3$ and contains a cycle. Since $G$ is triangle-free, its girth satisfies $d \ge 4$.  
   Notice that $\frac{d}{d - 2} = 1 + \frac{2}{d - 2}$ is decreasing in $d$, so for $d \ge 4$:
   $$|E| \le \frac{4}{4 - 2}(|V| - 2) = 2|V| - 4$$
   *(If $G$ is acyclic/a tree, $|E| = |V| - 1 \le 2|V| - 4$ for $|V| \ge 3$ also holds.)*
3. Assume for contradiction that $\delta(G) \ge 4$ (every vertex has degree at least $4$).  
   By the Handshaking Lemma:
   $$2|E| = \sum_{v \in V} \deg(v) \ge 4|V| \implies |E| \ge 2|V|$$
4. This directly contradicts $|E| \le 2|V| - 4 < 2|V|$.  
   Therefore, $G$ must contain a vertex of degree at most $3$: $\delta(G) \le 3$. $\blacksquare$
