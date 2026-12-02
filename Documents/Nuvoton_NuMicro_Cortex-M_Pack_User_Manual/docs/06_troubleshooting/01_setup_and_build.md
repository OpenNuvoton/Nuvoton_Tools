## Setup and Build

This section covers issues with missing workspace configurations and build tools.

### Probe-rs Load or Debug Configurations Are Missing

If the **Probe-rs Load** task or `CMSIS_DAP@pyOCD` debug configurations do not appear, check the following:

- Make sure the project folder contains `.vscode/launch.json`, `.vscode/tasks.json` and a `*.csolution.yml` for a
  Nuvoton device.
- Run **Nuvoton: Update workspace tasks.json for probe-rs**.

### CMSIS-Toolbox Cannot Be Found

The project has no `vcpkg-configuration.json`. Click **Add to Arm Tools** to create it. While connected to the
Internet, VS Code downloads and installs the Arm tools listed in it.

<p>
    <img src="../../media/arm_tool1.png" alt="arm_tool1.png" width="512">
</p>
<p>
    <img src="../../media/arm_tool2.png" alt="arm_tool2.png" width="459">
</p>
