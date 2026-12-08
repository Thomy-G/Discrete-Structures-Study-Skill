# Quiz 2 Simulation 1 — Discrete Structures (89-2197)
**Lecturer:** Dr. Arnold Filtser  
**Coverage:** Lectures 5–7, Recitations 5–7, and Homework Assignments 5–7 *(No HW 8)*  
**Time Limit:** 90 Minutes  
**Total Points:** 100 Points  

### Structure:
- **Part A (75 Points):** 5 Multiple-Choice Questions (15 points each). Exactly **one** correct answer per question. *(The 20% "I Don't Know" policy does not apply to multiple-choice questions).*
- **Part B (25 Points):** 1 Open Proof Question drawn directly from Homework Assignments 5–7. *(The 20% "I Don't Know" policy applies to the open question or to an entire sub-question).*
- Standard conventions: all graphs are finite, simple, and undirected unless stated otherwise.

---

## Part A: Multiple-Choice Questions (75 Points — 15 Points Each)

### Question 1 (15 Points) — Eulerian Circuits & Cartesian Products [HW 05, Q5(b)]
Recall that the Cartesian product $K_m \square K_n$ has vertex set $V(K_m) \times V(K_n)$, and every vertex $(u, v)$ has degree $\deg(u) + \deg(v) = (m - 1) + (n - 1) = m + n - 2$.

Which of the following graphs contains an **Eulerian circuit**?

1. $K_3 \square K_4$
2. $K_5 \square K_6$
3. $K_4 \square K_7$
4. $K_5 \square K_9$
5. $K_2 \square K_5$
6. None of the above answers is correct.

---

### Question 2 (15 Points) — Edge Density Forcing Hamiltonian Cycles [HW 05, Q4]
Let $G = (V, E)$ be a simple undirected graph on $|V| = 8$ vertices.  
What is the **minimum number of edges** $m$ that strictly **guarantees** $G$ contains a Hamiltonian cycle (regardless of how the edges are placed)?

1. $m = 21$
2. $m = 22$
3. $m = 23$
4. $m = 24$
5. $m = 28$
6. None of the above answers is correct.

---

### Question 3 (15 Points) — Hall's Marriage Theorem & Bipartite Matchings [HW 06, Q1]
Let $G = (A \cup B, E)$ be a bipartite graph with $|A| = |B| = 6$.  
Consider the following three assertions:
- **(I)** If $G$ is $3$-regular, then $G$ can be partitioned into $3$ pairwise edge-disjoint perfect matchings.
- **(II)** If every vertex in $A$ has degree $\ge 2$ and every vertex in $B$ has degree $\le 3$, then $G$ must have a perfect matching.
- **(III)** If for every subset $S \subseteq A$ with $|S| \le 3$ we have $|N(S)| \ge |S|$, then $G$ must have a perfect matching.

Which of these assertions are **always true**?

1. Only (I)
2. Only (I) and (II)
3. Only (I) and (III)
4. (I), (II), and (III) are all always true.
5. None of them is always true.
6. None of the above answers is correct.

---

### Question 4 (15 Points) — Symmetric Difference & Berge's Lemma [HW 06, Q2 & Q3]
Let $G = (V, E)$ be a simple graph. Let $M$ be a matching in $G$ of size $|M| = 6$, and let $M^*$ be a maximum matching in $G$ of size $|M^*| = 10$.  
Consider the symmetric difference subgraph $H = (V, M \oplus M^*)$.

Which of the following statements is **guaranteed to be true** about $H$?

1. Every connected component of $H$ is an $M$-augmenting path.
2. $H$ contains at least $4$ vertex-disjoint $M$-augmenting paths.
3. $H$ contains exactly $16$ edges.
4. $H$ contains no cycles.
5. $H$ is connected and bipartite.
6. None of the above answers is correct.

---

### Question 5 (15 Points) — Planar Graphs, Euler's Formula & Girth [HW 07, Q2 & Q3]
Let $G = (V, E)$ be a **connected, triangle-free planar graph** on $|V| = 10$ vertices.  
What is the **maximum possible number of edges** $|E|$ in $G$, and if $G$ achieves this maximum number of edges, how many faces $|F|$ does its planar embedding have?

1. $\max |E| = 24$, and $|F| = 16$.
2. $\max |E| = 16$, and $|F| = 8$.
3. $\max |E| = 16$, and $|F| = 6$.
4. $\max |E| = 18$, and $|F| = 10$.
5. $\max |E| = 20$, and $|F| = 12$.
6. None of the above answers is correct.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

Answer **both** of the following two sub-questions:

#### Part 1 (12 Points) — Union of Two Matchings is Bipartite [Homework 5, Question 2]
Let $G = (V, E)$ be an undirected graph, and let $M_1, M_2 \subseteq E$ be two matchings in $G$.  
Consider the subgraph formed by the union of both matchings:
$$G' = (V, M_1 \cup M_2)$$
**Prove formally** that $G'$ is a **bipartite graph**.

*(Hint: Analyze the maximum degree in $G'$, characterize the cycles of $G'$, and apply König's Theorem).*


---

#### Part 2 (13 Points) — Girth-Dependent Planar Edge Bound [Homework 7, Question 3(a) & 3(b)]
Let $G = (V, E)$ be a connected planar graph with $|V| \ge 3$ whose shortest simple cycle has length $d \ge 3$ (i.e., the girth of $G$ is $d$).

1. **(9 Points)** **Prove** that:
   $$|E| \le \frac{d}{d - 2}(|V| - 2)$$
2. **(4 Points)** **Conclude** that every triangle-free planar graph ($d \ge 4$) contains a vertex of degree at most $3$ (i.e., $\delta(G) \le 3$).
