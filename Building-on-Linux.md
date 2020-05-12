Tested on GCC 7.5.0.

You need i386 libraries/headers of;
- openal / libopenal-dev
- GLEW / libglew-dev (i386 unavailable on apt after Ubuntu 19.10)
- glfw / libglfw3-dev (min. 3.3 is required, i386 unavailable on apt after Ubuntu 19.10)
- libsndfile1-dev (*Caution:* install this before libmpg123-dev)
- libmpg123-dev

Steps:
- Make sure you completed the steps in **Preparing the environment for building** section of Readme.
- Run `./premake5Linux --with-librw gmake2` on re3 directory.
- `cd build`, run `make config=debug_linux-x86-librw_gl3_glfw-oal`
- Copy the `elf` file from `bin/linux-x86-librw_gl3_glfw-oal/Debug` directory to your GTA3 directory, run and voila!

You can expect poor performance if you're not using Nvidia/AMD drivers. (At least it was in my case with my iGPU)

Struct sizes are different then on Windows, so don't enable validating struct sizes. Needlesly to say, your previous savegames will be incompatible.

*Not so important:* You may consider enabling ONE_THREAD_PER_CHANNEL on CdStreamPosix.cpp, if you use SSD/Flash memory.
