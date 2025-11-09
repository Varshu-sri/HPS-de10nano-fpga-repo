# PWM Control Using Embedded C on DE10-Nano (Intel FPGA + HPS)

This project demonstrates a simple **Pulse Width Modulation (PWM)** signal generation using the **DE10-Nano development board**, which integrates both an **FPGA fabric** and a **Hard Processor System (HPS)** running Linux.

The PWM signal is generated and controlled by user input through the HPS terminal, illustrating HPS–FPGA interaction for embedded control applications.

---

## 🧩 Overview

The program runs on the **HPS (ARM Cortex-A9)** side under the embedded Linux environment.  
It performs the following tasks:

- Waits for a **user input** (0 or 1) through the terminal.  
- If the input is **1**, a PWM signal with:
  - **3 ms HIGH** and **7 ms LOW** is generated (≈30% duty cycle).  
- If the input is **0**, the PWM signal output is **stopped**.

The design is useful as a reference for basic signal generation and control using memory-mapped I/O between the HPS and FPGA.

---

## ⚙️ Hardware & Software Requirements

- **Development Board:** Terasic DE10-Nano (Intel Cyclone V SoC)
- **Processor:** ARM Cortex-A9 (HPS)
- **Operating System:** Embedded Linux (preloaded SD card image from Terasic)
- **Language:** Embedded C
- **Tools Used:**
  - Intel Quartus Prime
  - SoC EDS (Embedded Design Suite) or terminal access to HPS
  - SSH or UART terminal for user interaction

---

## 🧠 Functional Description

1. The user runs the compiled C program on the **HPS Linux terminal**.  
2. The program waits for keyboard input:
   - Enter `1` → Start PWM generation (3 ms HIGH, 7 ms LOW).  
   - Enter `0` → Stop PWM output.
3. The output pin for PWM can be assigned via FPGA pin mapping in **Quartus Pin Planner**.

The timing control is achieved using software-based delay functions for demonstration purposes.  
In advanced applications, this can be extended to hardware-timed PWM using FPGA logic.

---

## 🖥️ How to Run

1. Boot the DE10-Nano board with the provided **Linux SD card**.
2. Transfer the executable (or C source file) to the board using SCP or USB.
3. Compile on-board (if needed):
   ```bash
   gcc pwm_control.c -o pwm_control

