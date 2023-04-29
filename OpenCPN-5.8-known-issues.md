# Known issues in OpenCPN 5.8

## Crash on some Windows systems with CM93 charts and OpenGL

Fixed for 5.8.2

## Very early crash on systems without accelerated graphics

If the system keeps crashing on startup and the logfile ends in a way similar to 
```
12:32:08.900 MESSAGE glChartCanvas.cpp:1038 OpenGL-> Renderer String: GDI Generic
12:32:08.900 MESSAGE glChartCanvas.cpp:1047 OpenGL-> Version reported:  1.1.0
12:33:56.106 MESSAGE ocpn_app.cpp:1205 
```

Open the configuration file, search for line `OpenGL=1` and change it to `OpenGL=0`, save it and start OpenCPN as usually.