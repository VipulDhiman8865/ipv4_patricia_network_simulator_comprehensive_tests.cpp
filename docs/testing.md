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

The program executes the built-in tests before running the routing simulation.

## 1. Patricia Trie Tests

The Patricia Trie implementation is tested against different IPv4 prefix scenarios.

### Deterministic Test Cases

The tests cover:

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

Expected result:

```text
Patricia self-tests passed: boundary cases + 20,000 randomized lookups.
```

## 2. Network and Packet Forwarding Edge Cases

The simulator includes 23 edge-case checks to validate network operations and packet forwarding behavior.

### Input and Configuration Validation

Tests cover:

- Network initialization and router count validation.
- Invalid IPv4 addresses.
- Invalid TTL values.
- Invalid connected-prefix lengths.
- Non-canonical connected network addresses.

### Network Link Operations

Tests cover:

- Zero-cost link handling.
- Duplicate link rejection.
- Negative link weight rejection.
- Self-link rejection.
- Invalid router ID handling.
- Removal of non-existent links.
- Updates to non-existent links.
- Negative updated link weight rejection.

### Packet Forwarding

Tests cover:

- Packets with no matching route.
- Invalid source router handling.
- TTL expiration.
- Unreachable destination handling.

### Router Failure and Recovery

Tests cover:

- Router failure.
- Repeated router failure rejection.
- Router recovery.
- Repeated router recovery rejection.
- Packet forwarding after router recovery.
- Invalid router ID handling during router operations.

## 3. Expected Test Summary

When all tests pass, the program reports:

```text
Patricia self-tests passed: boundary cases + 20,000 randomized lookups.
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
| Edge Cases | 23 test checks |

## Conclusion

The testing process validates Patricia Trie lookup correctness, routing behavior, packet forwarding, and network topology changes. Deterministic test cases, randomized lookup comparisons, and edge-case checks help verify the correctness and reliability of the simulator.
