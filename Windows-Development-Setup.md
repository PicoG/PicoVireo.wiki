Given that G Web Development is only supported on Windows, Windows will also be the primary supported environment for working on PicoVireo firmware. We'll be leveraging Windows Subsystem for Linux (WSL - Ubuntu) so there is a lot of flexibility in toolchain choices and IDE setup. We'll also provide a high-level overview for ensuring the Raspberry Pi Pico SDK is installed as that is currently the primary target for firmware development. This will cover any variant of Pico which uses the Raspberry Pi organization's RP2040 microprocessor though specific board configurations may not be accounted for with firmware variants.

## Windows Tools

Before getting a copy of the source code, several pieces of software will need to be installed and setup. Since the source code will be used in WSL, be sure to follow the steps for the following software before forking/cloning this repository:
1. (Optional) Windows Terminal
2. Git for Windows
3. WSL - Ubuntu
4. VS Code

### Windows Terminal
While option, working in Windows Terminal is the easy mode for working with multiple terminals on Windows. As separate tabs within a single window, just like modern web browsers, you can have multiple terminals open and even different types of terminals.

You can install Windows Terminal from the Windows Store which you can find in Start Menu.

***

### Git for Windows

You can download Git for Windows, if you don't already have git, from https://gitforwindows.org/

Once installed, you can use git from a terminal as well as there being countless GUI clients available such as TortoiseGit, Sorucetree, GitKraken, etc. but we leave such choices up to you. You should probably be comfortable with git before trying to work on this firmware.

***

### Windows Subsystem for Linux

WSL is Microsoft's way to get a Linux compatible environment running within Windows. In a lot of cases, obtaining and configuring toolchains and build tools is more straight-forward in Linux environments once you get past the command-line hurdle.

From any elevated terminal in Windows (Run Command Prompt or Powershell as Administrator) you can simply type `wsl --install` to install the base WSL system. It also appears as if this will install an Ubuntu environment by default, which is what we want, though that may not always be the case. If Ubuntu isn't also automatically installed, it can be obtained by searching for "Ubuntu" in the Windows Store once WSL is installed.

_Note: WSL requires virtualization capabilities for processors to be available and you'll get misleading error messages when trying to start Ubuntu if virtualization isn't enabled. Ensure virtualization is enabled in your BIOS or if you're doing your development within a Virtual Machine (VM), ensure the VM settings have virtualization features enabled as well._

***

### Visual Studio Code

While nearly any text editor or IDE can be used, we'll focus on using VS Code for editing code and running builds as it provides integrations and extensions with all of the previous tools that have been installed.

VS Code can be obtained at https://code.visualstudio.com/

As mentioned, VS Code has countless extensions and integrations available, however, you only need to ensure the **Remote - WSL** extension is installed to get started. After opening VS Code you can click on the leftbar icon that has a couple of blocks (one separated). Search for and install the **Remote - WSL** extension. Once the extension is installed, VS Code can be closed.

## WSL - Ubuntu Setup