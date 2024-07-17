# Onyx - Build
This is a detailed guide on how to install and build Onyx by compiling yourself via CMake. Make sure you have CMake installed.

First, clone the repository to some folder: `git clone https://github.com/jopo86/onyx.git <dir>`

Open the new folder in a terminal or VSCode or whatever you want to get ready to build it. But first, there are four other dependencies we must build. I will add these as submodules soon, but for now we need to build each of them. One of the dependencies does not use CMake and only has a Unix Makefile, so you will have to use Linux or Windows with WSL.  

First, we will build GLFW. Clone GLFW to some folder: `git clone https://github.com/glfw/glfw.git <dir>`. From the folder it was cloned to, create a build folder and CD to it. From the build folder, create CMake files. I'm going to use MinGW makefiles (if on Linux use `Unix Makefiles`): `cmake -G "MinGW Makefiles" ../`. Then build: `cmake --build .`. Now you should have `libglfw3.a` in the build folder (it may be stuck under a `src` folder, GLFW does that for some reason, you can find it I believe in you). Copy `libglfw3.a` and paste it into the `lib` directory where you cloned Onyx to.  

Next, we will build FreeType. Go to this [SourceForge link](https://sourceforge.net/projects/freetype/files/) and download the latest version. After unzipping, enter the folder and do exactly the same as before - create a build folder, create CMake files, build. Then copy and paste `libfreetype.a` into the `lib` directory where you cloned Onyx to.  

Unfortunately, FreeType depends on two other libraries, so we have to install those two. The first is zlib, which can be downloaded (direct download) from [here](https://www.zlib.net/zlib131.zip). Same process, make the build folder, blah blah blah, copy `libzlib.a` (may be `libz.a`) to the `lib` dir.  

The final library that FreeType depends on is BZip2 which, like I said, does not use CMake, so we have to use its pre-made Makefile - it worked for me, hope it will for you too. [Direct Download](https://sourceware.org/pub/bzip2/bzip2-latest.tar.gz) The folder has a `Makefile` in it, so either on Linux or WSL, run `make` and hope for the best. Its makefile does give you some info along the way. Once that is finished, you should have a `libbz2.a` (I believe not in its own directory, instead piled with everything else) that you can copy and paste to you know where.  

Great, we're done with the dependencies! Now we can get back to Onyx, navigate to the build folder (or create one if it is no longer included on the repo), generate CMake files once again (either MinGW or Unix makefiles) with `cmake -G "MinGW Makefiles" ../`, and then build with `cmake --build .`. Now you can run `./test` (or `test.exe` for Windows, not WSL) and should see the demo run!  

To use the library, you just need to include it and all the other includes, and link it and all the other libraries which you should have compiled now.  