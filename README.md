# Network Optimization — Graph Algorithms

Advanced algorithms coursework modeling network planning between neighborhoods using C++.

## Problems explored

- Minimum spanning tree using Kruskal's algorithm.
- Route planning using a traveling salesperson problem formulation.
- Maximum flow using Ford–Fulkerson.
- Nearest central location using coordinate data.

## Repository structure

- `app/main.cpp` — reads the network inputs and invokes the algorithms.
- `src/functions.cpp` and `src/functions.h` — graph and network utilities.
- `input.txt` — example input.
- `tests/` — test source.
- `CMakeLists.txt` — C++20 build configuration, CMake 3.22+.

## Build and explore

Use a C++20 toolchain and CMake. The original build configuration can fetch dependencies, so network access may be required.

```bash
cmake -S . -B build
cmake --build build
```

The application reads the number of neighborhoods, distance and capacity matrices, and coordinates from standard input. Refer to the provided input file for the expected format.

**Concepts:** graphs, greedy algorithms, flow networks, optimization and input validation.
