# Water Management System

A C++ console application that models a water supply network as a capacitated graph and explores how infrastructure failures affect water delivery. Developed for the Design of Algorithms (DA) course, 2023–2024.

## Key features

- **Maximum-flow analysis:** uses Edmonds–Karp with residual capacities, a super-source for reservoirs and a super-sink for city demand.
- **Service metrics:** reports the flow allocated to individual cities and compares it with their requested demand to identify reported deficits.
- **Network resilience:** removes reservoirs, pumping stations or selected pipe connections in a copy of the graph, recomputes maximum flow, and compares results with the baseline.

The included large dataset contains 22 city records, 24 reservoirs, 81 stations and 173 pipe records. A smaller Madeira dataset is also available.

## Build and run

Requires a C++17 compiler and CMake 3.27 or newer. The configure command supplies the missing `<unordered_map>` include for GCC/Clang.

```bash
cmake -S . -B build '-DCMAKE_CXX_FLAGS=-include unordered_map'
cmake --build build
cd build
./proj1_2324
```

Launch from the build directory so the application can find the CSVs in `../large_data/`. Start with **Basic Service Metrics** to explore city deliveries and deficits, or **Reliability and Sensitivity to Failures** to compare outage scenarios. The large dataset is selected in [main.cpp](src/main.cpp); the smaller dataset is included for reference rather than exposed through the menu.

## Implementation

- [CSV ingestion](src/FileReader.cpp) and [network construction](src/GraphLoader.cpp)
- [Maximum-flow algorithm](src/SystemManager.cpp)
- [Service and failure analysis](src/Menu.cpp)
- [Large network data and map](large_data/) · [Madeira data and map](small_data/)
- [Generated Doxygen documentation](docs/html/index.html)

The model estimates feasible water allocations under the encoded capacities; it does not model hydraulic pressure or independently optimise each city's allocation. Pipe failures are represented as graph-edge removals, and results should be interpreted as coursework simulations rather than operational recommendations. No automated tests are included; build and run instructions have not been rerun during this documentation review.
