<div align="center">

# HIL-Style Embedded Validation Bench for STM32 Sensor Firmware
## Python Automation + pyserial + pytest + Fault Injection + Reports

<img src="docs/images/hil_workflow_animated.svg" alt="HIL Workflow" width="820"/>

<br/>

![Automation](https://img.shields.io/badge/Automation-Python-purple?style=for-the-badge)
![Testing](https://img.shields.io/badge/Testing-pytest-red?style=for-the-badge)
![UART](https://img.shields.io/badge/UART-pyserial-blue?style=for-the-badge)
![Reports](https://img.shields.io/badge/Reports-HTML%2FCSV%2FJSON-brightgreen?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Hardware-STM32-orange?style=for-the-badge)

</div>

---

## Project Overview

This repository contains the **Python automation and HIL-style validation bench** for STM32 sensor firmware.

It captures live UART logs from STM32 hardware, parses structured test-case results, validates expected behavior, guides SDA/SCL fault-injection workflows, runs pytest tests, and generates HTML/CSV/JSON reports.

This project is inspired by HIL validation workflows, but it is not a full commercial automotive HIL bench like dSPACE, NI PXI/VeriStand, ETAS LABCAR, or Vector CANoe/VT System. Instead, it demonstrates a practical host-driven embedded validation workflow using affordable hardware and Python automation.

---

## System Workflow

```mermaid
flowchart LR
    A[STM32 Firmware + AHT30] -->|UART COM Port| B[Python pyserial Capture]
    B --> C[Log Parser]
    C --> D[Validation Engine]
    D --> E[HTML / CSV / JSON Reports]
    F[Guided SDA/SCL Fault Injection] --> B
    G[pytest Regression Tests] --> C
```

---

## Framework Modules

| Module | Purpose |
|---|---|
| `serial_manager.py` | Captures live UART logs using pyserial |
| `log_parser.py` | Parses TC_xx PASS/FAIL messages and sensor values |
| `validation_engine.py` | Compares expected vs actual validation results |
| `report_generator.py` | Generates HTML, CSV, and JSON reports |
| `fault_injection.py` | Guides SDA/SCL disconnect and recovery workflows |
| `main.py` | CLI entry point for offline, live, and fault modes |

---

## Installation

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

---

## Offline Log Validation

```powershell
python -m hil_framework.main --mode offline --log logs\live_uart_capture.log
```

---

## Live STM32 UART Validation

Close Tera Term first, then run:

```powershell
python -m hil_framework.main --mode live --port COM7 --duration 20
```

---

## Guided Fault Injection

### SDA Fault Workflow

```powershell
python -m hil_framework.main --mode fault --fault sda --port COM7
```

### SCL Fault Workflow

```powershell
python -m hil_framework.main --mode fault --fault scl --port COM7
```

---

## pytest Automation

```powershell
pytest
```

Expected:

```text
5 passed
```

Run live hardware test:

```powershell
$env:STM32_PORT="COM7"
pytest tests\test_live_hardware.py -v
```

---

## Generated Evidence

| File | Description |
|---|---|
| `logs/live_uart_capture.log` | Live normal operation capture |
| `logs/live_sda_disconnect_fault.log` | SDA disconnect fault capture |
| `logs/live_sda_recovery.log` | SDA recovery capture |
| `logs/live_scl_disconnect_fault.log` | SCL disconnect fault capture |
| `logs/live_scl_recovery.log` | SCL recovery capture |
| `reports/validation_report.html` | Visual validation report |
| `reports/validation_summary.csv` | CSV validation summary |
| `reports/validation_results.json` | Machine-readable validation results |

---

## Related Repository

STM32 firmware and sensor validation foundation:

**STM32-AHT30-Sensor-Validation-System**

---

## Skills Demonstrated

- Python automation
- pyserial live UART capture
- pytest regression testing
- UART log parsing
- Validation engine design
- HTML/CSV/JSON reporting
- Fault-injection workflow design
- Host-driven embedded validation
- HIL-style validation process

---

## Author

**Tharun Reddy Mopuru**
