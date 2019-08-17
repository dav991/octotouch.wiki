1. Dependencies need to be installed:
* cmake
* gtkmm-3.0
* libconfig++
* boost
* cpprestsdk (On raspbian the version repository is new enough to be used directly. On other linux distros need the latest version from https://github.com/microsoft/cpprestsdk. The version available in repos is an older one that doesn't allow the threadpool size to be set).
* OpenSSL
* X-server

2. Clone the repository

`git clone https://github.com/dav991/octotouch.git`

`cd octotouch`

3. Create a build directory and run cmake

`mkdir build`

`cd build`

`cmake .. `

`make`

4. Edit octotouch.cfg

You will need to put the hostname of the octoprint instance, the api key, the snapshot url and the display resolution in the octotouch.cfg from the build folder.

5. Run the program.

If you build it on the raspberry pi  with the touchscreen connected without the window manager started use:

`./start_xinit.sh`

If you build it on a linux machine just to have a look or you are in a window manager on the raspberry pi run the binary directly:

'./octotouch'