You need i386 libraries/headers of;
- openal / libopenal-dev
- GLEW / libglew-dev (i386 unavailable on apt after Ubuntu 19.10)
- glfw / libglfw3-dev (min. 3.3 is required, i386 unavailable on apt after Ubuntu 19.10)
- libsndfile1-dev (*Caution:* install this before libmpg123-dev)
- libmpg123-dev

You may consider enabling ONE_THREAD_PER_CHANNEL on CdStreamPosix.cpp, if you use SSD/Flash memory.

Struct sizes are different then on Windows, so don't enable validating struct sizes. Needlesly to say, your previous savegames will be incompatible.

To be continued