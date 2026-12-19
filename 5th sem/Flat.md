## Unit I

### P1: Construct a Mealy machine equivalent to the given Moore machine. / Construct a Moore machine equivalent to the given Mealy machine.

**Basics**

| | Moore Machine | Mealy Machine |
|---|---|---|
| Output kispe depend karta hai | Sirf **current state** | **State + input** dono |
| Output kahan likhte hain | State ke andar (`q0/1`) | Transition arrow pe (`0/1`) |
| Length | Input n ho toh output **n+1** | Input n ho toh output **n** |

**(a) Moore → Mealy (easy)**

**Rule:** Mealy mein `λ(q, a)` = Moore mein `δ(q, a)` wali state ka output. Matlab arrow jis state pe jaa raha hai, uska output arrow pe likh do.

**Example, Moore machine:**

| State | Input 0 | Input 1 | Output |
|---|---|---|---|
| q0 | q0 | q1 | 0 |
| q1 | q0 | q2 | 0 |
| q2 | q0 | q2 | 1 |

**Steps:**
1. q0 pe input 1 → q1 jaata hai, q1 ka output 0 → `q0 --1/0--> q1`
2. q1 pe input 1 → q2 jaata hai, q2 ka output 1 → `q1 --1/1--> q2`
3. Baaki sab transitions ke liye bhi yahi karo.

**Mealy machine:**

| State | Input 0 (next, out) | Input 1 (next, out) |
|---|---|---|
| q0 | q0, 0 | q1, 0 |
| q1 | q0, 0 | q2, 1 |
| q2 | q0, 0 | q2, 1 |

**(b) Mealy → Moore (thoda tricky)**

**Rule:** Agar ek state pe **alag-alag outputs** ke saath transitions aa rahi hain, toh us state ko **split** karo. Har output ke liye ek nayi state banegi.

**Example, Mealy machine:**

| State | Input 0 | Input 1 |
|---|---|---|
| A | A, 0 | B, 0 |
| B | A, 0 | B, 1 |

**Steps:**
1. **Incoming outputs dekho:**
   - A pe aane wali transitions ka output sirf `0` → A ek hi rahegi, A(0)
   - B pe aane wali transitions ka output `0` (A se) aur `1` (B se) → **B split hogi**: B0 aur B1
2. **Nayi states:** A, B0 (output 0), B1 (output 1)
3. **Transitions:** B0 aur B1 dono B ki copy hain, toh unki transitions B jaisi hongi.
   - A: 0 → A, 1 → B0 (A pe input 1 ka output 0 tha)
   - B0 / B1: 0 → A, 1 → B1 (B pe input 1 ka output 1 tha)

**Moore machine:**

| State | Input 0 | Input 1 | Output |
|---|---|---|---|
| A | A | B0 | 0 |
| B0 | A | B1 | 0 |
| B1 | A | B1 | 1 |

**Tip:** Start state ka output clearly likho. Moore mein input se pehle bhi ek output aata hai.

---

### P2: Write the difference between NDFA and DFA. Construct a deterministic finite automaton equivalent to the given NDFA.

**Difference**

| Point | DFA | NDFA (NFA) |
|---|---|---|
| Next state | Ek input pe **exactly 1** next state | Ek input pe **0, 1 ya zyada** next states |
| Transition function | δ: Q × Σ → **Q** | δ: Q × Σ → **2^Q** (power set) |
| ε-move | Allowed nahi | Allowed hai |
| Dead state | Zaroori | Zaroori nahi |
| Design | Banana mushkil | Banana aasaan |
| Implement | Fast, aasaan | Backtracking lagti hai |
| Power | Dono **equally powerful** hain (same languages accept karte hain) | |

**NFA → DFA (Subset Construction)**

**Example, NFA** (strings jo `01` pe end hote hain):

| State | 0 | 1 |
|---|---|---|
| →q0 | {q0, q1} | {q0} |
| q1 | ∅ | {q2} |
| *q2 | ∅ | ∅ |

**Steps:**
1. Start state `{q0}` se shuru karo.
2. Har naye subset ke liye 0 aur 1 pe next subset nikalo (andar ki sab states ke next ka **union** lo).
3. Jab tak koi naya subset aana band na ho, repeat karo.
4. Jis subset mein **koi bhi NFA final state** ho, wo DFA ki final state.

**Calculation:**
- `{q0}`: 0 → {q0, q1}, 1 → {q0}
- `{q0,q1}`: 0 → {q0,q1} ∪ ∅ = {q0,q1}, 1 → {q0} ∪ {q2} = {q0,q2}
- `{q0,q2}`: 0 → {q0,q1}, 1 → {q0}

**Rename:** A = {q0}, B = {q0,q1}, C = {q0,q2}. Final state **C** (kyunki isme q2 hai).

| DFA State | 0 | 1 |
|---|---|---|
| →A | B | A |
| B | B | C |
| *C | B | A |

---

### P3: Construct a DFA accepting all strings over {0,1} that end in 00 / 000.

**Idea:** Sirf ye yaad rakho ki **end mein kitne 0 lagatar aaye hain**. Jaise hi 1 aaye, count wapas 0.

**Ends in `00`**

| State | Matlab | 0 | 1 |
|---|---|---|---|
| →q0 | koi 0 nahi (ya last 1 tha) | q1 | q0 |
| q1 | last mein ek 0 | q2 | q0 |
| *q2 | last mein do 0 (final) | q2 | q0 |

Test: `1100` → q0→q0→q0→q1→q2 ✔ accept. `1001` → ...→q2→q0 ✘ reject.

**Ends in `000`**

| State | Matlab | 0 | 1 |
|---|---|---|---|
| →q0 | koi 0 nahi | q1 | q0 |
| q1 | ek 0 | q2 | q0 |
| q2 | do 0 | q3 | q0 |
| *q3 | teen 0 (final) | q3 | q0 |

**Pattern:** "Ends in 0^k" ke liye k+1 states chahiye. Last state pe 0 aaye toh wahi rahe, 1 aaye toh q0 pe wapas.

---

### P4: Minimize the given DFA.

**Method (Partition / Equivalence method):**
1. Unreachable states hata do.
2. States ko do groups mein baanto: **Final** aur **Non-final**.
3. Har group ki states check karo: kya wo 0 aur 1 pe **same group** mein jaati hain? Nahi, toh alag karo.
4. Tab tak repeat karo jab tak koi group aur na toote.
5. Ek group ki sab states **ek state** ban jaati hain (merge).

**Example DFA** (start A, final E):

| State | 0 | 1 |
|---|---|---|
| →A | B | C |
| B | B | D |
| C | B | C |
| D | B | E |
| *E | B | C |

**Partitioning:**
- **P0:** {A, B, C, D}, {E}
- **P1:** D ka 1 pe E (final group) jaata hai, baaki ka nahi → D alag. {A, B, C}, {D}, {E}
- **P2:** A aur C ka 1 pe C (group ABC) jaata hai, B ka 1 pe D jaata hai → B alag. {A, C}, {B}, {D}, {E}
- **P3:** A aur C dono 0 pe B aur 1 pe C jaate hain, same behaviour → **A ≡ C**. Ab koi change nahi, stop.

**Minimized DFA** (5 se 4 states):

| State | 0 | 1 |
|---|---|---|
| →AC | B | AC |
| B | B | D |
| D | B | E |
| *E | B | AC |

**Tip:** Table-filling (Myhill-Nerode) method bhi aati ho toh likh dena: distinguishable pairs mark karo, unmarked pairs merge.

---

### P5: What is the Pumping Lemma? Write its applications.

**Statement**

Agar L ek **regular language** hai, toh ek number **p** (pumping length) hota hai, jisse L ka koi bhi string **w** jiski length |w| ≥ p ho, use **w = xyz** mein tod sakte hain, aur:

1. **|y| > 0** (y khali nahi)
2. **|xy| ≤ p**
3. **x yⁱ z ∈ L** for **har i ≥ 0**

**Idea:** Regular language ka DFA finite states ka hota hai. Lambe string pe koi state repeat hogi, yaani ek **loop** (y) milega, jise hum jitni baar chahein ghuma sakte hain.

**Applications**
1. **Kisi language ko non-regular prove karna** (sabse important use).
2. Finite ya infinite check karna: agar L mein ek string ki length p aur 2p-1 ke beech hai, toh L infinite hai.

**Dhyan rakho:** Ye sirf **non-regular prove karne** ke liye hai. Isse kisi language ko regular prove **nahi** kar sakte.

**Example:** L = { 0ⁿ1ⁿ | n ≥ 0 } regular nahi hai.
1. Maan lo L regular hai, pumping length p.
2. String chuno **w = 0ᵖ1ᵖ**.
3. w = xyz, |xy| ≤ p, toh y **sirf 0s** ka hai: y = 0ᵏ (k ≥ 1).
4. i = 2: x y² z = 0^(p+k) 1ᵖ, jahan 0 zyada hain 1 se → L mein nahi.
5. Contradiction, toh **L regular nahi hai**. ∎

---

## Unit II

### P1: Write and explain Arden's Theorem for regular expressions.

**Statement**

Agar **P** aur **Q** do regular expressions hain, aur **P mein ε nahi hai**, toh equation

**R = Q + RP**

ka **unique solution** hai:

**R = QP\***

**Proof (short):**
- *Check karo ye solution hai:* R = QP\* ko RHS mein daalo: Q + QP\*P = Q(ε + P\*P) = QP\* ✔
- *Unique kyun hai:* R = Q + RP ko baar-baar substitute karo:
  R = Q + QP + QP² + ... + QPⁿ + RPⁿ⁺¹
  P mein ε nahi, toh RPⁿ⁺¹ ke strings ki length ≥ n+1. Isliye length-n wala koi bhi string R ka sirf Q(ε + P + ... + Pⁿ) se aa sakta hai, yaani **QP\*** mein hai. ∎

**Use:** DFA se regular expression nikalna.

**Steps:**
1. Har state ke liye ek equation likho (us state tak pahunchne wale strings).
2. Start state ke equation mein **ε** add karo.
3. Arden's theorem se ek-ek state eliminate karo.
4. Final state(s) ka expression = answer.

**Example:** DFA, start q1, final q2

| State | 0 | 1 |
|---|---|---|
| →q1 | q2 | q1 |
| *q2 | q2 | q1 |

**Equations:**
- q1 = ε + q1·1 + q2·1
- q2 = q1·0 + q2·0

**Solve:**
- q2 = q1·0 + q2·0 → Arden (R = Q + RP): **q2 = q1·0·0\***
- q1 ke equation mein q2 daalo: q1 = ε + q1·1 + q1·00\*·1 = ε + q1(1 + 00\*1)
- Arden: **q1 = (1 + 00\*1)\***
- q2 = (1 + 00\*1)\* 0 0\*

q2 final hai, toh **RE = (1 + 00\*1)\* 00\*** (strings jo 0 pe end hote hain).

---

### P2: Construct a transition system corresponding to the regular expression.

**Transition system:** Ye NFA jaisa graph hai, bas edges pe **string ya ε** likh sakte hain (sirf ek symbol nahi).

**Rules:**

| RE | Transition system |
|---|---|
| `a` | start --a--> final |
| `r1 + r2` | start se dono ke liye alag path, dono final pe mil jaate hain |
| `r1 r2` | r1 ka final = r2 ka start |
| `r*` | final se start tak ε edge aur start pe loop |

**Example:** RE = **10 + (0+11)0\*1**

**Steps:**
1. Do parts hain (union): `10` aur `(0+11)0*1`.
2. Part 1 (`10`): q0 --1--> q1 --0--> qf
3. Part 2 (`(0+11)0*1`): q0 --0--> q2 aur q0 --11--> q2 (ye `0+11` hai). Phir q2 pe loop 0 (ye `0*` hai), aur q2 --1--> qf.

**Transition system:**

| Edge | Label |
|---|---|
| q0 → q1 | 1 |
| q1 → qf | 0 |
| q0 → q2 | 0 |
| q0 → q2 | 11 |
| q2 → q2 (loop) | 0 |
| q2 → qf | 1 |

Start = q0, final = qf.
Check: `10` ✔ (q0→q1→qf), `01` ✔ (q0→q2→qf), `1101` ✔... (q0 -11→ q2 -0→ q2 -1→ qf).

---

### P3: Construct a finite automaton equivalent to the regular expression.

**Method:** RE ko pehle NFA banao (rules se), phir chahiye toh DFA (subset construction).

**Example:** RE = **(a+b)\*abb**

**NFA (direct):**
- q0 pe a, b dono pe loop (ye `(a+b)*` hai)
- q0 --a--> q1 --b--> q2 --b--> q3 (ye `abb` hai)
- q3 final

| State | a | b |
|---|---|---|
| →q0 | {q0, q1} | {q0} |
| q1 | ∅ | {q2} |
| q2 | ∅ | {q3} |
| *q3 | ∅ | ∅ |

**DFA (subset construction):**
- A = {q0}: a → {q0,q1} = B, b → {q0} = A
- B = {q0,q1}: a → B, b → {q0,q2} = C
- C = {q0,q2}: a → B, b → {q0,q3} = D
- D = {q0,q3} (final): a → B, b → A

| State | a | b |
|---|---|---|
| →A | B | A |
| B | B | C |
| C | B | D |
| *D | B | A |

**Rules agar ε-NFA banana ho (Thompson):**
- **Union r1+r2:** naya start se ε se dono ke start tak, dono ke final se ε se naye final tak.
- **Concatenation r1r2:** r1 ke final se ε se r2 ke start tak.
- **Star r\*:** naya start/final, ε se r ke start tak, r ke final se ε wapas r ke start tak, aur start se final tak ε (zero baar ke liye).

---

### P4: State the Pumping Lemma and use it to prove that the given language is not regular.

**Statement:** Agar L regular hai, toh ek p hai jisse |w| ≥ p wale har w ∈ L ko w = xyz likh sakte hain, jahan:
1. |y| > 0
2. |xy| ≤ p
3. x yⁱ z ∈ L, har i ≥ 0 ke liye

**Proof ke 5 steps (hamesha ye likho):**
1. Maan lo L regular hai, pumping length p.
2. Ek string w ∈ L chuno, |w| ≥ p.
3. w = xyz split karo (|xy| ≤ p, |y| ≥ 1).
4. Koi i chuno (jaise i = 0 ya 2) jisse xyⁱz ∉ L.
5. Contradiction → L regular nahi.

**Example 1: L = { aⁿbⁿ | n ≥ 1 }**
- w = aᵖbᵖ
- |xy| ≤ p, toh y = aᵏ (k ≥ 1)
- i = 2: aᵖ⁺ᵏbᵖ, a zyada, b kam → L mein nahi ✘
- L regular nahi. ∎

**Example 2: L = { aᵐ | m perfect square } = {a, a⁴, a⁹, ...}**
- w = a^(p²)
- y = aᵏ, 1 ≤ k ≤ p
- i = 2: length = p² + k
- p² < p² + k ≤ p² + p < p² + 2p + 1 = (p+1)²
- Length p² aur (p+1)² ke beech hai, perfect square nahi → L mein nahi ✘
- L regular nahi. ∎

**Aur languages jo isi tarah non-regular prove hoti hain:** {ww^R}, {strings with equal 0s and 1s}, {aⁿbᵐ | n > m}.

---

### P5: Write the regular expression for the given language.

**Method:** Language ko ek-ek part mein tod ke likho. Union = `+`, concatenation = jodna, repeat = `*`.

| Language | Regular Expression |
|---|---|
| Sabhi strings over {0,1} | (0+1)\* |
| 0 se start | 0(0+1)\* |
| 1 pe end | (0+1)\*1 |
| 00 pe end | (0+1)\*00 |
| `01` substring contain karte hain | (0+1)\*01(0+1)\* |
| Even length strings | ((0+1)(0+1))\* |
| Exactly two 0s | 1\*01\*01\* |
| Even number of 0s | 1\*(01\*01\*)\* |
| Same symbol se start aur end | 0(0+1)\*0 + 1(0+1)\*1 + 0 + 1 |
| Koi do 0 saath nahi (no `00`) | (1+01)\*(ε+0) |
| aⁿbᵐ (n, m ≥ 0) | a\*b\* |
| Kam se kam ek a (over {a,b}) | b\*a(a+b)\* |
| 01 ya 10 se start | (01+10)(0+1)\* |

**Tip:** Exam mein language ka matlab pehle ek line mein likho, phir RE, phir 2 strings se check karke dikha do.

---

## Unit III

### P1: Define Greibach Normal Form. Convert the given grammar into GNF.

**Definition:** Grammar GNF mein hai jab har production is form mein ho:

**A → aα**

Yahan **a** ek terminal hai, aur **α** variables ki string hai (khaali bhi ho sakti hai). Matlab har production **terminal se start** hoti hai, uske baad sirf variables.

**Steps:**
1. Grammar simplify karo (ε-productions, unit productions, useless symbols hatao).
2. Variables ko A1, A2, ..., An naam do.
3. Har production ko `Ai → Aj γ` mein aisa banao ki **j > i** ho (substitute karke).
4. **Left recursion** (`A → Aα`) hatao (naya variable Z lekar).
5. Peeche se substitute karke har production ko terminal se start karao.

**Example 1:** S → AB, A → aA | bB | b, B → b

- A aur B ki productions already GNF mein hain (terminal se start).
- S → AB variable se start ho rahi hai → A ki jagah A ki productions daalo:

**GNF:**
- S → aAB | bBB | bB
- A → aA | bB | b
- B → b

**Example 2 (left recursion hatana):** A → Aa | b

- Rule: A → Aα | β ko A → βZ | β, aur Z → αZ | α mein badlo.
- **A → bZ | b**
- **Z → aZ | a**

---

### P2: Reduce the following grammar to Chomsky Normal Form.

**Definition:** CNF mein har production sirf do form mein hoti hai:
- **A → BC** (do variables)
- **A → a** (ek terminal)

**Steps:**
1. ε-productions, unit productions aur useless symbols hatao.
2. Jis production mein **terminal aur variable mix** ya terminal lamba string mein ho, terminal ke liye naya variable banao (`Ca → a`).
3. **Teen ya zyada variables** wali RHS ko tod ke do-do mein baanto (naye variables se).

**Example:** S → aAD, A → aB | bAB, B → b, D → d

**Step 1:** Koi ε, unit ya useless production nahi.

**Step 2:** Terminals ko variables se replace karo:
- Ca → a, Cb → b
- S → Ca A D
- A → Ca B | Cb A B
- B → b, D → d (ye already CNF)

**Step 3:** Lambi RHS todo:
- S → Ca A D → **S → Ca C1**, **C1 → AD**
- A → Cb A B → **A → Cb C2**, **C2 → AB**
- A → Ca B already do variables.

**CNF grammar:**
- S → Ca C1
- C1 → A D
- A → Ca B | Cb C2
- C2 → A B
- B → b
- D → d
- Ca → a
- Cb → b

---

### P3: Explain the Chomsky hierarchy of grammar. Discuss the relation between types of grammar.

Chomsky ne grammars ko **4 types** mein baanta, production rules ki restriction ke hisaab se.

| Type | Naam | Production form | Machine | Language |
|---|---|---|---|---|
| **Type 0** | Unrestricted (Phrase structure) | α → β (koi restriction nahi) | Turing Machine | Recursively enumerable |
| **Type 1** | Context-sensitive | αAβ → αγβ, \|LHS\| ≤ \|RHS\| | Linear Bounded Automaton | Context-sensitive |
| **Type 2** | Context-free | A → γ (LHS mein sirf ek variable) | Pushdown Automaton | Context-free |
| **Type 3** | Regular | A → aB ya A → a | Finite Automaton | Regular |

**Relation:**

**Type 3 ⊂ Type 2 ⊂ Type 1 ⊂ Type 0**

Har regular language context-free hai, har context-free context-sensitive hai, aur har context-sensitive Type 0 hai. Ulta sach nahi (proper subsets).

**Example languages jo ek level pe hain, neeche wale pe nahi:**
- (0+1)\*01 → Type 3 (regular)
- aⁿbⁿ → Type 2 hai, Type 3 nahi
- aⁿbⁿcⁿ → Type 1 hai, Type 2 nahi
- Halting problem ki language → Type 0 hai, Type 1 nahi

---

### P4: Define grammar. Explain Context Free Grammar in brief.

**Grammar:** Rules ka set jisse hum kisi language ke saare valid strings generate kar sakte hain.

Formal definition: **G = (V, T, P, S)**
- **V** = variables (non-terminals) ka finite set
- **T** = terminals ka finite set
- **P** = productions (rules) ka finite set
- **S** = start symbol (S ∈ V)

**Context Free Grammar (CFG):**
Wo grammar jisme har production ka **LHS mein sirf ek variable** hota hai:

**A → α**, jahan A ∈ V aur α ∈ (V ∪ T)\*

"Context free" isliye kyunki A ko α se replace karna A ke aaju-baaju ke symbols (context) pe depend nahi karta.

**Example:** S → aSb | ε

Ye aⁿbⁿ (n ≥ 0) generate karta hai.
Derivation: S ⇒ aSb ⇒ aaSbb ⇒ aabb

**Important terms:**
- **Derivation:** Start symbol se string tak rules lagana.
- **Language L(G):** G se generate hone wale saare strings.
- **Parse tree:** Derivation ka tree form.
- **Ambiguous grammar:** Ek hi string ke liye 2 ya zyada parse trees.
- CFL ko **PDA** accept karta hai.

---

### P5: For the given grammar, find the leftmost derivation and rightmost derivation for the given string, and draw the parse tree.

**Concept:**
- **Leftmost derivation:** Har step mein sabse **left wala variable** replace karo.
- **Rightmost derivation:** Har step mein sabse **right wala variable** replace karo.
- **Parse tree:** Root = S, internal nodes = variables, leaves = terminals (left to right padhne pe string milti hai).

**Example grammar:** S → aAS | a, A → SbA | SS | ba
**String:** aabbaa

**Leftmost derivation:**

S ⇒ aAS
 ⇒ aSbAS (A → SbA)
 ⇒ aabAS (S → a)
 ⇒ aabbaS (A → ba)
 ⇒ aabbaa (S → a) ✔

**Rightmost derivation:**

S ⇒ aAS
 ⇒ aAa (S → a)
 ⇒ aSbAa (A → SbA)
 ⇒ aSbbaa (A → ba)
 ⇒ aabbaa (S → a) ✔

**Parse tree:**

```
S
├── a
├── A
│   ├── S
│   │   └── a
│   ├── b
│   └── A
│       ├── b
│       └── a
└── S
    └── a
```

Leaves ko left se right padho: a, a, b, b, a, a = **aabbaa** ✔

---

## Unit IV

### P1: Construct a PDA accepting the set of all strings over {a,b} with equal number of a's and b's.

**Idea:** Stack mein **excess (extra) symbol** store karo.
- Same symbol aaya → stack pe push.
- Opposite symbol aaya → pop (cancel ho gaya).
- End mein stack sirf Z0 bacha → equal count.

**PDA:** M = ({q0, q1}, {a,b}, {a,b,Z0}, δ, q0, Z0, {q1})

**Transitions:**
1. δ(q0, a, Z0) = (q0, aZ0)
2. δ(q0, b, Z0) = (q0, bZ0)
3. δ(q0, a, a) = (q0, aa)
4. δ(q0, b, b) = (q0, bb)
5. δ(q0, a, b) = (q0, ε)
6. δ(q0, b, a) = (q0, ε)
7. δ(q0, ε, Z0) = (q1, Z0)

**Trace: `abba`**
(q0, abba, Z0) ⊢ (q0, bba, aZ0) ⊢ (q0, ba, Z0) ⊢ (q0, a, bZ0) ⊢ (q0, ε, Z0) ⊢ (q1, ε, Z0) → **Accept** ✔

---

### P2: Design a Turing machine that accepts the given language.

**Example language: L = { 0ⁿ1ⁿ | n ≥ 1 }**

**Idea:**
1. Pehla 0 ko **X** se mark karo.
2. Right jaake pehla 1 ko **Y** se mark karo.
3. Wapas left aake agla 0 dhundo, repeat.
4. Jab 0 khatam ho jaye, check karo sirf Y bache hain. Haan toh accept.

**TM:** M = (Q, {0,1}, {0,1,X,Y,B}, δ, q0, B, {q4})

**Transitions:**

| State | Symbol | Action | Matlab |
|---|---|---|---|
| q0 | 0 | (q1, X, R) | 0 ko X banao |
| q0 | Y | (q3, Y, R) | 0 khatam, check shuru |
| q1 | 0 | (q1, 0, R) | right chalo |
| q1 | Y | (q1, Y, R) | right chalo |
| q1 | 1 | (q2, Y, L) | 1 ko Y banao, left jao |
| q2 | 0 | (q2, 0, L) | left chalo |
| q2 | Y | (q2, Y, L) | left chalo |
| q2 | X | (q0, X, R) | X ke baad agla 0 |
| q3 | Y | (q3, Y, R) | sab Y check karo |
| q3 | B | (q4, B, R) | blank mila, **accept** |

**Trace: `0011`**
0011 → X011 → X0Y1 → XXY1 → XXYY → q3 pe Y, Y, B → **accept** ✔

`001` → ek 0 bacha rah jaata hai, 1 nahi milta → koi transition nahi → **reject** ✔

**Tip:** Agar language aⁿbⁿcⁿ ho toh same idea: a → X, b → Y, c → Z mark karte jao.

---

### P3: Prove that the Halting Problem of a Turing machine is undecidable.

**Halting Problem:** Diya hai TM **M** aur input **w**. Kya M, w pe **halt** karta hai (ya forever loop)?

**Proof (contradiction + diagonalization):**

1. **Maan lo** ek TM **H** hai jo halting problem decide karta hai:
   - H(⟨M⟩, w) = **accept** agar M, w pe halt karta hai
   - H(⟨M⟩, w) = **reject** agar M, w pe loop karta hai
   (H hamesha halt karta hai.)

2. Ek naya TM **D** banao, jo input ⟨M⟩ pe aisa kaam karta hai:
   - H ko ⟨M⟩, ⟨M⟩ pe chalao (M ko apne hi description pe).
   - Agar H **accept** kare (M halt karta hai) → D **forever loop** kare.
   - Agar H **reject** kare (M loop karta hai) → D **halt** kare.

3. Ab **D ko ⟨D⟩ pe chalao**:
   - Agar D, ⟨D⟩ pe **halt** karta hai → H accept karega → D **loop** karega. ✘ Contradiction.
   - Agar D, ⟨D⟩ pe **loop** karta hai → H reject karega → D **halt** karega. ✘ Contradiction.

4. Dono cases mein contradiction, toh H exist nahi kar sakta.

**Isliye Halting Problem undecidable hai.** ∎

**Extra:** Ye problem **semi-decidable** (recursively enumerable) hai, kyunki M ko simulate karke halt hone pe accept kar sakte hain. Lekin loop ke case mein kabhi "no" nahi bol sakte.

---

### P4: Design a pushdown automaton for the language L = {aⁿbⁿ | n ≥ 1}.

**Idea:** Har `a` pe stack mein `a` push karo. Har `b` pe ek `a` pop karo. End mein stack sirf Z0 ho toh accept.

**PDA:** M = ({q0, q1, q2}, {a,b}, {a,Z0}, δ, q0, Z0, {q2})

**Transitions:**
1. δ(q0, a, Z0) = (q0, aZ0)  ← pehla a push
2. δ(q0, a, a) = (q0, aa)  ← baaki a push
3. δ(q0, b, a) = (q1, ε)  ← pehla b, pop
4. δ(q1, b, a) = (q1, ε)  ← baaki b, pop
5. δ(q1, ε, Z0) = (q2, Z0)  ← stack khaali, accept

**Trace: `aabb`**
(q0, aabb, Z0) ⊢ (q0, abb, aZ0) ⊢ (q0, bb, aaZ0) ⊢ (q1, b, aZ0) ⊢ (q1, ε, Z0) ⊢ (q2, ε, Z0) → **Accept** ✔

`aab` → ek a bacha, stack mein Z0 nahi aata → **reject**.
`abb` → doosre b pe stack mein a nahi → **reject**.
Khaali string → q0 pe koi move nahi → **reject** (n ≥ 1 ✔).

---

### P5: Define Pushdown Automata and differentiate between PDA and FA.

**PDA:** Finite automaton + **stack** (extra memory). Ye context-free languages accept karta hai.

**Formal definition:** 7-tuple **M = (Q, Σ, Γ, δ, q0, Z0, F)**
- **Q** = states ka finite set
- **Σ** = input alphabet
- **Γ** = stack alphabet
- **δ** = transition function: Q × (Σ ∪ {ε}) × Γ → finite subsets of Q × Γ\*
- **q0** = start state
- **Z0** = stack ka initial (bottom) symbol
- **F** = final states

**Difference:**

| Point | FA | PDA |
|---|---|---|
| Memory | Koi extra memory nahi, sirf states | **Stack** hai (unlimited memory) |
| Tuple | 5-tuple | 7-tuple |
| Accepts | Regular languages | Context-free languages |
| Example | (0+1)\*01 | aⁿbⁿ (FA nahi kar sakta) |
| Transition | State + input se | State + input + **stack top** se |
| Stack operation | Nahi | Push, pop |
| Deterministic vs Non-det | DFA = NFA (power same) | **DPDA < NPDA** (NPDA zyada powerful) |
| Grammar | Regular grammar | CFG |

---

## Unit V

### P1: Compute A(1,1), A(2,1), A(1,2) and A(2,2) using Ackermann's function.

**Definition:**
- A(0, n) = n + 1
- A(m, 0) = A(m−1, 1)  (m > 0)
- A(m, n) = A(m−1, A(m, n−1))  (m, n > 0)

**Pehle chhoti values:**
- A(1,0) = A(0,1) = 2
- A(2,0) = A(1,1) (neeche nikalenge)

**A(1,1)**
= A(0, A(1,0))
= A(0, 2)
= **3**

**A(1,2)**
= A(0, A(1,1))
= A(0, 3)
= **4**

**A(2,1)**
= A(1, A(2,0))
A(2,0) = A(1,1) = 3
= A(1, 3)
= A(0, A(1,2))
= A(0, 4)
= **5**

**A(2,2)**
= A(1, A(2,1))
= A(1, 5)
Pattern: A(1,n) = n+2, toh A(1,5) = **7**
(Step se: A(1,5) = A(0,A(1,4)) = A(1,4)+1 = ... = 7)

**Answer:**

| Value | Result |
|---|---|
| A(1,1) | 3 |
| A(2,1) | 5 |
| A(1,2) | 4 |
| A(2,2) | 7 |

**Yaad rakhne ke liye:** A(1,n) = n+2, A(2,n) = 2n+3.

**Extra:** Ackermann function **recursive (total) hai lekin primitive recursive nahi**. Ye bahut tez badhta hai.

---

### P2: State the Post Correspondence Problem. Prove that the given PCP instance has no solution.

**PCP:** Do lists of strings diye hain, same length ki:
- List A = (x1, x2, ..., xn)
- List B = (y1, y2, ..., yn)

Kya ek sequence **i1, i2, ..., ik** (k ≥ 1) hai jisse

**x_i1 x_i2 ... x_ik = y_i1 y_i2 ... y_ik**

Ye problem **undecidable** hai (general case mein).

**Solution wale example se samjho:**
A = (1, 10, 011), B = (101, 00, 11)
Sequence 1, 3, 2, 3:
- A side: 1 · 011 · 10 · 011 = 101110011
- B side: 101 · 11 · 00 · 11 = 101110011 ✔ Match

**No solution kaise prove karein (2 common tricks):**

**Trick 1: Length argument**
Agar har i ke liye |y_i| > |x_i| ho, toh B side ka total string hamesha A se lamba hoga. Kabhi equal nahi.

Example: A = (1, 10), B = (11, 101)
- |1| < |11| aur |10| < |101|
- Koi bhi sequence lo, B-string A-string se lamba hoga → **no solution** ✔

**Trick 2: First symbol mismatch**
Pehla tile hi match hona chahiye, kyunki dono strings ka start same hona chahiye.

Example: A = (0, 01), B = (1, 10)
- A ki saari strings **0** se start hoti hain, B ki saari **1** se.
- Pehla symbol kabhi match nahi hoga → **no solution** ✔

**Exam tip:** Diye hue instance mein dekho kaunsi trick lagti hai. Agar koi tile pair first symbol mein match karta hai, toh us se shuru karke try karo aur dikhao ki aage koi tile fit nahi hota (dead end).

---

### P3: Explain recursive, partial and initial functions.

**1. Initial (Basic) Functions**

Ye 3 simple functions hain jinse baaki sab functions banate hain:

| Function | Definition | Matlab |
|---|---|---|
| **Zero** | Z(x) = 0 | Hamesha 0 deta hai |
| **Successor** | S(x) = x + 1 | Next number |
| **Projection** | Uᵢⁿ(x1, ..., xn) = xᵢ | n inputs mein se i-th chuno |

**2. Partial Function**

Wo function jo **sabhi inputs ke liye defined nahi** hota.
- Example: f(x, y) = x / y undefined hai jab y = 0.
- Jo function **har input pe defined** ho, use **total function** kehte hain (jaise addition).

**3. Recursive Function**

Initial functions se ye 3 operations lagake bane functions:
- **Composition:** f(g1(x), g2(x), ...)
- **Primitive Recursion:** f(x, 0) = g(x), f(x, y+1) = h(x, y, f(x, y))
- **Minimization (μ-operator):** μy[f(x, y) = 0] = sabse chhota y jisse f(x, y) = 0

**Types:**
- **Primitive recursive:** sirf composition + primitive recursion se bane (hamesha total hote hain). Example: add, multiply, factorial.
- **(Total) recursive:** primitive recursion + minimization, aur har input pe defined. Example: Ackermann.
- **Partial recursive:** minimization ke saath, har input pe defined hona zaroori nahi.

**Relation:** Primitive recursive ⊂ Total recursive ⊂ Partial recursive.
Partial recursive functions = Turing machine se compute hone wale functions.

---

### P4: Show that the given function is primitive recursive.

**Primitive recursion ka form:**
- f(x, 0) = g(x)
- f(x, y+1) = h(x, y, f(x, y))

Agar g aur h primitive recursive hain, toh f bhi hai.

**Example 1: Addition, add(x, y) = x + y**
- add(x, 0) = x = U₁¹(x)  ← g(x)
- add(x, y+1) = S(add(x, y))  ← h(x, y, z) = S(U₃³(x, y, z))

Ye sirf initial functions (U, S) aur primitive recursion se bana → **primitive recursive** ✔

**Example 2: Multiplication, mult(x, y) = x · y**
- mult(x, 0) = Z(x) = 0
- mult(x, y+1) = add(mult(x, y), x)

add primitive recursive hai (upar prove kiya) → **mult primitive recursive** ✔

**Example 3: Factorial, fact(y) = y!**
- fact(0) = 1 = S(Z(0))
- fact(y+1) = mult(S(y), fact(y))

mult primitive recursive hai → **fact primitive recursive** ✔

**Exam format:**
1. Function ko `f(x,0)` aur `f(x,y+1)` form mein likho.
2. Dikhao `g` aur `h` initial functions ya pehle se prove hue primitive recursive functions se bane hain.
3. Conclude: f primitive recursive hai.

---

### P5: Explain recursive and recursively enumerable languages with an example.

**Recursive Language (Decidable)**

Language L recursive hai agar ek **Turing machine** ho jo **har input pe halt** kare:
- w ∈ L → **accept** karke halt
- w ∉ L → **reject** karke halt

TM kabhi loop nahi karta.

**Example:** L = { aⁿbⁿcⁿ | n ≥ 1 } aur "kya number prime hai?". Dono ke liye aisa TM ban sakta hai jo hamesha halt kare.

**Recursively Enumerable (RE) Language (Semi-decidable)**

Language L RE hai agar ek TM ho jo:
- w ∈ L → **accept** karke halt
- w ∉ L → **reject kar sakta hai ya forever loop** kar sakta hai

**Example:** Halting problem ki language
H = { ⟨M, w⟩ | M, w pe halt karta hai }
M ko w pe simulate karo. Halt hua toh accept. Agar loop kare, toh hum kabhi "no" nahi bol sakte. Isliye H **RE hai lekin recursive nahi**.

**Difference:**

| Point | Recursive | Recursively Enumerable |
|---|---|---|
| TM har input pe halt karta hai? | Haan | Sirf "yes" inputs pe (guaranteed) |
| Aur naam | Decidable | Semi-decidable / Turing-recognizable |
| Complement | Hamesha recursive | RE hona zaroori nahi |
| Example | Primality, aⁿbⁿcⁿ | Halting problem |

**Relation:**
- **Recursive ⊂ RE** (har recursive language RE hai, ulta nahi).
- L recursive hai **⟺ L aur uska complement dono RE hain.**
- Halting problem ka complement RE bhi nahi hai.

**Hierarchy:** Regular ⊂ CFL ⊂ CSL ⊂ Recursive ⊂ RE
