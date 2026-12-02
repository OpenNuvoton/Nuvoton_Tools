## Flashing the Application

Use **Load application** in the **CMSIS** view or the **Probe-rs Load** task to program the compiled image into the
target device's flash memory.

1. Build the project.
2. Click **Load application** (the **Run** button) in the **CMSIS** view, or run
   **Terminal > Run Task... > Probe-rs Load**. Both flash the application with probe-rs.

   <p>
       <img src="../../media/run.png" alt="run.png" width="291">
   </p>

3. Watch the progress in the terminal panel. When erasing and programming reach **100%** and the terminal reports
   **Finished**, the application has been flashed successfully.

   <p>
       <img src="../../media/download_complete.png" alt="Terminal showing that the flash operation finished successfully" width="1300">
   </p>
