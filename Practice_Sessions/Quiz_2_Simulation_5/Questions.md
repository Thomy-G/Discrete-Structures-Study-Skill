# Quiz 2 Simulation 5 — Discrete Structures (89-2197)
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

### Question 1 (15 Points) — Eulerian Trails vs. Eulerian Circuits [Lecture 5]
Let $G = (V, E)$ be a connected undirected graph on $|V| = 7$ vertices.  
Which of the following degree sequences guarantees that $G$ contains an **open Eulerian trail** (a walk that traverses every edge exactly once, starting and ending at **different** vertices) and **no** Eulerian circuit?

1. $(4, 4, 4, 2, 2, 2, 2)$
2. $(4, 4, 3, 3, 2, 2, 2)$
3. $(5, 3, 3, 3, 2, 2, 2)$
4. $(4, 3, 2, 2, 2, 2, 2)$
5. $(6, 4, 4, 2, 2, 2, 2)$
6. None of the above answers is correct.

---

### Question 2 (15 Points) — Hall's Condition via Degree Bounds [Lecture 6 / HW 06]
Let $G = (A \cup B, E)$ be a bipartite graph with $|A| = |B| = 8$.  
Suppose that every vertex in $A$ has degree **at least $3$** ($\forall a \in A : \deg(a) \ge 3$), and every vertex in $B$ has degree **at most $3$** ($\forall b \in B : \deg(b) \le 3$).

Which of the following statements is **guaranteed to be true**?

1. $G$ must contain a **perfect matching**.
2. $G$ must be $3$-regular, and therefore has a Hamiltonian cycle.
3. $G$ might not have a perfect matching because the vertices in $B$ could have degree less than $3$.
4. $G$ has a matching of size $4$, but might not have a perfect matching.
5. $G$ must be connected.
6. None of the above answers is correct.

---

### Question 3 (15 Points) — Planar Edge Bounds vs. Planarity [Lecture 7 / HW 07]
Consider the following three assertions about simple graphs with $|V| \ge 3$:
- **(I)** If a simple graph $G$ satisfies $|E| \le 3|V| - 6$, then $G$ is guaranteed to be planar.
- **(II)** Every planar graph on $|V| = 9$ vertices has at most $21$ edges and (in any planar embedding) at most $14$ faces.
- **(III)** Every planar graph contains at least one vertex of degree at most $5$ ($\delta(G) \le 5$).

Which of these assertions are **always true**?

1. Only (II)
2. Only (I) and (II)
3. Only (II) and (III)
4. (I), (II), and (III) are all always true.
5. Only (III)
6. None of the above answers is correct.

---

### Question 4 (15 Points) — Nordhaus-Gaddum Chromatic Sum Bound [Lecture 8]
Let $G = (V, E)$ be a simple graph on $|V| = 10$ vertices whose chromatic number is $\chi(G) = 6$, and let $\overline{G}$ be its complement graph.  
According to the **Nordhaus-Gaddum Sum Bound** ($\chi(G) + \chi(\overline{G}) \le n + 1$), what is the **maximum possible value** of $\chi(\overline{G})$?

1. $4$
2. $5$
3. $6$
4. $7$
5. $9$
6. None of the above answers is correct.

---

### Question 5 (15 Points) — Odd Cycles Sharing a Common Vertex [Lecture 8]
Let $G = (V, E)$ be a simple graph (not necessarily planar) in which **every odd cycle in $G$ passes through a single fixed vertex $v \in V$**.  
What is the **tightest upper bound** guaranteed on the chromatic number $\chi(G)$?

1. $\chi(G) \le 2$
2. $\chi(G) \le 3$
3. $\chi(G) \le 4$
4. $\chi(G) \le \deg(v) + 1$ (and no constant bound exists)
5. $\chi(G) = 1$
6. None of the above answers is correct.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

Answer **both** of the following two sub-questions:

#### Part 1 (12 Points) — Directed Eulerian Circuits in Pseudo-Graphs [Homework 5, Question 1]
Let $D = (V, E)$ be a finite, **strongly connected** directed pseudo-graph (loops and multiple directed edges allowed).  
**Prove formally** that $D$ contains a directed **Eulerian circuit** (a closed directed walk traversing every directed edge in $E$ exactly once) if and only if for every vertex $v \in V$:
$$\deg_{\text{in}}(v) = \deg_{\text{out}}(v)$$

---

#### Part 2 (13 Points) — Fundamental Planar Graph Edge & Face Bounds [Homework 7, Question 2(a) & 2(b)]
1. **(7 Points)** **Prove** that for **every** planar graph $G = (V, E)$ (not necessarily connected) with $|V| \ge 3$:
   $$|E| \le 3|V| - 6$$
2. **(6 Points)** **Prove** that for every planar graph $G = (V, E)$ with $|V| \ge 3$, the number of faces $|F|$ in any planar embedding satisfies:
   $$|F| \le 2|V| - 4$$
