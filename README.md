# input-sync

System state synchronization and hardware interaction management for graphical display environments including Wayland protocols and device data transfer.

## Overview

`input-sync` is a core framework designed to manage the complex synchronization between system state, hardware input devices, and graphical display protocols, particularly focusing on modern environments like Wayland. It serves as the foundation for reading raw device feedback, managing session state, registering Wayland callbacks, handling data transfer pipelines, and ensuring consistent system state across diverse hardware interactions.

The project focuses on establishing reliable interfaces between low-level hardware information and high-level display protocols, enabling precise control and synchronization necessary for advanced graphical applications and compositor management.

## Core Functionality

### State Synchronization and Management
The repository provides robust mechanisms for managing and synchronizing the system's current state:

*   **State Tracking:** Functions like `state_root_resolver` and persistent data structures (`seat_registry`, `data_transfer_state`) allow the system to accurately track and persist complex states across hardware interactions.
*   **Atomic Operations:** The core uses atomic primitives (`atom`) and specialized synchronization logic (`runtime_locking`, linked list implementations) to ensure thread-safe state management, crucial when handling real-time device data.

### Hardware and Input Interaction
`input-sync` bridges the gap between raw hardware feedback and usable system state:

*   **Hardware Scanning:** Mechanisms are in place to scan and manage raw device data ownership (`raw_linux_dmabuf_feedback_owner`, `raw_data_device_owner`), allowing direct handling of DMA buffer feedback.
*   **Pointer and Input Listener:** Provides functionality for listening to pointer events and processing raw text input via specialized managers.

### Wayland Protocol Handling
The system is heavily oriented towards graphical environment interaction:

*   **Wayland Interaction:** Modules handle the necessary aspects for Wayland session readiness, clientkit session reading, callback registration, and display extensions (`wayland_clientkit_session_readiness`, `wayland_callback_registration_state`, `wayland_interaction`).
*   **Display Information:** The system includes parsers for CSS/styling (`css_parser.zig`) and metadata handling to manage information retrieval during display operations.

### Data Transfer Pipeline
Synchronization of external data is handled via dedicated modules:

*   **Data Transfer Management:** Implements a system for managing the source and destination of data, including state tracking for data flow (`data_transfer_state`, `data_transfer_source_writer`, `data_transfer_manager_receive_tests`).

## Setup

The repository is implemented primarily using Zig and Swift components.

### Prerequisites

*   Zig Compiler (for core logic compilation)
*   Swift toolchain (for state management and utility functions)

### Building the Project

Building the synchronization system typically involves compiling the core modules and managing dependencies:

1.  **Core Compilation:** Compile the central logic residing in `src/` directories using the appropriate build configuration defined in `build.zig`.
2.  **Toolchain Configuration:** Ensure all necessary compiler toolchains (Zig, Swift) are correctly set up in your environment.
3.  **Testing:** Run unit and integration tests to validate state synchronization, hardware interaction handlers, and Wayland protocol adherence.

*Note: Specific build commands for cross-compilation or dependencies should be detailed within the `build.zig` file.*