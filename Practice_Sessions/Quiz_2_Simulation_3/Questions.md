# Quiz 2 Simulation 3 — Discrete Structures (89-2197)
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

### Question 1 (15 Points) — Cyclic Ordering & Dirac's Theorem [HW 05, Q3]
Let $A = \{1, 2, \dots, 30\}$. Define a simple graph $G = (A, E)$ where two distinct elements $a, b \in A$ are connected by an edge if and only if:
$$a \equiv b \pmod 2 \;\lor\; a \equiv b \pmod 3 \;\lor\; a \equiv b \pmod 5$$
What is the degree $\deg_G(a)$ of every vertex $a \in A$, and does **Dirac's Theorem** immediately guarantee that $G$ has a Hamiltonian cycle?

1. $\deg_G(a) = 21$, and YES — Dirac's Theorem applies since $21 \ge \frac{30}{2} = 15$.
2. $\deg_G(a) = 22$, and YES — Dirac's Theorem applies since $22 \ge 15$.
3. $\deg_G(a) = 14$, and NO — Dirac's Theorem does not apply since $14 < 15$.
4. $\deg_G(a) = 19$, and YES — Dirac's Theorem applies since $19 \ge 15$.
5. The graph $G$ is not regular (different elements have different degrees).
6. None of the above answers is correct.

---

### Question 2 (15 Points) — Hopcroft-Karp Short Augmenting Paths [HW 06, Q2]
Let $G = (V, E)$ be a simple graph, let $M^*$ be a maximum matching in $G$ of size $|M^*| = 100$, and let $M$ be a matching in $G$ with $|M| < 90$.  
According to the Hopcroft-Karp short augmenting path theorem (HW 06, Q2), what upper bound does the theorem guarantee on the length (number of edges) of a shortest $M$-augmenting path in $G$?

1. At most $15$ edges.
2. At most $19$ edges.
3. At most $20$ edges.
4. At most $21$ edges.
5. At most $13$ edges.
6. None of the above answers is correct.

---

### Question 3 (15 Points) — Augmenting Path Length Dynamics [HW 06, Q3]
Let $G = (V, E)$ be a simple graph and $M$ a non-maximum matching.  
Let $P$ be a **shortest** $M$-augmenting path of length $|E(P)| = 5$.  
Let $M' = M \oplus E(P)$ be the augmented matching, and suppose $P'$ is an $M'$-augmenting path that shares **exactly $2$ edges** with $P$ (i.e., $|E(P) \cap E(P')| = 2$).

What is the **minimum possible length** $|E(P')|$ of the path $P'$?

1. $|E(P')| \ge 5$
2. $|E(P')| \ge 7$
3. $|E(P')| \ge 9$
4. $|E(P')| \ge 11$
5. $|E(P')| \ge 13$
6. None of the above answers is correct.

---

### Question 4 (15 Points) — Euler's Formula for Disconnected Planar Graphs [HW 07, Q2]
Let $G = (V, E)$ be a planar graph with $|V| = 12$ vertices, $|E| = 15$ edges, and **$c = 3$ connected components**.  
How many faces $|F|$ (including the single infinite outer face) does **any** planar embedding of $G$ have?

1. $|F| = 5$
2. $|F| = 6$
3. $|F| = 7$
4. $|F| = 8$
5. $|F| = 9$
6. None of the above answers is correct.

---

### Question 5 (15 Points) — Faces in 3-Regular Bipartite Planar Graphs [HW 07, Q5]
Let $G = (V, E)$ be a connected, planar, bipartite, and $3$-regular graph in which every edge borders two distinct faces (no bridges).  
Suppose $G$ has **only** quadrilateral faces (degree $4$) and hexagonal faces (degree $6$).

Which of the following statements is **guaranteed to be true**?

1. $G$ must have **exactly** $6$ quadrilateral faces (regardless of how many hexagonal faces it has).
2. $G$ must have **at least** $8$ quadrilateral faces.
3. The number of hexagonal faces must equal the number of quadrilateral faces.
4. $G$ cannot have any hexagonal faces; it must be the cube graph $Q_3$.
5. $G$ must have at least $12$ quadrilateral faces.
6. None of the above answers is correct.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

Answer **both** of the following two sub-questions:

#### Part 1 (12 Points) — Short Augmenting Paths in Hopcroft-Karp [Homework 6, Question 2]
Let $G = (V, E)$ be a simple graph, let $M$ be an arbitrary matching in $G$, and let $M^*$ be a maximum matching in $G$ with $|M^*| = k$.  
**Prove formally** that if:
$$|M| < k - \sqrt{k}$$
then there exists an $M$-augmenting path in $G$ of length (number of edges) at most:
$$2\sqrt{k} - 1$$

---

#### Part 2 (13 Points) — Complements and Unions of Planar Graphs [Homework 7, Question 4(a) & 4(b)]
1. **(7 Points)** **Prove** that for every planar graph $G = (V, E)$ with strictly more than $10$ vertices ($|V| > 10$), the complement graph $\overline{G}$ is **non-planar**.
2. **(6 Points)** Let $G = (V, E)$ and $G' = (V, E')$ be two planar graphs on the same vertex set $V$. **Prove** that the union graph $G \cup G' = (V, E \cup E')$ contains a vertex of degree at most $11$:
   $$\delta(G \cup G') \le 11$$
