# STM32WB55 BLE LED Control + OTA — WeAct Board

> BLE peripheral demo for the STM32WB55 (WeAct Core Board) that exposes a **P2P Server** profile with LED control and **Over-The-Air firmware update** support, controllable from [ST BLE Toolbox](https://www.st.com/en/embedded-software/stbletoolbox.html) and [ST BLE Sensor](https://www.st.com/en/embedded-software/stblesensor.html).

---

## Overview

This project demonstrates:

- Toggle the onboard LED on/off over BLE via ST BLE Toolbox
- Button press sends a BLE notification back to the phone
- **OTA firmware update** — trigger reboot into `STM_OTA` bootloader from ST BLE Sensor, then flash a new `.bin` over BLE at address `0x007000`

| LED Off | LED On | OTA Reboot UI | STM_OTA ready |
|---------|--------|---------------|---------------|
| ![LED off](img/led_app_with_ota_led-off.jpg) | ![LED on](img/led_app_with_ota_led-on.jpg) | ![OTA enable](img/led_app_enable_ota.jpg) | ![STM OTA](img/stm_ota.png) |

---

## Hardware

| Item | Detail |
|------|--------|
| MCU | STM32WB55 (Cortex-M4 app core + Cortex-M0+ radio core) |
| Board | [WeAct STM32WB55 Core Board](https://github.com/WeActStudio/WeActStudio.STM32WB55CoreBoard) |
| LED | GPIOE Pin 4 |
| Button | GPIOE Pin 4 (EXTI, shared with LED output) |
| BLE Stack | STM32WB FUS + BLE full-stack wireless firmware |
| Toolchain | STM32CubeIDE + STM32CubeProgrammer |

---

## BLE Profile

```
Primary Service — P2P Server  (UUID: 0xFE40)  [ST BLE Toolbox]
│
├── Write Characteristic  (Write)
│     payload[0] = 0x00 or 0x01  →  device selector
│     payload[1] = 0x01          →  LED ON   (HAL_GPIO_WritePin SET)
│     payload[1] = 0x00          →  LED OFF  (HAL_GPIO_WritePin RESET)
│
├── Notify Characteristic (Notify)
│     sent on button press — toggles ButtonStatus 0x00 ↔ 0x01
│
└── OTA Reboot Characteristic  (Write, BLE_CFG_OTA_REBOOT_CHAR=1)
      phone writes magic value → SRAM1_BASE patched → NVIC_SystemReset()
      → bootloader advertises STM_OTA (UUID: 0xFE20)
```

Advertising name: **`WeAct`** — MAC `00:80:E1:27:56:A1`

---

## Flash Memory Layout (OTA-enabled)


```
0x08000000  BLE_Ota bootloader     (~24 KB)   ← flash once via SWD
0x08007000  This application       (≤ 484 KB) ← flashed by OTA thereafter
            TAG_OTA_START / END               ← linker placed, validates image
0x080C0000  M0+ BLE wireless stack            ← reserved, do not touch
```
Ref : 
https://github.com/STMicroelectronics/STM32CubeWB/blob/master/Projects/P-NUCLEO-WB55.Nucleo/Applications/BLE/BLE_p2pServer_ota/STM32CubeIDE/STM32WB55RGVX_FLASH.ld

Linker script: `weact-wb55-use-with-ota\STM32WB55CGUX_FLASH.ld`

---

## Getting Started

### Prerequisites

- **STM32CubeIDE** ≥ 1.13
- **STM32CubeProgrammer** — first-time SWD flash of bootloader + BLE stack
- **ST BLE Toolbox** — LED control — [Android](https://play.google.com/store/apps/details?id=com.st.dit.stbletoolbox) / [iOS](https://apps.apple.com/app/st-ble-toolbox/id1531295550)
- **ST BLE Sensor** — OTA firmware update — [Android](https://play.google.com/store/apps/details?id=com.st.bluems) / [iOS](https://apps.apple.com/app/st-ble-sensor/id993670214)

<!-- ### Step 1 — Flash BLE wireless stack (once)

```
STM32CubeProgrammer → Wireless Upgrade
└── stm32wb5x_BLE_Stack_full_fw.bin  (address per AN5185)
``` -->

### Step 1 — Flash OTA bootloader (once via SWD)

Ref : https://github.com/STMicroelectronics/STM32CubeWB/tree/master/Projects/P-NUCLEO-WB55.Nucleo/Applications/BLE/BLE_Ota/Binary

```
STM32CubeProgrammer → Erasing & Programming
└── File:    STM32CubeWB/.../BLE/BLE_Ota/Binary/BLE_Ota_reference.hex
    Address: 0x08000000
```

> ⚠️ After this step, **never** flash at `0x08000000` again — doing so overwrites the bootloader. All future application flashes go to `0x08007000`.

### Step 2 — Build and flash application (first time via SWD)

```bash
git clone https://github.com/Aum2010/Evaluation-STM32WB55-BLE
# Open in STM32CubeIDE → Build
# STM32CubeProgrammer → flash Debug/weact-wb55-use-with-ota.bin at 0x08007000
```

### Step 3 — LED control via ST BLE Toolbox

1. Open **ST BLE Toolbox** → Scan → tap **`WeAct`**
2. Select **P2P Server** tile
3. Use the LED toggle — LED turns on/off
4. Press onboard button — alarm notification appears on phone

### Step 4 — OTA firmware update via ST BLE Sensor

1. Open **ST BLE Sensor** → connect to **`WeAct`**
2. Scroll to **Reboot on OTA app** → select **Application Binary** → tap **REBOOT**
3. Board reboots into bootloader — scan shows **`STM_OTA`**
4. Connect to `STM_OTA` → **Over The Air Update Server** (UUID: `0xFE20`)
5. Board type: `STM32WB5x/WB3x` · Address: `0x007000`
6. Tap **SELECT FILE** → choose `weact-wb55-use-with-ota.bin`
![LED off](img/led_app_with_ota-1.jpg)
7. Tap the download button — board flashes and reboots into new firmware

---

## How It Works

![LED off](img/led_app_with_ota.gif.mp4)

### LED Write

```
Phone (ST BLE Toolbox)
    │  Write [device_sel, led_state]
    ▼
P2PS_STM_App_Notification() — case P2PS_STM_WRITE_EVT
    │  payload[0] == 0x00 or 0x01  (device selector)
    │  payload[1] == 0x01 → HAL_GPIO_WritePin(GPIOE, GPIO_PIN_4, SET)
    │  payload[1] == 0x00 → HAL_GPIO_WritePin(GPIOE, GPIO_PIN_4, RESET)
```

### Button Notification

```
GPIOE Pin 4 EXTI → HAL_GPIO_EXTI_Callback()
    │  UTIL_SEQ_SetTask(CFG_TASK_SW1_BUTTON_PUSHED_ID)
    ▼
P2PS_Send_Notification()
    │  toggles ButtonControl.ButtonStatus 0x00 ↔ 0x01
    ▼
P2PS_STM_App_Update_Char(P2P_NOTIFY_CHAR_UUID, &ButtonControl)
    │  BLE Notify → phone alarm icon
```

### OTA Reboot

```
Phone (ST BLE Sensor) — tap REBOOT
    │  Write OTA reboot characteristic (magic value)
    ▼
P2PS_STM_App_Notification() — case P2PS_STM_BOOT_REQUEST_EVT
    │  *(uint32_t*)SRAM1_BASE = *(uint32_t*)pPayload
    │  NVIC_SystemReset()
    ▼
BLE_Ota bootloader @ 0x08000000
    │  advertises STM_OTA (UUID: 0xFE20)
    ▼
Phone sends .bin in 248-byte chunks → written to Flash @ 0x08007000
    │  validates TAG_OTA_START / TAG_OTA_END
    ▼
Jumps to new application
```

---

## Key Source Changes vs Stock P2P Server

| File | Change |
|------|--------|
| `p2p_server_app.c` | Added `P2PS_STM_BOOT_REQUEST_EVT` handler (`SRAM1_BASE` patch + `NVIC_SystemReset()`); added `P2P_Server_App_Context_t` struct for LED/button state; notify sends full `ButtonControl` struct |
| `ble_conf.h` | `BLE_CFG_OTA_REBOOT_CHAR = 1` |
| `stm32wb55xx_flash_cm4_ota.ld` | FLASH origin `0x08007000`; adds `TAG_OTA_START` / `TAG_OTA_END` sections |
| `system_stm32wbxx.c` | Removed `SCB->VTOR` override — bootloader sets VTOR, app must not overwrite it |

---

## References

- [AN5247 — OTA application and wireless firmware update for STM32WB](https://www.st.com/resource/en/application_note/an5247-overtheair-application-and-wireless-firmware-update-for-stm32wb-series-microcontrollers-stmicroelectronics.pdf)
- [STM32WB BLE with STM32CubeMX — ST Wiki](https://wiki.st.com/stm32mcu/wiki/Connectivity:STM32WB_BLE_STM32CubeMX)
- [STM32 Sequencer utility — ST Wiki](https://wiki.st.com/stm32mcu/wiki/Utility:Sequencer)
- [STM32CubeWB BLE_Ota example](https://github.com/STMicroelectronics/STM32CubeWB/tree/master/Projects/P-NUCLEO-WB55.Nucleo/Applications/BLE/BLE_Ota)
- [WeAct STM32WB55 Core Board](https://github.com/WeActStudio/WeActStudio.STM32WB55CoreBoard)

---

## License

MIT — see [LICENSE](LICENSE)