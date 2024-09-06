# Pilot Light Build

The **pl-build** tool is a lightweight utility used to generate batch/bash build scripts.

## Background
The **pl-build** tool is a part of the larger [Pilot Light](https://github.com/PilotLightTech/pilotlight) project. In this larger project, we do not have a "build system" per se. Instead we prefer to write batch/bash scripts that directly call the compiler (in a manner similar to Casey Muratori's [Handmade Hero](https://handmadehero.org/)). If this project was an end user product, this would be the end of it. However, this is not the case. It is meant to be easily extended through adding additional extensions and being used as a "pilot light" to start new projects. With this comes a couple issues. Extensions are meant to be cross platform so users need the ability to easily add new binaries for all target platforms with minimal duplication. Users shouldn't need to be bash or batch scripting experts to build new targets for all platforms and shouldn't need to test the build scripts continuously on each platform. 

Another way of putting it, is we want to focus on what matters to build binaries. Ultimately this is just compiler & linker settings. We don't want to think about the differences in bash/batch syntax.

The idea is simple:

```mermaid
flowchart LR
    gen_build.py --> build_win32.bat
    gen_build.py --> build_linux.sh
    gen_build.py --> build_macos.sh
```

## Features

* entire system can be understood in an hour
* minimizes duplicated information
* generates standalone simple build scripts
* fine-grained control over compilation & linker settings
* supports hot reloading
* easily extended to add new platforms & compilers
* extremely light weight
* no preference on editor/IDE
* doesn't pretend different platforms don't exist


## High Level

The idea here is to create a single build script in python that is used to generate build scripts for different platforms/compilers.

Typical build scripts follow a similar pattern:
1. import core & backends
2. create project
3. create targets
4. create configurations
5. specify platforms
6. specify compilers
7. apply settings
8. generate build scripts using backends

In code:
```python
import os
import pl_build.core as pl
import pl_build.backend_win32 as win32
import pl_build.backend_linux as linux
import pl_build.backend_macos as apple

with pl.project("project name"):

    # project only settings here
    #pl.set_hot_reload_target("path to hot reload target")

    # project wide common settings
    #pl.set_output_directory(...)
    #pl.set_output_binary_extension(...)
    #pl.set_output_binary(...)
    #pl.add_source_files(...)
    #pl.add_definitions(...)
    #pl.add_static_link_libraries(...)
    #pl.add_dynamic_link_libraries(...)
    #pl.add_include_directories(...)
    #pl.add_link_directories(...)
    #pl.add_static_link_libraries(...)
    #pl.add_linker_flags(...)
    #pl.add_compiler_flags(...)
    
    with pl.target("target name", pl.TargetType.EXECUTABLE, False):

        # common to entire target for this project
        #pl.set_output_directory(...)
        #pl.set_output_binary_extension(...)
        #pl.set_output_binary(...)
        #pl.add_source_files(...)
        #pl.add_definitions(...)
        #pl.add_static_link_libraries(...)
        #pl.add_dynamic_link_libraries(...)
        #pl.add_include_directories(...)
        #pl.add_link_directories(...)
        #pl.add_static_link_libraries(...)
        #pl.add_linker_flags(...)
        #pl.add_compiler_flags(...)

        # default config
        with pl.configuration("configuration name"):

            # common to entire config for this target
            #pl.set_output_directory(...)
            #pl.set_output_binary_extension(...)
            #pl.set_output_binary(...)
            #pl.add_source_files(...)
            #pl.add_definitions(...)
            #pl.add_static_link_libraries(...)
            #pl.add_dynamic_link_libraries(...)
            #pl.add_include_directories(...)
            #pl.add_link_directories(...)
            #pl.add_static_link_libraries(...)
            #pl.add_linker_flags(...)
            #pl.add_compiler_flags(...)

            with pl.platform("platform name"):
                with pl.compiler("compiler name"):
                    #pl.add_link_frameworks(...)
                    #pl.set_pre_target_build_step(...)
                    #pl.set_post_target_build_step(...)
                    #pl.set_output_directory(...)
                    #pl.set_output_binary_extension(...)
                    #pl.set_output_binary(...)
                    #pl.add_source_files(...)
                    #pl.add_definitions(...)
                    #pl.add_static_link_libraries(...)
                    #pl.add_dynamic_link_libraries(...)
                    #pl.add_include_directories(...)
                    #pl.add_link_directories(...)
                    #pl.add_static_link_libraries(...)
                    #pl.add_linker_flags(...)
                    #pl.add_compiler_flags(...)

working_directory = os.path.dirname(os.path.abspath(__file__))
win32.generate_build(working_directory + '/' + "build_win32.bat", {"dev env setup" : True})
linux.generate_build(working_directory + '/' + "build_linux.sh")
apple.generate_build(working_directory + '/' + "build_macos.sh")
```

The above is also a useful template!

It is worth noting that the hierachy relationship is made obvious through the use of python context managers. This is also used to allow inheriting many settings if the settings are common across lower scopes. For example if multiple a source file `main.c` is used by all configurations, platforms, and compilers for a target, you can use `add_source_files("main.c")` once at the target scope. 

# Documentation

## Projects
Projects are the root scope used to contain all targets of the build. There are only a 2 functions specific to this scope:

<hr>

`set_hot_reload_target(target)`

When specified, only targets that are specified as hot reloadable will rebuild when the hot reload target is still running.

<hr>

`add_profile(...)`

Under construction.

<hr>

## Targets
Targets represent an actual binary produced by the build. There are currently no functions specific to this scope however the context manager has 2 args for specifying the target type and whether or not the target is hot reloadable.

The following types of targets are:
* `TargetType.EXECUTABLE` (default)
* `TargetType.STATIC_LIBRARY`
* `TargetType.DYNAMIC_LIBRARY`

If the target is specified as hot reloadable, they will rebuild even if the hot reload target is still running.

## Configurations
Configurations are used to specify different settings based on a configuration name. For example, configurations can be used to specify a release or debug build.

Configurations are controlled in the final build script like so:

```bash
./build_linux.sh # uses first config found by default
./build_linux.sh -c debug # uses 'debug' config
```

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

## Settings
The following settings can be applied at any scope and will be inherited by lower scopes:

<hr>

`set_pre_target_build_step(code)`

Under construction.

<hr>

`set_post_target_build_step(code)`

Under construction.

<hr>

`set_output_directory(directory)`

Under construction.

<hr>

`set_output_binary(binary)`

Under construction.

<hr>

`set_output_binary_extension(extension)`

Under construction.

<hr>

`add_source_files(*args)`

Under construction.

<hr>

`add_static_link_libraries(*args)`

Under construction.

<hr>

`add_dynamic_link_libraries(*args)`

Under construction.

<hr>

`add_link_frameworks(*args)`

Under construction.

<hr>

`add_definitions(*args)`

Under construction.

<hr>

`add_compiler_flags(*args)`

Under construction.

<hr>

`add_linker_flags(*args)`

Under construction.

<hr>

`add_include_directories(*args)`

Under construction.

<hr>

`add_link_directories(*args)`

Under construction.

<hr>

## Profiles
Under construction.

## Backends
Under construction.

## Graphics

In the figure below, you can visualize the scopes. Settings in green can be placed at any scope and will be inherited. Settings in red are just specified at the respective scope.
```mermaid
flowchart TD
    project --> targets
    targets --> configurations
    configurations --> platforms
    platforms --> compilers

    subgraph project
    tb0([hot reload target]):::red
    tb1([profiles]):::red
    end

    subgraph targets
    tc0([target type]):::red
    tc1([hot reloadable]):::red
    tc12([target name]):::red
    end

    subgraph configurations
    td12([config name]):::red
    end

    subgraph platforms
    te12([platform name]):::red
    end

    subgraph compilers
    tf14([compiler name]):::red
    tf13([pre build step]):::red
    tf15([post build step]):::red
    tf12([binary extension]):::red
    end

    subgraph settings
    direction LR
    tb2([output directory]):::green
    tb3>source files]:::green
    tb4>compiler flags]:::green
    tb5>linker flags]:::green
    tb6>static libs]:::green
    tb7>dynamic libs]:::green
    tb8>definitions]:::green
    tb9>include directories]:::green
    tb10>link directories]:::green
    tb11([output binary]):::green
    tb2 ~~~ tb3 ~~~ tb4 ~~~ tb11
    tb5 ~~~ tb6 ~~~ tb7
    tb8 ~~~ tb9 ~~~ tb10
    end

    compilers --> settings

    classDef red stroke:#ff0000
    classDef green stroke:#00ff00
```
