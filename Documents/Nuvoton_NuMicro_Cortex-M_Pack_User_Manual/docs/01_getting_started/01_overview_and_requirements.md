## Overview and Requirements

### Overview

[**Nuvoton NuMicro Cortex-M Pack**](https://marketplace.visualstudio.com/items?itemName=Nuvoton.nuvoton-numicro-cortex-m-pack)
is a Visual Studio Code Extension Pack that brings together the Arm CMSIS workflow and Nuvoton tools for developing on
NuMicro Cortex-M microcontrollers.

Key capabilities include:

- **Project Management and Build** — Open and build CMSIS Solution (`*.csolution.yml`) projects from NuMicro BSPs or
  Device Family Packs (DFPs), with automatic toolchain and workspace setup.
- **Flashing and CONFIG Words** — Program applications via **probe-rs** and read or update chip User Configuration
  (**CONFIG**) words from VS Code.
- **Hardware Debugging** — Debug on target hardware over Nu-Link2 or Nu-Link3 using **pyOCD**.
- **Visual Configuration and Inspection** — Configure pins, clocks and segment LCDs, and inspect pin states and
  peripherals while debugging (**NuTool** and **Peripheral Insight** extensions).
- **AI-Assisted Development** — Generate NuMicro BSP driver code and look up Technical Reference Manual (TRM) details
  in Copilot Chat (**NuCodeGen** and **NuTRM Chatbot**).
- **Extension Version Control** — Locks companion extensions to verified compatible versions to prevent issues from
  automatic upgrades (note that fixed versions may be enforced; see
  [Nuvoton NuMicro Development Tools](https://marketplace.visualstudio.com/items?itemName=Nuvoton.nuvoton-extension-version-manager)
  for details).

### Requirements

Before installing the extension pack and connecting your debug probe, make sure your hardware and software meet the
minimum requirements listed below:

- Visual Studio Code: Version 1.127.0 or higher.
- Nu-Link_USB_Driver: Version 1.11 or higher.  ([Nu-Link_USB_Driver download link](https://www.nuvoton.com/resource-download.jsp?tp_GUID=SW1120201207161057&currentFolder=/products/microcontrollers/arm-cortex-m0-mcus/m031-series/))
- Probe firmware version: Nu-Link2: 7675r (v3.16) or later; Nu-Link3: 8062r (v3.24) or later
- **Ensure that your corporate or personal firewall does not block VS Code's network access during the installation of extensions**.
