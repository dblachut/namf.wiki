# Build instructions
The project can be built using Platformio IDE which is an extension to Visual Studio Code.

The commands listed in this page can be run from PlatformIO CLI from within Visual Studio Code.  
(PlatformIO CLI is available in status bar under the terminal icon)

## NAM 0.3.3
Polish version:

    pio run -e nodemcuv2

or if you wish to built from the GUI add to your `platformio.ini` file:

    default_envs = nodemcuv2

For English version the env is `nodemcuv2_en`.

## The build results should be in `builds/` subdirectory
*.bin and *.elf files.
# Firmware upload

## USB cable
Connect the micro USB cable to your ESP8266 module and run
```
pio run -t upload -e nodemcuv2 --upload-port <PORT_NAME>
```

to get the available ports use
```
pio device list
```

## Remotely using `/forceUpdate` page
This way of uploading is more convenient because it does not require to open your device's housing.

1. You need to serve the built *.bin file through http.

   The easiest way to do this is to use the python which should be installed with PlatformIO.
   
   In builds/ directory run:
   ```
   python -m http.server
   ```
   On Windows python.exe can be found in `%USERPROFILE%\.platformio` e.g.:
   - `%USERPROFILE%\.platformio\penv\Scripts\python.exe`
   - `%USERPROFILE%\.platformio\python3\Lib\venv\scripts\nt\python.exe`
   - `%USERPROFILE%\.platformio\python3\python.exe`
2. Once the files are available on the server go to `/forceUpdate` page of your NAM device
3. Enter the *.bin file location details (**HOST**, **PORT**, **PATH**)

   If you used the python server command from above:
   - **HOST** would be your ip address
     - to find it you can use `ifconfig` (or `ipconfig` on Windows) command
   - **PORT** is 8000
   - **PATH** is the name of the file prefixed with '/' e.g. `/latest_pl.bin`
4. Save & restart the device.

   You should see the GET request in console log of your python server.