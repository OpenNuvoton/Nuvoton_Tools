## Debugging Multiple Devices

When several CMSIS-DAP probes are connected, specify which probe to use for flashing and debugging so the extension
targets the correct board.

### Finding a Probe's UID

You can look up the unique ID (UID) of each connected probe from either the **CMSIS** view or the terminal:

- In the **CMSIS** view, select **Target Information** to show the UID of each connected CMSIS-DAP device.

  <p>
      <img src="../../media/GetDeviceUID.png" alt="Get device UID" width="960">
  </p>

- Or run `probe-rs list` in a terminal to list the UID of each connected device.

  <p>
      <img src="../../media/GetProbersDeviceUID.png" alt="Get probe-rs device UID" width="640">
  </p>

### Selecting a Probe for Flashing

Before loading code to the target, edit the **Probe-rs Load** task in `.vscode/tasks.json` and add the desired device
UID. Then click **Load application** — probe-rs will use the device with that UID to flash the target.

<p>
    <img src="../../media/SetDownloadDeviceUID.png" alt="Set download device UID" width="545">
</p>

If you already know the probe's index instead of its UID, you can skip editing `tasks.json`: click **Load application**
and enter the probe index when prompted.

<p>
    <img src="../../media/SelectProbeDevice.png" alt="Select probe device" width="650">
</p>

### Selecting a Probe for Debugging

Append the UID after the `probe_uid:` prefix in `pyocdOptions` of `.vscode/launch.json`, save, then click
**Debug application**.

<p>
    <img src="../../media/SetDebugDeviceUID.png" alt="Set debug device UID" width="535">
</p>
