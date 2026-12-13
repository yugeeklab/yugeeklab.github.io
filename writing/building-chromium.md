---
layout: page
title: 'Building Chromium: What GN and Ninja Do'
dynamic_title: true
permalink: /writing/building-chromium/
translation_of: /posts/chromium-chromium%EC%9D%98-%EB%B9%8C%EB%93%9C/
---

When I first built Chromium, the useful distinction was between generating the build configuration and running the build. With the source checked out and the platform prerequisites installed, the basic commands from the repository root are:

```sh
gn gen out/Default
gn args out/Default
autoninja -C out/Default chrome
```

- `gn gen` generates build files in the output directory.
- `gn args` opens the build configuration for that directory.
- `autoninja` runs Chromium's build wrapper for the `chrome` target from that output directory. This note originally used Ninja; current Chromium toolchains may use Siso.

## Why do I need an incremental build?

A build system automates steps such as compiling source files into object files and linking those objects into an executable. It also tracks dependencies so it can avoid repeating work that is still up to date.

Suppose an executable depends on object files built from `main.c`, `memo.c`, and `io.c`. If only `memo.c` changes, an incremental build can recompile it, reuse the other two object files, and then relink. Changing a shared header, a compiler flag, or a generated input can invalidate more targets. The build graph, rather than the timestamp on a single source file, determines what must run again.

In a familiar Make-based setup, CMake can generate Makefiles and Make can run the build. In Chromium, think of GN as the generator and Ninja or Siso as the executor.

For platform setup and current toolchain details, see the [official Chromium Linux build guide](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/linux/build_instructions.md).
