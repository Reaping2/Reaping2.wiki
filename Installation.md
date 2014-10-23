## Dependencies:

### Linux: 
run install_deps.sh from the maketools folder, or manually install the followinf libraries:
* libboost-all-dev
* glew-dev
* glfw3-dev
* glm-dev
* libogg-dev
* libvorbis-dev
* libpng-dev
* zlibc-dev
* portaudio19-dev
* libX11
* libXrandr
* libXi

### Windows:

install the following:
* boost ( http://sourceforge.net/projects/boost/files/boost-binaries/ )
* glew ( http://glew.sourceforge.net/ )
* glfw ( http://sourceforge.net/projects/glfw/files/glfw/3.0.4/ )
* glm ( http://glm.g-truc.net/0.9.5/index.html )
* libogg and libvorbis ( https://www.xiph.org/downloads/ , you'll have to compile from source )
* libpng ( http://www.libpng.org/pub/png/libpng.html , compile from source )
* zlib ( http://www.zlib.net/ )
* portaudio19 ( http://www.portaudio.com/docs/v19-doxydocs/compile_windows.html , compile from source )

( Of course it's not necessary to use the precompiled installers, it's encouraged to compile your own. Who knows what's in the precompiled stuff, anyway. )

As for libpng and portaudio it is recommended to use CMake for solution generation, as that assures automatic dependency detection, and you can specify the ZLIB include / library path instead of having to use a hardcoded one.

When in doubt, build multi-threaded dll and multi-threaded debug dll (/MD, /MDd) configurations.

After installation, you'll have to set up a few environment variables.
