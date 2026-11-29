# Water Management System

A C++ tool for analysing how much water a supply network can deliver. It models reservoirs, pumping stations, cities, and pipes as a capacitated graph.

## Key Features

- **Maximum-flow analysis** uses Edmonds–Karp with a super-source and super-sink to estimate deliveries across the network. [Flow implementation](src/SystemManager.cpp)
- **Demand deficits** compare simulated delivery with each city’s demand.
- **Outage simulations** remove reservoirs, pumping stations, or pipes and recompute flow to identify affected cities.

## Run locally

Use CMake 3.27 or newer and a C++17 compiler. The configure command below supplies the missing `<unordered_map>` include for GCC and Clang.

```bash
cmake -S . -B build '-DCMAKE_CXX_FLAGS=-include unordered_map'
cmake --build build
cd build
./proj1_2324
```

Run from `build/` so the application can load `../large_data/`. Choose **Basic Service Metrics** to view city deliveries and deficits or use the reliability menu to explore outages. The repository also includes the smaller [Madeira dataset](small_data/) and [network maps](large_data/LargeDataSetMap.pdf). The executable selects the large dataset in [main.cpp](src/main.cpp).
