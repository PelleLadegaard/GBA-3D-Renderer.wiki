## Basic setup using VSCode.

__Tools:__
- As development environment, download and install [VSCode](https://code.visualstudio.com/). 
- As compiler, download and install [DevKitPro](https://github.com/devkitPro/installer/releases). Make sure "GBA Development" is selected.
- To run the game, download the [No$Gba **Debug version**](https://www.nogba.com/no$gba-download.htm) emulator.
- Make sure you have make installed.  
- For C/C++ syntax support, download and install the [VSCode C/C++ plugin](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools).
- For ARM assembly syntax support, download and install the [VSCode ARM plugin](https://marketplace.visualstudio.com/items?itemName=dan-c-underwood.arm).
- For custom syntax highlighting support, download and install the [VSCode TODO highlight plugin](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight).  
Also download the VSCode [settings.json](https://drive.google.com/open?id=1zTazb20ZdpR-eiGMYa4LldHKrj9GnLgR) file.
- For automatic building support, download the VSCode [tasks.json](https://drive.google.com/open?id=1-s_u8c1WcfxHG1wMJs30k5Vn4UreoApd) file templates.

__Project setup:__
- Download this GitHub project.
- Add a folder named ".vscode".  
Include the tasks.json and settings.json files in this folder.
- Edit the tasks.json file.  
Replace every instance of "C:/NO$GBA.exe" with the path to the No$Gba executable.  
- Open the project with VSCode.
-  Hit Ctrl+Shift+B to build and run the project.

_Setup designed by [Menno Markus](https://github.com/MennoMarkus)_