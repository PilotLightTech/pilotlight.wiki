<h1 align="center">
  Pilot Light Build
</h1>

<p align="center">
The <b>pl-build</b> tool is a lightweight utility used to generate batch/bash build scripts.
</p>

<p align="center">
  <a href="#information">Information</a> •
  <a href="#documentation">Documentation</a> • 
  <a href="#api">API</a>
</p>

# Information

### Background
The **pl-build** tool is a part of the larger [Pilot Light](https://github.com/PilotLightTech/pilotlight) project. In this larger project, we do not have a "build system" per se. Instead we prefer to write batch/bash scripts that directly call the compiler (in a manner similar to Casey Muratori's [Handmade Hero](https://handmadehero.org/)). If this project was an end user product, this would be the end of it. However, this is not the case. It is meant to be easily extended through adding additional extensions and being used as a "pilot light" to start new projects. With this comes a couple issues. Extensions are meant to be cross platform, so users need the ability to easily add new binaries for all target platforms with minimal duplication. Users shouldn't need to be bash or batch scripting experts to build new targets for all platforms and shouldn't need to test the build scripts continuously on each platform. 

Another way of putting it, is we want to focus on what matters to build binaries. Ultimately this is just compiler & linker settings. We don't want to think about the differences in bash/batch syntax.

The idea is simple:

```mermaid
flowchart LR
    gen_build.py --> build_win32.bat
    gen_build.py --> build_linux.sh
    gen_build.py --> build_macos.sh
```

### Features

* entire system can be understood in an hour
* minimizes duplicated information
* generates standalone simple build scripts
* fine-grained control over compilation & linker settings
* supports hot reloading
* easily extended to add new platforms & compilers
* extremely light weight
* no preference on editor/IDE
* doesn't pretend different platforms don't exist

### High Level

The idea here is to create a single build script in python that is used to generate build scripts for different platforms/compilers.

Typical build scripts follow a similar pattern:
1. import core & backends
2. specify project
3. specify targets
4. specify configurations
5. specify platforms
6. specify compilers
7. apply settings
8. generate build scripts using backends

In code:
```python
import os
import pl_build.core as pl
import pl_build.some_backend as backend

with pl.project("project name"):

    # add project only settings here
   
    # add profiles here

    # add settings shared by all targets here

    with pl.target("target name", pl.TargetType.EXECUTABLE, False):

        # add settings shared by all this target's configurations here

        with pl.configuration("configuration name"):

            # add settings shared by all this configuration's platforms

            with pl.platform("platform name"):

                # add settings shared by all this platform's compilers

                with pl.compiler("compiler name"):
                    
                    # add settings

working_directory = os.path.dirname(os.path.abspath(__file__)) # where this python file is
backend.generate_build(working_directory + '/' + "build.sh")
```

It is worth noting there is a hierarchy relationship that is made obvious through the use of python context managers. This is also used to allow inheriting many settings if the settings are common across lower scopes. For example, if a source file `main.c` is used by all configurations, platforms, and compilers for a target, you can use `add_source_files("main.c")` once at the target scope. 

# API

### General Settings

The following settings can be set at any scope:

<details>
<summary>$${\color{rgb(180, 55, 76)}set\_output\_directory(directory)}$$</summary>
Sets the output directory of the final build script.

Example:
```python
pl.set_output_directory("../out")
```
</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}set\_output\_binary(binary)}$$</summary>
Sets the name of the output binary (do not include extension).

Example:

```python
pl.set_output_binary("pilot_light")
```
</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}set\_output\_binary\_extension(extension)}$$</summary>
Sets the output binary extension. If this is not set, the backend chooses an appropriate default:

For executables:
* Windows -> **exe**
* MacOS/Linux-> no extension

For dynamic libraries:
* Windows -> **dll**
* Linux -> **so**
* MacOS -> **dylib**

For static libraries:
* Windows -> **lib**
* Linux -> **a**
* MacOS -> **a**

Example:

```python
pl.set_output_binary_extension("dll")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_source\_files(*files)}$$</summary>
Adds source files.

Examples:

```python
pl.add_source_files("lib.c")
pl.add_source_files("../extensions/pl_extensions.c", "main.c")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_static\_link\_libraries(*libraries)}$$</summary>
Adds static link libraries.

The backend will handle appropriate flags for compiler/linker and other things like prepending "lib" for clang.

Example:

```python
pl.add_static_link_libraries("pthread")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_dynamic\_link\_libraries(*libraries)}$$</summary>
Adds dynamic link libraries.
The backend will handle appropriate flags for compiler/linker among other things.

Example:

```python
pl.add_dynamic_link_libraries("pthread")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_link\_frameworks(*frameworks)}$$</summary>
Adds frameworks for MacOS.

The backend will handle appropriate flags for compiler/linker among other things.

Example:

```python
pl.add_link_frameworks("Metal", "MetalKit", "Cocoa")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_definitions(*definitions)}$$</summary>
Adds preprocessor definitions. The backend will handle flags.

Example:

```python
pl.add_definitions("PL_METAL_BACKEND")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_compiler\_flags(*flags)}$$</summary>
Adds compiler flags. The backend does **NOT** handle flags. That is your responsibility.

Examples:

```python
pl.add_compiler_flags("-Wno-deprecated-declarations")
pl.add_compiler_flags("-std=c99", "-fmodules", "-ObjC", "-fPIC")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_linker\_flags(*flags)}$$</summary>
Adds linker flags. The backend does **NOT** handle flags. That is your responsibility.

Examples:

```python
pl.add_linker_flags("-incremental:no")
pl.add_linker_flags("-ldl", "-lm")
pl.add_linker_flags("-Wl,-rpath,/usr/local/lib")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_include\_directories(*directories)}$$</summary>
Adds include directories. The backend will handle flags.

Example:

```python
pl.add_include_directories("../examples", "../src")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_link\_directories(*directories)}$$</summary>
Adds link directories. The backend will handle flags.

Example:

```python
pl.add_link_directories("../out")
```

</details>

### Project Scope Only

The following settings can only be set at the project scope:

<details>
<summary>$${\color{rgb(180, 55, 76)}set\_hot\_reload\_target(target)}$$</summary>
When specified, only targets that are specified as hot reloadable will rebuild when the hot reload target is still running.

Example:

```python
pl.set_hot_reload_target("../out/pilot_light_test")
```

</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}add\_profile(...)}$$</summary>

Filter Arguments:
* _compiler_filter_ -> list of compilers or **None** for all compilers
* _platform_filter_ -> list of platforms or **None** for all platforms
* _configuration_filter_ -> list of configurations or **None** for all configurations
* _target_filter_ -> list of targets or **None** for all targets
* _target_type_filter_ -> list of target types or **None** for all target types

Setting Arguments:
* _definitions_ -> list of definitions
* _include_directories_ -> list of include directories
* _link_directories_ -> list of link directories
* _static_link_libraries_ -> list of static link libraries
* _dynamic_link_libraries_ -> list of dynamic link libraries
* _link_frameworks_ -> list of link frameworks
* _source_files_ -> list of source files
* _compiler_flags_ -> list of compiler flags
* _linker_flags_ -> list of linker flags
* _output_directory_ -> output directory
* _output_binary_extension_ -> output binary extension

This function adds settings if the current compiler/platform/configuration/target/target type either matches on of the filters or if the filter in that category is set to **None**.

### Examples
```python
# add compiler flags to anything that is using both "msvc" compiler
# and "debug" configuration
pl.add_profile(compiler_filter=["msvc"],
                    configuration_filter=["debug"],
                    compiler_flags=["-Od", "-MDd", "-Zi"])

# add definitions to anything that is either "msvc" or "gcc" compilers and "debug"
# or "release" configuration
pl.add_profile(configuration_filter=["debug", "release"], compiler_filter=["gcc", "msvc"],
                    definitions=["PL_VULKAN_BACKEND"])
```
</details>

### Compiler Scope Only

The following settings can only be set at the compiler scope:

<details>
<summary>$${\color{rgb(180, 55, 76)}set\_pre\_target\_build\_step(code)}$$</summary>
Inserts code before the current build step.
</details>

<details>
<summary>$${\color{rgb(180, 55, 76)}set\_post\_target\_build\_step(code)}$$</summary>
Inserts code after the current build step.
</details>

# Documentation

## Projects
Projects are the root scope used to contain all targets of the build.

## Targets
Targets represent an actual binary produced by the build. The context manager has 3 arguments for specifying the target type, whether or not the target is hot reloadable, and if the target should always be built.

The following types of targets are:
* `TargetType.EXECUTABLE` (default)
* `TargetType.STATIC_LIBRARY`
* `TargetType.DYNAMIC_LIBRARY`

If the target is specified as hot reloadable, it will rebuild even if the hot reload target is still running. If the target is not hot reloadable, it will only rebuild if the hot reload target is not running.

## Configurations
Configurations are used to specify different settings based on a configuration name. For example, configurations can be used to specify a release or debug build.

Configurations are controlled in the final build script like so:

```bash
./build_linux.sh # uses first config found by default
./build_linux.sh -c debug # uses 'debug' config
```

> [!NOTE]
> The first configuration encountered will be the default configuration.

## Platforms
Platforms are used to specify different settings & compilers based on a platform. This is used by the backends to generate the correct scripts. The current backends support the following platform types:
* "Windows"
* "Linux"
* "Darwin"

## Compilers
Compilers are used to specify different settings based on a compiler. This is used by the backends to generate the correct scripts. The current backends support the following compiler types:
* "msvc"
* "gcc"
* "clang"

> [!NOTE]
> The current backends each only support a single backend (Windows supports msvc, MacOS supports clang, and Linux supports gcc). We will add further support to the backends soon.

## Scopes
The context managers for projects, targets, configurations, and platforms form a hierarchy of scopes. Settings applied at a higher scope are inherited by lower scopes. Taking advantage of this feature reduces code duplication significantly and is encouraged. For example if a specific target has the source file `main.c` shared across all configurations, platforms, and compilers, you can just use `add_source_files("main.c")` once at the target scope instead of at each compiler scope (the lowest scope).

## Profiles
In the same spirit of _Scopes_, _Profiles_ aim to reduce code duplication. Instead of being scope based, _Profiles_ are filter based. You can apply settings across a project to anything that matches the filters. You can filter based on compiler, platform, configuration, target, and target type.

For example, if you wanted to apply a certain set of compiler and linker flags to anything using the "gcc" compiler and "debug" configuration you could do that:

```python
pl.add_profile(configuration_filter=["debug"], compiler_filter=["gcc"],
                    compiler_flags=["-std=gnu11", "-fPIC"],
                    linker_flags=["-ldl", "-lm"])
```

> [!NOTE]
> Setting a filter to **None** ignores that filter

## Backends
Under construction.