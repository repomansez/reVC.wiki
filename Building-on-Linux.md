This wiki page shows how to build re3-unix on various Linux distros. Tested on x86, x86_64, arm64 architectures, and GCC 7.5.0, 8.3.0, clang 10.0 compilers. In case of issues, fill an issue on github to be reviewed by one of the re3-unix developers.

You need libraries and headers of;

    openal / libopenal-dev
    GLEW / libglew-dev (i386 unavailable on apt after Ubuntu 19.10)
    glfw / libglfw3-dev (min. 3.4 is required, i386 unavailable on apt after Ubuntu 19.10)
    libmpg123-dev

and compilers set up, i.e. for Ubuntu you should install build-essential.
Steps

    Run $ git clone --recursive https://github.com/xls69/re3-unix.git to clone the project to your PC

    Enter the newly created re3-unix directory;
        If you're on x86/x86_64, run $ ./premake5Linux --with-librw gmake2.
        If you're on i.e. arm/arm64, you need to build your own premake5 from source. Then you can proceed to running premake5 with --with-librw gmake2 arguments.

    Enter the build directory and run $ make help to see a help message with supported build configurations and architectures.

    Compile librw and re3-unix by running $ make config=(your configuration goes here). If you want you can change compiler with setting CC and CXX.

    In case you didn't copy some of the required gamefiles, copy all content from re3-unix/gamefiles/ to the game root directory

    (If you didn't set GTA_III_RE_DIR env. variable) Revisit the re3-unix directory, go to bin and find the appropriate re3 binary you just compiled, and copy it to your game folder with GTA3 inside

    Play the game by running $ ./re3
