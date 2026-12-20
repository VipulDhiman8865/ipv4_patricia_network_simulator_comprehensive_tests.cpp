# Testing Documentation

## Overview

The IPv4 Patricia Network Routing Simulator includes built-in tests to verify the correctness, reliability, and robustness of its Patricia Trie implementation and network routing functionality.

Testing is integrated into the main C++ source file and runs automatically when the program is executed. No external testing framework is required.

## Build and Run Tests

Compile the project using:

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

## 1. Patricia Trie Tests

The Patricia Trie implementation is tested against different IPv4 prefix scenarios.

### Deterministic Test Cases

- Default route (`0.0.0.0/0`).
- IPv4 prefixes `/8`, `/16`, `/24`, and `/32`.
- Nested prefix matching.
- Longest Prefix Matching (LPM) correctness.
- Duplicate prefix insertion rejection.
- Invalid non-contiguous subnet mask rejection.
- Non-canonical network address rejection.

### Randomized Testing

- Attempted insertion of 3,000 randomly generated IPv4 prefixes.
- Performed 20,000 randomized lookup comparisons.
- Compared Patricia Trie lookup results against an exhaustive reference LPM implementation.
- Used a deterministic random seed for reproducible testing.

Expected result:

```text
Patricia self-tests passed: boundary cases + 20,000 randomized lookups.
```

## 2. Network and Packet Forwarding Edge Cases

The simulator includes 23 comprehensive edge-case checks.

### Input and Configuration Validation

- Rejecting a network with zero routers.
- Rejecting invalid IPv4 octets.
- Rejecting TTL equal to zero.
- Rejecting invalid connected-prefix lengths.
- Rejecting non-canonical connected network addresses.

### Network Link Operations

- Supporting zero-cost links.
- Rejecting duplicate links.
- Rejecting negative link weights.
- Rejecting self-links.
- Handling invalid router IDs.
- Handling removal of non-existent links.
- Handling updates to non-existent links.
- Rejecting negative updated link weights.

### Packet Forwarding

- Handling packets with no matching route.
- Detecting invalid source routers.
- Detecting TTL expiration before reaching the destination.
- Dropping packets when the destination becomes unreachable.

### Router Failure and Recovery

- Successfully failing an active router.
- Rejecting repeated router failure.
- Successfully recovering a failed router.
- Rejecting repeated router recovery.
- Verifying packet forwarding after router recovery.
- Handling invalid router IDs during failure operations.

## 3. Expected Test Summary

When all edge-case checks pass, the program reports:

```text
Edge-case test summary:
23 passed, 0 failed, 23 total.
```

## 4. Testing Coverage

| Testing Area | Coverage |
|---|---|
| Patricia Trie | Prefix insertion and LPM |
| Randomized Lookup | 20,000 comparisons |
| Random Prefix Insertion | 3,000 attempts |
| Input Validation | IPv4 and prefix validation |
| Graph Operations | Link addition, removal, and updates |
| Packet Forwarding | Route selection and TTL handling |
| Router Management | Failure and recovery |
| Edge Cases | 23 test cases |

## Conclusion

The testing process validates Patricia Trie lookup correctness, routing behavior, packet forwarding, and network topology changes. Randomized comparisons and deterministic edge-case checks help verify the reliability of the simulator.
