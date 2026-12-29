# conan

## Install
```
# Linux
## create virtual environment
cd $HOME/dev
python3 -m venv conan-python-venv
## option 1: install in sourced venv
source conan-python-venv/bin/activate
pip install conan|conan==2.26.2
pip show conan
conan version
deactivate
## option 2: install with pip in venv
$HOME/dev/conan-python-venv/bin/pip install conan|conan==2.26.2
$HOME/dev/conan-python-venv/bin/conan version

# Windows
## create virtual environment
cd C:\dev
where python
python -m venv <project>-win-conan-python-venv
## install in sourced venv
C:\dev\<project>-win-conan-python-venv\Scripts\activate.bat
# C:\dev\<project>-win-conan-python-venv\Scripts\Activate.ps1
where python
### C:\dev\<project>-win-conan-python-venv\Scripts\python.exe
## upgrade pip
python -m pip install --upgrade pip
## install conan
pip install "conan>=1.64.0"
pip show conan
where conan
### C:\dev\<project>-win-conan-python-venv\Scripts\conan.exe
### C:\Users\<user>\AppData\Roaming\Python\Python313\Scripts\conan.exe
conan version
python3 -m pip install pip-system-certs
```

## Files

- $HOME/.conan2/global.conf
- $HOME/.conan2/remotes.json

## Variables
```
export CONAN_CACERT_PATH=/path/to/certifi/cacert.pem
set CONAN_CACERT_PATH=C:\path\to\certifi\cacert.pem
```

## version
```
conan version
conan --version # short version
```

## config
```
conan config list
conan config home
conan config install .
```

```
cat $HOME/.conan2/global.conf

# Core configuration (type 'conan config list' to list possible values)
# e.g, for CI systems, to raise if user input would block
# core:non_interactive = True
# some tools.xxx config also possible, though generally better in profiles
# tools.android:ndk_path = my/path/to/android/ndk
# Linux
core.net.http:cacert_path=/etc/ssl/certs/ca-certificates.crt
# Windows
core.net.http:cacert_path={{conan_home_folder}}\cacert.pem
```

## remote
```
conan remote list
conan remote add artifactory https://<artifactory-base-url>/artifactory/api/conan/artifactory
conan remote login <remote-name>|artifactory <username> -p <password>
conan remote update <remote-name> [--url="<remote-url>"] [--insecure]
```

## remove
```
conan remove "*" -c
```

## export
```
# copies recipe into cache, source(), build() and package() are not executed
conan export . [<username>/<channel-name>]
```

## install
```
# resolve and install dependencies for preparation of build (make, cmake)
conan install . | <work-dir> [-r <remote-name>] [-o tests=True] [-pr:a <profile-name>] [--build=missing] [-deployer-package=*] [--envs-generation=false]
conan install . -of build.release -o tests=True -r artifactory -pr:a gcc13-cpp20-rel [-b missing | --build=missing] [--cli-args="VERBOSE=1"]
conan install . -of build.win.math.debug -o tests=True -r artifactory -pr:a vs17-cpp20-dbg [-b missing]
```

## build
```
# executes build()
conan build . -of build.release -o tests=True -r artifactory -pr:a gcc13-cpp20-rel [--lockfile .\conan-lx.lock]
conan build . -of build.release -o tests=True -r artifactory -pr:a gcc13-cpp20-rel-ubuntu [--lockfile .\conan-lx.lock]
conan build . -of build.win.math.debug -o tests=True -r artifactory -pr:a vs17-cpp20-dbg [-s compiler.update=4] [-c tools.cmake.cmaketoolchain:generator="Ninja"] [--lockfile .\conan-win.lock]
```

## create
```
# create = export + install + build + package
# exports recipe and runs source(), build() and package()
conan create . [<username>/<channel-name>]
conan create . --build=missing [--version=1.x.y]
```

## export-pkg
```
# export and store package in cache
# build() is not executed
conan export-pkg . | <work-dir> [<username>/<channel-name>] [--package-folder=/absolute/path/to/build_output] [-s build_type=Release -s compiler=gcc -s compiler.version=13] [-pr:a <profile-name>] [--lockfile conan.lock] [--lockfile-out conan.lock] [--settings:host=os=Linux]
```

## remove
```
# resolve
# ERROR: Pkg '<pkg-name>/<pkg-version>:<id>' folder must exist: $HOME\.conan2\p\<libxyz>-<hash>\p
conan remove "<pkg-name>/<pkg-version | *>"
```

## Profiles
```
conan profile detect

cat $HOME/.conan2/profiles/gcc13-cpp20-rel

[settings]
os=Linux
arch=x86_64
compiler=gcc
compiler.version=13
compiler.cppstd=gnu20
compiler.libcxx=libstdc++11
build_type=Release
[options]
#with_mongodb=False
[conf]
#tools.build:jobs=1
#tools.build:exelinkflags=['-lresolv']
#tools.build:sharedlinkflags=['-lresolv']
#tools.cmake.cmaketoolchain:user_toolchain=["/tmp/resolv.cmake"]
##tools.cmake.cmaketoolchain:generator_init_variables={"CMAKE_VERBOSE_MAKEFILE": "ON"}
#tools.cmake.cmaketoolchain:extra_variables={"CMAKE_VERBOSE_MAKEFILE": "ON"}

cat $HOME/.conan2/profiles/vs17-cpp20-dbg

[settings]
os=Windows
arch=x86_64
compiler=msvc
compiler.version=194
compiler.update=2
compiler.cppstd=20
compiler.runtime=static
compiler.runtime_type=Debug
build_type=Debug
[options]

cat $HOME/.conan2/profiles/vs17-cpp20-dbg-x86-md
[settings]
os=Windows
arch=x86
compiler=msvc
compiler.version=194
compiler.update=4
compiler.cppstd=20
compiler.runtime=dynamic
compiler.runtime_type=Debug
build_type=Debug
[options]
```

## CMake
```
cat /tmp/resolv.cmake
# resolv.cmake

#set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -lresolv")
#set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -lresolv")
#set(CMAKE_MODULE_LINKER_FLAGS "${CMAKE_MODULE_LINKER_FLAGS} -lresolv")

link_libraries(resolv)
```

## Errors

### Fatal Python error: Failed to import encodings module
```
# conan version or pip list
Could not find platform independent libraries <prefix>
Fatal Python error: Failed to import encodings module
Python runtime state: core initialized
ModuleNotFoundError: No module named 'encodings'

Current thread 0x00006fe8 (most recent call first):
  <no Python frame>

# solution:
reinstall Python (where python) and Conan (where conan)
```
