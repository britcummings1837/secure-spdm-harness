# secure-spdm-harness

A low-level library and harness designed for interfacing hardware security modules (such as TPM) and secure communication protocols (such as SPDM) for secured system communication and cryptographic operations.

This repository provides the foundational low-level primitives necessary to handle complex cryptographic workflows and secure hardware interactions. It serves as the backbone for establishing trusted communication channels and managing secrets within a secure embedded or system environment.

## Features

*   **Hardware Protocol Interface:** Provides drivers and libraries to interact with specific hardware protocols, including TPM operations and SPDM communication.
*   **Cryptographic Operations:** Implementation of low-level crypto functions crucial for securing data and communications.
*   **System Diagnostics:** Tools for monitoring system state, performance limits (NV limits), and providing runtime diagnostics.
*   **Secure Storage Management:** Interfaces for securely reading and writing data to storage.
*   **Session and Control Management:** Mechanisms for managing communication states, mode definitions, and system configuration using YAML structures.
*   **Low-Level Abstraction:** Provides foundational APIs for memory management, hashing, and handling embedded control signals.

## Components

The repository comprises numerous C source files and header files, indicative of a deeply embedded and hardware-aware library structure. Key areas covered include:

*   **Protocol Handling:** Libraries dedicated to SPDM, TPM parameter encoding, and WMBUS driver integration.
*   **Cryptographic Services:** Core implementations for various crypto functions, hashing, and secure communication.
*   **Hardware Abstraction:** Modules for managing specific CPU, GPU (NV), and physical device controls (e.g., ctrl83de debug, memory limits).
*   **Runtime and Mode Management:** Tools for operational decision-making, feature definition, and control dispatch.

## Setup and Installation

This project is written in C and requires a standard development environment capable of compiling low-level code, likely using cross-compilation for embedded targets.

### Prerequisites

*   A C compiler (e.g., GCC)
*   System development headers
*   A basic understanding of hardware interfaces and cryptography concepts.

### Compilation and Build Instructions

The build process requires compiling the source files, linking them with appropriate libraries, and compiling any related configuration files (e.g., Terraform configuration for environment setup).

If using a typical Linux or embedded build environment, compilation should follow a command similar to:

```bash
# Example compile command (implementation specific)
gcc -Wall -O2 src/*.c tests/test_program.c -o secure_spdm_harness
```

**Note:** Specific compilation commands depend heavily on the target operating environment and necessary peripheral library linkages. Consult the build files or project documentation for environment-specific instructions.

### Running Tests

Unit and integration tests are available in the `tests/` directory. These tests provide verifiable outcomes for key functionality implemented across the various modules.

```bash
# Example test run (implementation specific)
./secure_spdm_harness_tests
```