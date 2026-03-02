## Buttons & Switches Control LEDs – Hardware-Only Implementation

---

## 📌 Project Overview

This project is developed for the **Zybo Z7-10 (Zynq-7010)** using:

- Vivado 2025.2  

In this version of the project, **all logic is implemented entirely in the Programmable Logic (PL)**.

There is:
- ❌ No Processing System (PS) software
- ❌ No Vitis project
- ❌ No AXI interfaces
- ❌ No main.c

The design operates purely in FPGA hardware.

---

## 🎯 Functional Requirement

Each LED turns ON only when both the corresponding switch and button are active.

### Hardware Logic

```verilog
assign led = sw & btn;
```

### Behavior

- sw[0] + btn[0] → led[0]  
- sw[1] + btn[1] → led[1]  
- sw[2] + btn[2] → led[2]  
- sw[3] + btn[3] → led[3]  

✔ Order does not matter  
✔ LED turns ON only when both inputs are active  
✔ Entire logic handled in FPGA fabric  

---

## 🏗️ Design Architecture

### 🔹 Inputs
- `sw[3:0]` – Zybo switches  
- `btn[3:0]` – Zybo push buttons  

### 🔹 Output
- `led[3:0]` – Zybo LEDs  

The logic is implemented in a custom RTL module:

```verilog
module led_ctrl (
    input  [3:0] sw,
    input  [3:0] btn,
    output [3:0] led
);

assign led = sw & btn;

endmodule
```

---

## 🛠 Tools & Versions

| Tool | Version |
|------|---------|
| Vivado | 2025.2 |
| Target Board | Zybo Z7-10 |

---

# 🚀 How to Reproduce the Project

---

## 1️⃣ Clone the Repository

```bash
git clone <REPOSITORY_URL>
cd <REPOSITORY_FOLDER>
```

---

## 2️⃣ Open the Vivado Project

1. Launch **Vivado 2025.2**
2. Click **Open Project**
3. Select the `.xpr` file

---

## 3️⃣ Create HDL Wrapper (if using Block Design)

1. In **Sources → Block Design**
2. Right-click the block design
3. Select **Create HDL Wrapper**
4. Choose **Let Vivado manage wrapper and auto-update**

---

## 4️⃣ Generate Bitstream

Click **Generate Bitstream**.

Vivado will:
- Run Synthesis  
- Run Implementation  
- Generate Bitstream  

---

## 5️⃣ Program the Board

1. Open **Hardware Manager**
2. Click **Open Target → Auto Connect**
3. Program the device with the generated bitstream

---

## ✅ Testing

After programming:

- Turn ON sw[0] and press btn[0] → led[0] turns ON  
- Turn ON sw[1] and press btn[1] → led[1] turns ON  
- Turn ON sw[2] and press btn[2] → led[2] turns ON  
- Turn ON sw[3] and press btn[3] → led[3] turns ON  

The LEDs respond immediately because the logic is implemented entirely in hardware.

---

## 🔎 Key Characteristics

| Feature | This Project |
|----------|--------------|
| Software Required | No |
| Vitis Required | No |
| AXI Used | No |
| PS Used | No |
| Hardware Only | Yes |

---
