# Quiz 2 Simulation 4 — Discrete Structures (89-2197)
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

### Question 1 (15 Points) — Eulerian Circuits & Odd-Degree Vertices [Lecture 5]
Let $G = (V, E)$ be a connected undirected graph that has **exacty $6$ vertices of odd degree** (and all other vertices have even degree).  
What is the **minimum number of edges** that must be added to $G$ (allowing parallel edges if necessary) so that the resulting graph contains an **Eulerian circuit**?

1. $2$
2. $3$
3. $4$
4. $5$
5. $6$
6. None of the above answers is correct.

---

### Question 2 (15 Points) — Dirac's Theorem vs. Ore's Theorem [Lecture 5 / HW 05]
Let $G = (V, E)$ be a simple graph on $|V| = 10$ vertices.  
Consider the following three assertions:
- **(I)** If $\delta(G) \ge 5$, then $G$ is guaranteed to contain a Hamiltonian cycle.
- **(II)** If $G$ contains a Hamiltonian cycle, then we must have $\deg(u) + \deg(v) \ge 10$ for every non-adjacent pair $u, v \in V$.
- **(III)** If $\delta(G) = 4$, it is still possible for $G$ to satisfy Ore's condition ($\deg(u) + \deg(v) \ge 10$ for all non-adjacent $u, v$).

Which of these assertions are **true**?

1. Only (I)
2. Only (I) and (II)
3. Only (I) and (III)
4. (I), (II), and (III) are all true.
5. Only (III)
6. None of the above answers is correct.

---

### Question 3 (15 Points) — Tutte's Theorem [Lecture 6 / HW 06]
Let $G = (V, E)$ be a simple graph on $|V| = 14$ vertices.  
Suppose there exists a subset of vertices $U \subseteq V$ of size $|U| = 2$ such that $G \setminus U$ has **$4$ connected components of odd size** (i.e., $o(G \setminus U) = 4$).

Which of the following statements is **guaranteed to be true**?

1. $G$ has a perfect matching because $|V| = 14$ is even.
2. $G$ has **no** perfect matching, and every matching in $G$ leaves at least $2$ vertices unmatched.
3. $G$ has a perfect matching if and only if $G$ is bipartite.
4. $G$ must be disconnected.
5. Every maximum matching in $G$ has size at most $4$.
6. None of the above answers is correct.

---

### Question 4 (15 Points) — Planarity & Kuratowski's Theorem [Lecture 7 / HW 07]
Which of the following simple graphs is **planar**?

1. $K_5$
2. $K_{3, 3}$
3. $K_5 \setminus \{e\}$ (the complete graph on $5$ vertices with one edge removed)
4. $K_{3, 4}$
5. $K_6$
6. None of the above answers is correct.

---

### Question 5 (15 Points) — Chromatic Number of the Coprime Graph [Lecture 8]
Recall the **Coprime Graph** $\operatorname{Coprime}(n)$ on vertex set $V = \{1, 2, \dots, n\}$, where $\{a, b\} \in E \iff \gcd(a, b) = 1$.  
What is the exact chromatic number $\chi(\operatorname{Coprime}(10))$?

1. $3$
2. $4$
3. $5$
4. $6$
5. $10$
6. None of the above answers is correct.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

Answer **both** of the following two sub-questions:

#### Part 1 (12 Points) — Cyclic Ordering via Dirac's Theorem [Homework 5, Question 3]
Let $A = \{1, 2, \dots, 165\}$. Define a binary relation $R$ on $A$ by:
$$a R b \iff a \equiv b \pmod 3 \;\lor\; a \equiv b \pmod 5 \;\lor\; a \equiv b \pmod{11}$$
**Prove formally** that the elements of $A$ can be arranged in a circular sequence $(a_1, a_2, \dots, a_{165})$ such that:
$$a_i R a_{i+1} \quad \forall 1 \le i < 165, \quad \text{and} \quad a_{165} R a_1$$

---

#### Part 2 (13 Points) — Characterization of Perfect Matchings in Trees [Homework 6, Question 4]
Let $T = (V, E)$ be a tree.  
**Prove formally** that $T$ contains a **perfect matching** if and only if for every vertex $v \in V$, deleting $v$ leaves exactly one odd connected component:
$$\forall v \in V, \quad o(T \setminus \{v\}) = 1$$
*(where $o(H)$ denotes the number of connected components of $H$ having an odd number of vertices).*
