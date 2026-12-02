## Opening a Project

NuMicro Board Support Packages (BSPs) include ready-to-use VS Code sample projects. Follow the steps below to open a
sample project and inspect it in the **CMSIS** view.

1. Download a NuMicro BSP from [OpenNuvoton on GitHub](https://github.com/OpenNuvoton), for example
   [M55M1BSP](https://github.com/OpenNuvoton/M55M1BSP).
2. Use **File > Open Folder...** and select the `VSCode` folder of a sample project, for example
   `SampleCode\Template\Project\VSCode`.

   <p>
       <img src="../../media/open_vscodefolder.png" alt="open_vscodefolder" width="864">
   </p>

3. Wait until VS Code finishes starting. The extension prepares `.vscode/tasks.json` and `.vscode/launch.json`
   for flashing and debugging automatically.

4. Click **CMSIS** in the Activity Bar to open the **CMSIS** view. The view shows the opened solution:

   - **Device**: the target device of the project, for example `Nuvoton::M467HJHAE`.
   - **Project context**: the project name, build type and compiler, for example `Template.debug+ARMCLANG`.
     Expand it to see the source groups and files of the project, such as `main.c` under **User**.
   - **Toolbar**: the buttons at the top of the view build, load and debug the application.

   Double-click a file to open it in the editor.

   <p>
       <img src="../../media/bsp_vscode_project.png" alt="bsp_vscode_project.png" width="999">
   </p>

