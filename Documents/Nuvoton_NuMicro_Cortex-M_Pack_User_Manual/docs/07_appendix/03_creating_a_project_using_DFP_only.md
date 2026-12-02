## Creating an Empty Solution Using DFP Only

If you do not want to install the full **Nuvoton NuMicro Cortex-M Pack**, follow this guide to set up a blank CMSIS
solution (`*.csolution.yml`) using only the Arm extensions and the Nuvoton Device Family Pack (DFP). This is useful if
you prefer a minimal setup or are starting from scratch rather than opening a NuMicro BSP sample project.

### Step 1: Install the Arm Extensions

Install the core Arm CMSIS extensions required to create, build, and debug a CMSIS solution:

1. Open the Extensions view (**Ctrl+Shift+X**).
2. Search for and install the following extensions:
   - **Arm CMSIS Debugger**
   - **Arm CMSIS Solution**
   - **Arm Device Manager**
   - **Arm Tools Environment Manager**

   <p>
       <img src="../../media/install_arm_extension.png" alt="install_arm_extension.png" width="375">
   </p>

### Step 2: Create the Solution

Create a new blank CMSIS solution targeting your NuMicro microcontroller:

1. Click **CMSIS** in the Activity Bar, then click **Create a New Solution**.
2. In **Target Device**, select the NuMicro device, for example `M3334KIGAE`.
3. In **Templates, Reference Applications, and Examples**, select **Blank solution**.
4. Click **Browse** and select the **Solution Base Folder**.
5. Keep **Initialize Arm Tools Environment** selected and click **Create**.

   <p>
       <img src="../../media/create_solution.png" alt="create_solution.png" width="1018">
   </p>

> **Note:** When the new solution opens, **Arm Tools Environment Manager** downloads and activates CMSIS-Toolbox
> automatically. If your NuMicro device does not appear in **Target Device** (for example, when using an unpublished
> `.pack` file), install its DFP as described in **Step 3** and then create the solution.

### Step 3: Install the Nuvoton Device Pack (DFP)

After the solution opens and the Arm Tools environment is active, verify that the Nuvoton Device Family Pack (DFP) for
your device is installed, or install it manually with `cpackget` from CMSIS-Toolbox if needed:

1. Select **Terminal > New Terminal** in VS Code.
2. Update the pack index, then find the DFP name of the device series:

   ```powershell
   cpackget update-index
   cpackget list --public | Select-String Nuvoton
   ```

   The DFP name depends on the CPU core, for example `NuMicroM33_DFP` for `M3334KIGAE`.

3. Install the DFP with either of the following commands:

   - By DFP name:

     ```powershell
     cpackget add Nuvoton::NuMicroM33_DFP
     ```

   - By device name. `cpackget` finds and installs the DFP that supports the device:

     ```powershell
     cpackget add device M3334KIGAE
     ```

   To install a downloaded `.pack` file instead, run `cpackget add <path>\Nuvoton.NuMicroM33_DFP.<version>.pack`.

4. Check that the DFP is installed:

   ```powershell
   cpackget list | Select-String Nuvoton
   ```

   The pack is installed in `%LOCALAPPDATA%\Arm\Packs\Nuvoton\<DFP>\<version>`.

   <p>
       <img src="../../media/install_pack.png" alt="install_pack.png" width="670">
   </p>

> **Note:** If `cpackget` is not recognized, the CMSIS-Toolbox environment is not active in the terminal yet. Wait for
> **Arm Tools** to finish activating and open a new terminal, or run the command from the `bin` folder of an installed
> CMSIS-Toolbox.

### Step 4: Modify the Solution Settings

Most Nuvoton BSP projects use the C99 standard, but `cdefault:` applies the CMSIS-Toolbox default compiler
options, which use C11. Switch the solution to C99 as follows.

Open the `<Solution Name>.csolution.yml` file of the new solution, for example `Blank_solution.csolution.yml`,
and make the following changes:

1. Comment out the `cdefault:` line.
2. Under `misc:`, add `- -std=c99` to the `C-CPP:` options of the compiler that the solution uses. The example
   below uses `for-compiler: AC6`.

   ```yaml
   solution:
     created-for: CMSIS-Toolbox@2.6.0
     #cdefault: # use CMSIS-Toolbox default Compiler options

     misc:
       - for-compiler: AC6
         C-CPP:
           - -gdwarf-5
           - -std=c99
   ```

   <p>
       <img src="../../media/solution_setting.png" alt="solution_setting.png" width="465">
   </p>

### Step 5: Add Software Components

Select the startup and peripheral driver components from the Nuvoton DFP for your project:

1. Click **CMSIS** in the Activity Bar.
2. Hover over the project and click **Manage software components**.
3. Select the components that the application needs. For example, under **Device > StdDriver**, select
   **CLK**.
4. Click **Save**.

   <p>
       <img src="../../media/add_components.png" alt="add_components.png" width="1190">
   </p>

### Step 6: Check the Arm Compiler License (AC6 Only)

Arm Compiler 6 (AC6) needs an Arm license. Without a license, the build fails with a license error. If your
solution uses GCC instead of AC6, skip this step.

1. Select **Terminal > New Terminal** in VS Code.
2. Type the following command and press **Enter**:

   ```powershell
   armlm inspect
   ```

3. Look at the output:
   - If a license is listed and it has not expired, you already have a license. Go to Step 7.
   - If no license is listed, or the license has expired, get a license as described below.

   The active license is also shown in the status bar at the bottom of the VS Code window.

   <p>
       <img src="../../media/arm_license.png" alt="arm_license.png" width="557">
   </p>

> **Note:** If `armlm` is not recognized, the Arm Compiler environment is not active in the terminal. Make sure the
> solution folder is open in VS Code, close the terminal, and open a new one.

**Getting a free license**

Nuvoton and Arm provide **Keil MDK Nuvoton Edition – Full Cortex-M**, a free license that includes Arm Compiler 6
for all NuMicro Cortex-M devices.

1. Open the [Keil MDK Nuvoton Edition – Full Cortex-M](https://www.nuvoton.com/tool-and-software/ide-and-compiler/keil-mdk-nuvoton-edition/?index=0)
   page in a web browser.
2. Click **Apply for License** and fill in the application form.
3. Activate the license as described in the instructions that you receive. If the activation fails, see the
   **FAQ** tabs on the same page.
4. Run `armlm inspect` again and check that the license is now listed.

### Step 7: Build the Project

In the **CMSIS** view, click **Build application** to build the project.

<p>
    <img src="../../media/build.png" alt="build.png" width="295">
</p>

### Step 8: Add the Debug Probe

Register your Nu-Link probe in **Device Manager** so the CMSIS debugger can connect to the target:

1. Connect a Nu-Link2 or Nu-Link3 debug probe to the PC and the target board.
2. Click **Device Manager** in the Activity Bar, then click **Add Device**.
3. Select the connected probe, for example **Nu-Link2 CMSIS-DAP**.

   <p>
       <img src="../../media/add_device.png" alt="add_device.png" width="819">
   </p>

### Step 9: Load and Debug the Application

In the **CMSIS** view, click **Load & Debug application**.

<p>
    <img src="../../media/debug.png" alt="debug.png" width="286">
</p>

The application is loaded to the target and the debug session stops at `main`. You can now start developing
your application.

<p>
    <img src="../../media/load_and_debug.png" alt="load_and_debug.png" width="810">
</p>
