## Dependencies:

### Linux: 
run install_deps.sh from the maketools folder, or manually install the following libraries:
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
* xorg-dev

You might have to update boost and glm to a newer version than available in your distro's repository.

### Windows:

install the following:
* boost ( http://sourceforge.net/projects/boost/files/boost-binaries/ , 32bit recommended, a few symbols aren't found in 64bit, and I don't know windows well enough / can't be arsed to meddle with windows to figure out why )
* glew ( http://glew.sourceforge.net/ )
* glfw ( http://sourceforge.net/projects/glfw/files/glfw/3.0.4/ )
* glm ( http://glm.g-truc.net/0.9.5/index.html )
* libogg and libvorbis ( https://www.xiph.org/downloads/ , you'll have to compile from source )
* libpng ( http://www.libpng.org/pub/png/libpng.html , compile from source )
* zlib ( http://www.zlib.net/ )
* portaudio19 ( http://www.portaudio.com/docs/v19-doxydocs/compile_windows.html , compile from source )
* enet ( http://enet.bespin.org/Downloads.html , compile from source (upgrade from .dsp) )

( Of course it's not necessary to use the precompiled installers, it's encouraged to compile your own. Who knows what's in the precompiled stuff, anyway. )

As for libpng and portaudio it is recommended to use CMake for solution generation, as that assures automatic dependency detection, and you can specify the ZLIB include / library path instead of having to use a hardcoded one.

When in doubt, build multi-threaded dll and multi-threaded debug dll (/MD, /MDd) configurations.

After installation, you'll have to set up a few environment variables:

`BOOST_INCLUDEDIR=c:\local\boost_1_55_0\`

`BOOST_LIBRARYDIR=c:\local\boost_1_55_0\lib64-msvc-9.0\`

`GLEW_INCLUDEDIR=c:\local\glew-1.11.0\include\`

`GLEW_LIBRARYDIR=c:\local\glew-1.11.0\lib\Release\Win32\`

`GLFW_INCLUDEDIR=c:\local\glfw-3.0.4.bin.WIN64\include\`

`GLFW_LIBRARYDIR=c:\local\glfw-3.0.4.bin.WIN64\lib-msvc110\`

`GLM_INCLUDEDIR=c:\local\glm\`

`LIBOGG_INCLUDEDIR=c:\local\libogg-1.3.2\include\`

`LIBOGG_LIBRARYDIR=c:\local\libogg-1.3.2\win32\VS2008\Win32\Release\`

`LIBVORBIS_INCLUDEDIR=c:\local\libvorbis-1.3.4\include\`

`LIBVORBIS_LIBRARYDIR=c:\local\libvorbis-1.3.4\win32\VS2008\Win32\Release\`

`PNG_INCLUDEDIR=c:\local\lpng1612\`

`PNG_LIBRARYDIR=c:\local\lpng1612\build\Release\`

`PORTAUDIO_CMAKE_INCLUDEDIR=c:\local\portaudio\cmakebuild\`

`PORTAUDIO_INCLUDEDIR=c:\local\portaudio\include\`

`PORTAUDIO_LIBRARYDIR=c:\local\portaudio\cmakebuild\RelWithDebInfo\`

`ZLIB_INCLUDEDIR=c:\local\zlib\include\`

`ZLIB_LIBRARYDIR=c:\local\zlib\lib\`

`ENET_INCLUDEDIR=c:\local\enet-1.3.12\include\`

`ENET_LIBRARYDIR=c:\local\enet-1.3.12\Release\`

(The paths used are only an example. Adapt them according to your own setup.)

PORTAUDIO_CMAKE_INCLUDEDIR is the directory containing `options_cmake.h` generated when (and if) you used CMake to build portaudio. If you didn't use cmake, then omit it.

### Troubleshooting
* Internal error in cl exe in glm: ms compilers suck major donkeyballs. switch to a real operating system. if you're fixated upon using that shitbucket they call a compiler, try downgrading glm to 0.9.4.

* still won't link: use build_dependencies and configure the environment variables to use the libs under deps.