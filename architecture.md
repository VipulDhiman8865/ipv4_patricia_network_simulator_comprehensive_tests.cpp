# Project Architecture

## 1. Overview

The IPv4 Patricia Network Routing Simulator is designed to simulate IPv4 packet routing using a weighted network graph, Dijkstra's shortest path algorithm, and a Patricia Trie-based Longest Prefix Matching (LPM) mechanism.

The simulator is implemented in C++ and consists of four main components:

1. **Network Graph:** Represents routers and weighted communication links.
2. **Routing Engine:** Calculates shortest paths using Dijkstra's algorithm.
3. **Forwarding Table Generator:** Creates router-specific forwarding entries and stores them in Patricia Tries.
4. **Packet Forwarding Engine:** Uses Patricia Trie-based LPM at each router to determine the next hop.

## 2. System Architecture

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

## 3. Core Components

### 3.1 Network Graph

The network is represented using a weighted, undirected graph.

- Each vertex represents a router.
- Each edge represents a direct communication link between two routers.
- Edge weights represent communication costs.
- An adjacency-list representation stores the network topology.

The graph supports:

- Adding communication links.
- Removing existing links.
- Updating link costs.
- Router failure and recovery.

### 3.2 Routing Engine

The routing engine uses Dijkstra's shortest path algorithm to calculate minimum-cost paths between routers.

**Working process:**

1. Select an active router as the source.
2. Initialize shortest-distance values.
3. Use a priority queue to process the router with the minimum known distance.
4. Relax adjacent edges to find shorter paths.
5. Determine the next hop for each reachable destination.
6. Pass the routing information to the forwarding table generator.

Dijkstra's algorithm is executed from each active router to generate its forwarding table.

### 3.3 Forwarding Table Generation

The forwarding table generator creates router-specific forwarding entries using the shortest-path results.

Each forwarding entry contains:

- Destination network prefix.
- Prefix length.
- Next-hop router.
- Route cost.
- Connected-network information.

The generated entries are stored in the Patricia Trie maintained by each router.

### 3.4 Patricia Trie and Longest Prefix Matching

Each router maintains a Patricia Trie-based forwarding table.

The Patricia Trie is a path-compressed binary trie that stores IPv4 network prefixes.

**Working process:**

1. Convert the destination IPv4 address into its 32-bit representation.
2. Traverse the Patricia Trie using the destination bits.
3. Identify matching stored prefixes.
4. Select the most specific matching prefix.
5. Return the corresponding forwarding entry and next hop.

This implements Longest Prefix Matching (LPM), allowing the simulator to select the most specific route available for a destination IP address.

### 3.5 Packet Forwarding Engine

The packet forwarding engine simulates hop-by-hop packet transmission.

**Working process:**

1. Validate the source router and packet TTL.
2. Check whether the current router is active.
3. Perform LPM at the current router.
4. Retrieve the selected forwarding entry.
5. Check whether the destination network is directly connected.
6. If not, validate the selected next hop and remaining TTL.
7. Forward the packet to the next router.
8. Repeat until the packet reaches its destination or is dropped.

The engine also tracks the forwarding path and total forwarding cost.

## 4. Dynamic Network Updates

The simulator supports network topology changes.

These include:

- Updating link weights.
- Removing communication links.
- Adding new communication links.
- Router failure.
- Router recovery.

After a successful topology change, the simulator rebuilds the active routers' forwarding tables so that subsequent packet forwarding uses the updated network topology.

## 5. Packet Delivery and Drop Conditions

A packet can be dropped under the following conditions:

- No matching route is available.
- The source router is invalid or inactive.
- The current router becomes unavailable.
- The packet TTL expires.
- The destination becomes unreachable.
- The selected next hop is invalid or is not a direct neighbor.

Successful packet delivery occurs when the destination network is reached.

## 6. Design Summary

| Component | Responsibility |
|---|---|
| Network Graph | Maintains routers and weighted links |
| Dijkstra Algorithm | Calculates shortest paths |
| Routing Table Generator | Creates forwarding entries |
| Patricia Trie | Performs Longest Prefix Matching |
| Packet Forwarding Engine | Simulates packet transmission |
| TTL Mechanism | Prevents indefinite forwarding |

## Conclusion

The architecture combines graph algorithms and efficient prefix matching to simulate IPv4 routing. Dijkstra's algorithm determines cost-effective routes, while Patricia Trie-based LPM selects the appropriate forwarding entry at each router. Dynamic topology updates allow the simulator to demonstrate how routing decisions change when network links or routers become unavailable or are restored.
