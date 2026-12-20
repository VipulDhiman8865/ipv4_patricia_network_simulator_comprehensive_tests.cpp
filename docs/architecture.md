# Project Architecture

## Overview

The IPv4 Patricia Network Routing Simulator is designed to simulate network routing and packet forwarding using a combination of Dijkstra's shortest-path algorithm and a Patricia Trie-based Longest Prefix Matching (LPM) mechanism.

The system consists of three main components that work together to calculate routes, generate forwarding tables, and forward packets across the network.

## System Architecture

The simulator consists of the following components:

1. **Network Graph:** Represents routers as vertices and communication links as weighted edges.
2. **Routing Engine:** Uses Dijkstra's algorithm to calculate shortest paths and generate forwarding tables.
3. **Packet Forwarding Engine:** Uses Patricia Trie-based Longest Prefix Matching at each router to determine the next hop.

### Architecture Flow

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

## Core Components

### 1. Network Graph

- Represents routers as vertices and network links as weighted edges.
- Stores link costs in an adjacency-list representation.
- Supports adding, removing, and updating network links.
- Supports router failure and recovery.

### 2. Routing Engine

- Uses Dijkstra's algorithm to calculate shortest paths from each active router.
- Determines the optimal next hop for reachable destinations.
- Recalculates routes when network topology changes.
- Generates forwarding entries for each router.

### 3. Patricia Trie and Longest Prefix Matching

- Implements a path-compressed binary Patricia Trie for IPv4 prefixes.
- Stores forwarding information at trie nodes.
- Performs Longest Prefix Matching to select the most specific matching route.
- Supports prefixes ranging from /0 to /32.

### 4. Packet Forwarding Engine

- Processes packets hop by hop across the network.
- Uses Patricia Trie-based LPM at each router to determine the next hop.
- Validates TTL and next-hop information.
- Tracks packet paths, forwarding costs, delivery, and dropped packets.

## Dynamic Network Updates

The simulator supports dynamic network topology changes, including:

- Updating link costs.
- Adding new links.
- Removing existing links.
- Simulating router failures.
- Recovering failed routers.

After a successful topology change, forwarding tables are rebuilt for active routers to reflect the updated network.

## Packet Delivery and Drop Conditions

A packet can be delivered when a valid route exists and the destination network is reachable.

A packet may be dropped due to:

- No matching route.
- Invalid source router.
- Inactive or failed router.
- TTL expiration.
- Invalid or unavailable next hop.

## Design Summary

The architecture separates network representation, shortest-path calculation, forwarding-table generation, and packet forwarding responsibilities.

Dijkstra's algorithm calculates efficient paths through the network, while Patricia Trie-based LPM enables prefix-based next-hop selection at each router.

This combination provides a structured simulation of IPv4 routing and dynamic network behavior.
