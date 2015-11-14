
A beginner’s guide to using HackRF with Matlab:

I have tested this on two machines and operating systems:
1- Mac OS X 10.11 with Matlab R2015a
2- Windows 7 SP1 x64 with Matlab R2015a

First you should install HackRF libraries. They can be fetched from:
https://github.com/mossmann/hackrf

You need to build what’s inside the “host” folder.
Windows and Mac installation instructions are provided in that repository.

Note: If you’re on Windows, you can use jocover’s binary distribution which also contains the “hackrf.dll”, so you don’t need to build HackRF.

There are 3 pre-requisites for building: cmake, libusb and pthreads
https://cmake.org/download/
http://www.libusb.org/wiki/libusb-1.0#Download
http://sourceforge.net/projects/pthreads4w/files/latest/download

(on Mac, you can use brew to install them)

For Windows, use this command:

c:\hackrf\host\cmake>cmake ../ -G "Visual Studio 12 2013 Win64" -DLIBUSB_INCLUDE_DIR=c:\libusb-1.0.18-win\include\libusb-1.0 -DLIBUSB_LIBRARIES=c:\libusb-1.0.18-win\MS64\static\libusb-1.0.lib  -DTHREADS_PTHREADS_INCLUDE_DIR=c:\pthreads-w32-2-9-1-release\Pre-built.2\include -DTHREADS_PTHREADS_WIN32_LIBRARY=c:\pthreads-w32-2-9-1-release\Pre-built.2\lib\x64\pthreadVC2.lib

On Windows, you should copy pthreads DLLs to C:\Windows, or add its path to your %PATH% environment variable.
After compiling HackRF library, you can build this repository (Simulink-MATLAB-HackRF)

It can be either compiled from source or you can use the provided Windows binary.
For compiling, go to the Simulink-MATLAB-HackRF folder in Matlab.
Type “mex -setup” in Matlab’s command windows and follow the required steps to setup the C/C++ compiler.
Right click on “make.m” and click on “Run”

If everything is OK, you should see messages about successful compilation.
Note that this project needs hackrf header files and libraries. On Mac, it’s already in the ‘/usr/local/include’ and ‘/usr/local/lib’
On Windows, the simplest method is creating two folders inside “Simulink-MATLAB-HackRF” directory: include and lib. Copy “hackrf.h” to include and “hackrf.lib” to “lib”.
Note that “hackrf.dll” should be also in the path.
To test, run the provided “hackrf_mscript_demo.m” in “demo” folder.
