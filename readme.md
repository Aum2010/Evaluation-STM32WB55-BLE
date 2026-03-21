# STM32WB55 BLE LED Control — ST BLE Toolbox Demo

> BLE peripheral demo for the STM32WB55 that exposes a **P2P Server** profile, letting you toggle an LED from the [ST BLE Toolbox](https://www.st.com/en/embedded-software/stbletoolbox.html) app.

---

## Overview

This project demonstrates how to use the **STM32WB55** as a BLE peripheral advertising a **P2P Server** (service UUID `0xFE40`). Once connected to a smartphone running **ST BLE Toolbox**, you can:

- Toggle the onboard LED on/off via the app toggle switch
- Read back the current LED state
- Receive alarm/notification events from the device

The screenshots below show the app **before** (LED off) and **after** (LED on) toggling:

| LED Off | LED On |
|---------|--------|
| ![LED off](img/led_off.jpg) | ![LED on](img/led_on.jpg) |

---

## Hardware

| Item | Detail |
|------|--------|
| MCU | STM32WB55 (Cortex-M4 + Cortex-M0+ radio core) |
| Board | WeAct STM32WB55 Core Board (or P-NUCLEO-WB55) |
| BLE Stack | STM32WB FUS + BLE full-stack wireless firmware |
| Toolchain | STM32CubeIDE / STM32CubeMX |

---

## BLE Profile

```
Primary Service — P2P Server  (UUID: 0xFE40)
│
├── Write Characteristic  (Write)   — payload[0]=0x01 selects LED command
│                                     payload[1]=0x01 → LED ON
│                                     payload[1]=0x00 → LED OFF
└── Notify Characteristic (Notify)  — sent on GPIOE Pin 4 button press
```

The device advertises as **`P2P_Server`** at 100 ms interval. RSSI shown in the demo is **−54 dBm** at short range.

---

## Project Structure

```
├── Core/
│   ├── Inc/
│   └── Src/
│       └── main.c
├── STM32_WPAN/
│   └── App/
│       ├── p2p_server_app.c   ← BLE application logic
│       └── p2p_server_app.h
├── Middlewares/
│   └── ST/STM32_WPAN/        ← BLE stack middleware
└── README.md
```

---

## Getting Started

<!-- ### Prerequisites

- **STM32CubeIDE** ≥ 1.13 or any ARM GCC toolchain
- **STM32CubeProgrammer** — to flash the wireless co-processor firmware (FUS + BLE stack)
- **ST BLE Toolbox** app — [Android](https://play.google.com/store/apps/details?id=com.st.dit.stbletoolbox) / [iOS](https://apps.apple.com/app/st-ble-toolbox/id1531295550) -->

<!-- ### Flash the Wireless Firmware First

> ⚠️ The BLE stack must be programmed into the M0+ core before flashing the application.

1. Open **STM32CubeProgrammer** → Wireless Upgrade
2. Flash `stm32wb5x_BLE_Stack_full_fw.bin` at the correct address (see [ST AN5185](https://www.st.com/resource/en/application_note/an5185-getting-started-with-stm32wb-series-stm32cubemx.pdf))

### Build & Flash Application

```bash
# Clone the repo
git clone https://github.com/<your-username>/<your-repo>.git

# Open in STM32CubeIDE → Build → Flash
# Or using OpenOCD:
openocd -f interface/stlink.cfg -f target/stm32wbx.cfg \
  -c "program build/your_project.elf verify reset exit"
``` -->

### Connect via ST BLE Toolbox

1. Open **ST BLE Toolbox** on your phone
2. Scan → tap **`P2P_Server`** (MAC: `00:80:E1:26:FC:A5`)
3. Select **P2P Server** service tile
4. Use the **LED toggle** to turn the LED on/off

---

## How It Works

### LED Control (Write)
The phone sends a 2-byte payload to the Write characteristic:

```
payload[0] = 0x01  →  LED command selector
payload[1] = 0x01  →  HAL_GPIO_WritePin(GPIOE, GPIO_PIN_4, GPIO_PIN_SET)   // LED ON
payload[1] = 0x00  →  HAL_GPIO_WritePin(GPIOE, GPIO_PIN_4, GPIO_PIN_RESET) // LED OFF
```

### Button Notification (Notify)
The same **GPIOE Pin 4** is also configured as an EXTI input. When pressed, the ISR schedules a sequencer task which calls `P2PS_STM_App_Update_Char()` to send a BLE notification back to the phone.

```
GPIOE Pin 4 (EXTI) → HAL_GPIO_EXTI_Callback()
        │  UTIL_SEQ_SetTask(CFG_TASK_SW1_BUTTON_PUSHED_ID)
        ▼
  STM32 Sequencer
        │  runs P2PS_Send_Notification()
        ▼
  P2PS_STM_App_Update_Char(P2P_NOTIFY_CHAR_UUID, 0x00)
        │  BLE Notify
        ▼
  Phone (ST BLE Toolbox) — alarm bell icon updates
```

The application uses:
- **STM32 Sequencer** (`stm32_seq`) for cooperative task scheduling — [wiki](https://wiki.st.com/stm32mcu/wiki/Utility:Sequencer)
- **STM32_WPAN middleware** for BLE GATT/GAP — [wiki](https://wiki.st.com/stm32mcu/wiki/Connectivity:STM32WB_BLE_STM32CubeMX)
- **IPCC** for M4 ↔ M0+ inter-processor communication

---

## Key Files

| File | Purpose |
|------|---------|
| `p2p_server_app.c` | `P2PS_STM_App_Notification()` — handles Write EVT, drives LED GPIO; `HAL_GPIO_EXTI_Callback()` — schedules notify task on button press |
| `app_ble.c` | BLE stack init, advertisement config |
| `main.c` | Sequencer init, peripheral init |

---

## References

- [STM32WB BLE with STM32CubeMX — ST Wiki](https://wiki.st.com/stm32mcu/wiki/Connectivity:STM32WB_BLE_STM32CubeMX)
- [STM32 Sequencer utility — ST Wiki](https://wiki.st.com/stm32mcu/wiki/Utility:Sequencer)
- [VisualGDB STM32WB BLE peripheral tutorial](https://visualgdb.com/tutorials/arm/stm32/stm32wb/peripheral/)
- [STM32CubeWB P-NUCLEO-WB55 USB Dongle examples](https://github.com/STMicroelectronics/STM32CubeWB/tree/master/Projects/P-NUCLEO-WB55.USBDongle)
- [WeAct STM32WB55 Core Board](https://github.com/WeActStudio/WeActStudio.STM32WB55CoreBoard)

---
