# Conveyor Sorting System – CODESYS

## Project Overview

This project implements a modular conveyor sorting system using **CODESYS and Structured Text (IEC 61131-3)**. The system simulates product tracking, metal/non-metal sorting, conveyor motor control, and a pneumatic sorter sequence.

The project focuses on PLC programming, modular software design, state machines, fault handling, and industrial automation principles.

## Technologies Used

- **PLC Development Environment:** CODESYS
- **Programming Language:** Structured Text (ST)
- **Standard:** IEC 61131-3
- **Runtime:** CODESYS Control Win V3 (simulation)
- **Concepts:** Function Blocks, state machines, edge detection, timers, fault handling, and product tracking

## System Features

- Modular PLC software architecture using separate Function Blocks
- Conveyor motor control and process-state management
- Product tracking using sensor signals and edge detection
- Metal and non-metal product classification
- Automated sorter extension and retraction sequence
- Timeout monitoring and fault handling
- Latched fault indication and reset logic
- Process permissive checks
- Simulation-based functional testing and debugging

## Project Structure

```text
Conveyor-Sorting-System/
├── README.md
├── Project/
│   └── CODESYS project file
└── Screenshots/
    └── Project and testing screenshots
```

*Note: The actual CODESYS project filename and screenshot filenames should be retained when uploading the files.*

## Software Architecture

The application is divided into modular Program Organization Units (POUs):

| POU | Responsibility |
|---|---|
| `PLC_PRG` | Main program coordinating the function block instances |
| `FB_ConveyorControl` | Conveyor motor command and process-state control |
| `FB_ProductTracking` | Product tracking and classification |
| `FB_SorterControl` | Sorter sequence, feedback monitoring, and fault handling |

## Fault Handling and Debugging

Fault handling is included to make the sequence more reliable and easier to troubleshoot.

- Timeout detection for the sorter sequence
- Latched fault status and fault-code reporting
- Reset handling for recovery from fault conditions
- Monitoring of process feedback signals
- Debugging of product-tracking edge detection and sorter sequencing

The project was tested by monitoring PLC variables and manually changing simulated input and feedback signals.

## How to Run

1. Install CODESYS and open the project file from the `Project` folder.
2. Build the application and resolve any environment-specific configuration issues.
3. Start the CODESYS Control Win V3 runtime and log in to the simulation.
4. Run the application and monitor the PLC variables.
5. Toggle the simulated sensor inputs and sorter feedback signals to observe product tracking, sorting, and fault-handling behavior.

*Exact steps may vary depending on the CODESYS version and project configuration.*

## Testing and Limitations

The application was tested in a software simulation environment. Sensor inputs and cylinder feedback were simulated manually to
