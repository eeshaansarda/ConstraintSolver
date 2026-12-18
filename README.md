# Binary Constraint Solver

A Java constraint solver for binary CSPs, using 2-way branching with forward checking or maintaining arc consistency (MAC).

## 🎓 About

CS4402 (Constraint Programming) Practical 2, University of St Andrews, 2022-23. Solo project. The assignment is [`src/CS4402_2022_P2.pdf`](./src/CS4402_2022_P2.pdf); the write-up is [`report/CS4402___P2.pdf`](./report/CS4402___P2.pdf) (source in `report/Report.org`).

## 🧩 What it does

* Reads a binary CSP from a `.csp` file and prints the node count, the arc-revision count and a solution.
* **Algorithms**: forward checking (`fc`) and MAC (`mac`), both with 2-way branching (assign the value, or remove it from the domain).
* **Variable ordering**: ascending (file order, `asc`) or smallest-domain-first (`sdf`). Value ordering is ascending.
* Generators for N-Queens, Langford's problem and Sudoku, and ready-made instances in `instances/` (4/6/8/10 Queens, `langfords2_3`, `langfords2_4`, `langfords3_9`, `langfords3_10`, `FinnishSudoku`, `SimonisSudoku`).

## 🧠 How it works

* Domains are kept in an array of lists and assignments in an array, since the number of variables is fixed. A list tracks the unassigned variables.
* **Forward checking**: after assigning a value, `reviseArcs` prunes the domains of future variables that share a constraint. If any domain empties, the branch fails. Domains are copied before pruning and restored on backtrack.
* **MAC**: a FIFO queue of arcs is seeded with the arcs on the current variable and revised until it is empty or a domain wipes out.

## 🏗️ Run it

Needs a JDK. From `src/`:

```bash
cd src
make                                                  # builds P2.jar
java -jar P2.jar ../instances/8Queens.csp fc sdf asc  # <file.csp> <fc|mac> <asc|sdf> asc
make clean
```

For example, `8Queens.csp` with `fc sdf asc` prints node count 170, arc count 323 and `Solution: [0, 4, 7, 5, 2, 6, 1, 3]`. Generators print a `.csp` to standard output:

```bash
java QueensGenerator 8
java LangfordsGenerator 3 9
java SudokuGenerator
```

## 📊 Results

Seconds, nodes and arc revisions from the report, with `asc` variable ordering (the report has the full tables, including `sdf`):

| Instance | Forward checking | MAC |
| --- | --- | --- |
| 8 Queens | 0.29 s, 203, 367 | 0.41 s, 235, 1933 |
| langfords3_10 | 7.20 s, 61798, 429417 | 9.17 s, 1608, 244534 |
| FinnishSudoku | 34.77 s, 319314, 7066671 | 193.68 s, 86347, 43494423 |

MAC visits far fewer nodes but does many more arc revisions, so it is often slower in wall-clock time. Smallest-domain-first helps on the larger problems: FinnishSudoku drops to 3.63 s (forward checking) and 2.17 s (MAC).
