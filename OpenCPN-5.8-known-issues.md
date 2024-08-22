For known issues in OpenCPN 5.10, please continue to https://github.com/OpenCPN/OpenCPN/wiki/OpenCPN-5.10-known-issues


# Known issues in OpenCPN 5.8

## Crash on some Windows systems with CM93 charts and OpenGL

Fixed in 5.8.2.

## Very early crash on systems without accelerated graphics

If the system keeps crashing on startup and the logfile ends in a way similar to 
```
12:32:08.900 MESSAGE glChartCanvas.cpp:1038 OpenGL-> Renderer String: GDI Generic
12:32:08.900 MESSAGE glChartCanvas.cpp:1047 OpenGL-> Version reported:  1.1.0
12:33:56.106 MESSAGE ocpn_app.cpp:1205 
```

Open the configuration file, search for line `OpenGL=1`, change it to `OpenGL=0` and add line `DisableOpenGL=1` bellow, save the file and start OpenCPN as usually.

In case there is no config file yet, you need to create it manually and paste the following content to it:

```
[Settings]
OpenGL=0
DisableOpenGL=1
```

Note: Even though OpenCPN will run on your system now, the lack of graphics acceleration has a huge impact on performance and makes some of the features unavailable. If possible, get the appropriate drivers for your graphic card that provide support for OpenGL and enable graphics acceleration by reversing the steps described above.

## macOS, after upgrade from earlier version OpenCPN crashes immediately on start

Let the system generate the crash report. If it contains information about a mixup of library version `3.2.0.2.1` and other (3.1.5.0.0) in this case, like bellow

```
Thread 0 Crashed:: Dispatch queue: com.apple.main-thread
0 libwx_osx_cocoau_core-3.2.0.2.1.dylib 0x10d2b4444 wxWindowBase::SendIdleEvents(wxIdleEvent&) + 52
1 libwx_osx_cocoau_core-3.1.5.0.0.dylib 0x12c88abff wxWidgetImpl::CreateUserPane(wxWindow*, wxWindow*, int, wxPoint const&, wxSize const&, long, long) + 95
```

Delete OpenCPN.app and install again.

## On Debian, o-charts plugin does not communicate with the USB dongle.

Run `sudo apt-get install libusb-0.1-4` from the terminal and try again.

## On Linux, OpenCPN crashes with vector charts with OpenGL enabled

Mainly observed on systems with AMD Radeon GPUs with Mesa 22.3 or newer.

Start OpenCPN from the terminal with `mesa_glthread=false opencpn`

***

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