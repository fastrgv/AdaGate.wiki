Welcome to the AdaGate wiki!

This first entry is aimed at helping GNU/Linux users get AdaGate to run on their distro.

**ver 5.8 -- 29mar16**

* In this latest release, an attempt is made to alleviate and better explain some lingering deficiencies with the portability of ./gnulibs/ and the prebuilt AdaGate executable for linux.  Linux has so many variants that it is difficult to generate an executable or build script that works on all of them.  Most of the recent troubles with AdaGate for linux are centered on the new SFML library, with its manifold dependencies: FLAC, ogg, vorbis, freetype, jpeg, & openal.  My current build system is OpenSUSE v13.2, so that, and similar platforms should have no problems executing.

* The prebuilt AdaGate executable for GNU/Linux uses GLIBC_2.14.  This usually means that if your linux distro uses glibc v2.14 or newer, then the prebuilt binary should probably run on your system, assuming you can get SFML libraries into place (/usr/local/) that do not cause a runtime loader error.

* If the precompiled executable for AdaGate does not run on your linux machine, and you think it's because of SFML, then try the following.

	* First and easiest, try a system update for your particular linux distribution of "sfml-devel".  For example, on a debian system you could type "sudo apt-get install libsfml-dev".  On my OpenSUSE system, I used YaST.
	* Second, if for some reason that is not possible, you can try downloading the precompiled libraries from SFML.  You can either copy them into the usual place, per the installation tutorial, or you can copy them into ./gnulibs/.  They just might work for you;  but they did not work on my system.
	* Last, you can attempt to build the SFML libraries from source on your own machine.  That solution requires Cmake and is more complex because you might need all the dependencies first.  You might be able to use the .so files that come with AdaGate, under ./gnulibs/.

	* Then retry the precompiled executable for AdaGate.  If it runs, fine.  If not...

	* Finally, try recompiling with the script provided.  You need to download and install the Ada Libre compiler from AdaCore in order to do this.  That is very easy and simple to do.

	* AdaGate also uses SDL2, but that library seems a bit more self contained, and less problematic.  Moreover, its static version, libSDL2.a, might work for you.

* Note that the OS-X build system is now reasonably stable and portable.
