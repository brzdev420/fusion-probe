# fusion-probe

A framework for parsing, architecture mapping, and runtime observation of system states and compiler instruction flow.

fusion-probe provides a comprehensive set of tools and modules designed to deeply analyze computational systems. It aims to bridge the gap between raw system observation and detailed compiler/instruction flow by offering a unified framework for data parsing, architectural mapping, and real-time state tracking.

## ✨ Features

*   **Architecture Mapping:** Tools for mapping complex system architectures and core functional structures.
*   **System Observation:** Mechanisms for observing and tracking runtime system states, including CPU/IRQ states and crash activity.
*   **Compiler Instruction Flow Analysis:** Capabilities to parse and analyze the flow of compiler instructions.
*   **Data Parsing:** Robust modules for handling various data fixtures (including JSON metadata) related to system states and layout.
*   **Custom Lexer and Parser:** Integrated custom lexing and parsing mechanisms to handle proprietary or complex data formats.
*   **Runtime Monitoring:** Components designed for real-time observation of system data and critical performance markers (e.g., `system/kernel_optimization_plan`).
*   **GUI Integration:** Interface layers to visualize complex system data and observations.

## 🚀 Getting Started

### Prerequisites

This project utilizes C++ compilation, suggesting the following requirements:

*   A C++ compiler (e.g., GCC, Clang).

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/brzdev420/fusion-probe.git
    cd fusion-probe
    ```

2.  Compile the framework:
    (Instructions for full build process should be inserted here, based on compiler conventions and build scripts. Example conceptual steps.)
    ```bash
    # Hypothetical compilation command
    make all
    ```

## 🏗️ Architecture

The framework is structured into core components responsible for data flow, system access, and presentation:

*   **Core (`src/core/`):** Contains fundamental data types, decision mechanisms, and workspace observation structures.
*   **Parser/Lexer (`src/parser/`, `src/lexer.cpp`):** Modules dedicated to transforming raw data (from JSON or files) into structured information.
*   **System Components (`src/system/`):** Interfaces responsible for observing and modeling hardware and OS states (e.g., CPU IRQ state, VCPU observation).
*   **Data Processing (`src/data/`):** Modules for handling specific observation data and modifiers.
*   **GUI (`src/gui/`):** Components handling the visualization of the generated architecture maps and observations.

## Usage

Due to the specialized nature of the framework, usage involves integrating various modules:

1.  **Load Metadata and Fixtures:** Utilize `dataset_metadata.json` and `data_fixture.json` to initialize the framework with known system characteristics.
2.  **Perform Parsing:** Use modules within `src/parser/` to process input files and establish structured relationships between observed data points.
3.  **Monitor System State:** Engage functions within the system components to continuously observe running system metrics.
4.  **Analyze Flow:** Employ the core components to track the architecture and interpret data correlation for instruction flow analysis.