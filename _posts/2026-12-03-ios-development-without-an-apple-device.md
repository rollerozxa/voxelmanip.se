---
title: iOS Development Without an Apple Device
cover_alt: Tensy running inside the iOS Simulator on macOS, emulating an iPad and showing the game board with debug text visible.
tags: Projects
forum_thread: 188
---

Developing for iOS platforms has always felt like the final frontier for me. While I have made various explorations into homebrew console development primarily with Nintendo consoles, iOS has remained an elusive platform which I have little experience with both as a user and developer, having largely lived squarely outside of the Apple ecosystem.

In May of 2024 I ported Principia to the macOS, despite still not having my hands on any Mac hardware. I set up a macOS VM and managed to get Principia ported without much effort. But at the time I stopped it at there, and did not attempt to do porting work with any further devices. However, it is perfectly possible to do iOS development in this virtual environment too. As such, I set out to see how far I could go to port my game Tensy to iOS with this setup.

<!--more-->

## Hackintosh VM
The first part of the process is to get a macOS environment set up for Xcode iOS development. While you could surely get great deals on used, maybe a bit broken hardware (a MacBook with a broken screen is still a Mac when you plug in a monitor!), virtualising macOS on the computer you already have sounds like a much more convenient option. Traditionally, Apple Mac hardware has been pretty bog standard Intel-based x86 hardware, but there are still some pitfalls with trying to run macOS on non-Apple hardware.

The most famous of these is the poem embedded into the SMC chip which macOS tries to read on boot:

> our hard work \
> by these words guarded \
> please don't steal

Apple attempted to claim copyright on this poem in order to hunt down people who embedded it for Hackintosh machines, but enforcement of it seems to have been shot down in court. However some years later Apple released their first generation of ARM-based Apple Silicon devices, so I guess they got the final laugh in the end.

It's likely possible to manually set up a macOS VM with any kind of VM program, but for me it has been much faster and easier to get one set up using [Quickemu](https://github.com/quickemu-project/quickemu) available on Linux. Quickemu is a wrapper for QEMU that can simply set up virtual machines for macOS, but also Windows and Linux. And a whole lot of other more niche operating systems.

When creating a macOS VM using `quickget`, it will download a recover image straight from Apple's servers (hah!) and set up the VM's files with a `.conf` file you can execute to start the VM. The `.conf` file is Quickemu's configuration file for the VM and is what it uses to generate the Bash script that it runs QEMU with - you can customise the CPU core count, RAM [and a whole other settings](https://github.com/quickemu-project/quickemu/wiki/05-Advanced-quickemu-configuration) in the `.conf` file without needing to fiddle with QEMU arguments.

When making a macOS VM with Quickemu you have the following versions to choose from:

- Mojave (10.14)
- Catalina (10.15)
- Big Sur (11)
- Monterey (12)
- Ventura (13)
- Sonoma (14)
- Sequoia (15)
- Tahoe (26)

You can of course try your luck with Tahoe (the final macOS with x86 support), but I have experienced that the newer you go, the likelier the chance is that the installation just won't work, or you end up with a system that's too slow to be usable.

Monterey was the sweet spot when I first set up my VM for porting Principia to macOS. It was closer to the recent version back then (Homebrew even used to support it!), but the gamble of going past that doesn't seem worthwhile at the moment for me.

Once you have created the VM and booted it, you will have to boot into the recovery image and install macOS onto the virtual drive. It will reboot multiple times and you will have to choose the right partition every time (See the [Quickemu docs for more information on how to actually set up the VM](https://github.com/quickemu-project/quickemu/wiki/03-Create-macOS-virtual-machines#automatically-create-macos-guests)).

Eventually you will end up at the out of box experience (sorry that's Microsoft terminology, I mean Setup Assistant), and once that is done you are in macOS!

{% include image.html
    name="macos_about_dialog.webp"
    alt="The macOS about dialog thinking the virtual machine is actually a 2017 iMac Pro" %}

I'm not sure where it tries to retrieve the Mac model information and processor from, but that information is obviously not accurate.

Once we've got macOS set up, it's time to set up the development tools, most notably Xcode. But first, a small detour...

## Downloading Xcode... with what Apple ID?
Xcode is the suite of development tools that you need to develop and build iOS apps. I found [xcodereleases.com](https://xcodereleases.com/) which is a third-party site which contains a big table of every Xcode release, as well as which iOS version they target and which minimum macOS version they require. This is very handy if you're on an older version of macOS as you'll have to find the last version that supports your specific version. For me it is Xcode 14.2, being the last version that supports macOS 12 Monterey.

The download links point straight to Apple's servers, but they also require you to log in with an Apple ID... I do not have an Apple ID, as I have never had any reason to make one previously. But that shouldn't be an issue, right?

I initially tried to just register at the Apple website in my Firefox browser on Linux, just like I would register for anything else. I input my account details, then was prompted for phone verification. I put in the SMS verification code and...

{% include image.html
    name="error_register_on_web.webp"
    alt="Your account cannot be created at this time." %}

Fair enough, that would have been too simple. I decided to try inside my macOS VM instead. Quickemu has the [`qe_mac_apid`](https://github.com/quickemu-project/qe_mac_apid) tool for randomising device identifiers to make it able to authenticate with Apple's servers, theoretically speaking. However, trying both to register an Apple ID within the settings app or in Safari did not work.

I then tried registering through the App Store, which at first seemed to go better. I input my account details, then was prompted for debit card details... Turned out I could skip that, but a billing address was necessary anyway. I put in my phone number for the phone verification again and...

{% include image.html
    name="error_app_store.webp"
    alt="We've run into a problem. Please try again later." %}

I literally gave you my address! What gives?

After looking up ways of making an Apple ID without access to an Apple device, I stumbled upon the Apple Music app for Android. Apple publishes several apps for Android onto Google Play, one of them being Apple Music. Supposedly this path may make it easier to create an Apple account which you can then use outside of the app.

I installed it and registered an Apple ID within the account and... Success! I now had an Apple account, and I subsequently went back to my computer to log into the newly created account. I was asked to input a phone number for verification - yes, I don't think I was ever prompted for a phone number in the Apple Music app - and typed in the SMS verification code. Then...

{% include image.html
    name="error_unknown_error.webp"
    alt="An unknown error has occurred." %}

Yeah. I have an account now, but cannot log into it. I tried again, but my phone number was then rejected for sending verification codes. Probably because I had been at this for a while and triggered whatever security mechanisms they have in place.

Going back to the registration page at this point, I could not even retrieve a CAPTCHA for the registration form anymore.

{% include image.html
    name="error_captcha.webp"
    alt="We've run into a problem. Please try again later." %}

Safe to say, I gave up on this route. I decided to ask around for someone who had an Apple ID and could send the correct version of Xcode to me, but instead ended up finding the exact version of Xcode I needed (14.2) on the Internet Archive before I found anyone willing. Useful advice to look there first, I guess.

## Installing Xcode and setting up other stuff
Once downloaded, I could then put it into the VM. An easy way for me to transfer files from host to guest is to set up a HTTP server with `python -m http.server` and serve the file to the guest. Then go through the installation process and install the iOS SDKs.

While Xcode includes an IDE for development, I won't actually be spending any time in there. While the Xcode IDE is useful if you are going to be doing development with native Apple technology (Objective-C, Swift, UIKit...), if you are porting an existing application using something like SDL all of that plumbing is taken care of for you and you basically just need to compile it all together into a binary.

This is similar to how [I ported Tensy to Android](/2025/05/06/porting-a-game-to-7-platforms/#android) with nothing but the command-line tools and the SDL Android project template, without touching Android Studio for anything. You can get quite far with just that.

In addition to Xcode I will need some miscellaneous tools such as CMake and Ninja. Since Homebrew deletes pre-built binaries for unsupported macOS versions and will laugh in your face about it, I've been using [MacPorts](https://www.macports.org/) instead in my VM ever since Monterey lost support from Apple.

Once installed, you just install whatever additional stuff you need like CMake and ninja:

```bash
sudo port install cmake ninja
```

(Sidenote, but from an outsider's perspective I do not understand why Homebrew remains the most popular choice over MacPorts. I guess I like MacPorts because it feels the least Apple-like and Homebrew just gives me bad vibes.)

## Porting Tensy
Now that we got the right environment, let's introduce the program I will be porting. [Tensy](https://tensy.voxelmanip.se) is a number-based puzzle game I released last year. It is written in C and uses SDL for basically everything making it extremely portable, and [I have made a blog post about porting it to 7 platforms](/2025/05/06/porting-a-game-to-7-platforms/). In the time since then I have ported it to the Nintendo 3DS and the Switch (both with homebrew toolchains), though the 3DS version was quite unplayable and the Switch version has some issues which I hope will be fixed sometime in the future.

But if we count all those, iOS would now be the 10th platform. Exciting!

When working on the command-line, the iOS SDK seems to have pretty good CMake support. You just need to specify the type of sysroot, architecture and the deployment target for the minimum iOS version you want to support. When it comes to the sysroot and architectures, these three configurations are basically the only ones worth mentioning:

| Sysroot           | Arch     | Purpose                                                                   |
| ----------------- | -------- | ------------------------------------------------------------------------- |
| `iphoneos`        | `arm64`  | Building for a real iOS device                                            |
| `iphonesimulator` | `x86_64` | Building for iOS Simulator on an x86-based device (Intel Mac or macOS VM) |
| `iphonesimulator` | `arm64`  | Building for iOS Simulator on an ARM-based Apple Silicon device           |

So it's probably worth noting that the iOS Simulator that comes with Xcode is technically an entirely different platform than the iOS you have on an actual device. So even if you were to run the iOS Simulator on an ARM-based Mac, the distinction stays the same.

Then to specify them when configuring a CMake build directory, I do the following:

```bash
cmake .. -G Ninja \
    -DCMAKE_SYSTEM_NAME=iOS \
    -DCMAKE_SYSTEM_PROCESSOR="x86_64" \
    -DCMAKE_OSX_SYSROOT="iphonesimulator" \
    -DCMAKE_OSX_ARCHITECTURES="x86_64" \
    -DCMAKE_OSX_DEPLOYMENT_TARGET="11.0"
```

Now I can just run `ninja` and eventually produce a Mach-O binary inside of the `tensy.app/` directory that targets the iOS Simulator. It also helpfully emits a dummy `Info.plist` file, though it needs some manual adjustments to add an app ID, name, version number... For a game you may want to force the orientation to landscape too. [You can find the full Info.plist here](https://github.com/rollerozxa/tensy/blob/master/packaging/ios/Info.plist).

As for the minimal code changes I ended up making to the game:

- Define `ALWAYS_FULLSCREEN` for iOS, which creates the game window with the fullscreen flag set and ensures that SDL will always try to make the window as fullscreen as possible for the current platform.
- Set `SDL_WINDOW_HIGH_PIXEL_DENSITY` when creating the game window. The rest of the scaling is taken care of by SDL's 2D renderer.
- A fix to the prefix of data paths to make it find the location that the game data resides in.

That's it. Outside of the packaging and buildscript, these were the only changes to the actual Tensy codebase. Thanks to SDL and its 2D renderer for graphics, Tensy remains extremely portable across platforms. While iOS does still support OpenGL ES, Metal is what you really want to be on nowadays, and SDL has a fully functional Metal 2D renderer without you needing to do anything.

### Packaging
I'll just go over further what goes into manually packaging an iOS app. While the simulator can work with a simple extracted .app directory with just a Mach-O binary, a proper iOS app needs some more packaging such as app icons and some metadata packed into an .ipa file, which like many other file formats is just a ZIP file.

For app icons, you'll need to generate a large amount of different sizes of icons and then package them together using a tool in the SDK. I just made [a shell script](https://github.com/rollerozxa/tensy/blob/master/packaging/ios/generate-icons.sh) to generate all the variants with Imagemagick, taking a source PNG file and outputting scaled versions of it in an output directory. Along with this you will also need [a JSON file](https://github.com/rollerozxa/tensy/blob/master/packaging/ios/AppIcon.appiconset/Contents.json) which lists all the icon sizes you just generated.

After you've got all of those files, you can then use the `actool` as part of Xcode to generate the `Assets.car` file containing all of this.

```bash
xcrun actool \
	--compile "$ASSET_BUILD" \
	--platform iphoneos \
	--minimum-deployment-target $DEPLOYMENT_TARGET \
	--target-device iphone \
	--target-device ipad \
	--app-icon AppIcon \
	--output-partial-info-plist "$PARTIAL_PLIST" \
	"$ASSETS"
```

The resulting .ipa looks like this:

```
- Payload/
  - tensy.app/
    - data/ - Game data (arbitrary directory)
    - AppIcon60x60@2x.png - App icon for iPhone
    - AppIcon76x76@2x~ipad.png - App icon for iPad
    - Assets.car - Full catalog of app icon sizes
    - Info.plist - App metadata
    - tensy - The Mach-O binary
```

When properly signing an iOS app for the App Store, there will be some more files, but that is the bare minimum structure of an unsigned iOS app.

Once I had gotten this build and packaging step all written down [into a Bash script](https://github.com/rollerozxa/tensy/blob/master/packaging/build-ios.sh), I could then set up [a GitHub Actions workflow](https://github.com/rollerozxa/tensy/blob/master/.github/workflows/ios.yml) on a macOS runner to build the app with the latest version of Xcode using the script!

If your project exists in a public repository then you have free (albeit sometimes slightly unreliable) access to macOS runners, which is very convenient for building iOS apps with an up-to-date toolchain if your development machine does not support it. I assume you could then also extend the workflow to automatically sign and upload the resulting .ipa to the App Store for those who do have an Apple developer account.

Now back to running the app we just built.

## Let's run it!
Along with the development tools, Xcode also comes with the fabled iOS Simulator, which allows specially built apps targeting the simulator to run on macOS. Unlike the Android SDK emulator, this simulator can't actually run actual apps targeting iOS (`iphoneos`) proper, but specifically needs to be built for the simulator (`iphonesimulator`). Think of it as devkits for game consoles that only allow running unsigned developer builds, or something.

First of all, list the devices that iOS Simulator can emulate.

```bash
xcrun simctl list devices
```

There is much choice! I'll go with the iPhone 14 Pro:

```bash
xcrun simctl boot "iPhone 14 Pro"
```

Then install the extracted .app directory produced in the build directory:

```bash
xcrun simctl install booted tensy.app
```

And launch the simulator program:

```bash
open -a Simulator
```

The app will appear in the homescreen of the simulator once launched, and you can run the app. And... yes, it works! In this environment, graphics rendering will be rather slow and you will only have OpenGL ES support available, no Metal. But good enough for testing and SDL both has a Metal and OpenGL ES backend for its 2D renderer so games like Tensy will work fine.

{% include image.html
    name="tensy_ios_simulator.webp"
    alt="Tensy running in the iOS simulator emulating an iPhone 14 Pro" %}

## But the real hardware...
However, a game running in the iOS simulator is not quite the same thing as running it on an actual device, due to how they are quite literally two different targets. When building the app for the `iphoneos` target, you will not be able to test the resulting binary in the simulator at all. You'll just have to hope it works as well as the simulator build did.

This is where I ended up calling for help. I asked my friend [Noxii](https://github.com/noxii7d) who I knew had some Apple devices lying around if she knew how to sideload IPAs. Which she did, and she managed to install and run the version of Tensy I had sent her on an iPad:

{% include image.html
    name="noxii_tensy_ios.webp"
    alt="Tensy running on an iPad, in game showing the number board."
    max_width="720" %}

It works! Tensy is running natively on an iPad with the game fully playable. The game shows black bars due to the fact that the game renders at a fixed 16:9 aspect ratio at a fixed resolution, and then the SDL renderer scales it up to the actual screen resolution.

I had sent her an unsigned .ipa file like what I had packaged together above, but to install it on a real device you need to sign it. For personal usage on your own device, you can sign apps that remain valid for 7 days for free. She used [Sideloadly](https://sideloadly.io/) to accomplish this.

## Time is running out
This project was quite successful despite all the cards being stacked against my favour, and it gave me a lot of hands-on experience developing for a platform I previously never have developed for, but there are clouds on the horizon. Apple's release of the M1 series Macs in 2020 started their transition from Intel x86 processors to ARM-based Apple Silicon, and the recently released macOS Golden Gate drops support for Intel-based Macs.

There will come a time when the final macOS version that supports x86, Tahoe, will no longer be supported. The modern iOS toolchain will no longer support building for the x86-based iOS Simulator, and the frozen development environment you have in your macOS VM will drift further away from what is the current in the Apple space, changing quickly to the whims of Apple.

While I do not use Apple devices and still believe that the [Apple reality distortion field](https://en.wikipedia.org/wiki/Reality_distortion_field) is a very real effect for those within the ecosystem, just dismissing the entire ecosystem of Apple products and the users of them is rather irrational. Coming into this endeavour, I entered it with an open mind and genuinely wanting to learn about development on a platform I have previously had very little interaction with. However it's hard to not recognise that at multiple points in this process there were arbitrary barriers set in place to prevent me from doing development for the Apple ecosystem. To truly develop for Apple, you need upfront financial investment in their entire ecosystem. That's a tall ask for many individual people.

Nothing of what I did in this blog post is officially supported by Apple, and only works by sheer luck. This luck will gradually run out as the Apple ecosystem goes further down the path it is heading towards. But at least I can say I was here while it still was possible.
