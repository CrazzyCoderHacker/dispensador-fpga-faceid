# Face ID Medication Dispenser

**Biometric access control for hospital infusion, enforced in hardware.**

A liquid-medication dispenser where every sensitive action (starting an infusion, changing the program, requesting an extra dose) requires **Face ID on an iPhone**, and where every clinical rule is enforced by an **FPGA**, not by software that can be bypassed.

> 🇪🇸 Versión en español: [README.es.md](README.es.md) · Full technical report (Spanish): [reporte/reporte.pdf](reporte/reporte.pdf)

<p align="center">
  <img src="reporte/img/fpga_infusion_a.jpg" width="24%" alt="Infusion running on the FPGA">
  <img src="reporte/img/fpga_free.jpg" width="24%" alt="Free-flow alarm">
  <img src="reporte/img/fpga_tapa.jpg" width="24%" alt="Tamper alarm">
  <img src="reporte/img/iphone_faceid_login.png" width="16%" alt="Face ID sign-in on iPhone">
</p>

![FPGA](https://img.shields.io/badge/FPGA-Intel%20MAX%2010-0071C5)
![Verilog](https://img.shields.io/badge/HDL-Verilog-555)
![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)
![WebAuthn](https://img.shields.io/badge/Auth-WebAuthn%20%2F%20Passkeys-black)
![Tests](https://img.shields.io/badge/tests-297%2F297%20passing-2ea44f)

---

## The problem

In many hospitals, an infusion line can be opened by hand or a dose requested by whoever is next to the pump: a patient, a relative, anyone with the key. Patient-controlled analgesia (PCA) limits doses with lockout times, but **those limits only work if nobody else can request the dose or change the program**. The FDA has reported persistent safety issues with infusion pumps, many tied to design flaws.

## The solution

| | |
|---|---|
| **Identity** | Each nurse and patient signs in with a **passkey (WebAuthn)** unlocked by Face ID. The server only ever sees a signature, never a biometric or a secret. |
| **Trust boundary** | Roles, ranges, assigned patient, dose limits and alarms are decided **in the FPGA**. If the laptop sends an invalid command, the hardware rejects and logs it. |
| **Zero extra hardware** | The laptop talks to the FPGA through the **same USB-Blaster cable used to program it** (JTAG In-System Sources & Probes). No Wi-Fi module, UART or extra sensors were bought. |
| **Accountability** | Every command is tied to a person ID and recorded in a hardware event log. |

## Key results

| Metric | Value |
|---|---|
| FPGA resources used | **2,595 logic elements (5%)** |
| Timing | **Fmax 72.81 MHz** on a 50 MHz clock (45% margin) |
| Automated tests | **297 / 297 passing** (268 simulation checks + 29 server tests) |
| Free-flow detection | **0.7 s** |
| No-flow (empty bag / blocked line) detection | **5.6 s** |
| Unauthorized cabinet opening | **0.1 s** |
| Hardware purchased | **None**: one DE10-Lite board, a laptop and an iPhone |

---

## Architecture

```mermaid
flowchart TB
    subgraph PHONE["iPhone · Safari"]
        direction LR
        UI["Web app<br/>nurse · patient · audit log"]
        FACE["Face ID<br/>passkey (private key)"]
    end
    subgraph LAPTOP["Laptop · Python"]
        direction LR
        CF["Cloudflare Tunnel<br/>HTTPS"]
        SRV["Flask server<br/>WebAuthn verification"]
        STP["quartus_stp<br/>Tcl bridge"]
    end
    subgraph FPGA["DE10-Lite · Intel MAX 10 · 50 MHz"]
        direction LR
        JL["jtag_link<br/>32-bit command · 224-bit status"]
        CMD["cmd_ctrl<br/>roles · 120 s session · ranges"]
        BOL["bolus_limiter<br/>lockout · max per hour"]
        INF["infusion_ctrl<br/>FSM · closed-loop drip · alarms"]
        LOG["event log"]
    end
    FACE <--> UI
    UI <-- HTTPS --> CF <--> SRV <--> STP
    STP <-- "USB-Blaster · JTAG" --> JL
    JL --> CMD --> BOL --> INF
    CMD --> LOG
    INF --> LOG --> JL
    INF --> IO["7-segment displays · LEDs<br/>switches · buttons"]
```

**Design principle:** the laptop and the phone are just the interface. They verify signatures and carry commands. **10 of the 12 dispenser functions, and every clinical decision, run in the FPGA.**

### Face ID sign-in, end to end

```mermaid
sequenceDiagram
    autonumber
    actor N as Nurse
    participant P as iPhone (Safari)
    participant S as Flask server
    participant Q as quartus_stp
    participant F as FPGA (cmd_ctrl)
    N->>P: Tap "Sign in with Face ID"
    P->>S: POST /api/auth/options
    S-->>P: random challenge
    P->>N: Face ID prompt
    N-->>P: face verified
    P->>S: challenge signed with passkey
    S->>S: verify signature, origin, challenge, UV flag
    S->>Q: write command {seq, LOGIN, id=3}
    Q->>F: 32-bit word over JTAG
    F->>F: nurse ID (1–49)? open 120 s session
    S->>Q: read status
    Q-->>S: ack_seq = seq, result = OK
    S-->>P: "Session opened by nurse #3"
```

A **bolus request** follows the same path with the patient's passkey. The FPGA first checks that it is the assigned patient, then the PCA limiter decides (lockout time and hourly maximum).

### Infusion state machine (in hardware)

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUN: START (session + valid program)
    RUN --> PAUSE: pause (iPhone or KEY1)
    PAUSE --> RUN: START (session)
    RUN --> DONE: delivered = programmed volume
    RUN --> ALARM: no flow / free flow / tamper
    IDLE --> ALARM: drops without infusion / tamper
    PAUSE --> ALARM: drops without infusion / tamper
    ALARM --> PAUSE: nurse acknowledges (session)
    PAUSE --> IDLE: new bag (session)
    DONE --> IDLE: new bag (session)
```

### Closed-loop dosing

With a 20 drops/mL set, the interval between drops for a rate *Q* (mL/h) is `T_drop = 3,600,000 / (Q · 20) ms`. A scheduler adds one expected drop every `T_drop`, and the pump runs only while delivered drops are fewer than scheduled ones:

`pump_on = (state == RUN) AND (delivered < scheduled)`

The same counters supervise the device: **pump on with no drops → no-flow alarm**; **more drops than scheduled → free-flow alarm**.

---

## How it was built

Built as an **AI-assisted engineering project**, run like a client engagement from requirements to delivery:

1. **Discovery and requirements:** threat model (who could misuse the pump and how), scope, and success criteria.
2. **Architecture:** a hard trust boundary. The FPGA decides, the laptop transports. A versioned 32-bit command protocol with sequence numbers and a 224-bit status map ([protocol spec](docs/protocolo-jtag.md)).
3. **Implementation:** 12 Verilog modules (1,294 lines) and a Python/Flask server with WebAuthn verification (platform authenticator, resident credential, user verification required).
4. **Verification:** unit and system testbenches, a server test suite with a software P-256 authenticator, then nine real-world scenarios on the physical board.
5. **Security review and documentation:** tampered signatures, missing UV, wrong patient and out-of-range values are all rejected. Full report and runbooks included.

AI tools were used throughout: architecture exploration, code generation and review, test design and documentation. Every result was validated against simulation and the real board.

## Tech stack

| Layer | Tools |
|---|---|
| Hardware | Verilog-2001 · Intel Quartus Prime Lite 25.1 · DE10-Lite (MAX 10 10M50DAF484C7G) · Icarus Verilog |
| Backend | Python 3.11 · Flask · py_webauthn |
| Identity | WebAuthn / passkeys · Face ID |
| Hardware bridge | JTAG · In-System Sources & Probes · `quartus_stp` (Tcl) |
| Networking | Cloudflare Tunnel (HTTPS) |

## Test scenarios validated on the board

| # | Scenario | Expected FPGA response |
|---|---|---|
| 1 | Authenticated nurse programs and starts | `ru`, closed loop, volume increases |
| 2 | Command without a session | Rejected |
| 3 | Out-of-range rate (0 or 2000 mL/h) | Rejected |
| 4 | Patient requests two boluses | 1st granted, 2nd denied by lockout |
| 5 | Bolus with someone else's face | Rejected |
| 6 | Line opened by hand | `AL FrEE`, pump off |
| 7 | Empty bag / blocked line | `AL noFL` after 5 s |
| 8 | Cabinet opened without / with session | `AL tAPA` / allowed |
| 9 | Nurse acknowledges; volume completes | `PA`; `dn` |

| Idle | Infusing | Bolus lockout | Free flow | No flow | Tamper |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="reporte/img/fpga_inactivo.jpg" width="120"> | <img src="reporte/img/fpga_infusion_b.jpg" width="120"> | <img src="reporte/img/fpga_bloqueo.jpg" width="120"> | <img src="reporte/img/fpga_free.jpg" width="120"> | <img src="reporte/img/fpga_nofl.jpg" width="120"> | <img src="reporte/img/fpga_tapa.jpg" width="120"> |

---

## Quick start

Requirements: Windows, Quartus Prime Lite 25.1 with MAX 10 support, Python 3.11 (`pip install -r server/requirements.txt`), Icarus Verilog + Git Bash for simulation, and `cloudflared` for iPhone access.

```bash
# Simulate the FPGA logic (no board needed)
bash sim/run_all.sh
```

```powershell
# Web app with a software-simulated FPGA (no board needed)
.\scripts\servidor.ps1 -Mock -Pin 123456      # http://localhost:5000

# With the board: program it, start the server and the HTTPS tunnel
.\scripts\programar.ps1
.\scripts\servidor.ps1 -Pin 123456
.\scripts\tunel.ps1
```

Step-by-step guide (Spanish): [docs/como-correr.md](docs/como-correr.md).

## Repository structure

```
├── rtl/        FPGA design in Verilog (12 modules)
├── sim/        Testbenches (Icarus Verilog) and run_all.sh
├── quartus/    Quartus project and compiled bitstreams
├── server/     Flask server: WebAuthn (Face ID) and JTAG bridge
├── scripts/    Build, program, server, tunnel and demo scripts
├── docs/       Architecture, JTAG protocol, board pinout, tests, demo script
├── capturas/   Web app screenshots for each scenario
└── reporte/    LaTeX report, PDF, board and iPhone photos
```

## Limitations and next steps

- Pump, drip chamber and faults are modeled inside the FPGA. Results validate the control logic, not the hydraulics. Next: a real peristaltic pump and optical drop sensor (PWM and H-bridge outputs are already wired to GPIO).
- The laptop verifies signatures. Next: end-to-end signed commands so the FPGA can verify authenticity without trusting the laptop.
- Move from a quick tunnel to a dedicated server with a fixed domain.

## Team

Developed by **Víctor Hugo De la Calleja Mojica** and **Rodrigo Daniel Carretero Santamaría** · Embedded Systems, Universidad de las Américas Puebla (UDLAP), Fall 2026.
