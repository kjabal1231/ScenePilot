# ScenePilot

**A framework for interpreting, tracking, and visualizing state across scheduled operations and view-based systems.**

ScenePilot is a flexible framework designed to manage and visualize complex operational states resulting from scheduled actions and interactive view-based flows. It provides the necessary tools to interpret system events, track dependencies, run defined stories, and present the processed state visually.

## Features

*   **State Interpretation and Tracking:** Core capabilities for interpreting system states based on scheduled operations and view context.
*   **Scheduled Operation Management:** Framework for executing, scheduling, and running defined sequences (stories or operations).
*   **View-Based Interaction:** Mechanisms to process and represent state extracted from dynamic views.
*   **System Visualization:** Tools for visualizing tracked state and configuration data across the framework.
*   **External Data Tracking:** Includes capabilities for monitoring external processes (e.g., browser XHR tracking).
*   **Configuration Driven:** Relies on configuration files (`config.toml`) to define system parameters.

## Setup and Installation

ScenePilot is primarily implemented in Swift. Setup involves ensuring you have the necessary Swift toolchain installed to build and test the framework.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kjabal1231/ScenePilot.git
    cd ScenePilot
    ```

2.  **Build the project:**
    Use Xcode or the Swift command-line tools to compile the project targets:
    ```bash
    # For use with Swift Package Manager or direct compilation
    swift build
    ```

3.  **Configure Environment:**
    Review and adjust settings in `config.toml` to initialize the framework paths and system parameters.

4.  **Run Tests:**
    To ensure the framework functions correctly, execute the included test suites:
    ```bash
    swift test
    ```

## Core Functionality Overview

The architecture of ScenePilot revolves around several specialized internal components dedicated to fulfilling its core mission:

*   **The Interpreter and Execution Core:** Components like `ttm_interpreter.swift` and `interpreter_evaluator.swift` handle the task of translating scheduled events or view data into quantifiable state updates.
*   **Story Runner Management:** The `story_runner.swift` and related files manage the sequential execution of state changes defined by `story_scene.swift`.
*   **State Persistence:** The framework includes mechanisms to manage shared spatial and location data, utilizing features in `shared_location_data.swift`.
*   **Utility Parsers and Sinks:** Utility modules such as `screen_parser.swift`, `palette_parser.swift`, and `sound_sink.swift` facilitate the ingestion and output of visual, sensory, and positional information.
*   **Tool and System Registration:** `tool_registry.swift` facilitates the dynamic addition and reference of interactive tools within the system context.

## Directory Structure

*   **`src/`**: Contains the primary source code logic and implementations for the framework components.
*   **`tests/`**: Contains all unit and integration tests verifying the correctness of the system's interpretation and tracking logic.
*   **`config.toml`**: The main configuration file used to initialize runtime settings.