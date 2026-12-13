# IPv4 Patricia Network Routing Simulator

A C++ based IPv4 network routing simulator that combines Patricia Trie-based Longest Prefix Matching (LPM), Dijkstra's shortest path algorithm, and dynamic network topology management.

## Features

- Patricia Trie implementation for IPv4 Longest Prefix Matching.
- Weighted router network using graph representation.
- Dijkstra's algorithm for shortest path calculation.
- Automatic forwarding table generation.
- Hop-by-hop packet forwarding.
- TTL validation and packet drop handling.
- Dynamic link addition, removal, and cost updates.
- Router failure and recovery simulation.
- Multiple packet simulation.
- Network performance statistics.
- Comprehensive edge-case testing.

## Technologies and Algorithms

- Language: C++
- Standard: C++14
- Data Structure: Patricia Trie
- Graph Algorithm: Dijkstra's Shortest Path
- Networking Concept: IPv4 Routing and Longest Prefix Matching

## Network Topology

The simulator uses a sample network containing four routers:

| Router | ID | Connected Network |
|---|---:|---|
| A | 0 | — |
| B | 1 | 10.0.0.0/8 |
| C | 2 | 172.16.0.0/16 |
| D | 3 | 192.168.1.0/24 |

Network links:

- A–B: Cost 2
- A–C: Cost 1
- B–D: Cost 2
- C–D: Cost 2

## How the Simulator Works

1. Configure routers, network links, and IPv4 prefixes.
2. Calculate shortest paths using Dijkstra's algorithm.
3. Generate forwarding tables for each router.
4. Perform Longest Prefix Matching using the Patricia Trie.
5. Forward packets hop by hop using the selected next hop.
6. Validate TTL and routing availability.
7. Record packet delivery and network performance statistics.

## Packet Simulation Results

The tested batch contains seven packets:

| Metric | Result |
|---|---:|
| Total packets | 7 |
| Delivered packets | 5 |
| Dropped packets | 2 |
| Delivery ratio | 71.4286% |
| Average hops (delivered) | 1.6 |
| Total forwarding cost | 13 |

## Network Performance Statistics

The simulator calculates:

- Packet delivery ratio
- Packet drop ratio
- Average hop count
- Maximum hop count
- Total forwarding cost
- Average forwarding cost for delivered packets
- Average forwarding cost for all packets

## Dynamic Network Simulation

The simulator supports:

- Increasing or decreasing link costs.
- Adding new network links.
- Removing existing links.
- Router failure and recovery.
- Recalculating routes after topology changes.

## Testing

The project includes:

- Patricia Trie boundary tests.
- 20,000 randomized Patricia lookup tests.
- 3,000 randomized route insertion tests.
- 23 comprehensive edge-case tests.

**Verified edge-case test result: 23 passed, 0 failed.**

## Compilation and Execution

Compile using a C++14-compatible compiler:

```bash
g++ -std=c++14 -O2 ipv4_patricia_network_simulator_comprehensive_tests.cpp -o simulator.exe
```

Run on Windows PowerShell:

```powershell
.\simulator.exe
```

## Limitations

The simulator focuses on routing decisions, forwarding behavior, and link costs. It does not currently model real-time packet transmission, bandwidth, or measured network latency.

## Future Scope

- Support for larger network topologies.
- Additional routing algorithms.
- Real-time network visualization.
- Bandwidth and latency simulation.
- More advanced packet traffic models.

## Conclusion

This project demonstrates how Patricia Trie-based Longest Prefix Matching can be integrated with graph-based shortest path routing to simulate IPv4 packet forwarding, dynamic network changes, and router failure recovery.
