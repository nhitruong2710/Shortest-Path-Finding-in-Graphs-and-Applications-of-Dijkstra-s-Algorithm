# Shortest Path Finding in Graphs and Applications of Dijkstra's Algorithm

## Overview

This project investigates the Single-Source Shortest Path (SSSP) problem in graph theory and presents a comprehensive study of Dijkstra's Algorithm.

The project includes theoretical analysis, algorithm design, implementation, performance evaluation, and comparison with Breadth-First Search (BFS) on large-scale real-world graph datasets from the Stanford Network Analysis Project (SNAP).

## Objectives

- Study the shortest path problem in graphs.
- Implement Dijkstra's Algorithm using:
  - Linear Array
  - Min-Heap Priority Queue
- Implement Breadth-First Search (BFS).
- Analyze theoretical time and space complexity.
- Compare Dijkstra and BFS on unweighted graphs.
- Evaluate performance on large-scale SNAP datasets.

## Technologies Used

- Python 3.11
- Jupyter Notebook
- Graph Theory
- Data Structures and Algorithms
- Priority Queue (Min-Heap)
- SNAP Datasets

## Algorithms

### Dijkstra (Min-Heap)

- Time Complexity: O((V + E) log V)
- Space Complexity: O(V + E)

Suitable for sparse weighted graphs.

### Dijkstra (Linear Array)

- Time Complexity: O(V²)

Suitable for dense graphs and educational purposes.

### Breadth-First Search (BFS)

- Time Complexity: O(V + E)

Optimal for unweighted graphs or graphs with uniform edge weights.

## Experimental Setup

Experiments were conducted using:

- Python 3.11
- Windows 11
- Intel Core i7 Processor
- 32 GB RAM

Performance metrics:

- Execution Time (ms)
- Peak Memory Usage (KB)

## Datasets

The project evaluates algorithm performance on 10 real-world graph datasets from SNAP:

| Dataset | Vertices | Edges |
|----------|----------:|----------:|
| ca-GrQc | 5,242 | 28,980 |
| ca-HepTh | 9,877 | 51,971 |
| wiki-Vote | 7,115 | 103,689 |
| p2p-Gnutella04 | 10,876 | 39,994 |
| email-Enron | 36,692 | 367,662 |
| web-Stanford | 281,903 | 2,312,497 |
| web-Google | 875,713 | 5,105,039 |
| roadNet-PA | 1,088,092 | 3,083,796 |
| roadNet-TX | 1,379,917 | 3,843,320 |
| roadNet-CA | 1,965,206 | 5,533,214 |

## Key Findings

- BFS significantly outperforms Dijkstra on unweighted graphs.
- Dijkstra remains the preferred solution for weighted shortest path problems.
- Min-Heap implementation provides substantial performance improvements on sparse graphs.
- Experimental results align with theoretical complexity analysis.

## Repository Structure

```

├── Source Code.ipynb
├── Report.pdf
└── README.md

```

## References

- Stanford Network Analysis Project (SNAP)
- Edsger W. Dijkstra, A Note on Two Problems in Connexion with Graphs (1959)
