# Complete Solutions — Quiz 2 Simulation 4
**Course:** Discrete Structures (89-2197) — Dr. Arnold Filtser  
**Coverage:** Lectures 5–8 (MCQs include Graph Coloring); Open Question strictly HW 05–07  
**Max Score:** 100 Points (Part A: 75 Points, Part B: 25 Points)

---

## Part A: Multiple-Choice Questions (75 Points — 15 Points Each)

### Question 1 (15 Points) — Eulerian Circuits & Odd-Degree Vertices [Lecture 5]
**Correct Answer: 2** ($3$).

#### Detailed Explanation:
1. A connected undirected graph has an Eulerian circuit if and only if **every vertex has even degree**.
2. Adding a single edge increases the degree of **two** endpoints by $1$, changing their parity.
3. To fix $6$ odd-degree vertices, we need at least $\frac{6}{2} = 3$ edges (pairing the $6$ odd vertices into $3$ disjoint pairs and adding an edge between each pair).

---

### Question 2 (15 Points) — Dirac's Theorem vs. Ore's Theorem [Lecture 5 / HW 05]
**Correct Answer: 3** (`Only (I) and (III)`).

#### Detailed Explanation:
- **(I) is TRUE:** By **Dirac's Theorem**, if $n \ge 3$ and $\delta(G) \ge n/2 = 5$, then $G$ has a Hamiltonian cycle.
- **(II) is FALSE:** Ore's condition is a **sufficient** condition, **not** a necessary condition! For example, the $10$-cycle $C_{10}$ is Hamiltonian, yet every vertex has degree $2$, so non-adjacent vertices have degree sum $4 < 10$.
- **(III) is TRUE:** Consider taking $K_9$ (all vertices have degree $8$) and adding a $10$-th vertex $v$ connected to $4$ vertices of $K_9$. Then $\deg(v) = 4 = \delta(G)$. The only non-adjacent pairs are $(v, u)$ where $u$ is one of the $5$ vertices in $K_9$ not connected to $v$; each such $u$ has degree $8$, so $\deg(v) + \deg(u) = 4 + 8 = 12 \ge 10$! Thus Ore's condition holds even though $\delta(G) = 4$.

---

### Question 3 (15 Points) — Tutte's Theorem [Lecture 6 / HW 06]
**Correct Answer: 2** (`G has no perfect matching, and every matching in G leaves at least 2 vertices unmatched`).

#### Detailed Explanation:
1. In any matching $M$ of $G$, each odd connected component $C_i$ of $G \setminus U$ has an odd number of vertices, so $M$ cannot match all vertices of $C_i$ internally—at least one vertex in $C_i$ must either be matched to a vertex in $U$ or remain **unmatched**.
2. Since there are $4$ odd components in $G \setminus U$ and only $|U| = 2$ vertices in $U$, at most $2$ of the $4$ odd components can be "rescued" by matching to $U$.
3. Therefore, at least $o(G \setminus U) - |U| = 4 - 2 = 2$ vertices must remain unmatched in **every** matching of $G$. In particular, $G$ has no perfect matching (and by Tutte's Theorem $o(G \setminus U) > |U|$ already proves no perfect matching exists).

---

### Question 4 (15 Points) — Planarity & Kuratowski's Theorem [Lecture 7 / HW 07]
**Correct Answer: 3** ($K_5 \setminus \{e\}$).

#### Detailed Explanation:
- $K_5$ and $K_{3, 3}$ are the two minimal non-planar graphs (Kuratowski's Theorem).
- $K_{3, 4}$ contains $K_{3, 3}$ as a subgraph, and $K_6$ contains $K_5$ as a subgraph, so both are non-planar.
- **$K_5 \setminus \{e\}$ is planar:** Draw a triangle on the $3$ common neighbors, place one endpoint of the missing edge $e$ inside the triangle connected to all $3$ vertices, and place the other endpoint of $e$ outside the triangle connected to all $3$ vertices—zero crossings!

---

### Question 5 (15 Points) — Chromatic Number of the Coprime Graph [Lecture 8]
**Correct Answer: 3** ($5$).

#### Detailed Explanation:
1. The primes $\le 10$ are $\{2, 3, 5, 7\}$, so $\pi(10) = 4$.
2. **Lower bound ($\ge 5$):** Every pair of distinct primes is coprime, and $1$ is coprime to every integer. Thus $\{1, 2, 3, 5, 7\}$ forms a **clique of size $5$** ($K_5$), forcing $\chi(\operatorname{Coprime}(10)) \ge 5$.
3. **Upper bound ($\le 5$):** Assign color $0$ to vertex $1$, and colors $1, 2, 3, 4$ to the primes $2, 3, 5, 7$ respectively. For every composite number $m \in \{4, 6, 8, 9, 10\}$, assign it the color of its **smallest prime factor** ($4, 6, 8, 10 \mapsto$ color of $2$; $9 \mapsto$ color of $3$). Any two numbers with the same color share a common prime factor $p \ge 2$, so $\gcd(a, b) \ge p > 1$ and there is no edge between them!
4. Therefore, $\chi(\operatorname{Coprime}(10)) = \pi(10) + 1 = 5$.

---

## Part B: Open Proof Question (25 Points) — Drawn from HW 05–07

### Question 6 (25 Points)

---

### Part 1 (12 Points) — Cyclic Ordering via Dirac's Theorem [HW 05, Q3]

#### Formal Proof:
1. **Graph Modeling:**  
   Define a simple undirected graph $G = (V, E)$ with vertex set $V = A = \{1, 2, \dots, 165\}$ ($|V| = 165$), where two distinct vertices $a \ne b$ are connected by an edge if and only if $a R b$, i.e.,
   $$a \equiv b \pmod 3 \;\lor\; a \equiv b \pmod 5 \;\lor\; a \equiv b \pmod{11}$$
   A circular arrangement $(a_1, a_2, \dots, a_{165})$ of all elements of $A$ with $a_i R a_{i+1}$ and $a_{165} R a_1$ is precisely a **Hamiltonian cycle** in $G$.
2. **Degree Calculation via Inclusion-Exclusion:**  
   Note that $165 = 3 \times 5 \times 11$, and $3, 5, 11$ are pairwise coprime. Fix an arbitrary $a \in A$, and define:
   - $S_3 = \{b \in A \mid b \equiv a \pmod 3\} \implies |S_3| = \frac{165}{3} = 55$
   - $S_5 = \{b \in A \mid b \equiv a \pmod 5\} \implies |S_5| = \frac{165}{5} = 33$
   - $S_{11} = \{b \in A \mid b \equiv a \pmod{11}\} \implies |S_{11}| = \frac{165}{11} = 15$
   
   By the Chinese Remainder Theorem, the pairwise and triple intersections are:
   - $|S_3 \cap S_5| = \frac{165}{15} = 11$
   - $|S_3 \cap S_{11}| = \frac{165}{33} = 5$
   - $|S_5 \cap S_{11}| = \frac{165}{55} = 3$
   - $|S_3 \cap S_5 \cap S_{11}| = \frac{165}{165} = 1$ (namely, $a$ itself)
   
   By the Principle of Inclusion-Exclusion:
   $$|S_3 \cup S_5 \cup S_{11}| = 55 + 33 + 15 - (11 + 5 + 3) + 1 = 103 - 19 + 1 = 85$$
   Excluding $b = a$ itself (since $G$ is simple):
   $$\deg_G(a) = 85 - 1 = 84$$
3. **Applying Dirac's Theorem:**  
   Since $|V| = 165 \ge 3$ and every vertex satisfies:
   $$\deg_G(a) = 84 \ge \frac{165}{2} = 82.5$$
   by **Dirac's Theorem**, $G$ contains a Hamiltonian cycle, which yields the desired circular sequence. $\blacksquare$

---

### Part 2 (13 Points) — Characterization of Perfect Matchings in Trees [HW 06, Q4]

#### Formal Proof:

##### Direction 1 ($\implies$): Suppose $T$ has a perfect matching $M$.
1. Since $T$ has a perfect matching, $|V|$ must be **even** ($|V| = 2m$).
2. Fix any vertex $v \in V$. By **Tutte's Theorem**, $o(T \setminus \{v\}) \le |\{v\}| = 1$, so $o(T \setminus \{v\}) \in \{0, 1\}$.
3. On the other hand, $|V(T \setminus \{v\})| = |V| - 1$ is **odd**. Since the sum of the vertex counts of all connected components of $T \setminus \{v\}$ is odd, there must be an **odd** number of odd-sized components, so $o(T \setminus \{v\}) \ge 1$.
4. Combining $o(T \setminus \{v\}) \le 1$ and $o(T \setminus \{v\}) \ge 1$ gives $o(T \setminus \{v\}) = 1$ for all $v \in V$.

##### Direction 2 ($\impliedby$): Suppose $\forall v \in V, \; o(T \setminus \{v\}) = 1$.
1. First observe that $|V|$ must be **even**: pick any $v \in V$. Since $T \setminus \{v\}$ has exactly $1$ odd component (and all other components are even), $|V(T \setminus \{v\})|$ is odd, so $|V| = |V(T \setminus \{v\})| + 1$ is even ($n = 2m \ge 2$).
2. We prove $T$ has a perfect matching by **strong induction on even $n = |V| \ge 2$**:
   - **Base Case ($n = 2$):** The only tree on $2$ vertices is $K_2$ (a single edge), which trivially has a perfect matching.
   - **Inductive Step ($n \ge 4$):** Assume the claim holds for every tree on fewer than $n$ vertices satisfying the condition.  
     Since $T$ is a tree with $n \ge 4$, $T$ has a leaf $v \in V$ ($\deg_T(v) = 1$). Let $u \in V$ be the unique neighbor of $v$ in $T$.
   - Consider $T \setminus \{u\}$: since $v$ is a leaf attached only to $u$, $\{v\}$ is an isolated vertex in $T \setminus \{u\}$ — an **odd** connected component of size $1$.
   - By our hypothesis, $o(T \setminus \{u\}) = 1$. Since $\{v\}$ already accounts for that single odd component, **every other connected component** $C_1, C_2, \dots, C_r$ of $T \setminus \{u\}$ (which are the exact connected components of $T' = T \setminus \{u, v\}$) must be a tree of **even** size!
   - We claim each component $C_i$ of $T \setminus \{u, v\}$ also satisfies the condition $\forall w \in V(C_i), \; o(C_i \setminus \{w\}) = 1$:
     - Fix any $w \in V(C_i)$. In $T \setminus \{w\}$, the connected components are:
       1. All components of $C_i \setminus \{w\}$ that do **not** contain the unique neighbor of $u$ in $C_i$, plus
       2. One merged component $C^*$ consisting of the component of $C_i \setminus \{w\}$ containing the neighbor of $u$, together with $\{u, v\}$ and all other components $C_j$ ($j \ne i$).
     - Notice that $\{u, v\}$ has size $2$ (even) and every $C_j$ ($j \ne i$) has **even** size! Therefore, adding $\{u, v\} \cup \bigcup_{j \ne i} C_j$ adds an **even** number of vertices, which **preserves the parity** of that component!
     - Hence $o(C_i \setminus \{w\}) = o(T \setminus \{w\}) = 1$ for every $w \in V(C_i)$.
   - By the induction hypothesis, each tree $C_i$ has a perfect matching $M_i$.
   - Taking $M = \{\{u, v\}\} \cup \bigcup_{i=1}^r M_i$ gives a **perfect matching** of $T$. $\blacksquare$
