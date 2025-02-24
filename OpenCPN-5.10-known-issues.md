# Known issues in OpenCPN 5.10

## Make sure to update all the plugins to the latest available version before upgrading to OpenCPN 5.10

## Crash on some Windows systems immediately after start

Check your logfile, if it ends with messages like
```
15:08:46.883 MESSAGE glChartCanvas.cpp:1045 OpenGL-> Renderer String: GDI Generic
15:08:46.883 MESSAGE glChartCanvas.cpp:1054 OpenGL-> Version reported: 1.1.0
```
you are missing working drivers for your GPU. You need to get drivers for your graphic card either from the manufacturer of your computer or from the respective GPU vendor (Usually AMD, Nvidia or Intel)


If you are upgrading from an earlier OpenCPN version, have the chart object search plugin installed and did not update it to the 0.27 version before upgrade to OpenCPN 5.10, delete the file `C:\Users\<your username>\AppData\Local\objsearch_pi.dll`

## OpenCPN hangs with Dutch IENC charts on a Raspberry Pi

Switch to use Software OpenGL (Go to the Toolbox -> Display -> Advanced tab and click on the Options button) to avoid using the VC4 video driver.

## Where is my logfile?

### Windows

The config file is `C:\ProgramData\opencpn\opencpn.log`

Beware that the `C:\ProgramData` folder is by default hidden by Windows

### Linux

The logfile is `~/.opencpn/opencpn.log`

### Linux Flatpak

The logfile is `~/.var/app/org.opencpn.OpenCPN/config/opencpn/opencpn.log`

### macOS

The logfile is `<Your user's home directory>/Library/Logs/opencpn.log`

## Where is my config file?

### Windows

The config file is `C:\ProgramData\opencpn\opencpn.ini`

Beware that the `C:\ProgramData` folder is by default hidden by Windows

### Linux

The config file is `~/.opencpn/opencpn.conf`

### Linux Flatpak

The config file is `~/.var/app/org.opencpn.OpenCPN/config/opencpn/opencpn.conf`

### macOS

The config file is `<Your user's home directory>/Library/Preferences/opencpn/opencpn.ini`