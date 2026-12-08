# Quiz 2 Simulation 2 — Discrete Structures (89-2197)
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

### Question 1 (15 Points) — Directed Eulerian Circuits [HW 05, Q1]
Let $D = (V, E)$ be a finite directed graph (with no isolated vertices).  
Consider the following statements about **Eulerian circuits** in $D$:
- **(I)** If $\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$ for every $v \in V$ and the underlying undirected graph of $D$ is connected, then $D$ is strongly connected and has a directed Eulerian circuit.
- **(II)** If $\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$ for every $v \in V$, then $D$ always has a directed Eulerian circuit even if $D$ is weakly disconnected.
- **(III)** If $D$ is strongly connected and every vertex has even total degree ($\deg_{\text{in}}(v) + \deg_{\text{out}}(v)$ is even), then $D$ has a directed Eulerian circuit.

Which of these statements are **always true**?

1. Only (I)
2. Only (I) and (II)
3. Only (I) and (III)
4. (I), (II), and (III) are all true.
5. Only (III)
6. None of the above answers is correct.

---

### Question 2 (15 Points) — Hypercube Graphs $Q_n$ [HW 05, Q5(d)]
Recall that the $n$-dimensional hypercube graph $Q_n$ has vertex set $\{0, 1\}^n$ (so $|V(Q_n)| = 2^n$), where two binary strings are adjacent if and only if they differ in exactly one coordinate (so $Q_n$ is $n$-regular).

For which values of $n \ge 2$ does $Q_n$ contain **both** an Eulerian circuit **and** a Hamiltonian cycle?

1. For all $n \ge 2$.
2. For all **even** $n \ge 2$.
3. For all **odd** $n \ge 3$.
4. Only for $n = 2$ and $n = 4$.
5. Never; $Q_n$ is bipartite so it cannot be both Eulerian and Hamiltonian.
6. None of the above answers is correct.

---

### Question 3 (15 Points) — Tutte's Condition & Perfect Matchings in Trees [HW 06, Q4]
Let $T = (V, E)$ be a tree on $|V| = 10$ vertices.  
Suppose $T$ contains a vertex $u \in V$ that is adjacent to **two distinct leaves** $v_1, v_2 \in V$ (i.e., $\deg_T(v_1) = \deg_T(v_2) = 1$).

Which of the following statements is **guaranteed to be true**?

1. $T$ has a perfect matching because $|V| = 10$ is even.
2. $T$ has a perfect matching if and only if $\deg_T(u) = 3$.
3. $T$ has **no** perfect matching, because $o(T \setminus \{u\}) \ge 2 > 1$.
4. $T$ has a unique perfect matching if and only if $T$ is a caterpillar.
5. $o(T \setminus \{u\})$ must be even, so $T$ can have a perfect matching if $\deg_T(u)$ is even.
6. None of the above answers is correct.

---

### Question 4 (15 Points) — König-Egerváry & Gallai's Theorem (Exam Seating) [HW 07, Q1]
An exam hall is modeled as a bipartite conflict graph $G = (V, E)$ with $|V| = 26$ available seats, where an edge connects two seats if one student can copy from the other.  
Suppose a maximum matching in $G$ has size $\nu(G) = 9$.

What is the **minimum vertex cover** size $\tau(G)$, and what is the **maximum number of students** $\alpha(G)$ that can be seated simultaneously without cheating?

1. $\tau(G) = 9$, and $\alpha(G) = 17$.
2. $\tau(G) = 17$, and $\alpha(G) = 9$.
3. $\tau(G) = 18$, and $\alpha(G) = 8$.
4. $\tau(G) = 9$, and $\alpha(G) = 18$.
5. Cannot be determined uniquely without knowing the sizes of the two bipartition sides.
6. None of the above answers is correct.

---

### Question 5 (15 Points) — Graph Coloring, Brooks' Theorem & Four-Color Theorem [Lecture 8]
Let $G = (V, E)$ be a connected simple graph with maximum degree $\Delta(G) = 4$.  
Consider the following three assertions:
- **(I)** If $G$ is not isomorphic to $K_5$, then $\chi(G) \le 4$.
- **(II)** If $G$ is planar and $|V| = 40$, then $G$ must contain an independent set of size at least $10$.
- **(III)** If $G$ is triangle-free (contains no $K_3$), then $G$ must be $2$-colorable ($\chi(G) \le 2$).

Which of these assertions are **always true**?

1. Only (I)
2. Only (I) and (II)
3. Only (II) and (III)
4. (I), (II), and (III) are all always true.
5. Only (II)
6. None of the above answers is correct.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

Answer **both** of the following two sub-questions:

#### Part 1 (12 Points) — Edge Bound Forcing a Hamiltonian Cycle [Homework 5, Question 4]
Let $G = (V, E)$ be a simple undirected graph on $|V| = n \ge 3$ vertices such that:
$$|E| > \binom{n - 1}{2} + 1$$
**Prove formally** that $G$ contains a **Hamiltonian cycle**.  
*(You may use Ore's Theorem without proving it).*

---

#### Part 2 (13 Points) — 1-Factorization of Regular Bipartite Graphs [Homework 6, Question 1]
Let $G = (V, E)$ be a $k$-regular bipartite graph with $k \ge 1$.  
**Prove formally** that $E$ can be decomposed into $k$ pairwise edge-disjoint **perfect matchings**:
$$E = M_1 \;\dot\cup\; M_2 \;\dot\cup\; \dots \;\dot\cup\; M_k$$
*(You may use Hall's Marriage Theorem without proving it, but you must explicitly verify Hall's condition).*

