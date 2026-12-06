---
title: The Mesa Software Renderer
last_modified: 2026-12-06
---

Mesa is an open source implementation for OpenGL and other graphics APIs, used primarily on Linux and other Unix-like operating systems. While typically you would want to pair this with a GPU from AMD or Intel for hardware accelerated rendering, Mesa also has a compliant OpenGL software renderer that can be used if you do not have access to a GPU.

<!--more-->

## Forcing software rendering
If you are on a system with Mesa installed and it uses hardware acceleration, you can define the `LIBGL_ALWAYS_SOFTWARE=1` environment variable to force Mesa to use the software renderer instead. This typically looks like such in the terminal:

```bash
LIBGL_ALWAYS_SOFTWARE=1 ./myprogram
```

## The "software renderer"
While I use the term "Mesa software renderer" to refer to Mesa's ability to do software rendering with OpenGL, it is important to note that Mesa contains multiple software rendering implementations:

- `llvmpipe`: Typically the default, uses LLVM for runtime code generation
- `softpipe`: A simpler software renderer that does not make use of LLVM, at the cost of being significantly slower

Generally `llvmpipe` should be fine but if you are having issues with it you can switch to `softpipe` by setting the environment variable `GALLIUM_DRIVER=softpipe` before running your application.

If you get some error akin to the following (me trying to run llvmpipe on NetBSD on a modern AMD Ryzen processor), it might be a good idea to try `softpipe`:

```
renamable $ymm1(tied-def 1) :: (load 32, align 1)
 (Try with MCSchedModel.CompleteModel set to false)incomplete machine model
UNREACHABLE executed at /usr/src/external/apache2/llvm/librt/libLLVMCodeGen/../../lib/../dist/llvm/lib/CodeGen/TargetSchedule.cpp:246!
```

## Mesa on Windows
There are precompiled builds of Mesa for Windows available, which primarily contain the `llvmpipe` software renderer. This can be useful e.g. for testing OpenGL applications on Windows in a QEMU virtual machine without GPU passthrough, or for other kind of testing with an alternative OpenGL implementation on Windows.

You can find third-party builds of Mesa for Windows on [Federico Dossena's website](https://fdossena.com/?p=mesa/index.frag).

The version (32-bit or 64-bit) you download must correspond with what the program is built for, but both versions are called `opengl32.dll`. Most of the time it should be enough to just place the `opengl32.dll` in the same directory as the program, but the website also has some potential workarounds for programs that will not load the DLL.

There is another Mesa distribution for Windows by pal1000 on GitHub available [here](https://github.com/pal1000/mesa-dist-win), which is significantly larger but also contains more different drivers and features than just the llvmpipe software renderer for OpenGL.
