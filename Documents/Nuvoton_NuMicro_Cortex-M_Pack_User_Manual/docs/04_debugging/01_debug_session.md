## Starting a Debug Session

You can start a debug session either by resetting the target and halting at `main` (launch) or by connecting to a
running program without resetting (attach). Follow the steps below to start debugging.

1. Flash the application to the target.
2. Open the **Run and Debug** view (**Ctrl+Shift+D**) and select a configuration:
   **CMSIS_DAP@pyOCD (launch):** resets the target and stops at `main`.
   **CMSIS_DAP@pyOCD (attach):** attaches to the running program without reset.

   <p>
       <img src="../../media/run_and_debug_configuration.png" alt="Select a debug configuration in the Run and Debug view" width="400">
   </p>

3. Click **Debug application** in the **CMSIS** view or press **F5**.

   <p>
       <img src="../../media/debug.png" alt="debug.png" width="286">
   </p>

> **Note:** If a project built with Arm Compiler 6 does not stop at `main`, see the **Troubleshooting** section.
