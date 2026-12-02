## Peripheral Register View (SVD)

The SVD (System View Description) file describes the peripheral registers of the device. The debugger uses it
to show the registers by name.

When you build the project, the SVD file path is automatically added to the generated project settings. You can
view the path in the `*.cbuild-run.yml` file under `system-descriptions`:

<p>
    <img src="../../media/cbuildrun_svd_path.png" alt="SVD file path in the generated cbuild-run file" width="953">
</p>

After a debug session starts, open the **Run and Debug** view and expand **Peripherals**. The peripheral
registers are listed by name with their addresses and current values:

<p>
    <img src="../../media/svd_view.png" alt="svd_view.png" width="1088">
</p>

### Where the SVD File Is

The SVD file is part of the Nuvoton device pack (DFP):

```text
%LOCALAPPDATA%\Arm\Packs\Nuvoton\<DFP>\<version>\SVD\Nuvoton\<file>.svd
```

For example, the SVD file of M487JIDAE in NuMicroM4_DFP 1.0.3 is:

```text
%LOCALAPPDATA%\Arm\Packs\Nuvoton\NuMicroM4_DFP\1.0.3\SVD\Nuvoton\M481_v1.svd
```
