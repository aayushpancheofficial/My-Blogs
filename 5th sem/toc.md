# Theory of Computation (TOC) – All Units Complete Answers

## UNIT I – Finite Automata

### Q1. Construct a Mealy machine equivalent to the given Moore machine and vice versa.

**1. Difference between Moore and Mealy Machine**

| Moore Machine | Mealy Machine |
| --- | --- |
| Output depends on present state. | Output depends on present state and input. |
| Output is written inside state. | Output is written on transition. |
| Generally more states. | Generally fewer states. |
| Output changes after state change. | Output can change immediately with input. |

**2. Moore to Mealy Conversion**

**Rule:** Write the output of the destination state on the transition arrow.

**Example:**

Moore machine:

| State | Output | Input 0 | Input 1 |
| --- | --- | --- | --- |
| A | 0 | B | A |
| B | 1 | A | B |

Equivalent Mealy machine:

| Present State | Input 0 | Input 1 |
| --- | --- | --- |
| A | B/1 | A/0 |
| B | A/0 | B/1 |

Here, `B/1` means next state `B` and output `1`.

**3. Mealy to Moore Conversion**

**Rule:**

1. Check the output of every transition.
2. If a state is entered with different outputs, split it into separate states (one for each distinct output).
3. Assign the respective output to each new state.
4. Rebuild the transitions accordingly.
5. Handle the initial state output carefully. If necessary, create a dummy initial state.

**Example:**

Mealy transition:

| State | Input 0 | Input 1 |
| --- | --- | --- |
| A | B/0 | B/1 |

Since state `B` has two different incoming outputs, split `B` into two states in the Moore machine:

* $B_0 \rightarrow$ Output `0`
* $B_1 \rightarrow$ Output `1`

**Quick Trick:**

* **Moore $\rightarrow$ Mealy:** Write the destination state's output on the transition.
* **Mealy $\rightarrow$ Moore:** Split destination states that have different incoming outputs.

---

### Q2. Difference between NDFA and DFA. Convert NDFA into DFA.

**1. Difference between DFA and NDFA**

| DFA | NDFA |
| --- | --- |
| DFA = Deterministic Finite Automata. | NDFA = Non-Deterministic Finite Automata. |
| Exactly one transition for each input at every state. | Zero, one, or multiple transitions for each input. |
| $\varepsilon$-transitions are not allowed. | $\varepsilon$-transitions may be present. |
| Only one path is followed. | Multiple paths are possible. |
| Easy to implement. | Comparatively easy to design. |
| One final state reached for acceptance. | Accepted if any possible path reaches a final state. |

**2. NDFA to DFA Conversion (Subset Construction Method)**

**Steps:**

1. Make the initial state of the NDFA the initial state of the DFA.
2. Form reachable combinations (subsets) of states.
3. Find transitions for each subset on every input symbol.
4. Any subset containing at least one NDFA final state becomes a final state in the DFA.
5. Repeat until all reachable subsets are processed.

**Example:**

NDFA:

| State | 0 | 1 |
| --- | --- | --- |
| A | A, B | A |
| B | – | B |

* Initial state = `A`
* Final state = `B`

DFA table:

| DFA State | 0 | 1 |
| --- | --- | --- |
| {A} | {A, B} | {A} |
| {A, B} | {A, B} | {A, B} |

Final state = `{A, B}` (since it contains `B`).

---

### Q3. Construct a DFA accepting all strings ending in 00 / 000.

**A. DFA for strings ending with 00**

**Language:** All binary strings ending in `00`.

**States:**

* $q_0$ = No useful trailing `0`.
* $q_1$ = Last symbol is `0`.
* $q_2$ = Last two symbols are `00` (Final state).

**Transition Table:**

| Present State | Input 0 | Input 1 |
| --- | --- | --- |
| $q_0$ | $q_1$ | $q_0$ |
| $q_1$ | $q_2$ | $q_0$ |
| $q_2$ | $q_2$ | $q_0$ |

**B. DFA for strings ending with 000**

**States:**

* $q_0$ = No trailing zero.
* $q_1$ = One trailing zero.
* $q_2$ = Two trailing zeros.
* $q_3$ = Three or more trailing zeros (Final state).

**Transition Table:**

| State | Input 0 | Input 1 |
| --- | --- | --- |
| $q_0$ | $q_1$ | $q_0$ |
| $q_1$ | $q_2$ | $q_0$ |
| $q_2$ | $q_3$ | $q_0$ |
| $q_3$ | $q_3$ | $q_0$ |

* Initial state = $q_0$
* Final state = $q_3$

---

### Q4. Minimize the given DFA.

**Meaning:** DFA minimization means reducing the number of states without changing the language accepted by the DFA.

**Steps:**

1. Divide states into two groups:
* Final states.
* Non-final states.


2. Check transitions of states in each group.
3. If two states go to different groups on any input, separate them.
4. Repeat until no further division is possible.
5. Combine equivalent states.
6. Draw the minimized DFA.

**Example:**
Suppose states are `A, B, C, D`.

* Final states = `{C, D}`
* Non-final states = `{A, B}`

If `A` and `B` have identical transition behaviour, they can be combined. Similarly, `C` and `D` can be combined if their behaviour is identical.

**Important:** Two states are equivalent only if no input string can distinguish them.

---

### Q5. What is Pumping Lemma? Write its applications.

**Definition**
Pumping Lemma is a property of regular languages. It is mainly used to prove that a language is not regular.

If $L$ is a regular language, then there exists a positive integer $p$ called the pumping length, such that every string $w \in L$ with length at least $p$ can be divided into three parts:


$$w = xyz$$

**Conditions:**

1. $|xy| \leq p$
2. $|y| \geq 1$
3. $xy^i z \in L$, for every $i \geq 0$.

**Applications**

1. To prove a language is not regular.
2. To show limitations of finite automata.
3. To distinguish regular and non-regular languages.

**Example**
Prove that $L = \{0^n 1^n \mid n \geq 1\}$ is not regular.

**Proof:**
Assume $L$ is regular. According to Pumping Lemma, let pumping length be $p$. Choose:


$$w = 0^p 1^p$$


Divide $w$ into $xyz$. According to the condition $|xy| \leq p$, $x$ and $y$ contain only zeros. Also, $|y| \geq 1$.

Take $i = 0$:


$$xy^0 z = xz$$


One or more zeros are removed. Now the number of zeros becomes less than the number of ones. Therefore:


$$xz \notin L$$


This contradicts the Pumping Lemma. Hence, **$\boxed{L \text{ is not regular.}}$**

---

## UNIT II – Regular Expressions

### Q1. Write and explain Arden's Theorem.

**Statement**
Arden's Theorem is used to find a regular expression from a finite automaton.

If:


$$R = Q + RP$$


Then:


$$\boxed{R = QP^*}$$

Similarly, if:


$$R = Q + PR$$


Then:


$$\boxed{R = P^*Q}$$

Where:

* $R$ = Unknown regular expression.
* $P$ and $Q$ = Known regular expressions.
* $+$ = Union.
* $*$ = Kleene Star.

**Example**
Given:


$$R = a + Rb$$


Compare with $R = Q + RP$. Here $Q = a$ and $P = b$.
Using Arden's theorem:


$$\boxed{R = ab^*}$$

**Applications**

1. To convert finite automata into regular expressions.
2. To solve regular expression equations.
3. To represent regular languages.

---

### Q2. Construct a transition system corresponding to the regular expression.

A transition system consists of states and transitions that represent the given regular expression.

**Example:**
Regular expression:


$$(a + b)^*$$


**Meaning:** Any combination of `a` and `b`, including the empty string ($\varepsilon$).

**Transition system:**

* $q_0$ is both the initial and final state, with self-loops on inputs `a` and `b`.
* **Accepted strings:** $\varepsilon, a, b, ab, ba, aabb$, etc.

---

### Q3. Construct a finite automaton equivalent to the regular expression.

**Example:**
Regular expression:


$$a^* b$$


**Meaning:** Zero or more `a`'s followed by exactly one `b`.

**DFA:**

* $q_0$ = Initial state.
* $q_1$ = Final state.
* $q_d$ = Dead state.

| State | a | b |
| --- | --- | --- |
| $q_0$ | $q_0$ | $q_1$ |
| $q_1$ | $q_d$ | $q_d$ |
| $q_d$ | $q_d$ | $q_d$ |

* **Example accepted strings:** `b, ab, aab, aaab`.

**General Method**

1. Read the regular expression.
2. Identify its symbols and operators.
3. Construct an NFA using Thompson's construction.
4. Convert NFA to DFA if required.
5. Mark initial and final states.

---

### Q4. State Pumping Lemma and prove given language is not regular.

*(Statement is given in Unit I, Q5.)*

**Common Exam Examples:**

1. $L = \{a^n b^n \mid n \geq 1\}$
2. $L = \{0^n 1^n \mid n \geq 1\}$
3. $L = \{ww \mid w \in \{0,1\}^*\}$

**Proof Steps:**

* Assume the language is regular.
* Choose a string of length at least $p$.
* Divide it into $xyz$.
* Apply pumping with $i = 0$ or $i = 2$.
* Show that the resulting string is not in $L$.
* Conclude contradiction.

---

### Q5. Write regular expression for the given language.

| Language | Regular Expression |
| --- | --- |
| All strings over `{0, 1}` | $(0+1)^*$ |
| Strings starting with `0` | $0(0+1)^*$ |
| Strings ending with `1` | $(0+1)^*1$ |
| Strings starting with `0` and ending with `1` | $0(0+1)^*1$ |
| Strings containing `00` | $(0+1)^*00(0+1)^*$ |
| Strings containing only `a` | $a^*$ |
| Strings containing at least one `a` | $a^*aa^*$ |
| Strings ending with `00` | $(0+1)^*00$ |
| Strings ending with `000` | $(0+1)^*000$ |
| Strings with exactly one `1` | $0^*10^*$ |
| Strings with even number of `0`s | $1^*(01^*01^*)^*$ |

**Symbols:**

* `+` = OR / Union
* `*` = Zero or more times
* Concatenation = Joining symbols

---

## UNIT III – Context Free Grammar (CFG)

### Q1. Define Greibach Normal Form (GNF). Convert grammar into GNF.

**Definition**
A Context Free Grammar is in Greibach Normal Form (GNF) if every production is of the form:


$$\boxed{A \rightarrow a\alpha}$$

Where:

* $A$ = Non-terminal.
* $a$ = Terminal.
* $\alpha$ = Zero or more non-terminals.

**Example:**


$$S \rightarrow aAB$$

$$A \rightarrow bB$$

$$B \rightarrow a$$


These are valid GNF productions because every RHS starts with a single terminal followed by zero or more non-terminals.

**Conversion into GNF (Steps):**

1. Remove null productions.
2. Remove unit productions.
3. Remove useless symbols.
4. Remove left recursion.
5. Make sure every production starts with a terminal.
6. Replace terminals appearing after the first position with new variables.

---

### Q2. Reduce the following grammar to Chomsky Normal Form (CNF).

**Definition**
A grammar is in Chomsky Normal Form (CNF) if every production is of the following forms:


$$\boxed{A \rightarrow BC} \quad \text{or} \quad \boxed{A \rightarrow a}$$

Where:

* $A, B, C$ = Non-terminals.
* $a$ = Terminal.

Also, $S \rightarrow \varepsilon$ is allowed if the language contains the empty string and $S$ does not occur on any RHS.

**Conversion Steps**

1. Remove null productions.
2. Remove unit productions.
3. Remove useless symbols.
4. Replace terminals in long productions with new variables.
5. Break long productions into two variables.

**Solved Example**
Given grammar:


$$S \rightarrow aAB$$

$$A \rightarrow a$$

$$B \rightarrow b$$

**Step 1:** Replace terminal `a` with $X$.


$$X \rightarrow a$$

**Step 2:** Break $S \rightarrow XAB$ into two variables.


$$S \rightarrow XC$$

$$C \rightarrow AB$$

**Step 3:** Final CNF:


$$\boxed{\begin{aligned} S &\rightarrow XC \\ C &\rightarrow AB \\ X &\rightarrow a \\ A &\rightarrow a \\ B &\rightarrow b \end{aligned}}$$

---

### Q3. Explain Chomsky Hierarchy of Grammar. Discuss relation between types of grammar.

**Definition**
Chomsky Hierarchy classifies grammars into four types according to their generative power.

| Type | Grammar | Recognizing Machine | Power |
| --- | --- | --- | --- |
| **Type 0** | Unrestricted Grammar | Turing Machine | Most powerful |
| **Type 1** | Context Sensitive Grammar | Linear Bounded Automaton |  |
| **Type 2** | Context Free Grammar | Pushdown Automaton |  |
| **Type 3** | Regular Grammar | Finite Automaton | Least powerful |

**1. Type 0 – Unrestricted Grammar**
No restriction on production rules, except that the LHS must contain at least one non-terminal.
Example: $AB \rightarrow BA$

**2. Type 1 – Context Sensitive Grammar**
Production rules do not decrease string length.
Example: $AB \rightarrow ACB$

**3. Type 2 – Context Free Grammar**
Production form: $A \rightarrow \alpha$. LHS contains only one non-terminal.
Example: $S \rightarrow aSb$

**4. Type 3 – Regular Grammar**
Production form: $A \rightarrow aB$ or $A \rightarrow a$.
Example: $S \rightarrow aA, \quad A \rightarrow b$

**Relationship**


$$\boxed{\text{Regular} \subset \text{Context Free} \subset \text{Context Sensitive} \subset \text{Unrestricted}}$$

$$\boxed{T_3 \subset T_2 \subset T_1 \subset T_0}$$

---

### Q4. Define Grammar. Explain Context Free Grammar (CFG) in brief.

**Grammar Definition**
Grammar is a set of rules used to generate strings of a language. It is represented as:


$$G = (V, T, P, S)$$


Where:

* $V$ = Set of non-terminals.
* $T$ = Set of terminals.
* $P$ = Set of production rules.
* $S$ = Start symbol.

**Context Free Grammar**
A Context Free Grammar is a grammar in which the left-hand side of every production contains exactly one non-terminal.

General form:


$$\boxed{A \rightarrow \alpha}$$


Where $A$ is a non-terminal and $\alpha$ can contain terminals and non-terminals.

**Example:**


$$S \rightarrow aSb$$

$$S \rightarrow \varepsilon$$


Generates: $\varepsilon, ab, aabb, aaabbb$.
Therefore, the language is: $L = \{a^n b^n \mid n \geq 0\}$.

**Applications of CFG**

1. Used in programming language design.
2. Used in compiler construction.
3. Used in syntax analysis.
4. Used to describe programming language structures.

---

### Q5. Find Leftmost Derivation, Rightmost Derivation and Parse Tree.

**Example:**
Given grammar:


$$S \rightarrow aSb$$

$$S \rightarrow ab$$


Find the derivation for string `aabb`.

**1. Leftmost Derivation**
Always replace the leftmost non-terminal first:


$$S \Rightarrow aSb \Rightarrow aabb$$

**2. Rightmost Derivation**
Always replace the rightmost non-terminal first:


$$S \Rightarrow aSb \Rightarrow aabb$$

**3. Parse Tree**
A hierarchical tree rooted at $S$, expanding to branches `a`, `S`, and `b`, where the inner `S` expands to `a` and `b`.

**Important:** Both leftmost and rightmost derivations produce the same final string, differing only in the order of replacement.

---

## UNIT IV – Pushdown Automata and Turing Machine

### Q1. Construct a PDA accepting all strings over `{a, b}` with equal number of a's and b's.

**Language:**


$$L = \{w \in \{a,b\}^* \mid n_a(w) = n_b(w)\}$$

* **Accepted:** `ab, ba, aabb, abab, aaabbb`
* **Rejected:** `aab, abb`

**Logic (Using Stack)**

* If `a` arrives and top of stack is unmatched `b`, pop `b`. Otherwise, push `a`.
* If `b` arrives and top of stack is unmatched `a`, pop `a`. Otherwise, push `b`.
* At the end, if stack returns to initial symbol $Z_0$, accept.

**Stack Symbols:**

* $Z_0$ = Bottom stack symbol.
* `A` = Unmatched `a`.
* `B` = Unmatched `b`.

**Transition Table:**

| Input | Stack Top | Operation |
| --- | --- | --- |
| `a` | $Z_0$ | Push `A` |
| `a` | `A` | Push `A` |
| `a` | `B` | Pop `B` |
| `b` | $Z_0$ | Push `B` |
| `b` | `B` | Push `B` |
| `b` | `A` | Pop `A` |

**Example (Input = `aabb`):**

| Input read | Stack |
| --- | --- |
| Start | $Z_0$ |
| `a` | $AZ_0$ |
| `a` | $AAZ_0$ |
| `b` | $AZ_0$ |
| `b` | $Z_0$ |

Stack returns to $Z_0$. Therefore, the string is **Accepted**.

---

### Q2. Design a Turing Machine that accepts the given language.

**Definition**
A Turing Machine is a mathematical model of computation using an infinite tape, read/write head, and finite control. It is represented as:


$$M = (Q, \Sigma, \Gamma, \delta, q_0, B, F)$$


Where:

* $Q$ = Set of states.
* $\Sigma$ = Input alphabet.
* $\Gamma$ = Tape alphabet.
* $\delta$ = Transition function.
* $q_0$ = Initial state.
* $B$ = Blank symbol.
* $F$ = Final states.

**Example: Turing Machine for $L = \{0^n 1^n \mid n \geq 1\}$**

**Logic:**

1. Find the first unmarked `0` and mark it `X`.
2. Move right and find the first unmarked `1`.
3. Mark that `1` as `Y`.
4. Return to the left.
5. Repeat.
6. If all `0`s and `1`s are correctly marked, accept.
7. If matching is impossible, reject.

**Example (Input = `0011`):**

* First `0` $\rightarrow$ `X`, first matching `1` $\rightarrow$ `Y`.
* Second `0` $\rightarrow$ `X`, second matching `1` $\rightarrow$ `Y`.
* All symbols matched $\rightarrow$ **Accepted**.

---

### Q3. Prove that Halting Problem of a Turing Machine is Undecidable.

**Definition**
The Halting Problem determines whether a given Turing Machine stops or runs forever on a particular input.

**Proof by Contradiction**
Assume a machine $H$ exists that solves the Halting Problem. $H$ takes $H(M, w)$ and outputs:

* **YES** = Machine $M$ halts on input $w$.
* **NO** = Machine $M$ does not halt on input $w$.

Construct another machine $D$ that works opposite to $H$:

* If $H$ says **YES**, $D$ loops forever.
* If $H$ says **NO**, $D$ halts.

Now feed $D$ its own description as input: $D(D)$.

* **Case 1:** $H$ says $D$ halts. By construction, $D$ loops forever. *(Contradiction)*
* **Case 2:** $H$ says $D$ does not halt. By construction, $D$ halts. *(Contradiction)*

Both cases lead to a contradiction. Therefore, our assumption is wrong.


$$\boxed{\text{Halting Problem is Undecidable.}}$$

---

### Q4. Design a PDA for language $L = \{a^n b^n \mid n \geq 1\}$.

**Meaning:** Number of `a`'s must equal the number of `b`'s, and all `a`'s must precede `b`'s.

* **Accepted:** `ab, aabb, aaabbb`
* **Rejected:** `aab, abab, abb`

**PDA Logic:**

1. For every `a`, push `A` onto stack.
2. When `b` starts, pop one `A` for every `b`.
3. If input finishes and all `A`'s are popped, accept.
4. If `a` comes after `b`, reject.

**Transition Table:**

| Input | Stack Top | Operation |
| --- | --- | --- |
| `a` | $Z_0$ | Push `A` |
| `a` | `A` | Push `A` |
| `b` | `A` | Pop `A` |
| $\varepsilon$ | $Z_0$ | Accept |

**Example (Input = `aabb`):**

| Step | Remaining Input | Stack |
| --- | --- | --- |
| Start | `aabb` | $Z_0$ |
| Read `a` | `abb` | $AZ_0$ |
| Read `a` | `bb` | $AAZ_0$ |
| Read `b` | `b` | $AZ_0$ |
| Read `b` | $\varepsilon$ | $Z_0$ |

Stack is empty above $Z_0$ and input is finished. Hence, **Accepted**.

---

### Q5. Define PDA and differentiate between PDA and FA.

**Definition**
PDA stands for Pushdown Automaton. It is a finite automaton with an additional stack memory:


$$M = (Q, \Sigma, \Gamma, \delta, q_0, Z_0, F)$$

| PDA | FA |
| --- | --- |
| Has a stack memory. | No stack memory. |
| More powerful than FA. | Less powerful than PDA. |
| Accepts Context Free Languages. | Accepts Regular Languages. |
| Can remember unlimited stack information. | Has only finite states as memory. |
| Used in syntax parsing. | Used in lexical analysis. |
| Example: $a^n b^n$ | Example: $a^* b^*$ |

---

## UNIT V – Computability and Recursive Functions

### Q1. Compute A(1,1), A(2,1), A(1,2), A(2,2) using Ackermann's Function.

**Definition:**


$$A(0, n) = n + 1$$

$$A(m, 0) = A(m - 1, 1), \quad m > 0$$

$$A(m, n) = A(m - 1, A(m, n - 1))$$

**1. Calculate $A(1, 1)$**


$$A(1, 1) = A(0, A(1, 0))$$


Since $A(1, 0) = A(0, 1) = 2$:


$$A(1, 1) = A(0, 2) = \boxed{3}$$

**2. Calculate $A(2, 1)$**


$$A(2, 1) = A(1, A(2, 0))$$


Since $A(2, 0) = A(1, 1) = 3$:


$$A(2, 1) = A(1, 3) = \boxed{5}$$

**3. Calculate $A(1, 2)$**


$$A(1, 2) = A(0, A(1, 1)) = A(0, 3) = \boxed{4}$$

**4. Calculate $A(2, 2)$**


$$A(2, 2) = A(1, A(2, 1)) = A(1, 5) = \boxed{7}$$

| Function | Answer |
| --- | --- |
| $A(1, 1)$ | 3 |
| $A(2, 1)$ | 5 |
| $A(1, 2)$ | 4 |
| $A(2, 2)$ | 7 |

---

### Q2. State the Post Correspondence Problem (PCP). Prove that the given PCP instance has no solution.

**Definition**
Post Correspondence Problem (PCP) is a decision problem where we are given two lists of strings. We must find a sequence of indices such that the concatenation of the top strings equals the concatenation of the bottom strings.

**Example:**

| Tile | Top | Bottom |
| --- | --- | --- |
| 1 | `a` | `ab` |
| 2 | `ba` | `a` |

Selecting tile 1 followed by tile 2:

* Top: `a + ba = aba`
* Bottom: `ab + a = aba`

Both are equal. Thus, the solution is `(1, 2)`.

**Steps to Prove No Solution:**

1. Write all available tiles.
2. Try possible sequences of tile indices.
3. Compare top and bottom concatenations.
4. Eliminate sequences that create an unrecoverable mismatch.
5. Show that no sequence can produce equality.

**Important:** PCP is an undecidable problem in general.

---

### Q3. Explain Recursive, Partial and Initial Functions.

**1. Initial Functions**

* **Zero Function:** $Z(x) = 0$ (e.g., $Z(5) = 0$)
* **Successor Function:** $S(x) = x + 1$ (e.g., $S(4) = 5$)
* **Projection Function:** $P_i^n(x_1, x_2, \ldots, x_n) = x_i$ (e.g., $P_2^3(4, 5, 6) = 5$)

**2. Primitive Recursive Functions**
Formed using initial functions, composition, and primitive recursion. Examples: Addition, Multiplication, Subtraction (truncated), Exponentiation, Factorial.

**3. Recursive Functions (Total Recursive)**
Computable by a Turing Machine that always halts. Examples: Addition, Multiplication, Factorial.

**4. Partial Recursive Functions**
May not produce an output for every input (may run forever).

| Primitive Recursive | Recursive | Partial Recursive |
| --- | --- | --- |
| Always terminates. | Always terminates. | May not terminate. |
| Constructed via initial functions, composition, and primitive recursion. | Computable by a halting Turing Machine. | Computable by a Turing Machine that may not halt. |
| Limited class of total functions. | Includes all primitive recursive functions. | Includes recursive and non-total computable functions. |

**Relationship:**


$$\boxed{PR \subset R \subset PRF}$$

---

### Q4. Show that the given function is Primitive Recursive.

**Definition**
A function is Primitive Recursive if it is obtained from initial functions using composition and primitive recursion a finite number of times.

**Example 1: Addition**


$$f(x, 0) = x$$

$$f(x, y+1) = S(f(x, y))$$


Therefore, $f(x, y) = x + y$ is primitive recursive.

**Example 2: Multiplication**


$$f(x, 0) = 0$$

$$f(x, y+1) = f(x, y) + x$$


Therefore, $f(x, y) = x \times y$ is primitive recursive.

**Example 3: Factorial**


$$fact(0) = 1$$

$$fact(n+1) = (n+1) \times fact(n)$$


Therefore, $fact(n) = n!$ is primitive recursive.

---

### Q5. Explain Recursive and Recursively Enumerable Languages with an example.

**1. Recursive Language**
A language is Recursive if there exists a Turing Machine that **always halts** and decides membership (Accepts valid strings, Rejects invalid strings).

* Example: $L = \{a^n b^n \mid n \geq 1\}$.

**2. Recursively Enumerable Language (RE)**
A language is Recursively Enumerable if there exists a Turing Machine that accepts every string in the language, and may reject or run forever on strings not in the language.

* Example: The language associated with the Turing Machine Halting Problem (RE but not Recursive).

| Recursive Language | RE Language |
| --- | --- |
| Machine always halts. | Machine may run forever. |
| Accepts valid strings. | Accepts valid strings. |
| Rejects invalid strings. | May not halt on invalid strings. |
| Decidable language. | Recognizable language. |
| More restricted class. | More general class. |

**Relationship:**


$$\boxed{\text{Recursive} \subset \text{Recursively Enumerable}}$$

---

## Last Minute Exam Revision – Most Important Formulas

| Topic | Important Formula / Rule |
| --- | --- |
| Moore $\rightarrow$ Mealy | Destination state output |
| Mealy $\rightarrow$ Moore | Split states according to outputs |
| Arden's Theorem | $R = Q + RP \Rightarrow R = QP^*$ |
| Pumping Lemma | $w = xyz$ |
| GNF | $A \rightarrow a\alpha$ |
| CNF | $A \rightarrow BC$ or $A \rightarrow a$ |
| CFG | $A \rightarrow \alpha$ |
| PDA | Uses stack |
| DFA | Exactly one transition per input |
| Ackermann | $A(0, n) = n + 1$ |
| Recursive Language | Machine always halts |
| RE Language | Machine may not halt |
