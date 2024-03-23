# Onyx Tutorial

This is a tutorial that will help you easily get started creating projects with Onyx.  
Before we get into the code, we need to set up our project.  

## Setup
The pre-compiled binaries provided are compiled with Visual Studio 2022 for x64 and Release mode, and therefore this setup is specific to Visual Studio. If you choose to compile yourself so you don't have to use VS, be sure to also compile or find pre-compiled binaries for GLFW and FreeType that fit your platform.

Create a new C++ project in Visual Studio. Again, this setup is specific to Visual Studio; you can do whatever you want but can still follow this setup loosely.  

We will need to set up the proper include and library directories, and specify what libraries we will be using.  
From the download, move/copy the include and lib directories to wherever you want in the solution. Go to the properties page for the project, and under C/C++ > General, enter the include path in Additional Include Directories. Do the same for Additional Library Directories under Linker > General. Then, under Linker > Input, in Additional Dependencies, add `opengl32.lib`, `glfw3.lib`, `freetype.lib`, and `onyx.lib`. It is also necessary to change your configuration to Release and x64.

If you aren't using VS then you probably know what you're doing, just set the include and lib directories as I have described and link those four libraries, however you may have compiled them.  

Now, to test, create a source file, and in the main method, enter:
```cpp
Onyx::ErrorHandler errorHandler(true, false);
Onyx::Init();

Onyx::Terminate();

return 0;
```

If everything was done right, the application should start and end with no errors. Don't worry, nothing fancy should have happened.