This is how I compile Mac OS using M1 CPU.
## Requirements
A Mac computer supporting OpenGL 3.3 and above.

Mac OS X 11.0 Big Sur and above (This is for ARM based only but if you're looking for Intel one it will be [here](https://zandronum.com/download))

Xcode 12.1 and above, the latest one is available [here](https://developer.apple.com/xcode/) (requires free registration)

Xcode Command Line Tools, which contains the compilers and git tools

Homebrew (this must be installed after Xcode Command Line Tools)

CMake 2.4 or later, available [here](https://cmake.org/download/)

libjpeg FluidSynth, OpenAL-Soft, libsndfile, mpg123, openssl (for playing multiplayer) and SDL (note that OpenAL-Soft is different from the OpenAL framework already provided by Apple, not compatible with Zandronum).

## Installing depencies
In case you don't have Xcode Command Line Tools, this can be installed with this command line on the terminal:

`xcode-select --install`

For Homebrew, just follow the instructions at Install Homebrew section [Here](https://brew.sh/).

To install the jpeg and other packages, copy and paste the following to the terminal:

`brew install jpeg-turbo fluid-synth openal-soft libsndfile mpg123 openssl`

If in your Homebrew enviroment the package jpeg is already installed, then jpeg-turbo can be omitted, as it's equivalent.

## Compiling
You can either grab it [here](https://github.com/doomjoshuaboy/zandronum-1), or install through brew:

`brew install git`.

And then:

`git clone https://github.com/doomjoshuaboy/zandronum-1 zandronum`

When you run the CMake application, you will be greeted with a window asking for a source code path and a build directory. It is recommended that the build directory is created inside the source code.

After you click Configure, select the Unix Makefiles option and you will end up having to tell CMake where the sound libraries are located, so some options must be changed (you may need to switch to advanced view to see these options). First, enable NO_FMOD and click Configure again, then change the OPENAL_INCLUDE_DIR entry to /usr/local/opt/openal-soft/include/ and the OPENAL_LIBRARY one to /usr/local/opt/openal-soft/lib/libopenal.dylib . Last step in case you need the compatibility with OSX 11.0: set CMAKE_OSX_DEPLOYMENT_TARGET to "11.0".


After all of this, click "Configure" one more time and you click "Generate".

Open a terminal and cd to the build directory. Type `make` or `make -j6` (it compiles depends on threads) to compile. Assuming everything was done correctly you should have a working Zandronum application bundle.