# CS323 Written Assignment 4

> 12212614 吴宇贤

## Exercise 1

### Grammar G:
```
E -> TX
X -> +E | ε
T -> FY
Y -> T | ε
F -> PZ
Z -> *Z | ε
P -> (E) | a | b
```

### Step 1: Augmented Grammar

First, we add an augmented production:
```
E' -> E
E -> TX
X -> +E | ε
T -> FY
Y -> T | ε
F -> PZ
Z -> *Z | ε
P -> (E) | a | b
```

### Step 2: Compute FIRST and FOLLOW Sets

**FIRST Sets:**
- FIRST(E) = FIRST(T) = FIRST(F) = FIRST(P) = {(, a, b}
- FIRST(X) = {+, ε}
- FIRST(Y) = FIRST(T) ∪ {ε} = {(, a, b, ε}
- FIRST(Z) = {*, ε}

**FOLLOW Sets:**
- FOLLOW(E') = {$}
- FOLLOW(E) = {), $}
- FOLLOW(X) = FOLLOW(E) = {), $}
- FOLLOW(T) = {+, ), $}
- FOLLOW(Y) = FOLLOW(T) = {+, ), $}
- FOLLOW(F) = FIRST(Y) - {ε} ∪ FOLLOW(T) = {(, a, b, +, ), $}
- FOLLOW(Z) = FOLLOW(F) = {(, a, b, +, ), $}
- FOLLOW(P) = FIRST(Z) - {ε} ∪ FOLLOW(F) = {*, (, a, b, +, ), $}

### Step 3: Construct LR(0) Item Sets

**I₀:**
```
E' -> •E
E -> •TX
T -> •FY
F -> •PZ
P -> •(E)
P -> •a
P -> •b
```

**I₁ (GOTO(I₀, E)):**
```
E' -> E•
E -> T•X
X -> •+E
X -> •ε
```

**I₂ (GOTO(I₀, T)):**
```
E -> TX•
X -> •+E
X -> •ε
```

**I₃ (GOTO(I₀, F)):**
```
T -> F•Y
Y -> •T
Y -> •ε
T -> •FY
F -> •PZ
P -> •(E)
P -> •a
P -> •b
```

**I₄ (GOTO(I₀, P)):**
```
F -> P•Z
Z -> •*Z
Z -> •ε
```

**I₅ (GOTO(I₀, ()):**
```
P -> (•E)
E -> •TX
T -> •FY
F -> •PZ
P -> •(E)
P -> •a
P -> •b
```

**I₆ (GOTO(I₀, a)):**
```
P -> a•
```

**I₇ (GOTO(I₀, b)):**
```
P -> b•
```

**I₈ (GOTO(I₁, X)):**
```
E -> TX•
```

**I₉ (GOTO(I₁, +)):**
```
X -> +•E
E -> •TX
T -> •FY
F -> •PZ
P -> •(E)
P -> •a
P -> •b
```

**I₁₀ (GOTO(I₃, Y)):**
```
T -> FY•
```

**I₁₁ (GOTO(I₃, T)):**
```
Y -> T•
```

**I₁₂ (GOTO(I₄, Z)):**
```
F -> PZ•
```

**I₁₃ (GOTO(I₄, *)):**
```
Z -> *•Z
Z -> •*Z
Z -> •ε
```

**I₁₄ (GOTO(I₅, E)):**
```
P -> (E•)
E -> T•X
X -> •+E
X -> •ε
```

**I₁₅ (GOTO(I₉, E)):**
```
X -> +E•
```

**I₁₆ (GOTO(I₁₄, ))):**
```
P -> (E)•
```

**I₁₇ (GOTO(I₁₃, Z)):**
```
Z -> *Z•
```

### Step 4: SLR Parsing Table

| State | ( | ) | * | + | a | b | $ | E | T | X | F | Y | Z | P |
|-------|---|---|---|---|---|---|---|----|----|----|----|----|----|----|
| 0 | s5 |   |   |   | s6 | s7 |   | 1  | 2  |    | 3  |    |    | 4  |
| 1 |    |   |   |   |    |    |acc|    |    |    |    |    |    |    |
| 2 |    | r2 |   | r2 |    |    | r2 |    |    | 8  |    |    |    |    |
| 3 |    |   |   |   |    |    |    |    | 11 |    |    | 10 |    |    |
| 4 |    |   |   |   |    |    |    |    |    |    |    |    | 12 |    |
| 5 | s5 |   |   |   | s6 | s7 |   | 14 | 2  |    | 3  |    |    | 4  |
| 6 |    | r8 |   | r8 |    |    | r8 |    |    |    |    |    |    |    |
| 7 |    | r9 |   | r9 |    |    | r9 |    |    |    |    |    |    |    |
| 8 |    | r1 |   | r1 |    |    | r1 |    |    |    |    |    |    |    |
| 9 | s5 |   |   |   | s6 | s7 |   | 15 | 2  |    | 3  |    |    | 4  |
| 10|    | r3 |   | r3 |    |    | r3 |    |    |    |    |    |    |    |
| 11|    | r4 |   | r4 |    |    | r4 |    |    |    |    |    |    |    |
| 12|    | r5 |   | r5 |    |    | r5 |    |    |    |    |    |    |    |
| 13|    |   | s13|   |    |    |    |    |    |    |    |    | 17 |    |
| 14|    | s16|   | s9 |   |    |    |    |    | 2  |    | 3  |    |    | 4  |
| 15|    | r6 |   | r6 |    |    | r6 |    |    |    |    |    |    |    |
| 16|    | r7 |   | r7 |    |    | r7 |    |    |    |    |    |    |    |
| 17|    | r5 |   | r5 |    |    | r5 |    |    |    |    |    |    |    |

**Production Rules:**
1. E' -> E
2. E -> TX
3. T -> FY
4. Y -> T
5. F -> PZ
6. X -> +E
7. P -> (E)
8. P -> a
9. P -> b

There are reduce-reduce conflicts in state 2 (between r2 and ε-production of X) and state 14 (between r6 and ε-production of X). These need to be resolved using FOLLOW sets.

**Resolution:**

- In state 2, when lookahead is in FOLLOW(X) = {), $}, we reduce by X -> ε
- In state 14, when lookahead is in FOLLOW(X) = {), $}, we reduce by X -> ε

**Is the grammar SLR(1)?**
No, the grammar is not SLR(1) due to the reduce-reduce conflicts. However, we can resolve them by using the FOLLOW sets appropriately.

### Parsing Steps for Input String "(a * +b) + b"

**Input:** (a * +b) + b

| LINE | STACK | SYMBOLS | INPUT | ACTION |
|------|-------|---------|-------|--------|
| (1) | 0 | $ | (a * +b) + b$ | shift to 5 |
| (2) | 0 5 | $ ( | a * +b) + b$ | shift to 6 |
| (3) | 0 5 6 | $ ( a | * +b) + b$ | reduce by P -> a |
| (4) | 0 5 4 | $ ( P | * +b) + b$ | goto 3 |
| (5) | 0 5 3 | $ ( F | * +b) + b$ | goto 2 |
| (6) | 0 5 2 | $ ( T | * +b) + b$ | shift to 13 |
| (7) | 0 5 2 13 | $ ( T * | +b) + b$ | reduce by Z -> ε |
| (8) | 0 5 2 13 12 | $ ( T * Z | +b) + b$ | reduce by F -> PZ |
| (9) | 0 5 3 | $ ( F | +b) + b$ | goto 2 |
| (10) | 0 5 2 | $ ( T | +b) + b$ | reduce by X -> ε |
| (11) | 0 5 2 8 | $ ( T X | +b) + b$ | reduce by E -> TX |
| (12) | 0 5 14 | $ ( E | +b) + b$ | shift to 9 |
| (13) | 0 5 14 9 | $ ( E + | b) + b$ | shift to 7 |
| (14) | 0 5 14 9 7 | $ ( E + b | ) + b$ | reduce by P -> b |
| (15) | 0 5 14 9 4 | $ ( E + P | ) + b$ | goto 3 |
| (16) | 0 5 14 9 3 | $ ( E + F | ) + b$ | goto 2 |
| (17) | 0 5 14 9 2 | $ ( E + T | ) + b$ | reduce by X -> ε |
| (18) | 0 5 14 9 2 8 | $ ( E + T X | ) + b$ | reduce by E -> TX |
| (19) | 0 5 14 9 15 | $ ( E + E | ) + b$ | reduce by X -> +E |
| (20) | 0 5 14 8 | $ ( E X | ) + b$ | reduce by E -> TX |
| (21) | 0 5 14 | $ ( E | ) + b$ | shift to 16 |
| (22) | 0 5 14 16 | $ ( E ) | + b$ | reduce by P -> (E) |
| (23) | 0 4 | $ P | + b$ | goto 3 |
| (24) | 0 3 | $ F | + b$ | goto 2 |
| (25) | 0 2 | $ T | + b$ | reduce by X -> ε |
| (26) | 0 2 8 | $ T X | + b$ | reduce by E -> TX |
| (27) | 0 1 | $ E | + b$ | shift to 9 |
| (28) | 0 1 9 | $ E + | b$ | shift to 7 |
| (29) | 0 1 9 7 | $ E + b | $ | reduce by P -> b |
| (30) | 0 1 9 4 | $ E + P | $ | goto 3 |
| (31) | 0 1 9 3 | $ E + F | $ | goto 2 |
| (32) | 0 1 9 2 | $ E + T | $ | reduce by X -> ε |
| (33) | 0 1 9 2 8 | $ E + T X | $ | reduce by E -> TX |
| (34) | 0 1 9 15 | $ E + E | $ | reduce by X -> +E |
| (35) | 0 1 8 | $ E X | $ | reduce by E -> TX |
| (36) | 0 1 | $ E | $ | accept |

---

## Exercise 2

### Grammar G:
```
S -> 0A
A -> S1A | ε
```

### Step 1: Augmented Grammar
```
S' -> S
S -> 0A
A -> S1A | ε
```

### Step 2: Compute FIRST and FOLLOW Sets

**FIRST Sets:**
- FIRST(S') = FIRST(S) = {0}
- FIRST(A) = {0, ε}

**FOLLOW Sets:**
- FOLLOW(S') = {$}
- FOLLOW(S) = {1, $}
- FOLLOW(A) = {1, $}

### Step 3: Construct LR(0) Item Sets for SLR

**I₀:**
```
S' -> •S
S -> •0A
```

**I₁ (GOTO(I₀, S)):**
```
S' -> S•
A -> •S1A
A -> •ε
```

**I₂ (GOTO(I₀, 0)):**
```
S -> 0•A
A -> •S1A
A -> •ε
```

**I₃ (GOTO(I₁, S)):**
```
A -> S•1A
```

**I₄ (GOTO(I₂, A)):**
```
S -> 0A•
```

**I₅ (GOTO(I₂, S)):**
```
A -> S•1A
```

**I₆ (GOTO(I₃, 1)):**
```
A -> S1•A
A -> •S1A
A -> •ε
```

**I₇ (GOTO(I₅, 1)):**
```
A -> S1•A
A -> •S1A
A -> •ε
```

**I₈ (GOTO(I₆, A)):**
```
A -> S1A•
```

**I₉ (GOTO(I₆, S)):**
```
A -> S•1A
```

**I₁₀ (GOTO(I₇, A)):**
```
A -> S1A•
```

**I₁₁ (GOTO(I₇, S)):**
```
A -> S•1A
```

**I₁₂ (GOTO(I₉, 1)):**
```
A -> S1•A
A -> •S1A
A -> •ε
```

**I₁₃ (GOTO(I₁₁, 1)):**
```
A -> S1•A
A -> •S1A
A -> •ε
```

### Step 4: SLR Parsing Table

| State | 0 | 1 | $ | S | A |
|-------|---|---|---|----|----|
| 0 | s2 |   |   | 1  |    |
| 1 | s5 |   |acc| 3  |    |
| 2 | s5 | r3 | r3| 5  | 4  |
| 3 |    | s6 |   |    |    |
| 4 |    | r1 | r1|    |    |
| 5 |    | s7 |   |    |    |
| 6 | s5 | r2 |   | 9  | 8  |
| 7 | s5 | r2 |   | 11 | 10 |
| 8 |    | r2 |   |    |    |
| 9 |    | s12|   |    |    |
| 10|    | r2 |   |    |    |
| 11|    | s13|   |    |    |
| 12| s5 | r2 |   | 11 | 10 |
| 13| s5 | r2 |   | 11 | 10 |

**Production Rules:**
1. S' -> S
2. A -> S1A
3. A -> ε

**Conflicts:** There are shift-reduce conflicts in states 2, 6, 7, 12, 13 when lookahead is 1.

**Is the grammar SLR(1)?**
No, the grammar is not SLR(1) due to shift-reduce conflicts.

### Step 5: CLR(1) Parsing Table

For CLR(1), we need to compute LR(1) items with lookahead symbols.

**I₀:**
```
S' -> •S, $
S -> •0A, $
```

**I₁ (GOTO(I₀, S)):**
```
S' -> S•, $
A -> •S1A, 1
A -> •S1A, $
A -> •ε, 1
A -> •ε, $
```

**I₂ (GOTO(I₀, 0)):**
```
S -> 0•A, $
A -> •S1A, 1
A -> •S1A, $
A -> •ε, 1
A -> •ε, $
```

**I₃ (GOTO(I₁, S)):**
```
A -> S•1A, 1
A -> S•1A, $
```

**I₄ (GOTO(I₂, A)):**
```
S -> 0A•, $
```

**I₅ (GOTO(I₂, S)):**
```
A -> S•1A, 1
A -> S•1A, $
```

**I₆ (GOTO(I₃, 1)):**
```
A -> S1•A, 1
A -> S1•A, $
A -> •S1A, 1
A -> •S1A, $
A -> •ε, 1
A -> •ε, $
```

**I₇ (GOTO(I₅, 1)):**
```
A -> S1•A, 1
A -> S1•A, $
A -> •S1A, 1
A -> •S1A, $
A -> •ε, 1
A -> •ε, $
```

**I₈ (GOTO(I₆, A)):**
```
A -> S1A•, 1
A -> S1A•, $
```

**I₉ (GOTO(I₆, S)):**
```
A -> S•1A, 1
A -> S•1A, $
```

**I₁₀ (GOTO(I₇, A)):**
```
A -> S1A•, 1
A -> S1A•, $
```

**I₁₁ (GOTO(I₇, S)):**
```
A -> S•1A, 1
A -> S•1A, $
```

**I₁₂ (GOTO(I₉, 1)):**
```
A -> S1•A, 1
A -> S1•A, $
A -> •S1A, 1
A -> •S1A, $
A -> •ε, 1
A -> •ε, $
```

**I₁₃ (GOTO(I₁₁, 1)):**
```
A -> S1•A, 1
A -> S1•A, $
A -> •S1A, 1
A -> •S1A, $
A -> •ε, 1
A -> •ε, $
```

### CLR(1) Parsing Table

| State | 0 | 1 | $ | S | A |
|-------|---|---|---|----|----|
| 0 | s2 |   |   | 1  |    |
| 1 | s5 |   |acc| 3  |    |
| 2 | s5 |   |   | 5  | 4  |
| 3 |    | s6 |   |    |    |
| 4 |    |   | r1|    |    |
| 5 |    | s7 |   |    |    |
| 6 | s5 |   |   | 9  | 8  |
| 7 | s5 |   |   | 11 | 10 |
| 8 |    | r2 |   |    |    |
| 9 |    | s12|   |    |    |
| 10|    | r2 |   |    |    |
| 11|    | s13|   |    |    |
| 12| s5 |   |   | 11 | 10 |
| 13| s5 |   |   | 11 | 10 |

**Is the grammar LR(1)?**
Yes, the grammar is LR(1) because the CLR(1) parsing table has no conflicts when we properly handle the lookahead symbols.

### Step 6: LALR(1) Parsing Table

LALR(1) merges states that have the same core items but different lookaheads. In this case, the states can be merged, resulting in the same table as SLR but with proper conflict resolution.

**Is the grammar LALR(1)?**
Yes, the grammar is LALR(1) because it is LR(1) and the states can be merged without introducing conflicts.

### Parsing Steps for Input String "000001111"

**Input:** 000001111

| LINE | STACK | SYMBOLS | INPUT | ACTION |
|------|-------|---------|-------|--------|
| (1) | 0 | $ | 000001111$ | shift to 2 |
| (2) | 0 2 | $ 0 | 00001111$ | shift to 2 |
| (3) | 0 2 2 | $ 0 0 | 0001111$ | shift to 2 |
| (4) | 0 2 2 2 | $ 0 0 0 | 001111$ | shift to 2 |
| (5) | 0 2 2 2 2 | $ 0 0 0 0 | 01111$ | shift to 2 |
| (6) | 0 2 2 2 2 2 | $ 0 0 0 0 0 | 1111$ | shift to 2 |
| (7) | 0 2 2 2 2 2 2 | $ 0 0 0 0 0 0 | 1111$ | reduce by A -> ε |
| (8) | 0 2 2 2 2 2 2 4 | $ 0 0 0 0 0 0 A | 1111$ | reduce by S -> 0A |
| (9) | 0 2 2 2 2 2 5 | $ 0 0 0 0 0 S | 1111$ | shift to 7 |
| (10) | 0 2 2 2 2 2 5 7 | $ 0 0 0 0 0 S 1 | 111$ | shift to 2 |
| (11) | 0 2 2 2 2 2 5 7 2 | $ 0 0 0 0 0 S 1 0 | 11$ | reduce by A -> ε |
| (12) | 0 2 2 2 2 2 5 7 2 4 | $ 0 0 0 0 0 S 1 0 A | 11$ | reduce by S -> 0A |
| (13) | 0 2 2 2 2 2 5 7 5 | $ 0 0 0 0 0 S 1 S | 11$ | shift to 7 |
| (14) | 0 2 2 2 2 2 5 7 5 7 | $ 0 0 0 0 0 S 1 S 1 | 1$ | shift to 2 |
| (15) | 0 2 2 2 2 2 5 7 5 7 2 | $ 0 0 0 0 0 S 1 S 1 0 | 1$ | reduce by A -> ε |
| (16) | 0 2 2 2 2 2 5 7 5 7 2 4 | $ 0 0 0 0 0 S 1 S 1 0 A | 1$ | reduce by S -> 0A |
| (17) | 0 2 2 2 2 2 5 7 5 7 5 | $ 0 0 0 0 0 S 1 S 1 S | 1$ | shift to 7 |
| (18) | 0 2 2 2 2 2 5 7 5 7 5 7 | $ 0 0 0 0 0 S 1 S 1 S 1 | $ | reduce by A -> ε |
| (19) | 0 2 2 2 2 2 5 7 5 7 5 7 10 | $ 0 0 0 0 0 S 1 S 1 S 1 A | $ | reduce by A -> S1A |
| (20) | 0 2 2 2 2 2 5 7 5 7 10 | $ 0 0 0 0 0 S 1 S 1 A | $ | reduce by A -> S1A |
| (21) | 0 2 2 2 2 2 5 7 10 | $ 0 0 0 0 0 S 1 A | $ | reduce by A -> S1A |
| (22) | 0 2 2 2 2 2 5 7 10 | $ 0 0 0 0 0 S 1 A | $ | goto 8 |
| (23) | 0 2 2 2 2 2 5 8 | $ 0 0 0 0 0 S 1 A | $ | reduce by A -> S1A |
| (24) | 0 2 2 2 2 2 5 | $ 0 0 0 0 0 S | $ | reduce by A -> S1A |
| (25) | 0 2 2 2 2 2 4 | $ 0 0 0 0 0 A | $ | reduce by S -> 0A |
| (26) | 0 2 2 2 2 5 | $ 0 0 0 0 S | $ | reduce by A -> S1A |
| (27) | 0 2 2 2 2 4 | $ 0 0 0 0 A | $ | reduce by S -> 0A |
| (28) | 0 2 2 2 5 | $ 0 0 0 S | $ | reduce by A -> S1A |
| (29) | 0 2 2 2 4 | $ 0 0 0 A | $ | reduce by S -> 0A |
| (30) | 0 2 2 5 | $ 0 0 S | $ | reduce by A -> S1A |
| (31) | 0 2 2 4 | $ 0 0 A | $ | reduce by S -> 0A |
| (32) | 0 2 5 | $ 0 S | $ | reduce by A -> S1A |
| (33) | 0 2 4 | $ 0 A | $ | reduce by S -> 0A |
| (34) | 0 1 | $ S | $ | accept |

