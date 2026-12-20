# IPv4 Patricia Network Routing Simulator

A C++ network routing simulator that combines a path-compressed Patricia Trie for IPv4 Longest Prefix Matching (LPM) with Dijkstra's algorithm for shortest-path calculation.

The project simulates routing-table generation, hop-by-hop packet forwarding, dynamic network topology changes, and router failure and recovery.

## Features

- **Patricia Trie:** Implements a path-compressed binary trie for efficient IPv4 prefix matching.
- **Longest Prefix Matching:** Selects the most specific matching network prefix for a destination IP address.
- **Dijkstra's Algorithm:** Calculates minimum-cost paths between routers using a weighted graph.
- **Forwarding Tables:** Generates router-specific forwarding entries containing network prefixes, next hops, and route costs.
- **Packet Forwarding:** Simulates hop-by-hop packet forwarding using each router's forwarding table.
- **TTL Handling:** Drops packets when their Time To Live expires.
- **Dynamic Topology:** Supports adding links, removing links, and updating link costs.
- **Router Failure and Recovery:** Recalculates routes when routers become unavailable or are restored.
- **Batch Simulation:** Processes multiple packets and reports delivery and forwarding statistics.
- **Validation and Testing:** Includes deterministic tests, 20,000 randomized lookup comparisons, and 23 edge-case tests.

## Technologies Used

- C++
- Data Structures and Algorithms
- Patricia Trie
- Graphs and Priority Queue
- Dijkstra's Shortest Path Algorithm
- C++ STL

## Project Architecture

The simulator consists of four main components:

1. **Network Graph:** Represents routers as vertices and communication links as weighted edges.
2. **Routing Engine:** Uses Dijkstra's algorithm to calculate shortest paths between routers.
3. **Forwarding Table Generation:** Creates router-specific forwarding entries and stores them in Patricia Tries.
4. **Packet Forwarding Engine:** Performs Longest Prefix Matching at each router to determine the next hop.

### Architecture Diagram

```mermaid
flowchart TD
    A[Network Setup] --> B[Weighted Network Graph]
    B --> C[Dijkstra Routing Engine]
    C --> D[Forwarding Table Generation]
    D --> E[Patricia Trie at Each Router]
    E --> F[Packet Forwarding Engine]
    F --> G{Destination Reached?}
    G -->|Yes| H[Packet Delivered]
    G -->|No| I[Next Hop Selection]
    I --> J[TTL and Next Hop Validation]
    J -->|Valid| K[Forward to Next Router]
    K --> E
    J -->|Invalid or Expired| L[Packet Dropped]
```

## How It Works

1. Create a network of routers and connect them using weighted links.
2. Assign IPv4 networks to their connected routers.
3. Run Dijkstra's algorithm from each active router to calculate shortest paths.
4. Generate forwarding tables containing network prefixes, next-hop information, and route costs.
5. Insert forwarding entries into the Patricia Trie of each router.
6. When a packet arrives, perform an LPM lookup at the current router.
7. Forward the packet to the selected next hop until the destination network is reached or the packet is dropped.
8. Recalculate forwarding tables whenever the network topology changes.

## Build and Run

The project requires a C++14-compatible compiler.

### Using g++

Compile the source file:

```bash
g++ -std=c++14 -O2 -Wall -Wextra ipv4_patricia_network_simulator_comprehensive_tests.cpp -o simulator
```

Run on Linux/macOS:

```bash
./simulator
```

Run on Windows PowerShell:

```powershell
.\simulator.exe
```

The program runs its self-tests first and then demonstrates packet forwarding, batch simulation, router failure and recovery, and dynamic topology changes.

## Sample Simulation Results

For the four-router demonstration network, the initial shortest path from Router 0 to the network `192.168.1.0/24` is:

```text
Router 0 -> Router 2 -> Router 3
Total link cost: 3
Status: DELIVERED
```

### Dynamic Link Cost Update

After increasing the cost of link `0-2` from 1 to 5, the route changes:

```text
Router 0 -> Router 1 -> Router 3
Total link cost: 4
Status: DELIVERED
```

### Direct Link Addition

After adding a direct link from Router 0 to Router 3 with cost 1:

```text
Router 0 -> Router 3
Total link cost: 1
Status: DELIVERED
```

### Router Failure and Recovery

When Router 2 fails:

```text
Router 0 -> Router 1 -> Router 3
Total link cost: 4
Status: DELIVERED
```

After Router 2 recovers:

```text
Router 0 -> Router 2 -> Router 3
Total link cost: 3
Status: DELIVERED
```

## Time and Space Complexity

Let:

- V = Number of routers
- E = Number of network links
- R = Maximum number of connected network prefixes
- W = IPv4 address width (32 bits)
- H = Number of hops in packet forwarding

### Time Complexity

| Operation | Time Complexity |
|---|---|
| Dijkstra (single source) | O((V + E) log V) |
| Dijkstra from all routers | O(V(V + E) log V) |
| Patricia Trie insertion | O(W) |
| Patricia Trie LPM lookup | O(W) |
| Packet Forwarding | O(H × (W + Maximum Degree)) |

### Space Complexity

| Data Structure | Space Complexity |
|---|---|
| Network Graph | O(V + E) |
| Patricia Trie (per router) | O(R × W) upper bound |
| All Router Patricia Tries | O(V × R × W) upper bound |
| Routing Tables | O(V × R) upper bound |

**Note:** Routing-table generation also includes next-hop calculation and Patricia Trie insertion costs. The space bounds assume each router can store at most one forwarding entry per connected network prefix. Path compression may reduce the actual number of trie nodes.

## Testing

The project includes:

- Deterministic Patricia Trie tests covering default routes, nested prefixes, host routes, duplicate prefixes, and invalid inputs.
- 3,000 randomly generated prefix insertion attempts.
- 20,000 randomized lookup comparisons against a reference LPM implementation.
- 23 edge-case tests covering input validation, graph link operations, packet forwarding, TTL expiration, router failures, and recovery.

Expected test summary:

```text
Patricia self-tests passed: boundary cases + 20,000 randomized lookups.
Edge-case test summary: 23 passed, 0 failed, 23 total.
```

The program reports test results in the terminal and exits with a failure status if a test fails.

## Limitations

- The current demonstration uses a predefined network topology and packet requests in `main()`.
- The simulator is a logical routing simulation; it does not transmit real network packets.
- Routing tables are rebuilt for all active routers after successful topology changes.

## Future Improvements

- Add interactive input for routers, links, and packet destinations.
- Support loading network topologies from configuration files.
- Add more routing and performance benchmarks.
- Visualize network topology and packet paths.

## Documentation

Detailed documentation is available below:

- [Project Architecture](docs/architecture.md) – Explains the system architecture, routing engine, Patricia Trie, and packet forwarding workflow.
- [Testing Documentation](docs/testing.md) – Describes deterministic tests, randomized testing, and edge-case validation.

## Author

**Vipul Dhiman**

- GitHub: [VipulDhiman8865](https://github.com/VipulDhiman8865)
