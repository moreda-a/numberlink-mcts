# Monte Carlo tree search for grid puzzles

[Numberlink solver](MCTS/src/spf/) · [Task assignment](MCTS/src/dcmagamcts/) · [Example grids](MCTS/testcase/) · [Pathfinding projects](https://github.com/moreda-a/multi-agent-pathfinding#related-repositories)

This repository contains an early Java implementation of two grid problems. In one, the endpoints are fixed. In the other, the agents choose goals as they move.

## Numberlink

Each label occurs twice. The objective is to join the two cells carrying each label with a path that does not overlap any other path. The default `SPF` configuration reads [an 8 × 8 grid with eight pairs](MCTS/testcase/testcase4.txt). For a smaller example, [testcase2.txt](MCTS/testcase/testcase2.txt) contains three pairs on a 5 × 5 grid.

The first two numbers in each file give the grid width and number of pairs. A zero is an empty cell. [`SPF_State.java`](MCTS/src/spf/SPF_State.java) reads this format. The [tree search](MCTS/src/main/MonteCarloTreeSearch.java) evaluates candidate moves.

Our [CoG 2019 paper](https://ieee-cog.org/2019/papers/paper_254.pdf) describes the Numberlink formulation. Our [FICC 2022 study](https://oulurepo.oulu.fi/handle/10024/34032) compares tree search, heuristics and SAT methods. This repository contains the Java search code and a small collection of examples. The papers cover additional instances and solvers.

## Task assignment

[`DCMAGAMCTS`](MCTS/src/dcmagamcts/) explores decentralized planning. For the full set of 22 instances from our ICCAR 2020 paper, use [the cooperative task assignment benchmark](https://github.com/moreda-a/cooperative-task-assignment#instance-index).

## Running the original project

The original file paths use Windows separators. In PowerShell, start from the repository root with a JDK on your path.

```powershell
Set-Location MCTS
New-Item -ItemType Directory -Force out | Out-Null
$sources = (Get-ChildItem -Path src -Recurse -Filter *.java).FullName
javac -encoding UTF-8 -d out $sources
java -cp out main.Main
```

[`Main.java`](MCTS/src/main/Main.java) reads [the configuration](MCTS/input/configuration.txt) and runs six scoring models. To use a different Numberlink instance, change the filename immediately after `SPF` in the first configuration block.
