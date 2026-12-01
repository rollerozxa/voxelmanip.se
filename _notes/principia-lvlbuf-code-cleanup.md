---
title: Principia lvlbuf code cleanup
last_modified: 2026-12-01
---

The `lvlbuf` class in Principia acts as a helper for reading and writing data in a buffer with binary primitives. It is used primarily for the level format, as well as other custom formats such as packages and the featured levels list in the main menu. It had some issues, such as being endian unsafe and in general having some overly complex code that could use being simplified.

<!--more-->

## The previous code
The `lvlbuf` class contains various methods for reading binary primitives into a variable from the current pointer. For example there is a method to read an unsigned 32-bit integer, and the code to read the value from the buffer was originally as such:

```c
uint32_t r;
if ((rp) & 3) {
    r = 0;

    // the address is misaligned, alternative fetch
    r |= (*(uint8_t*)(buf+rp));
    r |= (*(uint8_t*)(buf+rp+1)) << 8;
    r |= (*(uint8_t*)(buf+rp+2)) << 16;
    r |= (*(uint8_t*)(buf+rp+3)) << 24;
} else
    r = *(uint32_t*)(buf+rp);
```

A lot of bithacks in a game made by Bithack. The fast case is when the address is aligned, and then it just does a direct dereference to get 4 bytes from the buffer (casting from `uint8_t` to `uint32_t`). This is not endian safe, as while the buffer it reads from is always little-endian (all Principia file formats are little-endian), it will get incorrectly interpreted on big-endian systems where the byte order is swapped.

The special, slower case is when the address is unaligned, meaning the address is not evenly divisible by 4. In that case it reads each byte individually and shifts them into the correct position with bit operations. This path _is_ endian safe, but is, unless the compiler does really clever magic, slower than the aligned case. And this whole thing is just a mess! Similar code exists for reading every primitive type that's larger than just a byte, and all of these are inline methods assuming the compiler respects that.

## Unaligned memory access?
Unaligned memory access is when you try to read a contiguous value from memory larger than one byte with an address that is not aligned to the size of the value, such as trying to read a 4-byte value from an address that is not divisible by 4. 

The Linux kernel documentation has a useful page on the topic of [unaligned memory access](https://docs.kernel.org/core-api/unaligned-memory-access.html). Some of the sections later in the page are specific to working on the Linux kernel, but it was still a useful read to understand the topic. On x86 processors, unaligned memory access is generally considered safe, and the performance impact on modern processors appears to be negligible. However for other architectures such as ARM it's more complicated.

Principia was originally developed in around 2012-2014 with ARM-based Android phones as one of the targets, and this code was likely written somewhat early in the development of the game. Back then, the ARM architectures supported by Android were `armeabi` (32-bit ARMv5) and `armeabi-v7a` (32-bit ARMv7). While modern 64-bit ARMv8 does have much better support for unaligned memory access in some cases (though they are not atomic), ARMv7 has more exceptions and ARMv5 will just straight up not work.

For those older ARM versions it may either throw a SIGBUS error, or it will round the address down, rotate the values or cause other havoc. Not very good.

While we no longer support `armeabi` on Android in Principia as the ABI has fallen out from the Android version range we support, older Raspberry Pis use ARMv6 processors which may have the same issues (though I don't have any to test with) and [even this Hackaday article discusses memory alignment in the context of Raspberry Pis](https://hackaday.com/2022/05/10/data-alignment-across-architectures-the-good-the-bad-and-the-ugly/). So it's still something that needs to be considered, just removing special case without a proper replacement is not a good idea.

Anyways, the proper way you should be doing this is with `memcpy`, copying 4 bytes from the current buffer position into the variable `r` (for the case with a 32-bit integer):

```c
memcpy(&r, buf+rp, sizeof(uint32_t));
```

Compilers can then optimise that memcpy to whatever they feel like doing.

Then it's just the problem of endianness. Typically to implement converting a fixed byte order from a file format to the system's byte order you have a special case for the systems with the foreign byte order.

```c
	// We read something from a binary little endian file format
#if __BYTE_ORDER__ == __ORDER_BIG_ENDIAN__
	// Swap the bytes around
#else
	// The system is little-endian, we do nothing!
#endif
	// Endian safety...
```

Unfortunately this becomes complicated when you bring in different platforms and compilers. Thankfully Principia uses SDL, and SDL provides a [set of functions for endian handling](https://wiki.libsdl.org/SDL3/CategoryEndian) that work well across platforms. In addition to functions that will always perform byteswaps, they also provide functions that will only perform a byteswap if the system's byte order mismatches. So for the SDL_SwapLE\* functions, they will swap the bytes only if the system is big-endian, otherwise it's a no-op. Nice and clean:

```c
r = SDL_Swap32LE(r);
```

However the source files that contains the `lvlbuf` class, `pkgman.cc/hh`, is used in some command-line utility programs for working with Principia level files. For example we have the `lvledit` program which can be used to edit certain metadata in level files with command-line arguments, which is used in the community site backend.

This means we cannot rely on SDL being available here, but we can simply provide some stubs in that case since the only consumer of the utility programs is me, running it on an x86 (or maybe ARM) Linux system.

```c
#ifdef _NO_TMS
    // Stubs for byteswap functions when building utility programs.
    #if __BYTE_ORDER__ == __ORDER_BIG_ENDIAN__
        #error Building utils on big-endian is not supported
    #else
        #define SDL_Swap16LE(x) (x)
        #define SDL_Swap32LE(x) (x)
        #define SDL_Swap64LE(x) (x)
    #endif
#else
    #include <SDL3/SDL.h>
#endif
```

If someone somehow wants to run the utility programs on a big-endian system one day, they will get a cookie.

The resulting commit is [7a5dcfc](https://github.com/Bithack/principia/commit/7a5dcfc7697227ebea74e982b6ace1eefd05c11a), and also thanks to krisbug for helping brainstorming the changes that led up to this commit.
