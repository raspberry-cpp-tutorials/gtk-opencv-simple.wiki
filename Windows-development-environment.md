This article discusses how to configure your _Windows_ to retrieve sources, build and debug such a project. 

 * [https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv](https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv)

# Install M2SYS

_Windows_ doesn't have standard system locations for libraries as _Linux_ and _Mac OS X_ have. In consequence, to obtain the _Gtk_ and _OpenCV_ libraries, you need to use some non-standard procedure that involves installing a special package manager called _pacman_ and a special Linux-like development environment called _MinGW_.

The easiest way to obtain _pacman_ and _MinGW_ is through an open source project called _MSYS2_. Go to [MSYS2 homepage](http://www.msys2.org/) and download the _M2SYS_ installer that best corresponds to your system (probably the 64 one, as the i686 is actually 32 bits).

Install it with all default options, in <code>C:\msys64</code> folder. 

After installation you'll have:

 * The _MSYS2 MSYS_ environment, where you can use _pacman_ to install components.</li>
 * The _MSYS2 MinGW 64-bit_ environment, which stands for _Minimal GNU for Windows_, and where you can use all tools and libraries installed via _pacman_.</li>
 * You also get the _MSYS2 MinGW32_, to access 32 bit tools; you shouldn't install any of those if your system is 64 bits.</li>


<a href="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/install-windows-10-msys2-mingw64-1.png" rel="nofollow"><img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/install-windows-10-msys2-mingw64-1.png" alt="" width="1800" height="1222" class="aligncenter size-full wp-image-730553" /></a>

As explained in the download instructions, the first thing to do is to upgrade the package database. Open the _MSYS2 MSYS_ and type the following command:

<pre>
$ pacman -Syuu
</pre>

Should you encounter the message below, close the _MSYS2 MSYS_ window with your mouse, open it again, and run the same command, until it terminates normally.

<pre>
warning: terminate MSYS2 without returning to shell and check for updates again
warning: for example close your terminal window instead of calling exit
</pre>

If you're looking for a particular package, you can use a command similar to the following. Assuming you look for _CMake_:

<pre>
$ pacman -Ss cmake
</pre>

# Build a great linux-like toolkit

[Inspired by Alexey Pavlov's gist](https://gist.github.com/papesch/b401aa68d0a7c7c96095fa64a7c9f684), I advise to install the following packages and tools so you have a development environment very similar to the one present in _Linux_ machines. With it you can compile applications for windows using _Linux_ tools:

<pre>
$ pacman -S base base-devel net-utils git ruby wget man
$ pacman -S msys/openssh msys/vim msys/bc nano msys/tmux
$ pacman -S gzip zip unzip msys/p7zip tar msys/tree
$ pacman -S msys/winpty msys/ed msys/pwgen msys/zsh
$ pacman -S mingw64/mingw-w64-x86_64-jq
$ pacman -S msys/screenfetch
$ pacman -S mingw-w64-x86_64-toolchain
$ pacman -S mingw64/mingw-w64-x86_64-cmake
</pre>

After downloading and installing all those packages, you can verify if they're present testing some. To do this, open the _MSYS2 MingGW 64 bit_ environment, and test some commands:

<pre>
$ git --version
$ make --version
$ cmake --version
$ gcc --version
$ pkg-config --version
</pre>

See also:

 * [Installing GCC &amp; MYSYS2](https://github.com/orlp/dev-on-windows/wiki/Installing-GCC--&amp;-MSYS2).</li>
 * [Build a great linux-like toolkit](https://gist.github.com/papesch/b401aa68d0a7c7c96095fa64a7c9f684).</li>


# Installing Gtk and OpenCV

You can install the _Gtk_ and _OpenCV_ libraries using _pacman_ in _MSYS2 MSYS_, with the following commands:
<pre>
$ pacman -S mingw64/mingw-w64-x86_64-gtkmm3
$ pacman -S mingw64/mingw-w64-x86_64-opencv
</pre>

# Building with MinGW64

To build the project, open the _MSYS2 MinGW 64-bit_, locate an appropriate folder (the drive units are mapped to the root folder, for example <code>C:\Users\me\Document\Development\</code> would be <code>/c/Users/me/Development</code>):

<pre>
$ cd navigate/to/your/project/folder
$ git clone https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv.git
$ cd raspberry-cpp-gtk-opencv
$ mkdir build
$ cd build
$ cmake -G"Unix Makefiles" ../src/
$ make
$ ./racapp.exe
</pre>

If you want to debug with _gdb_, you can use slightly different <code>cmake</code> command. If you already built the project, do not hesitate in deleting the <code>build</code> folder and creating it again:

<pre>
$ cd ..
$ rm -rf build
$ mkdir build
$ cd build
$ cmake -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug ../src
$ make
$ gdb ./rascapp.exe
</pre>

After that you're in _gdb_. To find your way, look in _Linux_ instructions.

<h1>Making _MinGW_ tools available everywhere</h1>

By default, _MSYS2_ installs libraries and tools in the <code>C:\Msys2\MinGW64\bin</code> folder. Add it to the <code>PATH</code> environment variable, so that all applications can find the tools:

<a href="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/install-windows-10-mingw-visual-studio-cpp.png"><img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/install-windows-10-mingw-visual-studio-cpp.png" alt="" width="2216" height="1600" class="size-full wp-image-730659" /></a>

Once you're done, you can open the _Windows_ command line, and verify if the same tools are available from it:
<pre>
$ pkg-config --version
$ pkg-config gtkmm-3.0 --cflags --libs
$ pkg-config opencv-3.0 --cflags --libs
</pre>

This step is not strictly necessary if you're going to use _Code::Blocks_, but it doesn't hurt either.

# Installing Code::Blocks in Windows and configuring MSYS2 toolchain

The default IDE in Windows is _Visual Studio_. However, _Visual Studio_ expects a special format for debugging symbols that is not the one produced by _gcc_ and _g++_ in _MinGW_. In a cross platform project, if you don't want to make your life miserable following hyper complex installation procedures, is better to leave it out.

I chose _Code::Blocks_ because:

 * It exists in all three major platforms, so you can use it everywhere, including _Raspberry Pi_, with similar configuration.</li>
 * It's pretty popular, so you can look for instructions and community support.</li>
 * It has a _Windows_ installation wizard that takes cares of all configuration details.</li>


The installation procedure is completely straight forward, at least in _Windows 10_


 * Install a _Windows_ binary release of _Code::Blocks_ from official site: [http://www.codeblocks.org/downloads](http://www.codeblocks.org/downloads).</li>
 * Among all versions, chose the normal setup (you already installed the _mingw_ toolchain in the previous step).</li>
 * Install it with all default options.</li>
 * Launch application</li>


If there are no error messages, you're done. Otherwise, look at the troubleshooting.

# Building with Code::Blocks

The easiest path is to use _CMake_ to prepare a _Code::Blocks_ project for you. Assuming that you already cloned the project in a known location, and your _MSYS2 MinGW 64-bits_ terminal is already there, this is the sequence of commands:

<pre>
$ mkdir codeb
$ cd codeb
$ cmake -DCMAKE_BUILD_TYPE=Debug -G"CodeBlocks - Unix Makefiles" ../src/
</pre>

Follow the rest of the procedure from _Code::Blocks_:

 * From the menu, _File_ &rarr; </em>Open...</em>, look for the <code>codeb</code> folder that you just created, and for the <code>rascam.cbp</code> project file in it (note that the name of the project is the same as specified in <code>CMakeLists.txt</code>).</li>
 * If you like, go to _Project_ &rarr; _Project Tree_ and modify _Display folders as on disk_ and _Hide folder name_.</li>
 * Select one of the source files and place a break point on it by clicking in the gray area.</li>
 * In the toolbar, select the <code>rascapp</code> target.</li>
 * In the toolbar, launch the debugger.</li>
 * It should launch, and stop at the breakpoint.</li>
 * To see the variables, go to _Debug_ &rarr; _Debugging windows_ &rarr; _Watches_.</li>


<a href="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/build-and-debug-cmake-project-in-windows-with-msys2-mingw.png"><img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/build-and-debug-cmake-project-in-windows-with-msys2-mingw.png" alt="" width="1754" height="628" class="aligncenter size-full wp-image-735752" /></a>

# Troubleshooting

## cl is not a full path and was not found in the path

If you execute ``cmake ../src`` in _MinGW-64_ without any additional options, you will encounter the following error message:

```Bash
cmake ../src/
-- Building for: NMake Makefiles
-- The CXX compiler identification is unknown
CMake Error at CMakeLists.txt:5 (project):
  The CMAKE_CXX_COMPILER:

    cl

  is not a full path and was not found in the PATH.
  
  To use the NMake generator with Visual C++, cmake must be run from a shell
  etc...
  etc...
```

The same message will show even if you remember to add the correct options to the ``cmake`` command afterwards. To fix it, you need to completely delete the ``build`` folder, and start again:

```Bash
cd ..
rm -rf build
mkdir build
cd build
cmake -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug ../src
```

The ``CMAKE_BUILD_TYPE``option is to enable debug symbols, so you can skip it if you don't intend to debug the application.

## invalid or corrupted package (PGP signature)

Occasionally you may found the following error message when downloading, updating or upgrading with _pacman_:

<pre>
(4/4) checking package integrity                                                                                 [###################################################################] 100%
error: jsoncpp: signature from "Alexey Pavlov (Alexpux) " 
is invalid
:: File /var/cache/pacman/pkg/jsoncpp-1.8.4-1-any.pkg.tar.xz is 
corrupted (invalid or corrupted package (PGP signature)).
</pre>

It is a transitory problem related with authoring websites being unavailable, and you can solve it by just waiting (see a [discussion about signature problems from "Alexey Pavlov (Alexpux)"](https://github.com/Alexpux/MSYS2-pacman/issues/12)). Alternatively, you can deactivate the signature checking by editing <code>/etc/pacman.conf</code> (use _Vim_ from _MinGW64_) and changing the following entry:

<pre>
SigLevel = Never
</pre>

## Code::Blocks cannot find the compiler

At launching, _Code::Blocks_ may complain that it doesn't find the compiler toolchain. If you have installed it with _MSYS2_ as described above, it is just a matter of configuration:

 * At launching, just accept the dialog requiring you to choose an existing toolchain.</li>
 * In the main menu, open _Settings_ &rarr; _Compiler..._</li>
 * In the dialog, look for _Global compiler settings_ section, and _Toolchain executables_ tab.</li>
 * Ensure that the path is correct. If you installed _MSYS2_ with default options, it should be <code>C:\msys64\mingw64</code>.</li>
 * Also ensure that all mentioned program files correspond to existing executables in that folder.</li>
 * Accept everything, and do the same with _Settings_ &rarr; _Debugger..._</li>


<a href="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/install-windows-10-code-blocks-toolchain-setup.png"><img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/install-windows-10-code-blocks-toolchain-setup.png" alt="" width="2340" height="1500" class="aligncenter size-full wp-image-735708" /></a>

Note: I had this problem when I installed _Code::Blocks_ with _mingw-setup_. I guess it expects a standard _MinGW_ installation, and not the _MSYS2_ one.

## Code::Blocks cannot save configuration
When closing the application, or when saving all data, _Code::Blocks_ may complain that it cannot save configuration, and display an error message. To solve this:

 * Take note of the path where it tries to save the configuration file.</li>
 * Create the same path, and an empty file with the same name.</li>
 * Make this file writable.</li>


Note: I had this problem when I installed _Code::Blocks_ with _mingw-setup_. I guess it expects a standard _MinGW_ installation, and not the _MSYS2_ one.