## Table of Contents

* [Potential Reviewers](#potential-reviewers)
* [Status](#status)
  * [Legend](#status-legend)
  * [Core](#core)
  * [Extensions](#extensions)
  * [Libraries](#libraries)
* [Extension Interdependencies](#extension-interdependencies)

## Potential Reviewers
Before comfortably marking many of the existing APIs as **1.0**, we'd like to get more eyes on them. At the moment the priority is **NOT** new features or implementation details. Many of these APIs are extremely minimal and that's on purpose and can be added to later.

### Extendable
The 1st priority of these reviews is ensuring the APIs going into **1.0** do not box us in. An example of this could be something like this:

```c

// initial design
plShaderModule pl_compile_glsl(const char* pcShader, const char* pcEntryFunc, bool bIncludeDebugInfo);

// better design
plShaderModule pl_compile_glsl(const char* pcShader, const char* pcEntryFunc, plShaderOptions*);
```

In this particular case, some obvious thought into the compiling shaders would have quickly revealed many additional parameters you may or may not want to add in the future. With the initial design, you would be forced to either break the API or add additional functions (further complicating the API). A better design in this case would be to pack options into a struct so additional members could be added in the future. This is **not** to say we should just have this apply to every function. Simplicity plays an important factor and if there truly is no foreseeable reason to need more parameters, then choose the simpler API.

The "tools" for adding additional functionality looks something like this (in order of preference):
1. Add additional flags 
2. Add additional members to descriptor/options parameter
3. Add "extended" version function with new parameters `pl_compile_glsl_ext(...)`
4. Add new function
These are in order of preference.

### Compacting

Another thing to consider is "compacting" an API. For example:

```c
// typical memory allocation functions
void* pl_alloc(size_t);          // allocate new memory
void  pl_free(void*);            // free memory
void* pl_realloc(void*, size_t); // reallocate memory
```
If you spent some time considering this API, you'd realize the API can be simplified to just the `pl_realloc(...)`. For reallocations, just use the function like expected. To free memory, pass in the pointer and a size of 0. To allocator for the first time, just pass **NULL** for the data and a size > 0:

```c
// allocate new memory
int* iData = pl_realloc(NULL, 1024);

// reallocate memory
iData = pl_realloc(iData, 2048);

// free memory
pl_realloc(iData, 0);
```

This is a more compact design. For users who prefer the less compact design, that can easily be created on top with either macros, inline functions, or regular functions.

More examples will be added. Please open an issue to discuss any review items.

## Status

### Status Legend
The status symbols found below will be used throughout this document, but I will further explain them here.

| Symbol | Description | Notes |
| ------ | ----------- | ----- |
| ✔️ | 1.0 | API is stable (will not be broken) but can be added to |
| 🟢 | Review Needed | Candidate for 1.0. Just need more eyes on the API |
| 🟡 | Beta | Most of the API is stable but there are known changes needed |
| 🔴 | Active Development | API is under active development and subject to frequent changes |
| :memo: | Documentation Needed | This doesn't hold up 1.0 |
| :traffic_light: | Tests Needed | This doesn't hold up 1.0 |

### Core
The _**Core**_ of _Pilot Light_ is very small and entirely contained in the [src](https://github.com/PilotLightTech/pilotlight/tree/master/src) directory.
The _**Core**_ APIs are split into 2 categories. The _**Base**_ category APIs are provided in the [_pilotlight.h_](https://github.com/PilotLightTech/pilotlight/tree/master/src/pilotlight.h) header file and are **required** by any _Pilot Light_ application. The **_OS_** category APIs are optional and provided by the [_pl_os.h_](https://github.com/PilotLightTech/pilotlight/tree/master/src/pl_os.h) header file. The current status of these APIs can be found in the table below:

| | API | Status | Description |
| ---- | --- | ------ | ----------- |
| Base | | | platform agnostic systems |
| | API Registry | ✔️ :memo: :traffic_light: |
| | Data Registry | 🟡 :memo: :traffic_light: |
| | IO | 🟡 :memo: :traffic_light: | keyboard + mouse + event input/output |
| OS | | | provided by OS backends |
| | Window | 🟢 :memo: :traffic_light: | OS windowing |
| | Library | 🟢 :memo: :traffic_light: | shared library loading (dlls/so files) |
| | File | 🟢 :memo: :traffic_light: | simple file IO |
| | UDP | 🟢 :memo: :traffic_light: | UDP API |
| | Threads | 🟢 :memo: :traffic_light: | basic thread & synchronization primitives |
| | Atomics | 🟡 :memo: :traffic_light: | basic atomic primitives |

### Extensions
If some functionality can be an extension, then it should be. Most of the real work is put into the extensions which are found in the [extensions](https://github.com/PilotLightTech/pilotlight/tree/master/extensions) directory.
The _**Standard**_ extensions are those included directly in the _Pilot Light_ code base.
The current status of the APIs provided by these extensions can be found in the table below:

| Extension | API | Status | File | Description |
| --------- | --- | ------ | ---- | ----------- |
| Image | | 🟢 :memo: :traffic_light: | [pl_image_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_image_ext.h) | image loading |
| Stats | | 🟢 :memo: :traffic_light: | [pl_stats_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_stats_ext.h) | statistics |
| Rect Pack | | 🟢 :memo: :traffic_light: | [pl_rect_pack_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_rect_pack_ext.h) | rectangle packing |
| Job | | 🟢 :memo: :traffic_light: | [pl_job_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_job_ext.h) | basic job system |
| Model Loader | | 🟡 :memo: | [pl_model_loader_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_model_loader_ext.h) | model loaders |
| GPU Allocators | | 🟡 :memo: :traffic_light: | [pl_gpu_allocators_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_gpu_allocators_ext.h) | GPU allocators |
| Shader | | 🟢 :memo: :traffic_light: | [pl_shader_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_shader_ext.h) | shader compiling |
| Draw | | 🟢 :memo: :traffic_light: | [pl_draw_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_draw_ext.h) | 2D/3D drawing |
| UI | | 🟡 :memo: :traffic_light: | [pl_ui_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_ui_ext.h) | debug UI |
| Resource Manager | | 🔴 :memo: :traffic_light: | [pl_resource_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_resource_ext.h) | resource manager |
| Renderer | | 🔴 :memo: | [pl_ref_renderer_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_ref_renderer_ext.h) | reference renderer |
| Graphics | | | [pl_graphics_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_graphics_ext.h) | graphics API abstraction over Vulkan & Metal 2.0 |
| | Graphics | 🟡 :memo: | 
| | Device | 🟡 :memo: | | GPU abstraction for resource creation |
| ECS | | | [pl_ecs_ext.h](https://github.com/PilotLightTech/pilotlight/blob/master/extensions/pl_ecs_ext.h) |
| | ECS | 🟡 :memo: :traffic_light: | | entity component system |
| | Camera | 🟢 :memo: :traffic_light: | | camera functionality |

### Libraries
The _**Libraries**_ are referring to the [STB](https://github.com/nothings/stb) style libraries found in the [libs](https://github.com/PilotLightTech/pilotlight/tree/master/libs) directory. These are completely standalone libraries. The status of this can be seen below:

| Library | Status | File | Description |
| ------- |------- | ---- | ----------- |
| Data Structures | 🟢 :memo: :traffic_light: | [pl_ds.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_ds.h) | minimal data structures |
| JSON | 🟢 :memo: :traffic_light: | [pl_json.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_json.h) | JSON parser |
| Log | 🟡 :memo: :traffic_light: | [pl_log.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_log.h) | logger |
| Math | 🟢 :memo: :traffic_light: | [pl_math.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_math.h) | math |
| Memory | 🟡 :memo: :traffic_light: | [pl_memory.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_memory.h) | memory allocators |
| Profiler | 🟡 :memo: :traffic_light: | [pl_profile.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_profile.h) | profiler |
| STL | 🟢 :memo: :traffic_light: | [pl_stl.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_stl.h) | STL File parser |
| String | 🟢 :memo: :traffic_light: | [pl_string.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_string.h) | string utilities |
| Testing | 🟢 :memo: | [pl_test.h](https://github.com/PilotLightTech/pilotlight/blob/master/libs/pl_test.h) | minimal testing library |

## Extension Interdependencies
From an API standpoint, most of the extensions are standalone. However, it is worth noting that some of their internal implementations do have interdependencies. Extensions are meant to be built upon by users however we do try to minimize interdependencies internally. For reference, the current interdependencies can be seen in the graph below:

```mermaid
flowchart BT
    stats((stats))
    image((image))
    job{job}
    ecs(ECS)
    graphics{graphics}
    ui(ui)
    draw(draw)
    shader(shader)
    renderer([renderer])
    resource(resource)
    gpu(GPU allocators)
    model(model loader)
    os[(OS)]

    stats ------> renderer
    image ------> renderer
    gpu ----> renderer
    ui --> renderer

    os -.-> job
    os -.-> graphics
    os -.-> model
    os -.-> renderer


    job --> renderer
    job --> ecs
    

    graphics --> shader
    graphics --> draw
    graphics --> gpu
    graphics --> resource

    shader --> draw
    shader --> renderer

    draw --> ui
    draw --> renderer
    
    ecs ----> renderer
    ecs --> model

    resource ----> renderer
    resource --> model
```

Some notes about the above graph:
* All extensions depend on **_Core_** APIs. We do not show this.
* Some extensions depend on OS provided APIs. This is shown since those APIs are considered optional.
* Some extensions that aren't currently used by other extensions are not shown.

This can also be visualized somewhat as layers:

```mermaid
flowchart BT
    subgraph Libraries
        direction LR
        ds[[Data Structures]]
        json[[JSON]]
        log[[Log]]
        math[[Math]]
        mem[[Memory Allocators]]
        profile[[Profiler]]
        stl[[STL Parser]]
        string[[Strings]]
        test[[Testing]]
    end
    subgraph Core
        direction LR
        subgraph Base
            direction LR
            api([API Registry])
            data([Data Registry])
            memory([Memory Context])
            io([IO])
        end
        subgraph OS
            direction LR
            Window([Window])
            Library([Library])
            File([File])
            UDP([UDP])
            Threads([Threads])
            Atomics([Atomics])
        end
    end
    subgraph Standalone
        direction LR
        stats
        image
        rect_pack
        subgraph Partial
            direction LR
            graphics
            job
        end
    end
    subgraph Regular
        gpu(GPU Allocators)
        shader
        resource
        ecs(ECS)
        draw
        model(Model Loader)
        ui(UI)
        Renderer
    end
    Regular ~~~ App
    Libraries ~~~ Core
    Base ~~~ OS
    Core ~~~ Standalone
    Standalone ~~~ Regular
    Window ~~~ Library ~~~ File
    UDP ~~~ Threads ~~~ Atomics
    api ~~~ data
    memory ~~~ io
    graphics ~~~ job
    stats ~~~ image ~~~ rect_pack ~~~ Partial
    ds ~~~ json ~~~ log
    math ~~~ mem ~~~ profile
    stl ~~~ string ~~~ test
```