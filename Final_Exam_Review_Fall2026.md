# CIS 774 Programming Paradigms

## Final Exam Review and Question List — Fall 2026

The final exam will focus on topics and materials not covered in the midterm exam.

### Part I — Multiple Choice and True/False Questions

The multiple-choice and True/False questions will be selected or adapted from the following quizzes posted on Canvas:

1. Logic Programming — Prolog Quiz
2. Functional Programming and Lisp Quiz
3. COBOL Programming Quiz

Students should review all questions in these three quizzes and understand the concepts behind the correct answers.

### Part II — Problem-Solving Questions

The problem-solving questions will be based on the lectures, programming examples, exercises, and assignments covering Prolog, Common Lisp, COBOL, and Language Syntax and Semantics.

**Note:** The following questions are representative examples for exam preparation. The actual exam questions may be different and will not necessarily be identical to the questions in this review list.

### 1. Prolog — Unification

Consider the following expressions:

```prolog
ancestor(alice, bob) = ancestor(X, Y).

parent(alice, Z) = parent(alice, charlie).

parent(X, X) = parent(alice, bob).
```

Determine whether each unification succeeds or fails. Show the resulting variable bindings when successful and explain why unification fails when unsuccessful.

Review material: [Unification and Resolution Example](https://github.com/orientchen/CIS-774-Prolog-Logic-Programming/blob/main/ancestor-unification.md).

### 2. Prolog — Recursion and Backtracking

Consider the following program:

```prolog
parent(alice, charlie).
parent(charlie, bob).

ancestor(X, Y) :-
    parent(X, Y).

ancestor(X, Y) :-
    parent(X, Z),
    ancestor(Z, Y).
```

Given the query:

```prolog
?- ancestor(alice, X).
```

- Identify the base rule and recursive rule.
- Determine all possible values of `X`.
- Explain how recursion and backtracking produce the results.

**Review materials**

- [Recursive append and backward queries](https://github.com/orientchen/CIS-774-Prolog-Logic-Programming/blob/main/CIS774_Prolog_Part2_Examples/append-lists.md) traces recursive calls to a base case and shows how bindings propagate back through successful calls.
- [Depth-first search, backtracking, and clause order](https://github.com/orientchen/CIS-774-Prolog-Logic-Programming/blob/main/CIS774_Prolog_Part2_Examples/search-backtracking.md) traces how Prolog revisits a choice point when a goal fails or when you type `;` to request another answer.
- [ancestor.pl](https://github.com/orientchen/CIS-774-Prolog-Logic-Programming/blob/main/ancestor.pl) provides a runnable ancestor example.

Recursion occurs when a rule calls the same predicate on a new goal. Backtracking occurs when Prolog returns to an earlier choice point, undoes bindings made after that point, and tries another alternative.

### 3. Common Lisp — Evaluate Expressions

Determine the result of each expression:

```lisp
(+ 3 (* 2 5))

(car '(a b c))

(cdr '(a b c))

(cons 'x '(a b c))

(mapcar #'1+ '(1 2 3))
```

**Review materials**

- [List operations examples](https://github.com/orientchen/CIS-774-Common-Lisp-Codespaces/blob/main/examples/list-operations.lisp) shows how to use `car`, `cdr`, and `cons`.
- [Graph representation example](https://github.com/orientchen/CIS-774-Common-Lisp-Codespaces/blob/main/ai-examples/graph-representation.lisp) uses `mapcar` with `#'cadr`. In the review expression, `#'1+` supplies the increment function. `mapcar` applies that function to each element and returns the results in a new list.

### 4. Common Lisp — Recursive Functions

Consider the following function:

```lisp
(defun my-sum (lst)
  (if (null lst)
      0
      (+ (car lst)
         (my-sum (cdr lst)))))
```

- Identify the base case and recursive case.
- Trace the execution of `(my-sum '(3 5 7))`.
- Determine the final result.

**Review material**

- [Recursive list membership example](https://github.com/orientchen/CIS-774-Common-Lisp-Codespaces/blob/main/examples/my-member.lisp) checks for an empty list and uses `cdr` to make the list smaller on each recursive call. When tracing `my-sum`, write down the list passed to each call. Once the base case returns, work back through the calls and evaluate each pending addition.

### 5. COBOL — Trace Program Execution

Consider the following code fragment:

```cobol
01 I         PIC 99.
01 TOTAL-SUM PIC 999 VALUE 0.

PROCEDURE DIVISION.
    PERFORM VARYING I FROM 1 BY 2
        UNTIL I > 7
        ADD I TO TOTAL-SUM
    END-PERFORM

    DISPLAY TOTAL-SUM
    STOP RUN.
```

- Explain the PIC clauses.
- Show the successive values of `I` and `TOTAL-SUM`.
- Determine the output.

### 6. COBOL — Complete a Program Fragment

Given the following declarations:

```cobol
01 BALANCE PIC 9(6)V99 VALUE 500.
01 AMOUNT  PIC 9(6)V99 VALUE 100.
```

Write COBOL statements to subtract `AMOUNT` from `BALANCE` only when sufficient funds are available. Otherwise, display an error message.

### 7. BNF — Derivations and Parse Trees

Consider the following grammar:

```bnf
<assign> → <id> = <expr>
<expr>   → <expr> - <term> | <term>
<term>   → <term> / <factor> | <factor>
<factor> → (<expr>) | <id>
<id>     → A | B | C
```

Given the statement:

```text
C = A / B - C
```

- Show a leftmost derivation.
- Show a rightmost derivation.
- Draw the corresponding parse tree.
- Explain the operator precedence defined by the grammar.

### 8. BNF — Ambiguous Grammar

Consider the following grammar:

```bnf
<expr> → <expr> - <expr>
       | <expr> * <expr>
       | (<expr>)
       | <id>

<id>   → A | B | C
```

Given the expression:

```text
A * B - C
```

- Draw two different parse trees for the expression.
- Explain why the grammar is ambiguous.
- Modify the grammar so that multiplication has higher precedence than subtraction.

Review material for Questions 7 and 8: [BNF Examples](https://github.com/orientchen/CIS-774-BNF-Examples/blob/main/BNF_Examples.md).

## Preparation

Review the three quizzes listed in Part I, the relevant lecture materials, programming examples, exercises, and assignments. The questions in this review are examples, so study the related topics as well. The actual exam questions may differ from the examples. Practice solving problems independently and explaining your reasoning.
