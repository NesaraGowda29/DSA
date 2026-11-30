<div align="center">

# 🧠 Data Structures & Algorithms in C

**23 hands-on programs: linked lists, stacks, queues, trees, graphs, hashing, strings and recursion.**
Every program is a single, self-contained `.c` file. Compile it, run it, and see the output.

![Language](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Programs](https://img.shields.io/badge/Programs-23-2ea44f?style=for-the-badge)
![Compiler](https://img.shields.io/badge/Compiler-GCC-orange?style=for-the-badge&logo=gnu&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-DSA-blueviolet?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Tested-success?style=for-the-badge)

[Overview](#overview) · [Quick Start](#quick-start) · [Program Index](#program-index) · [Program Details](#program-details) · [Code Patterns](#code-patterns)

</div>

---

## Overview

This repository is a practice collection for the core topics of a Data Structures course.
All programs are written in plain C (no external libraries except `math.h` for one program) and follow the same simple style, so they are easy to read, trace by hand and extend.

```mermaid
mindmap
  root((DSA in C))
    Linked Lists
      Singly
      Doubly
      Circular
      Concatenation
      Cycle Detection
    Stacks
      Push / Pop
      Palindrome
      Infix to Postfix
      Postfix Evaluation
    Queues
      Circular Queue
      Priority Queue
      Queue using DLL
    Trees and Graphs
      Binary Search Tree
      BFS
    Strings
      String Functions
      Find and Replace
      KMP
    Other
      Insertion Sort
      Hashing
      Sparse Matrix
      Dynamic Array
      Recursion
```

> [!NOTE]
> Every output shown in this README was produced by compiling and running the actual programs with GCC.
> Lines starting with `Enter ...` are prompts; the values after them are what was typed.

---

## Quick Start

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/DSA.git
cd DSA
```

**2. Compile and run one program**

```bash
gcc Binary_Search_Tree.c -o bst
./bst            # on Windows: bst.exe
```

**3. Or compile everything at once**

```bash
mkdir -p bin
for f in *.c; do gcc "$f" -o "bin/${f%.c}" -lm; done
./bin/Stack_Operations
```

> [!TIP]
> `Postfix_Evaluation.c` uses `pow()` from `math.h`, so keep the `-lm` flag when compiling it on Linux/macOS.

### Repository structure

```text
DSA/
├── Binary_Search_Tree.c          ├── Postfix.c
├── Circular_Linked_List.c        ├── Postfix_Evaluation.c
├── Circular_Queue.c              ├── Priority_Queue.c
├── Cycle_Detection.c             ├── Queue_in_Doubly_Linked_List.c
├── Doubly_Linked_List.c          ├── Recursion_Examples.c
├── Dynamic_Array_Memory.c        ├── Singly_Linked_List.c
├── Graph_BFS.c                   ├── Sparse_Matrix.c
├── Hashing_Linear.c              ├── Stack_Operations.c
├── Infix_postfix.c               ├── Stack_Palindrome.c
├── Insertion_Sort.c              ├── String_Functions.c
├── KMP_Pattern_Search.c          ├── String_Matching.c
├── Linked_List_Concatenation.c   └── README.md
```

---

## Program Index

| # | Program | Category | Core idea | Interaction |
|--:|---------|----------|-----------|-------------|
| 1 | `Singly_Linked_List` | Linked Lists | Insert/delete at both ends | Menu |
| 2 | `Doubly_Linked_List` | Linked Lists | `prev` and `next` pointers | Menu |
| 3 | `Circular_Linked_List` | Linked Lists | Last node points back to first | Menu |
| 4 | `Linked_List_Concatenation` | Linked Lists | Join two lists | Fixed demo |
| 5 | `Cycle_Detection` | Linked Lists | Floyd's slow/fast pointers | Fixed demo |
| 6 | `Stack_Operations` | Stacks | Array stack, LIFO | Menu |
| 7 | `Stack_Palindrome` | Stacks | Reverse a string with a stack | Input |
| 8 | `Postfix` | Stacks | Infix to postfix, priority method | Input |
| 9 | `Infix_postfix` | Stacks | Infix to postfix, F()/G() method | Input |
| 10 | `Postfix_Evaluation` | Stacks | Evaluate a postfix expression | Input |
| 11 | `Circular_Queue` | Queues | Wrap-around array queue | Menu |
| 12 | `Priority_Queue` | Queues | Delete the highest priority first | Menu |
| 13 | `Queue_in_Doubly_Linked_List` | Queues | Queue with front and rear pointers | Menu |
| 14 | `Binary_Search_Tree` | Trees | Insert, traversals, height, zigzag | Fixed demo |
| 15 | `Graph_BFS` | Graphs | Breadth-first search on a matrix | Input |
| 16 | `String_Functions` | Strings | Own `strlen`, `strcmp`, `strcat`, `strrev` | Menu |
| 17 | `String_Matching` | Strings | Brute-force find and replace | Input |
| 18 | `KMP_Pattern_Search` | Strings | LPS table + linear-time search | Input |
| 19 | `Insertion_Sort` | Sorting | Shift and insert | Input |
| 20 | `Hashing_Linear` | Hashing | `K % M` with linear probing | Input |
| 21 | `Sparse_Matrix` | Arrays | Zero vs non-zero count | Input |
| 22 | `Dynamic_Array_Memory` | Memory | `malloc` / `free` | Input |
| 23 | `Recursion_Examples` | Recursion | Six classic recursive functions | Menu |

---

## Program Details

Click a program to expand it.

### Linked Lists

<details>
<summary><b>1 · Singly Linked List</b> &nbsp;·&nbsp; <code>Singly_Linked_List.c</code></summary>

<br>

**What it does:** a menu-driven singly linked list with insert and delete at the front and rear, plus display.

**How it works**
- A global pointer `first` holds the head; `getnode()` allocates a node and checks that `malloc` succeeded.
- Insert at front links the new node before `first`. Insert at rear walks to the last node.
- Delete at rear keeps a `prev` pointer so the second-last node can be set to `NULL`.

```text
first -> [20] -> [10] -> [30] -> NULL
```

| Operation | Time |
|-----------|------|
| Insert front / Delete front | O(1) |
| Insert rear / Delete rear | O(n) |
| Display | O(n) |

**Sample run** *(menu shown once; it is printed again after every choice)*

```text
--- Singly Linked List Operations ---
1. Insert at Front
2. Insert at Rear
3. Delete from Front
4. Delete from Rear
5. Display
6. Exit
Enter your choice: 1
Enter data to insert at front: 10
Enter your choice: 1
Enter data to insert at front: 20
Enter your choice: 2
Enter data to insert at rear: 30
Enter your choice: 5
Linked List elements: 20 -> 10 -> 30 -> NULL
Enter your choice: 3
Deleted element: 20
Enter your choice: 4
Deleted element: 30
Enter your choice: 5
Linked List elements: 10 -> NULL
```

---

**Extended description**

A singly linked list stores each element in a separate node made of `data` and a `next` pointer. The only way in is the head pointer `first`; an empty list is simply `first == NULL`. `getnode()` sets `next = NULL` on every new node, so a fresh node is always safe to link. Because nodes are scattered in memory, nothing needs to be shifted when you insert, which is the main advantage over an array.

**Step by step**
1. *Insert front:* create node, read data, `newnode->next = first`, then `first = newnode`.
2. *Insert rear:* create node, walk `temp` until `temp->next == NULL`, then `temp->next = newnode`.
3. *Delete front:* save `first` in `temp`, move `first` forward, print and `free(temp)`.
4. *Delete rear:* walk with two pointers (`prev`, `temp`) until `temp` is the last node, set `prev->next = NULL`, free `temp`.

**Dry run**
```text
insert front 10  ->  10
insert front 20  ->  20 -> 10
insert rear  30  ->  20 -> 10 -> 30
delete front     ->  removes 20   ->  10 -> 30
delete rear      ->  removes 30   ->  10
```

**Edge cases handled:** deleting from an empty list prints a message; deleting the only node resets `first` to `NULL`.

**Viva questions**
- *Why is insert at rear O(n)?* There is no tail pointer, so the whole list must be walked.
- *Why does delete at rear need `prev`?* A singly linked node cannot go backwards.

</details>

<details>
<summary><b>2 · Doubly Linked List</b> &nbsp;·&nbsp; <code>Doubly_Linked_List.c</code></summary>

<br>

**What it does:** the same menu as the singly list, but every node knows both its neighbours.

**How it works**
- Each node stores `prev` and `next`, so a node can be removed without keeping a separate `prev` pointer while traversing.
- Insert at front updates `first->prev`; delete at rear uses `temp->prev->next = NULL`.

```text
NULL <- [20] <-> [10] <-> [30] -> NULL
```

| Operation | Time |
|-----------|------|
| Insert front / Delete front | O(1) |
| Insert rear / Delete rear | O(n) |

**Sample run**

```text
Enter your choice: 1
Enter data to insert at front: 10
Enter your choice: 1
Enter data to insert at front: 20
Enter your choice: 2
Enter data to insert at rear: 30
Enter your choice: 5
Doubly Linked List elements: 20 <-> 10 <-> 30 <-> NULL
Enter your choice: 3
Deleted element: 20
Enter your choice: 4
Deleted element: 30
Enter your choice: 5
Doubly Linked List elements: 10 <-> NULL
```

---

**Extended description**

A doubly linked list adds a `prev` pointer to every node, so you can move in both directions. This makes some operations simpler (you never need a separate trailing pointer to delete a node) at the cost of one extra pointer of memory per node and more links to keep correct on every insert and delete.

**Step by step**
1. *Insert front:* `newnode->prev = NULL`, `newnode->next = first`; if the list was not empty set `first->prev = newnode`; then `first = newnode`.
2. *Insert rear:* walk to the last node, set `temp->next = newnode` and `newnode->prev = temp`.
3. *Delete front:* move `first` forward, set the new `first->prev = NULL`, free the old head.
4. *Delete rear:* walk to the last node and use `temp->prev->next = NULL`, then free it.

**Dry run**
```text
insert front 10  ->  NULL <- 10 -> NULL
insert front 20  ->  NULL <- 20 <-> 10 -> NULL
insert rear  30  ->  NULL <- 20 <-> 10 <-> 30 -> NULL
delete front     ->  NULL <- 10 <-> 30 -> NULL
delete rear      ->  NULL <- 10 -> NULL
```

**Edge cases handled:** empty list, and a list with a single node (both `prev` and `next` are `NULL`).

**Viva questions**
- *What is the advantage over a singly linked list?* Traversal in both directions and easy deletion of a known node.
- *What is the cost?* An extra pointer per node and more pointer updates.

</details>

<details>
<summary><b>3 · Circular Linked List</b> &nbsp;·&nbsp; <code>Circular_Linked_List.c</code></summary>

<br>

**What it does:** a singly linked list whose last node points back to the first node, so there is no `NULL` at the end.

**How it works**
- Insert and delete at the front must first walk to the last node so its `next` can be re-pointed to the new `first`.
- Traversal uses a `do { ... } while (temp != first)` loop, because a normal `while (temp != NULL)` would never stop.

```mermaid
graph LR
    A((20)) --> B((10)) --> C((30)) --> A
```

| Operation | Time |
|-----------|------|
| Insert / Delete (front or rear) | O(n) |
| Display | O(n) |

**Sample run**

```text
Enter your choice: 1
Enter data to insert at front: 10
Enter your choice: 1
Enter data to insert at front: 20
Enter your choice: 2
Enter data to insert at rear: 30
Enter your choice: 5
Circular Linked List elements: 20 -> 10 -> 30 -> (back to first)
Enter your choice: 3
Deleted element: 20
Enter your choice: 4
Deleted element: 30
Enter your choice: 5
Circular Linked List elements: 10 -> (back to first)
```

---

**Extended description**

In a circular linked list the last node points back to the first, so there is no `NULL` at the end. Starting from any node you can reach every other node. This is the structure behind round-robin scheduling and music playlists that loop.

Because this program keeps only `first` (no tail pointer), anything that touches the last node must first walk the whole ring to find it, which is why all operations are O(n).

**Step by step**
1. *Insert into an empty list:* `first = newnode; newnode->next = first` (the node points to itself).
2. *Insert front:* walk to the last node, set `newnode->next = first`, `last->next = newnode`, then `first = newnode`.
3. *Delete front:* walk to the last node, move `first` forward, set `last->next = first`, free the old head.
4. *Display:* use `do { ... } while (temp != first)`. A normal `while (temp != NULL)` would loop forever.

**Dry run**
```text
insert front 10  ->  [10] -> back to 10
insert front 20  ->  [20] -> [10] -> back to 20
insert rear  30  ->  [20] -> [10] -> [30] -> back to 20
delete front     ->  removes 20, last node (30) now points to 10
delete rear      ->  removes 30, node 10 points to itself
```

**Edge cases handled:** empty list, and a single node that points to itself.

**Viva questions**
- *Why a `do-while` for display?* The start and end condition are the same node, so the first node must be printed before the check.
- *Where is a circular list used?* Round-robin CPU scheduling, circular buffers, multiplayer turn order.

</details>

<details>
<summary><b>4 · Linked List Concatenation</b> &nbsp;·&nbsp; <code>Linked_List_Concatenation.c</code></summary>

<br>

**What it does:** builds `1 -> 2 -> 3` and `4 -> 5`, joins them, prints the result and frees every node.

**How it works:** if either list is empty the other is returned; otherwise the code walks to the tail of list 1 and sets `tail->next = head2`. Time: O(length of list 1).

**Output**

```text
First list: 1 -> 2 -> 3 -> NULL
Second list: 4 -> 5 -> NULL
Concatenated list: 1 -> 2 -> 3 -> 4 -> 5 -> NULL
```

---

**Extended description**

Concatenation joins two lists into one by linking the tail of the first list to the head of the second. No data is copied; only one pointer changes. The function returns the head of the combined list.

**Step by step**
1. If `head1` is `NULL`, return `head2`. If `head2` is `NULL`, return `head1`.
2. Walk `temp` to the last node of list 1.
3. Set `temp->next = head2`.
4. Return `head1`.

**Dry run**
```text
list1: 1 -> 2 -> 3 -> NULL        list2: 4 -> 5 -> NULL
tail of list1 is 3
3->next = head of list2
result: 1 -> 2 -> 3 -> 4 -> 5 -> NULL
```

**Good practice shown:** at the end the program frees the combined list once. Freeing `head2` separately would be a double free, because its nodes now belong to the joined list.

**Viva questions**
- *Can this be O(1)?* Yes, if the list keeps a tail pointer.
- *What happens to the original `head2` variable?* It still points into the combined list, so it must not be freed again.

</details>

<details>
<summary><b>5 · Cycle Detection (Floyd)</b> &nbsp;·&nbsp; <code>Cycle_Detection.c</code></summary>

<br>

**What it does:** builds the list `3 -> 7 -> 9 -> 12`, links `12` back to `9`, and checks whether the list has a cycle.

**How it works (tortoise and hare):** `slow` moves one step and `fast` moves two. If there is a cycle they must meet; if `fast` reaches `NULL` there is none. Time O(n), extra space O(1).

```mermaid
graph LR
    A((3)) --> B((7)) --> C((9)) --> D((12)) --> C
```

**Output**

```text
Cycle detected
```

---

**Extended description**

Floyd's cycle detection (the tortoise and hare) finds a loop in a linked list without extra memory. `slow` advances one node per step and `fast` advances two. If the list has no cycle, `fast` falls off the end (`NULL`). If it has a cycle, `fast` enters the loop and keeps gaining one node on `slow` per step, so they must eventually land on the same node.

**Step by step**
1. Start `slow` and `fast` at the head.
2. Repeat while `fast` and `fast->next` are not `NULL`: `slow = slow->next`, `fast = fast->next->next`.
3. If `slow == fast`, a cycle exists. If the loop ends, there is none.

**Dry run** on `3 -> 7 -> 9 -> 12 -> (back to 9)`
```text
start : slow = 3,  fast = 3
step 1: slow = 7,  fast = 9
step 2: slow = 9,  fast = 9   (12 -> 9)   => meet, cycle detected
```

**Complexity:** time O(n), extra space O(1). A visited-array approach would need O(n) space.

**Viva questions**
- *Why must the pointers meet?* Inside the loop the gap between them shrinks by one each step.
- *How do you find where the cycle starts?* After they meet, put one pointer back at the head and move both one step at a time; they meet at the start of the cycle.

</details>

### Stacks and Expressions

<details>
<summary><b>6 · Stack Operations</b> &nbsp;·&nbsp; <code>Stack_Operations.c</code></summary>

<br>

**What it does:** an array stack of size 5 with push, pop and display. It reports *Stack Overflow* and *Stack Underflow*.

**How it works:** `top` starts at `-1`. Push does `top++` then stores; pop reads `stack[top]` then does `top--`. Every operation is O(1).

**Sample run**

```text
--- STACK MENU ---
1. Push
2. Pop
3. Display
4. Exit
Enter your choice: 1
Enter value: 10
10 pushed into stack
Enter your choice: 1
Enter value: 20
20 pushed into stack
Enter your choice: 1
Enter value: 30
30 pushed into stack
Enter your choice: 3
Stack elements are:
30
20
10
Enter your choice: 2
30 popped from stack
Enter your choice: 2
20 popped from stack
Enter your choice: 2
10 popped from stack
Enter your choice: 2
Stack Underflow
```

---

**Extended description**

A stack is a last-in, first-out (LIFO) structure: the newest item is the first to leave. Here it is built on an array of size 5 with an integer `top` that tracks the index of the last item (`-1` means empty). All operations touch only the top, so each is O(1).

**Step by step**
1. *Push:* if `top == MAX - 1` print *Stack Overflow*; otherwise `top++` and store the value.
2. *Pop:* if `top == -1` print *Stack Underflow*; otherwise print `stack[top]` and `top--`.
3. *Display:* print from `top` down to `0`, so the newest element appears first.

**Dry run**
```text
push 10 -> [10]            top = 0
push 20 -> [10 20]         top = 1
push 30 -> [10 20 30]      top = 2
pop     -> removes 30      top = 1
```

**Note:** `pop` does not erase the old value from the array; it just lowers `top`, and the slot is overwritten by the next push.

**Viva questions**
- *Give three uses of a stack.* Function call stack, undo operations, bracket matching and expression evaluation.
- *What is overflow vs underflow?* Pushing onto a full stack vs popping from an empty one.

</details>

<details>
<summary><b>7 · Stack Palindrome</b> &nbsp;·&nbsp; <code>Stack_Palindrome.c</code></summary>

<br>

**What it does:** pushes every character of a word onto a stack, pops them back (which gives the word reversed) and compares with the original.

**How it works:** if every popped character matches `str[i]`, the word reads the same both ways. Time O(n). Input is a single word (no spaces).

**Output**

```text
Enter a string: madam
madam is a palindrome
```

```text
Enter a string: hello
hello is not a palindrome
```

---

**Extended description**

A stack reverses the order of whatever is pushed into it. Push every character of a word, then pop them all: the characters come out in reverse. If the reversed word equals the original, it is a palindrome.

**Step by step**
1. Read a single word with `scanf("%49s")`.
2. Push each character, left to right.
3. Pop one character at a time and compare it with `str[i]`.
4. On the first mismatch set `flag = 0` and stop. If all match, it is a palindrome.

**Dry run**
```text
madam : push m a d a m  -> pops give m a d a m  -> all equal    => palindrome
hello : push h e l l o  -> first pop gives o     -> o != h       => not a palindrome
```

**Limits:** the check is case-sensitive (`Madam` is not a palindrome here) and spaces are not supported because `%s` stops at whitespace.

**Viva questions**
- *Can you do this without a stack?* Yes, with two pointers from both ends; the stack version just demonstrates LIFO reversal.
- *What is the time complexity?* O(n).

</details>

<details>
<summary><b>8 · Infix to Postfix (priority method)</b> &nbsp;·&nbsp; <code>Postfix.c</code></summary>

<br>

**What it does:** converts an infix expression to postfix using a stack of operators.

**How it works**
- Operands go straight to the output.
- `(` is pushed; `)` pops until `(`.
- For an operator, pop while the stack top has higher priority, or equal priority (except `^`, which is right-associative), then push.

| Operator | Priority |
|----------|----------|
| `+` `-` | 1 |
| `*` `/` `%` | 2 |
| `^` | 3 |

**Output**

```text
Enter infix expression: (a+b)*c-d/e
Postfix expression = ab+c*de/-
```

```text
Enter infix expression: a+b*c^d
Postfix expression = abcd^*+
```

---

**Extended description**

Computers evaluate postfix (reverse Polish) expressions easily because the order of operations is already built into the order of symbols; no brackets are needed. This program converts a normal infix expression to postfix using an operator stack and a priority number for each operator.

**Step by step** (for each character `ch`)
1. *Operand* (letter or digit): copy it straight to the output.
2. `(`: push it.
3. `)`: pop operators to the output until `(` is found, then discard `(`.
4. *Operator:* while the stack top is not `(` and has higher priority (or equal priority, except for `^`), pop it to the output; then push `ch`.
5. At the end, pop everything left on the stack to the output.

**Dry run** on `(a+b)*c-d/e`
```text
(      push (                         stack: (
a      output a                       out:   a
+      push +                         stack: ( +
b      output b                       out:   a b
)      pop + until (                  out:   a b +        stack: empty
*      push *                         stack: *
c      output c                       out:   a b + c
-      * has higher priority, pop *   out:   a b + c *    stack: -
d      output d                       out:   a b + c * d
/      / outranks -, so push          stack: - /
e      output e                       out:   a b + c * d e
end    pop / then -                   out:   a b + c * d e / -
```

**Why `^` is special:** it is right-associative, so `a^b^c` becomes `abc^^`. The check `ch != '^'` stops equal-priority `^` operators from being popped early.

**Limits:** no spaces allowed, no check that the expression is valid, stack size 50.

**Viva questions**
- *What is the postfix of `a+b*c`?* `abc*+`.
- *Which algorithm is this?* A form of Dijkstra's shunting-yard algorithm.

</details>

<details>
<summary><b>9 · Infix to Postfix (F/G method)</b> &nbsp;·&nbsp; <code>Infix_postfix.c</code></summary>

<br>

**What it does:** the same conversion as program 8, but using two precedence functions: `F()` for the symbol *on the stack* and `G()` for the symbol *coming in*.

**How it works:** a `#` sentinel sits at the bottom of the stack. While `F(top) > G(symbol)` the top is popped to the output. If the values differ the symbol is pushed; if they are equal (a matching `(` and `)`) the top is just discarded.

| Symbol | `F()` in-stack | `G()` incoming |
|--------|:--:|:--:|
| `+` `-` | 2 | 1 |
| `*` `/` | 4 | 3 |
| `^` `$` | 5 | 6 |
| `(` | 0 | 9 |
| `)` | n/a | 0 |
| operand | 8 | 7 |
| `#` | -1 | n/a |

**Output**

```text
Enter a valid infix expression: (a+b)*c-d/e

Infix Expression:   (a+b)*c-d/e
Postfix Expression: ab+c*de/-
```

---

**Extended description**

This is the same conversion as program 8, but the decision to pop is made by two functions instead of one priority table. `F()` gives the precedence of a symbol that is *already on the stack*; `G()` gives the precedence of the symbol *arriving now*. The two numbers differ on purpose: for left-associative operators `F` is higher than `G`, so an equal operator already on the stack is popped first; for `^` it is the other way round, which gives right-to-left grouping.

A `#` at the bottom of the stack acts as a sentinel with the lowest value (`-1`), so the stack never needs an emptiness check.

**Step by step** (for each incoming symbol)
1. While `F(top) > G(symbol)`, pop the top to the output.
2. If `F(top) != G(symbol)`, push the symbol.
3. Otherwise the values are equal (a matching `(` and `)`), so just discard the top.
4. At the end pop everything above `#`.

**Dry run** on `a+b*c`
```text
a   F(#)=-1 is not > 7, push a        stack: # a
+   F(a)=8 > 1, pop a                 out: a        push +   stack: # +
b   F(+)=2 is not > 7, push b         stack: # + b
*   F(b)=8 > 3, pop b                 out: a b      F(+)=2 not > 3, push *   stack: # + *
c   push c                            stack: # + * c
end pop c, *, +                       out: a b c * +
```

**Trick to notice:** operands have `F = 8`, higher than any incoming operator's `G`, so an operand sitting on the stack is always popped as soon as the next symbol arrives. That is how operands reach the output in order.

**Viva questions**
- *Why `F(+)=2` but `G(+)=1`?* So an equal-precedence `+` already on the stack is popped before the new one is pushed (left-to-right).
- *Why `G('(') = 9` but `F('(') = 0`?* An incoming `(` must always be pushed, but once on the stack it must not be popped by any operator.

</details>

<details>
<summary><b>10 · Postfix Evaluation</b> &nbsp;·&nbsp; <code>Postfix_Evaluation.c</code></summary>

<br>

**What it does:** evaluates a postfix expression made of single-digit numbers and the operators `+ - * / % ^`.

**How it works:** digits are pushed; an operator pops `b` then `a`, computes `a op b` and pushes the result. The last value left on the stack is the answer.

```text
23*54*+9-   ->   (2*3) + (5*4) - 9   =   17
```

**Output**

```text
Enter postfix expression: 23*54*+9-
Result = 17
```

---

**Extended description**

Evaluating postfix needs just one stack of numbers. Scan left to right: every digit is pushed, and every operator takes the top two values, computes, and pushes the result back. When the scan ends, exactly one value remains: the answer.

**Step by step**
1. Read the expression as one string (`%49s`, no spaces).
2. For a digit: push `digit - '0'`.
3. For an operator: pop `b` first, then `a`, compute `a op b` (order matters for `-`, `/`, `%`, `^`), and push the result.
4. Print the value left on the stack.

**Dry run** on `23*54*+9-`
```text
2 3      push 2, push 3                   stack: 2 3
*        b=3, a=2  ->  6                  stack: 6
5 4      push 5, push 4                   stack: 6 5 4
*        b=4, a=5  ->  20                 stack: 6 20
+        b=20, a=6 ->  26                 stack: 26
9        push 9                           stack: 26 9
-        b=9, a=26 ->  17                 stack: 17
```

**Limits:** operands must be single digits; division or modulus by zero will crash; results are `int`; there is no check for an invalid expression.

**Viva questions**
- *Why pop `b` before `a`?* The second operand is on top of the stack.
- *Evaluate `82/3-`.* `8/2 = 4`, then `4 - 3 = 1`.

</details>

### Queues

<details>
<summary><b>11 · Circular Queue</b> &nbsp;·&nbsp; <code>Circular_Queue.c</code></summary>

<br>

**What it does:** an array queue of size 5 where `front` and `rear` wrap around with `% SIZE`, so freed slots are reused.

**How it works:** full when `(rear + 1) % SIZE == front`; empty when `front == -1`. All operations are O(1).

```mermaid
graph LR
    F[front] -.-> A
    A[10] --> B[20] --> C[30] --> D[40] --> E[50] --> A
    R[rear] -.-> E
```

**Sample run**

```text
--- QUEUE MENU ---
1. Enqueue   2. Dequeue   3. isFull   4. isEmpty   5. Peek   6. Display   7. Exit
Enter your choice: 1
Enter value: 10
10 inserted successfully.
 ... (20, 30, 40 and 50 are inserted the same way) ...
Enter your choice: 1
Enter value: 60
Queue Overflow!
Enter your choice: 6
Queue elements: 10 20 30 40 50
Enter your choice: 2
Deleted element: 10
Enter your choice: 2
Deleted element: 20
Enter your choice: 5
Front element: 30
Enter your choice: 6
Queue elements: 30 40 50
Enter your choice: 7
Exiting program.
```

---

**Extended description**

A plain array queue wastes space: after a few dequeues the front slots are empty but the rear has hit the end of the array. A circular queue fixes this by wrapping the indexes around with the modulo operator, so freed slots at the front are reused.

**Step by step**
1. *Enqueue:* if full, print *Overflow*. If empty, set `front = 0`. Then `rear = (rear + 1) % SIZE` and store the value.
2. *Dequeue:* if empty, print *Underflow*. If `front == rear` the queue had one item, so reset both to `-1`. Otherwise `front = (front + 1) % SIZE`.
3. *Full test:* `(rear + 1) % SIZE == front`. *Empty test:* `front == -1`.
4. *Display:* start at `front` and step with `% SIZE` until `rear` is printed.

**Dry run** (`SIZE = 5`)
```text
enqueue 10..50      -> slots 0..4 filled, front = 0, rear = 4  (full)
dequeue, dequeue    -> removes 10 and 20, front = 2
enqueue 60          -> rear = (4 + 1) % 5 = 0, so 60 goes into slot 0  (wrap-around)
queue now reads     -> 30 40 50 60
```

**Viva questions**
- *Why is a circular queue better than a linear queue?* It reuses freed space.
- *How is "full" told apart from "empty"?* Empty is `front == -1`; full is when `rear + 1` would land on `front`.

</details>

<details>
<summary><b>12 · Priority Queue</b> &nbsp;·&nbsp; <code>Priority_Queue.c</code></summary>

<br>

**What it does:** stores items with a priority number (**1 = highest**) in a queue of size 5. Delete always removes the item with the smallest priority number.

**How it works:** two parallel arrays hold the items and priorities. Insert appends in O(1); delete scans for the minimum priority in O(n) and shifts the remaining items left.

**Sample run**

```text
--- PRIORITY QUEUE ---
1. Insert  2. Delete  3. Display  4. Status  5. Exit
Enter your choice: 1
Enter item: 40
Enter priority (1 = highest): 3
Item inserted successfully!
Enter your choice: 1
Enter item: 10
Enter priority (1 = highest): 1
Item inserted successfully!
Enter your choice: 1
Enter item: 25
Enter priority (1 = highest): 2
Item inserted successfully!
Enter your choice: 3

Item    Priority
40      3
10      1
25      2
Enter your choice: 2
Deleted item: 10
Enter your choice: 4
Total number of items: 2
```

---

**Extended description**

In a priority queue, order of arrival does not decide who leaves first: priority does. Here a lower number means higher priority (1 is the most urgent). Two parallel arrays hold the item and its priority at the same index.

This version is the simplest implementation: insertion is just "add at the end", and all the work is done at deletion time.

**Step by step**
1. *Insert:* if `count == MAX` the queue is full; otherwise store item and priority at index `count` and increment `count`.
2. *Delete:* scan all items for the smallest priority number (`pos`), print that item, shift everything after it one place left, decrement `count`.
3. *Ties:* the comparison is strict (`<`), so among equal priorities the earliest inserted item wins (first come, first served).

**Dry run**
```text
insert (40, p3), (10, p1), (25, p2)
delete  -> smallest priority number is 1  -> removes 10
left    -> (40, p3), (25, p2)
```

**Complexity:** insert O(1), delete O(n). A binary heap would make both O(log n).

**Viva questions**
- *Where are priority queues used?* CPU scheduling, Dijkstra's algorithm, hospital triage, event simulation.
- *How would you speed this up?* Use a heap, or keep the array sorted on insert.

</details>

<details>
<summary><b>13 · Queue using Doubly Linked List</b> &nbsp;·&nbsp; <code>Queue_in_Doubly_Linked_List.c</code></summary>

<br>

**What it does:** a dynamic queue with no fixed size. Insert at the rear, delete from the front.

**How it works:** global `front` and `rear` pointers make both insert and delete O(1). When the last node is removed, `rear` is reset to `NULL`.

**Sample run**

```text
--- Queue Using Doubly Linked List ---
1. Insert
2. Delete
3. Display
4. Exit
Enter your choice: 1
Enter value to insert: 10
Inserted 10 into queue.
Enter your choice: 1
Enter value to insert: 20
Inserted 20 into queue.
Enter your choice: 1
Enter value to insert: 30
Inserted 30 into queue.
Enter your choice: 3
Queue elements: 10 20 30
Enter your choice: 2
Deleted 10 from queue.
Enter your choice: 3
Queue elements: 20 30
Enter your choice: 2
Deleted 20 from queue.
Enter your choice: 2
Deleted 30 from queue.
Enter your choice: 2
Queue is empty! Cannot delete.
Enter your choice: 4
Exiting program.
```

---

**Extended description**

A queue is first-in, first-out (FIFO). Built on a linked list it has no size limit, unlike the array queues. Two global pointers make it fast: `rear` for inserting and `front` for deleting, so both operations are O(1) and no traversal is needed.

**Step by step**
1. *Insert:* create a node. If the queue is empty (`rear == NULL`) set `front = rear = newNode`. Otherwise link it after `rear`, set its `prev`, and move `rear`.
2. *Delete:* if empty print a message. Otherwise remove the node at `front`, move `front` forward, clear the new front's `prev`; if the queue became empty also set `rear = NULL`. Free the node.
3. *Display:* walk from `front` to the end.

**Dry run**
```text
insert 10, 20, 30     front -> 10 <-> 20 <-> 30 <- rear
delete                removes 10   front -> 20 <-> 30
delete, delete        queue empty, front = rear = NULL
delete                "Queue is empty! Cannot delete."
```

**Note:** a queue only needs forward links, so a singly linked list with a tail would be enough. The `prev` pointer here makes it easy to extend into a deque (insert and delete at both ends).

**Viva questions**
- *Why keep a `rear` pointer?* Without it, every insert would walk the whole list.
- *What must be reset when the last node is deleted?* Both `front` and `rear`.

</details>

### Trees and Graphs

<details>
<summary><b>14 · Binary Search Tree</b> &nbsp;·&nbsp; <code>Binary_Search_Tree.c</code></summary>

<br>

**What it does:** inserts `6 9 5 2 8 15 24 14 7 8 5 2` (duplicates are ignored), then prints all traversals, searches for `7` and reports the height.

**How it works**
- Insert and search go left for smaller keys, right for larger keys.
- Inorder, preorder and postorder are recursive.
- Zigzag traversal uses a queue and flips direction on every level.

```mermaid
graph TD
    n6((6)) --> n5((5))
    n6 --> n9((9))
    n5 --> n2((2))
    n9 --> n8((8))
    n9 --> n15((15))
    n8 --> n7((7))
    n15 --> n14((14))
    n15 --> n24((24))
```

| Operation | Average | Worst (skewed tree) |
|-----------|---------|---------------------|
| Insert / Search | O(log n) | O(n) |
| Traversals / Height | O(n) | O(n) |

**Output**

```text
Inorder: 2 5 6 7 8 9 14 15 24
Preorder: 6 5 2 9 8 7 15 14 24
Postorder: 2 5 7 8 14 24 15 9 6
Zigzag: 6 9 5 2 8 15 24 14 7
Key 7 found
Height = 4
```

---

**Extended description**

A binary search tree (BST) keeps its keys ordered: everything in a node's left subtree is smaller, everything in the right subtree is larger. That ordering lets insert and search discard half of the remaining tree at each step. This program inserts a list that contains duplicates (`8`, `5`, `2` appear twice), and the duplicates are simply ignored, leaving 9 nodes.

**Step by step**
1. *Insert:* if the spot is empty create a node; if `x < data` go left; if `x > data` go right; if equal do nothing.
2. *Inorder (L, Root, R):* prints keys in sorted order. *Preorder (Root, L, R)* and *Postorder (L, R, Root)* print in the other two orders.
3. *Height:* `1 + max(height(left), height(right))`, with `0` for an empty tree.
4. *Search:* an iterative loop that goes left or right until the key is found or `NULL` is reached.
5. *Zigzag:* a queue processes the tree level by level; each level is written into a buffer left-to-right or right-to-left, flipping direction every level.

**Dry run of the inserts** (`6 9 5 2 8 15 24 14 7 ...`)
```text
6 is the root
9 > 6  -> right of 6        5 < 6 -> left of 6        2 < 6, 2 < 5 -> left of 5
8 > 6, 8 < 9 -> left of 9   15 > 9 -> right of 9      24 > 15 -> right of 15
14 > 9, 14 < 15 -> left of 15    7 > 6, 7 < 9, 7 < 8 -> left of 8
8, 5, 2 again -> already present, ignored
```

**Zigzag by level**
```text
level 1: 6              (left to right)
level 2: 5 9  -> 9 5    (right to left)
level 3: 2 8 15         (left to right)
level 4: 7 14 24 -> 24 14 7   (right to left)
```

**Limits:** the zigzag queue holds up to 100 nodes; the tree nodes are not freed at the end of the demo (fine for a short program, a leak in a long-running one).

**Viva questions**
- *Why does inorder print sorted output?* Left (smaller) is visited before root, and root before right (larger), at every node.
- *What is the worst case for a BST?* Inserting already-sorted data creates a skewed, list-like tree with O(n) operations.

</details>

<details>
<summary><b>15 · Graph BFS</b> &nbsp;·&nbsp; <code>Graph_BFS.c</code></summary>

<br>

**What it does:** reads a graph as an adjacency matrix (up to 10 nodes) and prints every node reachable from a starting node in breadth-first order.

**How it works:** the start node is marked visited and queued. Repeatedly remove the front node, print it and queue all its unvisited neighbours. Time O(V²) because each node scans a full matrix row.

```mermaid
graph LR
    a0((0)) --- a1((1))
    a0 --- a2((2))
    a1 --- a3((3))
    a2 --- a4((4))
```

**Sample run** *(graph above: edges 0-1, 0-2, 1-3, 2-4)*

```text
Enter number of cities: 5
Enter adjacency matrix:
0 1 1 0 0
1 0 0 1 0
1 0 0 0 1
0 1 0 0 0
0 0 1 0 0
Enter starting node: 0
Nodes reachable from 0: 0 1 2 3 4
```

---

**Extended description**

Breadth-first search (BFS) explores a graph in layers: first the start node, then all its neighbours, then their neighbours, and so on. It uses a queue to remember which nodes to visit next, and a `vis[]` array so no node is queued twice. The graph is stored as an adjacency matrix: `a[u][v] = 1` means there is an edge from `u` to `v`.

**Step by step**
1. Mark the start node visited and put it in the queue.
2. While the queue is not empty: remove the front node `u` and print it.
3. For every `v` from `0` to `n-1`: if `a[u][v] == 1` and `v` is not visited, mark it and enqueue it.
4. The printed nodes are all the nodes reachable from the start, in BFS order.

**Dry run** (edges 0-1, 0-2, 1-3, 2-4, start at 0)
```text
queue: [0]            visit 0   -> add 1, 2
queue: [1, 2]         visit 1   -> add 3
queue: [2, 3]         visit 2   -> add 4
queue: [3, 4]         visit 3
queue: [4]            visit 4
output: 0 1 2 3 4
```

**Limits:** at most 10 nodes, nodes are numbered from 0, and the start node is not range-checked. For an undirected graph the matrix must be symmetric. Nodes not connected to the start are never printed.

**Complexity:** O(V²) with a matrix (each node scans a whole row); O(V + E) with an adjacency list.

**Viva questions**
- *Why a queue and not a stack?* A queue gives level-by-level order; a stack would give DFS.
- *What is BFS used for?* Shortest path in unweighted graphs, finding connected components, level-order traversal.

</details>

### Strings and Searching

<details>
<summary><b>16 · String Functions</b> &nbsp;·&nbsp; <code>String_Functions.c</code></summary>

<br>

**What it does:** re-implements four library functions by hand, without `string.h`: length, compare, concatenate and reverse.

**How it works:** each function walks the character array until `'\0'`. Compare returns the difference of the first mismatching characters; reverse swaps from both ends toward the middle. Concatenation is blocked if the result would not fit the 100-char buffer.

**Sample run**

```text
==============================
       STRING OPERATIONS
==============================
1. String Length
2. String Compare
3. String Concatenate
4. String Reverse
5. Exit

Enter your choice: 1
Enter a string: hello world
Length of string = 11

Enter your choice: 2
Enter first string: apple
Enter second string: banana
First string is smaller than second string.

Enter your choice: 3
Enter first string: Data
Enter second string: Structures
After concatenation = DataStructures

Enter your choice: 4
Enter a string: stressed
Reversed string = desserts

Enter your choice: 5
Program terminated.
```

---

**Extended description**

C strings are character arrays that end with the special character `'\0'`. The standard library functions all rely on that terminator. This program rewrites four of them by hand so you can see exactly how they work.

**How each function works**
1. `my_strlen`: count characters until `'\0'` is reached.
2. `my_strcmp`: compare character by character; at the first difference return `str1[i] - str2[i]`; if one string ends first, the terminator makes it the smaller. A result of `0` means equal.
3. `my_strcat`: find the end of `str1`, copy `str2` after it, and write a new `'\0'`. The menu checks the combined length first so the 100-character buffer cannot overflow.
4. `my_strrev`: two indexes, `start` and `end`, swap their characters and move toward each other until they meet.

**Dry run**
```text
strcmp("apple", "banana"):  'a' (97) - 'b' (98) = -1   -> first is smaller
strrev("stressed"):         swap s<->d, t<->e, r<->s, e<->r  ->  desserts
```

**Input detail:** `scanf(" %99[^\n]")` reads a whole line including spaces; the leading space skips leftover whitespace, and `99` prevents buffer overflow.

**Viva questions**
- *What does `strcmp` return for equal strings?* `0`.
- *What happens if the `'\0'` is missing?* Functions run past the end of the array: undefined behaviour.

</details>

<details>
<summary><b>17 · String Matching (Find &amp; Replace)</b> &nbsp;·&nbsp; <code>String_Matching.c</code></summary>

<br>

**What it does:** finds every occurrence of a pattern `PAT` in a string `STR` and replaces it with `REP`.

**How it works:** brute force. At each position compare `PAT` character by character; on a full match copy `REP` to the result and skip `m` characters, otherwise copy one character. Time O(n·m).

**Output**

```text
Enter Main String (STR): the cat sat on the mat
Enter Pattern String (PAT): at
Enter Replacement String (REP): og

Pattern found and replaced successfully.
Result = the cog sog on the mog
```

---

**Extended description**

This is the brute-force (naive) pattern matching algorithm, extended to replace every match. At each position of the main string `STR` it tries to match the whole pattern `PAT`. When it matches, the replacement `REP` is written to a result buffer and the matched characters are skipped. When it does not, one character is copied and the position moves by one.

**Step by step**
1. Compute the lengths `n`, `m` and `r`.
2. At position `i` (only while `i <= n - m`), compare `PAT[j]` with `STR[i + j]` for `j = 0 .. m-1`.
3. Full match: copy `REP` into `result`, jump `i` forward by `m`, set `found = 1`.
4. No match: copy `STR[i]` into `result` and do `i++`.
5. Print the result if anything was found, otherwise say the pattern does not exist.

**Dry run** (`STR = "the cat sat on the mat"`, `PAT = "at"`, `REP = "og"`)
```text
"the c" copied -> "at" matches at index 5  -> write "og"
" s"   copied  -> "at" matches at index 9  -> write "og"
" on the m" copied -> "at" matches at index 20 -> write "og"
result: the cog sog on the mog
```

**Notes:** matches are replaced left to right and do not overlap; the replacement text is not searched again. The result buffer holds 999 characters and the program stops safely if it would overflow.

**Complexity:** O(n · m) in the worst case, which KMP (next program) improves.

**Viva questions**
- *What is the worst case input for brute force?* Text `AAAAAAB…` with pattern `AAAB`: many partial matches.
- *Why is the loop limit `i <= n - m`?* A match cannot start closer than `m` characters from the end.

</details>

<details>
<summary><b>18 · KMP Pattern Search</b> &nbsp;·&nbsp; <code>KMP_Pattern_Search.c</code></summary>

<br>

**What it does:** finds the first position (0-indexed) of a pattern in a text using the Knuth-Morris-Pratt algorithm, and prints the LPS table it built.

**How it works:** the LPS array stores, for each prefix of the pattern, the length of the longest proper prefix that is also a suffix. On a mismatch the pattern index jumps back using LPS, so the text pointer never moves backward. Time O(n + m).

| Pattern | A | B | A | B | C | A | B | A | B |
|---------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **LPS** | 0 | 0 | 1 | 2 | 0 | 1 | 2 | 3 | 4 |

**Output**

```text
Enter Main String: ABABDABACDABABCABAB
Enter Pattern String: ABABCABAB

LPS Array: 0 0 1 2 0 1 2 3 4
Pattern found at position 10
```

```text
Enter Main String: hello world
Enter Pattern String: xyz

LPS Array: 0 0 0
Pattern does not exist in the main string.
```

---

**Extended description**

Brute force throws away what it learned after a mismatch and starts again one position later. KMP keeps that knowledge. It first builds the **LPS** (longest proper prefix that is also a suffix) table for the pattern. When a mismatch happens, the table says how many characters of the pattern are already known to match, so the pattern index jumps back to that point while the text index never moves backwards.

**Step by step**
1. *Build LPS:* `lps[0] = 0`. For each next character, if it matches the character at `len`, then `len++` and `lps[i] = len`. On a mismatch with `len > 0`, set `len = lps[len-1]` and retry; with `len == 0`, `lps[i] = 0`.
2. *Search:* compare `text[i]` with `pattern[j]`. On a match advance both. If `j == m`, return `i - j`.
3. On a mismatch: if `j > 0` set `j = lps[j-1]`, otherwise advance `i`.

**LPS table for `ABABCABAB`**
```text
index   0 1 2 3 4 5 6 7 8
char    A B A B C A B A B
lps     0 0 1 2 0 1 2 3 4
```
For example `lps[3] = 2` because `AB` is both a prefix and a suffix of `ABAB`.

**Dry run of the first mismatch** (text `ABABDABAC...`)
```text
text[0..3] = ABAB matches pattern[0..3], so j = 4
text[4] = D, pattern[4] = C  -> mismatch
j = lps[3] = 2   (keep "AB" as already matched)  -> D vs A mismatch
j = lps[1] = 0   -> D vs A mismatch, j = 0, so i moves on
the search continues without going back in the text
```
The match is finally found starting at index 10.

**Notes:** it returns only the first match, and positions are 0-indexed. The LPS buffer and the pattern buffer are 100 characters.

**Viva questions**
- *What is the time complexity of KMP?* O(n + m).
- *What does `lps[i]` mean?* The length of the longest proper prefix of `pattern[0..i]` that is also its suffix.

</details>

### Sorting, Hashing, Memory and Recursion

<details>
<summary><b>19 · Insertion Sort</b> &nbsp;·&nbsp; <code>Insertion_Sort.c</code></summary>

<br>

**What it does:** sorts up to 100 integers in ascending order.

**How it works:** take `key = a[i]`, shift every larger element on the left one place right, then drop `key` into the gap. Best case O(n) (already sorted), worst case O(n²).

**Output**

```text
Enter the number of elements: 6
Enter 6 elements:
64
25
12
22
11
90
Array after Insertion Sort in ascending order:
11 12 22 25 64 90
```

---

**Extended description**

Insertion sort works the way many people sort playing cards in their hand: keep the left part sorted, pick up the next card, and slide it left until it sits in the right place. The array is divided into a sorted part (left) and an unsorted part (right), and the sorted part grows by one element per pass.

**Step by step**
1. Start at `i = 1` (a single element is already sorted).
2. Save `key = a[i]` and set `j = i - 1`.
3. While `j >= 0` and `a[j] > key`, shift `a[j]` one place right and do `j--`.
4. Place `key` at `a[j + 1]`.
5. Repeat for every `i` up to `n - 1`.

**Dry run** on `64 25 12 22 11 90`
```text
start      64 25 12 22 11 90
i=1 (25)   25 64 12 22 11 90
i=2 (12)   12 25 64 22 11 90
i=3 (22)   12 22 25 64 11 90
i=4 (11)   11 12 22 25 64 90
i=5 (90)   11 12 22 25 64 90    (already in place)
```

**Properties:** in-place (no extra array), stable (equal elements keep their order), fast on nearly sorted data, slow on large reversed data. Input size is limited to 1-100.

**Viva questions**
- *Best and worst case?* O(n) for sorted input, O(n²) for reverse-sorted input.
- *Why is it good for small arrays?* Very low overhead; many libraries use it for small partitions.

</details>

<details>
<summary><b>20 · Hashing with Linear Probing</b> &nbsp;·&nbsp; <code>Hashing_Linear.c</code></summary>

<br>

**What it does:** stores 4-digit keys in a hash table of size `M` using `H(K) = K % M`. If the slot is taken (a collision) it tries the next slot, wrapping around.

**How it works:** the table starts filled with `-1` (empty). Keys `1234` and `1241` both hash to slot 2, so `1241` moves to slot 3; likewise `9999` hashes to 3 and moves to 4.

**Output** *(5 records, table size 7)*

```text
Enter number of records and table size: 5 7
Enter 4-digit key: 1234
Enter 4-digit key: 5678
Enter 4-digit key: 1241
Enter 4-digit key: 3456
Enter 4-digit key: 9999
0 -> empty
1 -> 5678
2 -> 1234
3 -> 1241
4 -> 9999
5 -> 3456
6 -> empty
```

> [!IMPORTANT]
> The number of records must not be larger than the table size, otherwise the probing loop has no free slot to find.

---

**Extended description**

A hash table stores each key at a position computed directly from the key, so lookup can be close to O(1). The hash function here is `H(K) = K % M`, where `M` is the table size. Two different keys can give the same slot; this is a **collision**. Linear probing resolves it by trying the next slot (`a + 1`), wrapping around with `% m`, until an empty one is found.

**Step by step**
1. Fill the table with `-1` to mean "empty".
2. For each key compute `a = k % m`.
3. While `ht[a] != -1`, do `a = (a + 1) % m`.
4. Store the key at `ht[a]`.
5. Print every slot, showing `empty` for `-1`.

**Dry run** (table size 7)
```text
1234 % 7 = 2   slot 2 is free      -> store at 2
5678 % 7 = 1   slot 1 is free      -> store at 1
1241 % 7 = 2   slot 2 taken        -> try 3, free -> store at 3
3456 % 7 = 5   slot 5 is free      -> store at 5
9999 % 7 = 3   slot 3 taken        -> try 4, free -> store at 4
```

**Limits:** the number of records must not exceed the table size (otherwise the probe loop never ends), and `m` is at most 100. Only insertion and display are implemented; there is no search or delete.

**Viva questions**
- *What is primary clustering?* Long runs of occupied slots form, making later probes longer.
- *What are other collision methods?* Quadratic probing, double hashing, separate chaining.

</details>

<details>
<summary><b>21 · Sparse Matrix Check</b> &nbsp;·&nbsp; <code>Sparse_Matrix.c</code></summary>

<br>

**What it does:** reads a matrix (up to 10 × 10), counts zero and non-zero elements, and calls it **sparse** when zeros outnumber non-zeros.

**Output**

```text
Enter number of rows: 3
Enter number of columns: 3
Enter the matrix elements:
5 0 0
0 0 8
0 0 3

Given Matrix:
5	0	0
0	0	8
0	0	3

Number of zero elements = 6
Number of non-zero elements = 3

The given matrix is a SPARSE MATRIX.
```

---

**Extended description**

A sparse matrix is one in which most elements are zero. Real sparse matrices (graphs, scientific data) are stored in special compact forms to save memory, but the first step is simply to decide whether a matrix qualifies. This program uses a simple rule: it is sparse if the number of zeros is greater than the number of non-zeros.

**Step by step**
1. Read and validate the rows and columns (1 to 10 each).
2. While reading each element, count it as `zero` or `nonZero`.
3. Print the matrix with a tab between columns.
4. If `zero > nonZero` print *SPARSE*, otherwise *NOT SPARSE*.

**Dry run**
```text
5 0 0
0 0 8     zeros: 6     non-zeros: 3     6 > 3   ->  SPARSE
0 0 3
```

**Note:** some textbooks define sparse as "more than two thirds zeros". The rule used here is the more common classroom one. A natural next step is to store only the non-zero entries as `(row, column, value)` triples.

**Viva questions**
- *Why store a sparse matrix differently?* To save memory and skip useless zero operations.
- *Name two sparse storage formats.* Triplet (coordinate) form and compressed sparse row.

</details>

<details>
<summary><b>22 · Dynamic Array Memory</b> &nbsp;·&nbsp; <code>Dynamic_Array_Memory.c</code></summary>

<br>

**What it does:** asks for the size at run time, allocates an `int` array with `malloc`, reads and prints it, then releases it with `free` and sets the pointer to `NULL`.

**How it works:** the size is validated, the result of `malloc` is checked for `NULL`, and freeing then nulling the pointer avoids a dangling pointer.

**Output**

```text
Enter the number of elements: 5
Enter 5 elements:
10
20
30
40
50

Elements of the dynamically allocated array are:
10 20 30 40 50

Memory has been successfully released.
```

---

**Extended description**

Normal arrays need a size known when you write the program. With `malloc` the size can come from the user at run time, and the memory lives on the **heap** until you release it. The pattern to remember is: *ask, allocate, check, use, free, null*.

**Step by step**
1. Read `n` and reject anything that is not a positive integer.
2. `arr = malloc(n * sizeof(int))`.
3. If `arr == NULL` the system is out of memory, so print a message and stop.
4. Read the `n` values with `arr[i]` (a pointer can be indexed like an array).
5. Print them, then `free(arr)` and set `arr = NULL`.

**Why set the pointer to `NULL`?** After `free`, the pointer still holds the old address (a *dangling pointer*). Using it would be undefined behaviour; setting it to `NULL` makes an accidental use fail loudly instead.

**Common mistakes this avoids:** forgetting to free (memory leak), freeing twice (double free), using memory after free, and not checking `malloc`'s return value.

**Viva questions**
- *Difference between `malloc` and `calloc`?* `calloc` zero-initialises and takes a count and a size.
- *How do you resize the array?* With `realloc`.

</details>

<details>
<summary><b>23 · Recursion Examples</b> &nbsp;·&nbsp; <code>Recursion_Examples.c</code></summary>

<br>

**What it does:** one menu with six classic recursive functions.

| Option | Function | Recursive idea | Example |
|:-:|----------|----------------|---------|
| 1 | Factorial | `n * f(n-1)` | `5 -> 120` |
| 2 | Fibonacci series | `f(n-1) + f(n-2)` | `8 terms -> 0 1 1 2 3 5 8 13` |
| 3 | Sum of first N | `n + sum(n-1)` | `10 -> 55` |
| 4 | Reverse a number | pass `rev*10 + n%10` | `1234 -> 4321` |
| 5 | GCD | `gcd(b, a % b)` | `12, 18 -> 6` |
| 6 | Tower of Hanoi | move `n-1`, move disk, move `n-1` | `3 disks -> 7 moves` |

**Sample run**

```text
--- RECURSION MENU ---
1. Factorial
2. Fibonacci series
3. Sum of first N numbers
4. Reverse a number
5. GCD
6. Tower of Hanoi
7. Exit
Enter your choice: 1
Enter a number (0 to 20): 5
Factorial = 120
Enter your choice: 2
Enter number of terms (1 to 40): 8
0 1 1 2 3 5 8 13
Enter your choice: 3
Enter a number (0 to 10000): 10
Sum = 55
Enter your choice: 4
Enter a positive number: 1234
Reverse = 4321
Enter your choice: 5
Enter two numbers: 12 18
GCD = 6
Enter your choice: 6
Enter number of disks (1 to 10): 3
Move disk 1 from A to C
Move disk 2 from A to B
Move disk 1 from C to B
Move disk 3 from A to C
Move disk 1 from B to A
Move disk 2 from B to C
Move disk 1 from A to C
Enter your choice: 7
Exiting program.
```

---

**Extended description**

A recursive function solves a problem by calling itself on a smaller version of the same problem. Every recursive function needs a **base case** (when to stop) and a **recursive case** (how to shrink the problem). Missing the base case causes endless calls and a stack overflow.

**The six functions**

| Function | Base case | Recursive case |
|----------|-----------|----------------|
| `factorial(n)` | `n == 0` returns 1 | `n * factorial(n-1)` |
| `fibonacci(n)` | `n <= 1` returns `n` | `fibonacci(n-1) + fibonacci(n-2)` |
| `sum(n)` | `n == 0` returns 0 | `n + sum(n-1)` |
| `reverse(n, rev)` | `n == 0` returns `rev` | `reverse(n/10, rev*10 + n%10)` |
| `gcd(a, b)` | `b == 0` returns `a` | `gcd(b, a % b)` (Euclid) |
| `tower(n, A, B, C)` | `n == 1`: move one disk | move `n-1` to the spare peg, move disk `n`, move `n-1` on top |

**Dry runs**
```text
factorial(5) = 5 * 4 * 3 * 2 * 1 * 1 = 120
reverse(1234, 0) -> reverse(123, 4) -> reverse(12, 43) -> reverse(1, 432) -> reverse(0, 4321) = 4321
gcd(12, 18) -> gcd(18, 12) -> gcd(12, 6) -> gcd(6, 0) = 6
```

**Why the input limits exist**
- Factorial is limited to 20 because `21!` no longer fits in an `unsigned long long`.
- Fibonacci is limited to 40 terms because this version is exponential (O(2ⁿ)); it recomputes the same values many times.
- Tower of Hanoi needs 2ⁿ - 1 moves, so 10 disks already print 1023 lines.
- `reverse` drops trailing zeros (`1200` becomes `21`) because they become leading zeros.

**Viva questions**
- *What is the call stack?* The memory area that stores each active function call; deep recursion can exhaust it.
- *How can Fibonacci be made faster?* Memoization or a simple loop, which brings it to O(n).

</details>

---

## Code Patterns

The same few building blocks repeat across the repository. Once you know them, every program reads the same way.

| Pattern | What it looks like | Where it is used |
|---------|--------------------|------------------|
| **Menu loop** | `do { ... } while (choice != N)` or `while (1)` with a `switch` | Programs 1, 2, 3, 6, 11, 12, 13, 16, 23 |
| **Global head pointer** | `struct node *first = NULL;` shared by all functions | Programs 1, 2, 3 |
| **Safe node creation** | `getnode()` / `createNode()` calls `malloc` and exits if it returns `NULL` | Programs 1 to 5, 13 |
| **Array + index (stack/queue)** | `top`, or `front` / `rear`, with overflow and underflow checks | Programs 6, 7, 11, 12 |
| **Input validation** | `if (scanf("%d", &n) != 1 || n < 1)` before using a value | Programs 11, 19, 21, 22, 23 |
| **Two-pointer technique** | `slow`/`fast`, or `start`/`end` | Programs 5, 16 |
| **Queue-based traversal** | an array queue drives level-by-level visiting | Programs 14 (zigzag), 15 (BFS) |
| **Recursion** | the function calls itself on a smaller input | Programs 14, 23 |

### Complexity cheat sheet

| Structure / Algorithm | Best | Average | Worst |
|-----------------------|:----:|:-------:|:-----:|
| Stack push / pop | O(1) | O(1) | O(1) |
| Circular queue enqueue / dequeue | O(1) | O(1) | O(1) |
| Singly list insert at rear | O(n) | O(n) | O(n) |
| BST insert / search | O(log n) | O(log n) | O(n) |
| BFS (adjacency matrix) | O(V²) | O(V²) | O(V²) |
| Insertion sort | O(n) | O(n²) | O(n²) |
| Brute-force string match | O(n) | O(n·m) | O(n·m) |
| KMP search | O(n + m) | O(n + m) | O(n + m) |
| Linear-probing hash lookup | O(1) | O(1) | O(n) |

---

## Learning Path

If you are new to the topic, this order builds each idea on the previous one:

1. **Foundations:** Dynamic Array Memory, Recursion Examples, Insertion Sort
2. **Linked lists:** Singly, Doubly, Circular, Concatenation, Cycle Detection
3. **Stacks:** Stack Operations, Stack Palindrome, then the expression programs (Postfix, Infix_postfix, Postfix Evaluation)
4. **Queues:** Circular Queue, Priority Queue, Queue using DLL
5. **Trees and graphs:** Binary Search Tree, Graph BFS
6. **Strings and hashing:** String Functions, String Matching, KMP, Hashing

---

## Contributing

Ideas that fit this repository: delete and search in the BST, DFS for the graph, binary search, quicksort and merge sort, stack using a linked list. Fork the repo, add a new `.c` file in the same style, include a sample output in this README and open a pull request.

---

<div align="center">

**If this repository helped you, please give it a ⭐**

Made with ❤️ and C by [Nesara M Gowda](https://github.com/NesaraGowda29)

</div>
