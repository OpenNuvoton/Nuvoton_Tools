## Zephyr Projects

Use **Zephyr IDE** together with the **Nuvoton NuMicro Cortex-M Pack** to set up, build, flash, and debug a Zephyr
project for NuMicro devices.

### Before You Start

- A Windows PC with Internet access. The Zephyr source code, Python packages, and Zephyr SDK are downloaded during
  setup and need several GB of free disk space.
- A NuMaker board and a **Nu-Link2** or **Nu-Link3** probe with the Nu-Link USB driver installed.
- A short folder path for the Zephyr workspace that contains no spaces or non-ASCII characters, for example
  `C:\Zephyr`. Long paths or paths with spaces can cause build errors on Windows.

### Setup Guide

Follow the steps below to install the Zephyr development environment, create a workspace, and build, flash, and debug a
NuMicro Zephyr project. Steps 1 to 4 are needed only once per PC; steps 5 to 8 are repeated for each new project.

1. Install the required extension packs:
   - **Nuvoton NuMicro Cortex-M Pack**
   - **Zephyr IDE Extension Pack**

   Open the Extensions view and search the Marketplace for the required packs.

   <p>
       <img src="../../media/search_extension.png" alt="Search for extensions" width="626">
   </p>

   <p>
       <img src="../../media/install_Nuvoton_Pack.png" alt="Install Nuvoton Pack" width="734">
   </p>
   <p>
       <img src="../../media/install_Zephyr_Pack.png" alt="Install Zephyr Pack" width="737">
   </p>

   After installation, a **Zephyr IDE** icon appears in the Activity Bar.

2. Open the **Zephyr IDE** view in the Activity Bar, select **Host Tools**, and install the required development tools:

   <p>
       <img src="../../media/host_tool_setup.png" alt="Open Host Tools setup" width="561">
   </p>

   1. Under **Package Manager Status**, check that **winget** shows **Available**. If it does not, see
      [Problems Installing the winget Tool](#problems-installing-the-winget-tool).

      <p>
          <img src="../../media/install_winget.png" alt="Check winget availability" width="972">
      </p>

      <p>
          <img src="../../media/setup_configuration2.png" alt="Host Tools" width="1236">
      </p>

   2. Click **Install All Missing Packages**, then click **Refresh Status** and check that all packages show
      **Installed**. Restart VS Code if a tool is still not found.

      <p>
          <img src="../../media/setup_configuration3.png" alt="Required packages" width="854">
      </p>

   If a package fails to install, see [Problems Installing Related Packages](#problems-installing-related-packages).

3. Select **Zephyr SDK** and click **Install / Update**.

   <p>
       <img src="../../media/install_sdk.png" alt="Install SDK" width="1207">
   </p>

   Select the SDK version that matches the Zephyr version you will use in step 4, for example **1.0.1** for
   Zephyr 4.4.0. If you are not sure which SDK to use, check the release notes of your Zephyr version.

   <p>
       <img src="../../media/zephyr_sdk_version.png" alt="Zephyr SDK version" width="294">
   </p>

   Select **Select Specific Toolchains**, then select **arm-zephyr-eabi**. This is the only toolchain needed for
   NuMicro Cortex-M devices, so you do not need to install all toolchains.

   <p>
       <img src="../../media/install_toolchain.png" alt="Install toolchain" width="466">
   </p>

   When the installation is complete, **Zephyr SDK** shows the installed version, for example **v1.0.1**, and the
   supported Zephyr version, for example **Zephyr 4.4**.

4. Under **West Workspaces**, click **+** (**Create New West Workspace**), then select an empty folder for the
   workspace, for example `C:\Zephyr`.

   <p>
       <img src="../../media/workspace_setup2.png" alt="Workspace setup" width="778">
   </p>

   Select **Full Zephyr** as the workspace template.

   <p>
       <img src="../../media/full_zephyr.png" alt="Full Zephyr" width="317">
   </p>

   Select the Zephyr version, for example **v4.4.0**. It must match the SDK version installed in step 3.

   The extension then sets up the Python environment, initializes the west workspace, runs `west update`, and
   installs the Python requirements. This can take a long time because the full Zephyr source tree is downloaded.
   Do not close VS Code until **Workspace Setup** shows **Initialized**, **West Update** shows **Updated**, and the
   new workspace is listed under **West Workspaces** with its Zephyr version.

   When steps 1 to 4 are complete, **Extension Setup** looks like this:

   <p>
       <img src="../../media/zephyr_setup_complete.png" alt="Zephyr setup complete" width="405">
   </p>

5. In the **Projects** section, click **Create Project From Template**, type a keyword to filter the list, then select
   a sample. For a first test, select **hello world** (`zephyr\samples\hello_world`), which prints a message to the
   serial console, or **Blinky Sample** (`zephyr\samples\basic\blinky`), which blinks an LED on the board. Check the
   path shown under each item, because several samples have similar names. Follow the prompts to create the project.
   The new project appears under **Projects**.

   <p>
       <img src="../../media/select_template2.png" alt="Select template" width="1141">
   </p>

6. Under the project, click **+ Add Build**:

   1. In **Pick Additional Board Directory**, select **Zephyr Directory Only**.
   2. Type part of the board name, for example `m467`, and select the board target, for example
      `numaker_pfm_m467/m467` for the NuMaker-PFM-M467 board.
   3. Complete the remaining prompts.

   The build configuration appears under the project, for example `build/numaker_pfm_m467/m467`.

   If your board is not in the list, check that the selected Zephyr version supports it.

   <p>
       <img src="../../media/select_board.png" alt="Select board" width="993">
   </p>

7. Set up a runner profile so that flashing and debugging use pyOCD with the Nu-Link probe:

   1. Under the build configuration, the profile row shows **(none)**. Click its **Edit** (pencil) icon to open
      **Runner Profiles**.
   2. In the **Workspace** section, click **New profile**.
   3. Set **FLASH** to `pyocd`, **DEBUG** to `pyocd`, and **Probe / Interface** to `cmsisdap (alternate ID)`.
   4. Click **Save** at the bottom of the profile. The profile is not applied until it is saved, and
      **Unsaved changes** is shown until then.

   <p>
       <img src="../../media/add_runner_profiles.png" alt="Add runner profiles" width="1186">
   </p>

   After saving, the new profile is marked **active** and its name replaces **(none)** under the build configuration.
   Workspace profiles are saved to `.vscode/zephyr-ide.json`.

8. Connect the Nu-Link probe to the PC and the target board, then use the actions in the section named after the
   project and build at the bottom of the **Zephyr IDE** view, for example
   **Hello_world: Build/Numaker_pfm_m467/M467**. **Flash** and **Debug** should show `pyocd`; if they do not, check
   that the runner profile in step 7 was saved.

   1. Click **Build**. The output files, such as `zephyr.elf` and `zephyr.bin`, are written to the `zephyr` folder
      in the build folder.
   2. Click **Flash** to download the firmware to the board.
   3. Click **Debug** to start a debug session.

   <p>
       <img src="../../media/build_flash2.png" alt="Build and flash" width="357">
   </p>

   To check the **Hello World** sample, open a serial terminal on the Nu-Link virtual COM port at **115200** baud and
   press the reset button on the board. A message such as `Hello World! numaker_pfm_m467/m467` is displayed.

### Troubleshooting

This section covers common issues encountered when installing Zephyr host tools on Windows, and when flashing or
debugging a Zephyr project.

If flashing or debugging fails because the Nu-Link probe cannot be found or opened, see
[Probe Connection](../06_troubleshooting/03_probe_connection.md).

#### Problems Installing the winget Tool

If **winget** is not available on your system, download and install it manually before installing the host tools:

1. From the [winget-cli releases page](https://github.com/microsoft/winget-cli/releases), download:
   - `DesktopAppInstaller_Dependencies.zip`
   - `Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle`

   <p>
       <img src="../../media/download_winget.png" alt="Download winget" width="571">
   </p>

2. Unzip `DesktopAppInstaller_Dependencies.zip`, open PowerShell in its `x64` folder and install the dependencies
   for the winget version you downloaded:

   winget v1.12:
   ```powershell
   Add-AppPackage -Path .\Microsoft.VCLibs.140.00.UWPDesktop_14.0.33728.0_x64.appx
   Add-AppPackage -Path .\Microsoft.VCLibs.140.00_14.0.33519.0_x64.appx
   Add-AppPackage -Path .\Microsoft.WindowsAppRuntime.1.8_8000.616.304.0_x64.appx
   ```

   winget v1.11:
   ```powershell
   Add-AppPackage -Path .\Microsoft.VCLibs.140.00.UWPDesktop_14.0.33728.0_x64.appx
   Add-AppPackage -Path .\Microsoft.UI.Xaml.2.8_8.2310.30001.0_x64.appx
   ```

3. Install winget from the folder that contains the `.msixbundle` file:

   ```powershell
   Add-AppPackage -Path .\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle
   ```

4. Restart VS Code and check that **winget** shows **Available** in **Host Tools**.

#### Problems Installing Related Packages

If installation fails with a red error, open the **OUTPUT** panel and select **Zephyr IDE**.

<p>
    <img src="../../media/install_tool_message.png" alt="Install tool message" width="720">
</p>

If installation of any required package fails, install it manually from the terminal using the corresponding command
below. Use the exact package ID with `--id` and `-e`; a plain name such as `wget` matches several packages (for
example **Wget** and **Wget2**) and the installation fails.

```powershell
winget install --accept-package-agreements --accept-source-agreements -e --id Kitware.CMake --source winget
winget install --accept-package-agreements --accept-source-agreements -e --id Ninja-build.Ninja --source winget
winget install --accept-package-agreements --accept-source-agreements -e --id oss-winget.gperf --source winget
winget install --accept-package-agreements --accept-source-agreements -e --id oss-winget.dtc --source winget
winget install --accept-package-agreements --accept-source-agreements -e --id JernejSimoncic.Wget --source winget
```

After installing, restart VS Code so that the updated `PATH` is used, then click **Refresh Status** in
**Host Tools**.
