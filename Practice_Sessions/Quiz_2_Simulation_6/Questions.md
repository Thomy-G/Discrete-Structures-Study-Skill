# Quiz 2 Simulation 6 — Discrete Structures (89-2197)
**Lecturer:** Dr. Arnold Filtser  
**Coverage:** Lectures 5–8 (MCQs include Graph Coloring); Open Question strictly from Homework Assignments 5–7 *(No HW 8 open questions)*  
**Time Limit:** 90 Minutes  
**Total Points:** 100 Points  

### Structure:
- **Part A (75 Points):** 5 Multiple-Choice Questions (15 points each). Exactly **one** correct answer per question. *(The 20% "I Don't Know" policy does not apply to multiple-choice questions).*
- **Part B (25 Points):** 1 Open Proof Question drawn directly from Homework Assignments 5–7. *(The 20% "I Don't Know" policy applies to the open question or to an entire sub-question).*
- Standard conventions: all graphs are finite, simple, and undirected unless stated otherwise.

---

## Part A: Multiple-Choice Questions (75 Points — 15 Points Each)

### Question 1 (15 Points) — Cartesian Products: Eulerian & Hamiltonian [HW 05, Q5]
Consider the Cartesian product graph $G = K_4 \square K_6$.  
Which of the following statements is **correct** about $G$?

1. $|V(G)| = 10$, every vertex has degree $8$, and $G$ is Eulerian but not Hamiltonian.
2. $|V(G)| = 24$, every vertex has degree $8$, and $G$ is **both** Eulerian and Hamiltonian.
3. $|V(G)| = 24$, every vertex has degree $10$, and $G$ is Eulerian but not Hamiltonian.
4. $|V(G)| = 24$, every vertex has degree $8$, and $G$ is Hamiltonian but not Eulerian.
5. $|V(G)| = 24$, every vertex has degree $15$, and $G$ is neither Eulerian nor Hamiltonian.
6. None of the above answers is correct.

---

### Question 2 (15 Points) — Matchings & Vertex Covers in Non-Bipartite Graphs [Lecture 6 / HW 07]
Let $C_7$ be the simple cycle on $7$ vertices.  
What are the exact values of the **maximum matching size** $\nu(C_7)$, the **minimum vertex cover size** $\tau(C_7)$, and the **maximum independent set size** $\alpha(C_7)$?

1. $\nu(C_7) = 3$, $\tau(C_7) = 3$, $\alpha(C_7) = 4$.
2. $\nu(C_7) = 3$, $\tau(C_7) = 4$, $\alpha(C_7) = 3$.
3. $\nu(C_7) = 4$, $\tau(C_7) = 4$, $\alpha(C_7) = 3$.
4. $\nu(C_7) = 3$, $\tau(C_7) = 4$, $\alpha(C_7) = 4$.
5. $\nu(C_7) = 2$, $\tau(C_7) = 5$, $\alpha(C_7) = 2$.
6. None of the above answers is correct.

---

### Question 3 (15 Points) — Graph Minors & Wagner's Theorem [Lecture 7 / HW 07, Q6]
Consider the following three assertions regarding **graph minors** and **planarity**:
- **(I)** A graph $H$ is a minor of $G$ if $H$ can be obtained from $G$ by any sequence of vertex deletions, edge deletions, and **edge contractions**.
- **(II)** By Wagner's Theorem, a graph $G$ is planar if and only if $G$ contains neither $K_5$ nor $K_{3, 3}$ as a minor.
- **(III)** The Petersen graph (a $3$-regular graph on $10$ vertices) is planar because it has $|E| = 15 \le 3(10) - 6 = 24$ edges.

Which of these assertions are **true**?

1. Only (I)
2. Only (I) and (II)
3. Only (II) and (III)
4. (I), (II), and (III) are all true.
5. Only (II)
6. None of the above answers is correct.

---

### Question 4 (15 Points) — Edge Chromatic Index of Prism Graphs [Lecture 8]
Consider the prism graph $G = K_5 \square K_2$ (two copies of $K_5$ connected by a matching of $5$ vertical edges).  
What is the maximum degree $\Delta(G)$, and what is the exact **edge chromatic index** $\chi'(G)$?

1. $\Delta(G) = 5$, and $\chi'(G) = 5$.
2. $\Delta(G) = 5$, and $\chi'(G) = 6$.
3. $\Delta(G) = 4$, and $\chi'(G) = 5$.
4. $\Delta(G) = 6$, and $\chi'(G) = 6$.
5. $\Delta(G) = 5$, and $\chi'(G) = 4$.
6. None of the above answers is correct.

---

### Question 5 (15 Points) — Chromatic Number of Wheel Graphs $W_n$ [Lecture 8]
The **wheel graph** $W_n$ ($n \ge 3$) is formed by taking an $n$-cycle $C_n$ and adding one central hub vertex $v$ connected to **every** vertex of $C_n$ (so $|V(W_n)| = n + 1$).  
What are the exact vertex chromatic numbers $\chi(W_7)$ and $\chi(W_8)$?

1. $\chi(W_7) = 3$, and $\chi(W_8) = 3$.
2. $\chi(W_7) = 4$, and $\chi(W_8) = 3$.
3. $\chi(W_7) = 3$, and $\chi(W_8) = 4$.
4. $\chi(W_7) = 4$, and $\chi(W_8) = 4$.
5. $\chi(W_7) = 8$, and $\chi(W_8) = 9$.
6. None of the above answers is correct.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

Answer **both** of the following two sub-questions:

#### Part 1 (12 Points) — Augmenting Path Length Dynamics [Homework 6, Question 3(a) & 3(b)]
Let $G = (V, E)$ be a simple graph and let $M$ be a non-maximum matching.  
Let $P$ be a **shortest** $M$-augmenting path, and let $P'$ be an $M'$-augmenting path with respect to the augmented matching $M' = M \oplus E(P)$.

1. **(5 Points)** Consider the matching $N = M \oplus E(P) \oplus E(P')$. **Show** that the subgraph $G' = (V, N \oplus M)$ contains at least two vertex-disjoint $M$-augmenting paths.
2. **(7 Points)** **Conclude** that:
   $$|E(P')| \ge |E(P)| + 2|E(P) \cap E(P')|$$

---

#### Part 2 (13 Points) — Quadrilateral Faces in 3-Regular Bipartite Planar Graphs [Homework 7, Question 5]
Let $G = (V, E)$ be a connected, planar, bipartite, and $3$-regular graph where every edge is incident to exactly two distinct faces.  
**Prove formally** that $G$ has **at least $6$ quadrilateral faces** (faces of degree $4$).
