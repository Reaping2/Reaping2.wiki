## Dependencies:

### Linux: 

* Using bundled dependencies:
```
cmake -Hdeps -Bbuild-deps -DUSE_BUNDLED_DEFAULT=on
cmake --build build-deps
```

* Using packages from your distribution:

Install the following (**Ubuntu / Debian**):

```
sudo apt-get install libglfw3-dev zlibc libpng12-dev libogg-dev libvorbis-dev libasound2-dev portaudio19-dev libglew-dev libglm-dev libxrandr-dev libxi-dev libenet-dev
```

As of Ubuntu 15.10 (the latest release at the time of writing this), the highest boost version is 1.58, but we need newer. The easiest way is to use the [bundled boost](#more-configuration-for-bundled-dependencies) version from `deps/`:

```
# Note: on Linux the dependencies are not enabled by default, so the following will build _only_ boost
cmake -Hdeps -Bbuild-deps -DUSE_BUNDLED_BOOST=on
cmake --build build-deps
```

### Windows:

Only a few of the dependencies have pre-compiled binaries for windows, but even if an installer exists in some cases, it's a bit of a pain to get them one by one and ensure CMake finds them.

Therefore the recommended way is to use the [bundled dependencies](#more-configuration-for-bundled-dependencies) under `deps/` to compile all of them in one go (and this way it's also easier to ensure that they are compiled with the same MSVC version).

```
cmake -Hdeps -Bbuild-deps
cmake --build build-deps
```

## Reaping2 build instructions

If all dependencies are available, compiling Reaping2 itself should be as simple as

```
mkdir build
cd build
cmake ..
make
```

## More configuration for bundled dependencies

A separate (from the main folder) CMake project is available under `deps/`, which includes scripts to build all dependencies using the CMake ExternalProject module.

The following noteworthy options/parameters are used by this project:

* `USE_BUNDLED_DEFAULT`
  * Sets the default value for the `USE_BUNDLED_<DependencyName>` options. If not set, this is `ON` for WIN32 systems, and `OFF` for others. Explicitly setting the option for a dependency will take precedence.
* `USE_BUNDLED_BOOST`
* `USE_BUNDLED_GLEW`
* `USE_BUNDLED_GLFW`
* `USE_BUNDLED_GLM`
* `USE_BUNDLED_LIBOGG`
* `USE_BUNDLED_LIBVORBIS`
* `USE_BUNDLED_ZLIB`
* `USE_BUNDLED_LIBPNG`
* `USE_BUNDLED_PORTAUDIO`
* `USE_BUNDLED_ENET`
  * These options toggle whether a specific dependency should be included in the build.
* `REAPING2_DEPS_INSTALL_DIR`
  * Default value: `deps/../local`. This is the root location where the headers and libraries are copied. **Note:** the same parameter is used by the Reaping2 CMake project (with the default value pointing to the same location) - if set, the path is used when searching for the dependent packages.
