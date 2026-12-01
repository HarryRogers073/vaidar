# VAIDAR
### **V**erification & **A**rtificial **I**ntelligence for **D**igital **A**rchitecture **R**untime

[![CI](https://github.com/HarryRogers073/vaidar/actions/workflows/ci.yml/badge.svg)](https://github.com/HarryRogers073/vaidar/actions)
[![Dissertation Grade](https://img.shields.io/badge/Dissertation%20Grade-First%20Class%2091%25%20(A%2B)-success?style=for-the-badge&logo=academic-tree)](https://www.harry-rogers.com)
[![Award](https://img.shields.io/badge/Award-IET%20Prize%20Winner%202026-blue?style=for-the-badge&logo=shield)](https://www.harry-rogers.com)
[![Target Silicon](https://img.shields.io/badge/Target%20Silicon-AMD%20Xilinx%20Artix--7%20(Nexys%20A7)-orange?style=for-the-badge&logo=xilinx)](https://digilent.com/reference/programmable-logic/nexys-a7/start)
[![Language](https://img.shields.io/badge/Language-Python%203%20%7C%20Verilog%20HDL-teal?style=for-the-badge&logo=python)](https://github.com/HarryRogers073/vaidar)

> **VAIDAR** (**V**erification & **A**rtificial **I**ntelligence for **D**igital **A**rchitecture **R**untime) is an automated Hardware-in-the-Loop (HIL) FPGA verification framework developed as my Final Year BEng Individual Project at the **University of Brighton**. It connects a multi-threaded Python test engine and CustomTkinter desktop GUI directly to physical AMD Xilinx Artix-7 FPGA silicon over a deterministic 5-byte TX / 3-byte RX binary UART protocol, validating hardware responses against a Python golden model at **968.9 tests/sec** (100,000 vectors in 103.21 s) with optional LLM integration (Google Gemini, Anthropic Claude, OpenAI) for edge-case CSV test generation and failure diagnosis.

| Letter | Component | Engineering Role in the System |
| :---: | :--- | :--- |
| **V** | **Verification** | Automated HIL assertion testbench & cycle-accurate software golden model |
| **AI** | **Artificial Intelligence** | LLM edge-case stimulus synthesis & automated failure triage |
| **D** | **Digital** | Register-transfer level (RTL) Verilog logic & control FSM design |
| **A** | **Architecture** | 16-bit ALU core synthesised onto AMD Xilinx Artix-7 silicon |
| **R** | **Runtime** | Multi-threaded streaming execution engine (968.9 tests/sec verified; configurable up to 921,600 baud) |

---

### Academic Integrity & Attribution Disclosure
- **Author:** Developed and authored by **Harry Rogers** as an individual BEng dissertation project under academic supervision at the University of Brighton.
- **Award & Publication:** Recognised with **The IET Prize 2026** by the Institution of Engineering and Technology (Final Project Grade: First Class 91% / A+), and featured in an upcoming peer-reviewed journal article in **FPGA Horizons Journal** (January 2027 issue, co-authored with Dr. Bahawodin Baha).
- **Custom Hardware & Firmware:** All custom Verilog RTL modules (16-bit ALU, control FSM, seven-segment display controller) and all Python software (GUI, execution engine, golden model, device profiles) were written by Harry Rogers.
- **Adapted Hardware:** The UART receiver core (`hardware/src/sources_1/new/uart_receiver.v`) was adapted from Russell Merrick's open-source Nandland UART module with custom oversampling and framing for this platform.
- **Third-Party Libraries:** Standard open-source libraries used include `pyserial` (serial communication), `customtkinter` (desktop GUI), `watchdog` (test queue file monitor), and official API SDKs from Google, Anthropic, and OpenAI.

---

## Key Performance & Features

- **First Class 91% (A+)** in Capstone Individual Dissertation Project.
- **Recipient of the IET Prize 2026** awarded by the Institution of Engineering and Technology.
- **968.9 Tests/Second Verified Throughput:** Verified across 100,000 vectors in 103.21 s (100% pass rate, ~44,040x faster than the 0.022 tests/sec manual switch-and-LED baseline at 230,400 baud), with configurable serial baud rates up to 921,600 baud.
- **Deterministic Golden Model:** Python reference model computes expected 16-bit results (`0xFFFF` wraparound) and hardware `NZCV` flags for automated pass/fail verification.
- **AI-Assisted Generation & Diagnosis:** Optional LLM providers (Google Gemini, Anthropic Claude, OpenAI) generate schema-constrained boundary CSV test vectors and single-sentence root-cause failure diagnoses.
- **Modular Drivers & Device Profiles:** Switch cleanly in Settings between physical `UART (Serial)` and offline `Mock (Simulation)` mode (no hardware required to evaluate), with pluggable profiles (`16-bit ALU`, `8-bit ALU`, `3-to-5 Encoder`).
- **Pre-Built Bitstreams Included:** Program the physical FPGA board immediately without needing a 50GB Xilinx Vivado installation.

---

## 📸 Visual Tour & System Dashboard

### High-Throughput Verification GUI
The desktop dashboard provides real-time logic analyser waveforms, cycle-accurate pass/fail assertion monitors, and an integrated AI assistant:

![VAIDAR CustomTkinter GUI Verification Dashboard](docs/images/gui-testing-suite.png)
*Figure 1: High-throughput CustomTkinter GUI dashboard displaying real-time logic analyser signal traces (rendered via native Tkinter Canvas), transaction status, and telemetry.*

<br/>

### Physical Hardware-in-the-Loop Testbed
The host execution engine connects to physical FPGA silicon over high-speed serial links:

![Physical FPGA Hardware-in-the-Loop Testbed](docs/images/testbed-hardware.png)
*Figure 2: Physical bench testbed configurations connecting ThinkPad workstations to Digilent Nexys A7-100T boards via onboard FTDI USB-UART (left) and an external Silicon Labs CP2102 USB-to-UART adapter wired to digital RX/TX pins (right).*

---

## System Architecture

The verification framework operates as a closed-loop transaction pipeline between the host workstation and the physical FPGA testbed:

```mermaid
flowchart TD
    subgraph Host ["Host Workstation (Python Runtime)"]
        UI["CustomTkinter GUI\n(Live Waveforms, Controls, Logs)"]
        AI["AI Test Generator\n(Gemini / Claude / OpenAI API)"]
        ENG["TestEngine\n(Batch Execution & Comparison)"]
        PROF["DeviceProfile\n(Packet Serialisation & Schemas)"]
        DRV["CommDriver\n(Buffered Serial Transport)"]
    end

    subgraph Link ["Physical Interconnect"]
        UART["CP2102 / FTDI USB-UART Bridge\n(230,400 - 921,600 Baud)"]
    end

    subgraph Target ["Physical FPGA (Digilent Nexys A7-100T)"]
        RX["UART Receiver Module\n(Oversampling & Deserialiser)"]
        FSM["Control Finite State Machine\n(IDLE -> LATCH -> EXECUTE -> TX)"]
        ALU["16-Bit 18-Instruction ALU (DUT)\n(Arithmetic, Logic, Shift, SQRT, POW, STO/RCL)"]
        DISP["Multiplexed 7-Segment Controller\n(Live Bus & Register Monitor)"]
        TX["UART Transmitter Module"]
    end

    AI -->|Generated CSV Vectors| ENG
    UI -->|Start / Stop / Config| ENG
    ENG -->|Test Row Dictionary| PROF
    PROF -->|Packed Binary Stream| DRV
    DRV <-->|Raw Byte Packets| UART
    UART <-->|Serial Rx / Tx| RX
    RX --> FSM --> ALU --> TX --> UART
    FSM --> DISP
    DRV -->|Unpacked Results| PROF
    PROF -->|Structured Test Results| ENG
    ENG -->|Telemetry & Metrics| UI
```

---

## 🔌 Complete Hardware Setup & Physical Testbed Guide

Anyone with a Digilent Nexys A7 development board can replicate this setup in under 5 minutes.

### 1. Hardware Requirements
| Item | Specification | Notes |
| :--- | :--- | :--- |
| **FPGA Board** | **Digilent Nexys A7-100T** (or Nexys 4 DDR) | AMD Xilinx Artix-7 `XC7A100T-1CSG324C` |
| **Interface Cable** | Micro-USB to USB-A (or USB-C) | High-speed data cable (not power-only) |
| **Host PC** | Windows 10/11, Linux, or macOS | Python 3.10+ installed |
| **Optional Boot Drive** | FAT32 USB Thumb Drive | Required only for standalone USB boot |

---

### 2. Physical Jumper & Switch Settings

Before connecting the board, verify the following jumpers on the Nexys A7:

1. **Power Select Jumper (`JP3`)**: Set to **`USB`** (pins 1-2) to power the board from your PC's USB port. (If using an external 5V power supply, set to `WALL`).
2. **Programming Mode Jumper (`JP2` - labelled "MODE")**:
   - **For USB Flash Drive Boot (No Vivado Needed)**: Set to **`USB/SD`** (pins 2-3).
   - **For Vivado / JTAG Programming**: Set to **`JTAG`** (pins 1-2).
3. **Power Switch (`SW15`)**: Ensure the switch is initially in the **OFF** position.

---

### 3. Physical Connections
1. Connect the Micro-USB cable from your PC to the Nexys A7's **`PROG / UART` port (`J4`)** located directly adjacent to the power switch. *(Note: Do NOT connect to `USB HOST J8` for host communications; J4 handles both JTAG programming and UART serial).*
2. Flip power switch **`SW15`** to **ON**. The red power LED will illuminate.

---

### 4. Crucial Performance Tweak (Windows FTDI Latency Timer)

> [!IMPORTANT]
> **This step is critical to achieve ~1,000 tests/second.**
> By default, the Windows FTDI USB-Serial driver buffers small byte packets for **16 milliseconds** before flushing them to the operating system. Because VAIDAR operates on an interactive request-response transaction model, this 16 ms delay throttles test throughput down to ~60 tests/sec. Lowering the latency timer to **1 ms** unlocks the full 921,600 baud serial bandwidth.

**How to configure:**
1. Open **Windows Device Manager** (`Win + X` -> **Device Manager**).
2. Expand the **Ports (COM & LPT)** branch.
3. Locate **USB Serial Port (COMx)** corresponding to your Nexys A7.
4. Right-click the port and select **Properties**.
5. Go to the **Port Settings** tab and click **Advanced...**
6. Change the **Latency Timer (msec)** setting from `16` to **`1`**.
7. Click **OK**, then click **OK** again to apply.

```text
Device Manager -> Ports (COM & LPT) -> USB Serial Port (COMx)
  └── Properties -> Port Settings -> Advanced... -> Latency Timer (msec) = 1
```

---

### 5. Programming the Physical FPGA

Choose one of three methods:

#### Method A: Standalone USB Flash Drive Boot (Zero Vivado Installation Required)
1. Format a USB thumb drive to **FAT32**.
2. Copy the pre-built bitstream [`hardware/bitstreams/top_16bit_alu.bit`](hardware/bitstreams/top_16bit_alu.bit) to the **root** of the USB drive.
3. Insert the USB drive into the Nexys A7's **`USB HOST` port (`J8`)** (next to the RJ-45 Ethernet jack).
4. Set the **`JP2` (MODE)** jumper to **`USB/SD`**.
5. Switch **`SW15`** to **ON**.
6. The yellow **BUSY** LED will flash while configuring, followed by the bright green **DONE** LED turning solid. The FPGA is now fully programmed and listening!

#### Method B: Vivado Hardware Manager / Digilent Adept
1. Set the **`JP2` (MODE)** jumper to **`JTAG`**.
2. Open **Vivado Hardware Manager** (or Digilent Adept).
3. Click **Open Target** -> **Auto Connect**.
4. Select the `xc7a100t` target device and click **Program Device**.
5. Browse to [`hardware/bitstreams/top_16bit_alu.bit`](hardware/bitstreams/top_16bit_alu.bit) and flash.

#### Method C: Recompile from Source
1. Open [`hardware/ALU.xpr`](hardware/ALU.xpr) in AMD Xilinx Vivado (tested up to v2025.1.1).
2. Click **Generate Bitstream** in the Flow Navigator to run synthesis, place & route, and bitstream generation.

---

### 6. On-Board Peripheral Map & Live Visual Auditing

While tests are executing, you can visually audit the physical hardware logic directly on the Nexys A7:

```text
  ┌─────────────────────────────────────────────────────────────┐
  │                 NEXYS A7-100T HARDWARE BUS                  │
  ├──────────────────────────────┬──────────────────────────────┤
  │ Seven-Segment Display        │ Status LEDs (NZCV Flags)     │
  │ [ DIGITS 7..4 ] [ DIGITS 3..0 ] │ [LD3] [LD2] [LD1] [LD0] [LD15]│
  │   Operand A /      16-bit    │   V     C     Z     N    Ready │
  │ Active Opcode      Result    │ Over  Carry Zero  Neg   Heart  │
  └──────────────────────────────┴──────────────────────────────┘
```

- **Eight-Digit Multiplexed Seven-Segment Display**:
  - **Digits 7..4 (Left):** Displays Operand A or the active ALU opcode mnemonic.
  - **Digits 3..0 (Right):** Displays the raw 16-bit ALU calculation result in hexadecimal.
- **Status LEDs (Condition Code Register)**:
  - **`LD0` (Negative Flag, N):** Illuminates when MSB (`Result[15]`) is `1` (negative signed value).
  - **`LD1` (Zero Flag, Z):** Illuminates when the computation result equals `0x0000`.
  - **`LD2` (Carry Flag, C):** Illuminates when an arithmetic carry out or borrow occurs.
  - **`LD3` (Overflow Flag, V):** Illuminates on signed two's-complement overflow or divide-by-zero.
  - **`LD15` (Ready Indicator):** Indicates active FPGA state.

---

## 💻 Software Installation & Step-by-Step Execution

### 1. Prerequisites
- **Python 3.10+** (tested on 3.10, 3.11, 3.12).
- Git.

### 2. Clone and Setup Environment
```bash
# Clone the repository
git clone https://github.com/HarryRogers073/vaidar.git
cd vaidar

# Create and activate a clean virtual environment
python -m venv venv

# Windows (Command Prompt / PowerShell):
venv\Scripts\activate

# Linux / macOS:
source venv/bin/activate

# Install required dependencies
pip install -r requirements.txt
```

---

### 3. Launching the GUI Dashboard

Run the main application:
```bash
python app.py
```
*(On Windows, you can simply double-click `run.bat`)*

---

### 4. Running Your First Test (Step-by-Step)

#### Workflow A: Physical Hardware Execution (10s Visual Audit)
1. In the **Connection** panel on the **Dashboard** tab:
   - **Port:** Enter your active FPGA serial port (e.g. `COM10` or `/dev/ttyUSB0`).
   - **Baud Rate:** Select `921600` (matching the default pre-built bitstream in `hardware/bitstreams/top_16bit_alu.bit`).
2. Click **Connect**. The status dot turns green (**Connected**) and starts the `watchdog` queue monitor.
3. Click **Upload CSV Batch** under **System Operations**.
4. Navigate to [`sample_tests/02_Visual_Demonstration_Tests/`](sample_tests/02_Visual_Demonstration_Tests/) and select `visual_demo_01_arithmetic_10s_delay.csv`.
5. **Watch the physical Nexys A7 board!** The `watchdog` observer automatically picks up the queued CSV and runs each vector with the configured 10-second visual delay (`config.json`), letting you audit the 7-segment display and `NZCV` LEDs against the **Execution Log** tab.

#### Workflow B: High-Throughput Silicon Benchmark (~968.9 tests/sec)
1. Click **Settings** under **System Operations**, set **Visual Delay (seconds)** to `0.0`, and save.
2. Reconnect on the **Connection** panel.
3. Click **Upload CSV Batch** and choose [`sample_tests/03_Scale_Throughput_Benchmarks/benchmark_010000_tests.csv`](sample_tests/03_Scale_Throughput_Benchmarks/) (or `benchmark_100000_tests.csv`).
4. The queued batch executes immediately at full speed, plotting live throughput and pass/fail results.

#### Workflow C: Evaluating Without Hardware (Mock Mode)
If you do not have physical FPGA hardware connected:
1. Click **Settings** under **System Operations**, set **Communication Driver** to **`Mock (Simulation)`**, and save.
2. Click **Connect** on the **Connection** panel.
3. Click **Upload CSV Batch** and select any CSV file from `sample_tests/`. The engine executes the batch against the internal Python golden model.

---

### 5. Generating Custom Test Vectors

You can generate algorithmic test suites of any size using the built-in generator:

```bash
# Generate 1,000 random vectors:
python -m core.generate_tests 1000 my_tests.csv

# Generate 100,000 vectors for stress testing:
python -m core.generate_tests 100000 stress_100k.csv
```

---

### 6. AI-Assisted Test Generation & Anomaly Triage (Optional)

VAIDAR includes optional LLM integration (Google Gemini, Anthropic Claude, OpenAI ChatGPT) for intelligent boundary test synthesis:

1. Copy the template:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and paste your API key:
   ```ini
   GEMINI_API_KEY=your_key_here
   # or ANTHROPIC_API_KEY=your_key_here
   # or OPENAI_API_KEY=your_key_here
   ```
3. On the **Dashboard** tab, use the **Generate via AI** control to enter a natural-language prompt (e.g. *"Generate 20 division and overflow edge cases"*), which writes a schema-constrained CSV straight into `test_queue/`.
4. On the **AI Diagnostics** tab, load any completed or failing test log and click **Analyse Logs** to generate a single-sentence root-cause summary.

> [!NOTE]
> **API Key Security:** The `.env` file is explicitly ignored in `.gitignore`. Never commit API keys or secret credentials to source control.

---

### 7. Running Automated CI / Regression Tests

Execute the automated test suite locally to verify the golden model, packet serialisation, and mock HIL execution:

```bash
python -m unittest discover tests
```

---

## 📁 Sample Test Suites Included

All sample tests are located under [`sample_tests/`](sample_tests/):

| Directory | Contents & Purpose |
| :--- | :--- |
| **`01_Targeted_Command_Tests/`** | 17 command-specific test suites isolating individual ALU instructions: `ADD`, `SUB`, `MUL`, `DIV`, `MOD`, `SQRT`, `POW`, `AND`, `OR`, `XOR`, `NOT`, `SHL`, `SHR`, `INC`, `DEC`, `NEG`, and `STO_RCL`. |
| **`02_Visual_Demonstration_Tests/`** | Slow-running 10-second delay suites designed specifically for human visual auditing of on-board seven-segment displays and status LEDs. |
| **`03_Scale_Throughput_Benchmarks/`** | Scaled throughput stress tests: 10, 100, 1,000, 10,000, and 100,000 continuous test vector packages. |

---

## 📂 Architecture & Directory Breakdown

The codebase is organised into decoupled architectural layers:

| Layer / Directory | Primary Role | Key Components |
| :--- | :--- | :--- |
| **`hardware/`** | **FPGA Silicon & RTL** | Synthesised Verilog sources (`top_16bit_alu.v`, `uart_receiver.v`, `seven_segment_controller.v`), XDC timing constraints, and pre-built bitstream (`top_16bit_alu.bit`). |
| **`core/`** | **Execution Engine & Golden Model** | Transaction engine (`engine.py`), software golden model & flag calculator (`generate_tests.py`), abstract interfaces (`interfaces.py`), and configuration parser (`config_manager.py`). |
| **`drivers/`** | **Hardware Abstraction Layer (HAL)** | High-speed buffered PySerial driver (`uart_driver.py`) and loopback software emulator (`mock_driver.py`). |
| **`profiles/`** | **Target Device Schemas** | Pluggable schemas converting test dicts into packed binary frames (`alu_16bit.py`, `alu_8bit.py`, `encoder_3to5.py`). |
| **`gui/`** | **Visual Telemetry & Controls** | CustomTkinter application shell (`app_shell.py`), native Canvas logic analyser (`live_graph.py`), and interactive AI prompt console (`ai_console.py`). |
| **`ai/`** | **Intelligent Verification (LLMs)** | Model API connectors for Google Gemini (`gemini_provider.py`), Anthropic Claude (`claude_provider.py`), and OpenAI (`chatgpt_provider.py`). |
| **`sample_tests/`** | **Verification Test Packages** | Curated CSV test packages for targeted opcodes, human visual audits, and 100k throughput stress benchmarks. |
| **`tests/`** | **Automated Unit Testing** | Regression test suite (`test_vaidar_core.py`) verifying golden model assertions, binary packet packing, and mock execution. |
| **`.github/`** | **Continuous Integration** | Automated multi-version GitHub Actions workflow testing on push and pull requests. |

### Complete Repository File Tree

```text
vaidar/
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions CI matrix (Python 3.10–3.12)
├── app.py                      # Main desktop application entry point
├── config.json                 # Persistent configuration settings
├── requirements.txt            # Python dependencies (lightweight, zero bloat)
├── run.bat                     # Windows one-click desktop launcher
├── .env.example                # API key template (git-ignored .env)
├── ai/                         # Multi-provider LLM integrations
│   ├── gemini_provider.py      # Google Gemini client
│   ├── claude_provider.py      # Anthropic Claude client
│   ├── chatgpt_provider.py     # OpenAI ChatGPT client
│   └── mock_provider.py        # Offline simulated AI provider
├── core/                       # Core execution engine & golden model
│   ├── engine.py               # TestEngine transaction coordinator & file watcher
│   ├── interfaces.py           # Abstract base classes (DeviceProfile, CommDriver)
│   ├── generate_tests.py       # Algorithmic test generator & NZCV flag calculator
│   └── config_manager.py       # Configuration parser & key manager
├── drivers/                    # Transport layer implementations
│   ├── uart_driver.py          # PySerial hardware UART driver (921,600 baud)
│   └── mock_driver.py          # Software loopback driver for hardware-free evaluation
├── profiles/                   # Target DUT device profiles
│   ├── alu_16bit.py            # Digilent Nexys A7 16-bit ALU profile & opcodes
│   ├── alu_8bit.py             # 8-bit coprocessor profile
│   └── encoder_3to5.py         # Priority encoder profile
├── gui/                        # CustomTkinter graphical dashboard
│   ├── app_shell.py            # Main application window, tabs & status pills
│   ├── live_graph.py           # Native Tkinter Canvas logic analyser & waveforms
│   ├── ai_console.py           # Interactive AI assistant panel
│   └── results_table.py        # Live telemetry and pass/fail table
├── hardware/                   # Vivado hardware project & Verilog RTL
│   ├── ALU.xpr                 # Vivado project file
│   ├── bitstreams/             # Pre-compiled bitstreams (no Vivado needed!)
│   │   └── top_16bit_alu.bit   # Flash-ready Artix-7 bitstream (USB boot ready)
│   └── src/                    # Verilog sources & XDC constraints
│       ├── sources_1/new/top_16bit_alu.v
│       ├── sources_1/new/uart_receiver.v
│       ├── sources_1/new/seven_segment_controller.v
│       └── constrs_1/new/nexys_a7_alu.xdc
├── sample_tests/               # Curated test vector suites
│   ├── 01_Targeted_Command_Tests/      # 17 opcode-specific test suites
│   ├── 02_Visual_Demonstration_Tests/  # 10s-delay visual auditing tests
│   └── 03_Scale_Throughput_Benchmarks/ # 10 to 100k throughput benchmarks
├── tests/                      # Automated regression test suite
│   ├── __init__.py
│   └── test_vaidar_core.py     # Unittest suite (Golden model, HAL, Framing)
└── docs/                       # Architectural diagrams & media
    ├── diagrams/               # 20+ architectural schematics and flowcharts
    └── images/                 # High-resolution GUI and testbed photography
```

---

## Academic Attribution & Author

- **Author:** Harry Rogers
- **Degree:** BEng (Hons) Electronic & Computer Engineering (First Class 80%)
- **Institution:** University of Brighton
- **Project:** Capstone BEng Individual Dissertation Project (First Class 91% / A+)
- **Distinction:** Recipient of **The IET Prize 2026**
- **Publication:** Upcoming peer-reviewed journal article in *FPGA Horizons Journal* (January 2027 issue, co-authored with Dr. Bahawodin Baha)
- **Website:** [www.harry-rogers.com](https://www.harry-rogers.com)
- **LinkedIn:** [linkedin.com/in/harryrogers073](https://www.linkedin.com/in/harryrogers073/)

---

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
