You need i386 libraries/headers of;
- openal
- GL (comes alongside glfw on apt)
- GLEW (i386 unavailable on apt after Ubuntu 19.10)
- glfw (min. 3.3 is required, i386 unavailable on apt after Ubuntu 19.10)

You may consider enabling ONE_THREAD_PER_CHANNEL on CdStreamPosix.cpp, if you use SSD/Flash memory.

To be continued