
# Building
The build process for _Pilot Light_ is simple and will stay that way. We **do not** use a build system. You can use whatever editor or IDE you want. We prefer to use [Visual Studio Code](https://code.visualstudio.com) which in our opinion provides the most uniform experience across multiple platforms.

If you are using **Visual Studio Code**, run `python setup.py` from terminal to generate the _.vscode_ folder we use and continue to the appropriate operating system section below.

## Windows

### Requirements
* [git](https://git-scm.com)
* [Vulkan SDK](https://www.lunarg.com/vulkan-sdk/)
* [Visual Studio 2019](https://visualstudio.microsoft.com/vs/) or greater (just for the toolchain) with the following workflows:
  * Desktop development with C++
  * Game development with C++

### Instructions
From within a local directory, enter the following commands in your terminal:
```bash
git clone --recursive https://github.com/pilot-light/pilotlight
cd pilotlight/scripts
python gen_build.py
python download_assets.py
cd ../src
build.bat
```
Binaries will be in _pilotlight/out/_.

## Linux

### Requirements
* [git](https://git-scm.com)
* [Vulkan SDK](https://www.lunarg.com/vulkan-sdk/)
* libx11-dev (`sudo apt install libx11-dev`)
* libxkbcommon-x11-dev (`sudo apt install libxkbcommon-x11-dev`)
* libx11-xcb-dev (`sudo apt install libx11-xcb-dev`)

### Instructions
From within a local directory, enter the following commands in your terminal:
```bash
git clone --recursive https://github.com/pilot-light/pilotlight
cd pilotlight/scripts
python3 gen_build.py
python3 download_assets.py
cd ../src
chmod +x build.sh
./build.sh
```
Binaries will be in _pilotlight/out/_.

## MacOS

### Requirements
* [git](https://git-scm.com)
* [Vulkan SDK](https://www.lunarg.com/vulkan-sdk/)
* **Xcode**

### Instructions
From within a local directory, enter the following commands in your terminal:
```bash
git clone --recursive https://github.com/pilot-light/pilotlight
cd pilotlight/scripts
python3 gen_build.py
python3 download_assets.py
cd ../src
chmod +x build.sh
./build.sh
```
Binaries will be in _pilotlight/out/_.
