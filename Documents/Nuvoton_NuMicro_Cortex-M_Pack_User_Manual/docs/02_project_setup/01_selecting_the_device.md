## Selecting the Device

The **CMSIS** view shows the device currently configured for the project, as shown below. If you need to change
the device, follow the steps in **Change the Device**.

<p>
    <img src="../../media/project_device.png" alt="Device currently configured for the project in the CMSIS view" width="398">
</p>

### Change the Device

Use the Command Palette to switch the target device of the current project:

1. Press **Ctrl+Shift+P** and run **Nuvoton: Select Device Model**.
2. Pick the part number from the list.

   <p>
       <img src="../../media/select_device_command.png" alt="Select a device model from the Command Palette" width="500">
   </p>

The project and the linker script memory sizes are updated for the new device.

### Device Missing from the List

The device list is generated from the installed Nuvoton Device Family Pack (DFP). If your device is missing, install
the DFP before selecting the device:

1. Open **Terminal > New Terminal** in VS Code. Make sure the CMSIS-Toolbox environment is active so that
    `cpackget` is available.
2. Update the pack index and install the pack for your device:

    ```powershell
    cpackget update-index
    cpackget add device <device-name>
    ```

    Replace `<device-name>` with the device part number, for example `M3334KIGAE`.
3. Verify that the Nuvoton pack is installed:

    ```powershell
    cpackget list | Select-String Nuvoton
    ```

4. Run **Nuvoton: Regenerate chip description**, then run **Nuvoton: Select Device Model** again.

If `cpackget` is not recognized, activate the CMSIS-Toolbox environment or run the command from its `bin` folder.

### Checking ROM and RAM Sizes

ROM and RAM sizes in the linker files are updated automatically. You can check them in the
**linker** folder of the **CMSIS** view.

**Arm Compiler 6 (AC6):** open `regions_<device>.h` and check `__ROM0_SIZE` and `__RAM0_SIZE`.

<p>
    <img src="../../media/ac6_rom_ram_size.png" alt="ac6_rom_ram_size.png" width="999">
</p>

**GCC (GNUC):** open `gcc_arm.ld` and check `LENGTH` of `FLASH` and `RAM`.

<p>
    <img src="../../media/gnuc_rom_ram_size.png" alt="gnuc_rom_ram_size.png" width="999">
</p>
