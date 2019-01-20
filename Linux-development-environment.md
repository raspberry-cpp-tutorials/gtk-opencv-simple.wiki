I believe the lack of IDE in _Linux_ is because of its _Unix_ ancestor:

> *Unix* is a family of multitasking, multi-user computer operating systems that derive from the original AT&T Unix, development starting in the 1970sUnix systems are characterized by a modular design that is sometimes called the "Unix philosophy". This concept entails that the operating system provides a set of simple tools that each performs a limited, well-defined function, with a unified filesystem (the Unix filesystem) as the main means of communication, and a shell scripting and command language (the Unix shell) to combine the tools to perform complex workflows.
> See https://en.wikipedia.org/wiki/Unix

As a result, _Linux_ tends to rely on the scripting languages and filesystem to integrate the different tools. If don't know yet how to make yourself comfortable with _Vim_ and _Gdb_, then see how [Linux is an IDE - all of it](Linux-is-an-IDE---all-of-it).

To write this part, my initial intention after installing a fresh _Ubuntu_ distribution was to set up any well known IDE and click around until I could compile, debug and run the project. Boy, was I not naive! Several days later, I have had discarded _Clion_ because it is a paying application, I had unsuccessfully tried _Code::Blocks_, _Eclipse_, and lost my patience before trying _Qt Builder_ -- yet, I have not been able to find an acceptable IDE to just do the basic stuff with reasonable simplicity. And then I found this [Stack Oveflow question «C++ IDE for Linux?»](https://stackoverflow.com/questions/24109/c-ide-for-linux) where accepted and most voted answer states that _«UNIX is an IDE. All of it»_.

After further investigations I found out that [Sublime Text](https://www.sublimetext.com/docs/3/linux_repositories.html) is a popular editor, although real hardcore geeks will only deign speak to you if you can [configure Vim to be an IDE](https://coderoncode.com/tools/2017/04/16/vim-the-perfect-ide.html). As for a debugger, you have _gdb_ at your disposal, the straight from the seventies, pre user interface, bare bones, 8x8 pixel black and white font, command line debugger. Yes, it seems bleak. But, you know, I am the proud owner of a Mac, and if you hate yourself enough to keep using _Linux_ then it is not my problem. And I hope you enjoy the pain.

Inevitably came the day when I had to fix a bug that manifested itself only in _Linux_ and _Raspberry Pi_, and I had to go through it. At first I couldn't understand how is it possible that _Linux_, the one environment preferred by developers, has no decent IDE. Then I configured properly my _Vim_. Then I found my way with _gdb_. And I started liking it. 

It took me 7 days to evolve from feral hate to feeling comfortable. Then I fixed my bug and went back to _Xcode_... and I liked it less. Some days later, I configured _Vim_ in my Mac just as described below.

# Install develop tools

First things first, you need to install your development environment to fetch, build and launch the project.

## apt-get

This is the official package manager of _Debian_ spin-off distributions like _Ubuntu_ or _Raspbian_. Most popular applications are distributed through it and it is most usually pre-installed. 

It is a good practice to update and upgrade it before installing more stuff:

```Bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get autoremove
sudo apt-get clean
```

Commands:
- ``update`` - Updates the package lists for upgrades for packages that need upgrading, as well as new packages that have just come to the repositories.
- ``upgrade`` - Fetches new versions of packages existing on the machine if _apt_ knows about these new versions by way of the previous .``update`` command
- ``autoremove`` - removes unused dependencies, packages which were installed by other packeges but which are no longer needed by your system.
- ``clean`` - removes all the packages in the _apt_ cache

See more about this:
- https://raymii.org/s/tutorials/Debian-apt-get-dpkg-packages-cleanup-commands.html
- https://askubuntu.com/questions/222348/what-does-sudo-apt-get-update-do

## pkg-config

In a _Linux_ distribution there is the highest chance that _pkg-config_ is already installed. Still, you better be sure; should it be already installed it will just tell you:

```Bash
sudo apt-get install pkg-config
```

To verify the installation, and seeing a list with all available packages:

```Bash
pkg-config --list-all
```

## Gtkmm

_Gtkmm_ is the _Gtk_ for _C++_:

```Bash
sudo apt-get install libgtkmm-3.0-dev
```

To check if the library is available as a dependency:

```Bash
pkg-config --list-all | grep gtkmm
gtkmm-3.0                      gtkmm - C++ binding for the GTK+ toolkit
```

## CMake

You will need it to compile _OpenCV_, so you better install it now:

```Bash
sudo apt-get install cmake
```
To verify that _CMake_ is installed correctly:

```Bash
cmake --version
```

## OpenCV
Be sure to install _Gtk3_ *before* compiling _OpenCV_. If you don't, the _CMake_ configuration links to _Gtk2_, and ends up in conflict as this project uses _Gtk3_. 

As a prerequisite, you need to have the following libraries from _apt-get_:

```Bash
# required:
sudo apt-get install \
   libgtk-3-dev \
   pkg-config \
   libavcodec-dev \
   libavformat-dev \
   libswscale-dev 
# Optional:
sudo apt-get install \
   python-dev \
   python-numpy \
   libjpeg-dev \
   libpng-dev \
   libtiff-dev \
   libjasper-dev \
   libdc1394-22-dev
```

Once you've installed all prerequisites, fetch the sources of the latest release of _OpenCV_ from the [official repository at github](https://github.com/opencv/opencv/releases), and unzip it:

```Bash
wget https://github.com/opencv/opencv/archive/4.0.1.zip
unzip 4.0.1.zip
```

Prepare and compile:

```Bash
cd opencv-4.0.1
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF -DCMAKE_INSTALL_PREFIX=/usr/local ..
make -j2  # Number of processors. Don't use more that you computer has.
```

Go for a walk; this takes ages. If process breaks, you can launch again by just retyping:

```Bash
make -j2
```

When compilation is done, complete the installation:

```Bash
sudo make install
sudo ldconfig
```

You can now delete the sources folder; you don't need it any more:

```Bash
cd ..
cd ..
rm -rf opencv-3.4.1
rm 3.4.1.zip
```

## Git

To install _Git_:

```Bash
sudo apt-get install git
```

And to verify that _Git_ is present:

```Bash
git --version
> git version 2.7.4
```

# Launching application in Linux

Clone the example project (if needed, replace the URL in the ``git clone`` command with the project of your choice), configure it with [debug symbols](https://bytefreaks.net/programming-2/cc-how-do-you-set-gdb-debug-flag-g-with-cmake), build it, and launch it. 

```Bash
cd go-to-your-working-folder
git clone https://github.com/raspberry-cpp-tutorials/gtk-opencv-simple.git
cd gtk-opencv-simple.git
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ../src
make
./rascapp
```

# C++ - Linux is an IDE

Let's accept, no, let's embrace that Linux is and IDE, and let's make the most out of it.

## Configure _Vim_
I use the following plugins:
- [Vundle](https://github.com/VundleVim/Vundle.vim) - The mother of all _Vim_ plugins, the one that lets you install the others.
- [YouCompleteMe](https://github.com/Valloric/YouCompleteMe#linux-64-bit) - Provides excellent auto-completion with a reasonable set up and also instant compilation. This is the plugin that makes _Vim_ as good as any IDE.  
- [NERDTree](https://github.com/scrooloose/nerdtree) - To have a folder tree on your left side. It helps you to navigate, create new folders and files, and have a general view of your project. 
- [CPP enhanced highlight](https://github.com/octol/vim-cpp-enhanced-highlight) - A somewhat better c++ syntax highlight.
- [ConqueGdb](https://vimawesome.com/plugin/conque-gdb) - To embed a _gdb_ window in Vim. It shows the position of your breakpoints and current execution cursor on your source code.

The _Vim_ configuration is in a ``.vimrc`` file in your home folder. Open it with ``vim ~/.vimrc``. Add the following content:

```Vim
set nocompatible              " be iMproved, required by Vundle.
filetype off                  " Vim makes cache for filetype plugins from runtime path. 
                              " If vundle changes runtime path it must reset before calling

" set the runtime path to include Vundle and initialize
set rtp+=~/.vim/bundle/Vundle.vim
call vundle#begin()
Plugin 'VundleVim/Vundle.vim'
Plugin 'Valloric/YouCompleteMe'
Plugin 'scrooloose/nerdtree'
Plugin 'octol/vim-cpp-enhanced-highlight'
Plugin 'Conque-GDB'
call vundle#end()            " Place rest of configuration below this line.
filetype plugin indent on    " Restore filetype autodetection deactivated above.
syntax on                    " Syntax highlighting.

set exrc                     " Load the .vimrc from current folder.
set secure                   " Prevent security issues from exrc.
```

The ``exrc`` option makes _Vim_ to load local ``.vimrc`` files, so you can further configure for a particular folder. It is handy to add the file at the [project root](https://github.com/raspberry-cpp-tutorials/gtk-opencv-simple) , so it behaves like a workspace configuration.

 
To complete _YouCompleteMeInstallation_:
```bash
sudo apt install build-essential cmake python3-dev
cd ~/.vim/bundle/YouCompleteMe
python3 install.py --clang-completer
```

For example:
- Use ``set exrc`` to make _Vim_ to load the ``.vimrc`` configuration file from the current folder.
- Use ``set secure`` (see https://vi.stackexchange.com/questions/5055/why-is-set-exrc-dangerous)

In the ``src`` folder, create a ``.vimrc`` file. This will be like a workspace configuration. In it, place:

```vimrc
set path+=src/**10
autocmd vimenter * NERDTreeVCS
```

To open include file:
- gf : Open it.
- C-W f : Open it in a separate tab.
- C-W v : Open current file in a vertical split. Then you can gf to jump to the include file.

To go back after opening an include file:
- gf : Open an include file.
- Ctrl + O : Brings you back to the previous file.
- Ctrl + I : If you're back from a file, then jumps into the next file.
- _The mnemonic would be O = OUT, I = IN => Ctrl - O brings you out, Ctrl brings you in. If every jump is like going through a door, that is_. (comment by kronn in https://stackoverflow.com/questions/133626/how-do-you-return-from-gf-in-vim)

Create a symlink from the ``src`` folder to the ``compile_commands.json``:

    ln -s build/compile_commands.json compile_commands.json

To set up formatting:
- Read this: https://www.cs.ubc.ca/~goyal/tips/vim-advanced/chapter04.txt
- In ``.vimrc``, add following elements:

```
set path+=src/**10              " For 'gf', looks in current folder, and up to 10 level of sub-sub-folders
set hidden                      " For 'gf', let's you go to next file without requiring to save current.                 
set cindent shiftwidth=4        " In C/C++, size of the tabulation increase each time you have a {
set tabstop=4                   " In all files, size of the Tab
set expandtab                   " Use spaces instead of Tab
autocmd vimenter * NERDTreeVCS  " Automatically opens NERDTree
```

To compile and run using vim and conque:
- Edit files as you wish.
- When you want to compile, or perform any other task:
  - Ctrl Z - Pauses Vim, and you're back to the command line.
  - Do whatever, but ``make``
  - ``fg`` command reopens Vim at the exact point where you left it.
  - See more ways here: https://stackoverflow.com/questions/1236563/how-do-i-run-a-terminal-inside-of-vim
- From _Vim_, type:
  - ``:ConqueGDB build/rascapp`` - The path may vary
- From Gdb:
  - Here you have some commands: https://www.cs.rochester.edu/~nelson/courses/csc_173/review/gdb.html
  - Like any other Vim window, ``[I]`` let's you type, and ``[esc]`` gets you back in Vim command mode.


## Use _Gdb_
In the first step, a little bit below, I will give short specific instructions for compiling with debug symbols, and debug the programs with _gdb_.


To debug with _gdb_, assuming that you're still in <code>build</code> folder:

```
gdb ./rascapp
[Now you're in gdb]
b main-window.cpp:10  # Place a break-point on line 10 of this file.
run                   # Run the program. It will stop at the break point.
where                 # It will show the stack trace
list                  # It will show some context.
print width           # Displays the value of this variable
n                     # Step over
s                     # Step into
c                     # To continue the program
q                     # Quit gdb 
```

## Using core dumps
When opening _gdb_ with a core dump you need to be very sure that is has be produced with the exact same application you're loading. When you're developing, you change your application several times per minute and you don't always remember. So, if possible, recompile, relaunch, reproduce the crash, and then open it with _gdb_.

- ``where`` shows the stack trace. It informs you in what method the fault happened, plus which method called it, and which method called the method which called, etc. As crashes may occur in a library, you have to look for the first entry where it is your code.
- ``frame n`` navigates to the nth entry of the stack trace. ``where`` displays a number besides each entry of the stack trace.

See more about _gdb_ commands here:
- https://www.cs.rochester.edu/~nelson/courses/csc_173/review/gdb.html

/settings
More information about this topic:

- http://www.brendangregg.com/blog/2016-08-09/gdb-example-ncurses.html
- https://wiki.ubuntu.com/Apport
- https://superuser.com/questions/849099/where-does-ubuntu-14-04-drop-core-files
- https://stackoverflow.com/questions/13122480/core-dump-apport-no-crash-report
- https://unix.stackexchange.com/questions/343275/why-is-editing-core-pattern-restricted


## Further reading

Here are some pages I liked when I did my research:

 * [C Programming in Linux Tutorial #056 - GDB debugger (1/2)](https://www.youtube.com/watch?v=rlN3XI8kuhI)
 * [Quick Intro to gdb](https://www.youtube.com/watch?v=xQ0ONbt-qPs)
 * [CppCon 2015: Greg Law " Give me 15 minutes &amp; I'll change your view of GDB"](https://www.youtube.com/watch?v=PorfLSr3DDI)
 * [Hitchhikers guide to the gdb](http://apoorvaj.io/hitchhikers-guide-to-the-gdb.html)



# Troubleshooting

I hope you don't need this section

## Git requires your credentials every single time
By default, _Git_ doesn't store your credentials, so you need to type them over and over each time you ``push`` something. It is secure, but annoying. _Git_ offers a set of ``credential-store`` commands to control how and when you have to log in:

* ``git config credential.helper store`` - Stores your credentials once for all, in a file called ``~/.git-credentials``. It is very comfortable, but a security issue because the file is not encrypted.
* ``git config credential.helper "cache --timeout 7200"`` - Caches your credentials for the specified amount of seconds (here it is 2 hours). Afterwards, or when you close your session, your credentials are forgotten.
* ``git config --unset credential.helper`` - Removes the credential configuration. Don't forget to manually remove ``~/.git-credentials``.

I personally prefer the cache solution, as it is safer and already quite painless.

Read more about this:
- https://stackoverflow.com/questions/11403407/git-asks-for-username-every-time-i-push
- https://stackoverflow.com/questions/15381198/remove-credentials-from-git

## No core dump
# Configure core dumps

Usually _Linux_ distributions save a core dump file whenever an application crashes. However, there are multiple elements that may difficult you finding the core files.

The first step is setting the maximum size of the core file with ``ulimit -c``. If it is 0, then core dumping is disabled:

```bash
ulimit -c
> 0
ulimit -c unlimited
ulimit -c
> unlimited
```

Then you need to check ``core_pattern`` configuration file to verify where, and under what name, the core files are dumped:

```bash
cat /proc/sys/kernel/core_pattern
```

Here you may find different situations:
- You find a _apport_ configuration like this:
  - ``|/usr/share/apport/apport %p %s %c %d %P``
  - The pipe ``|`` means that the content of the core file is sent to an application.
  - _Apport_ is used, among others, by _Ubuntu_ to send crash reports to the authors of the applications installed via ``apt-get``. As a consequence of its main goal, _Apport_ just ignores crash reports of user applications like the one you're trying to develop and debug.
- Or you find a relative path and file name.
- Or you find an absolute path and file name.

Depending on your preference, you can either configure _Apport_ not to ignore your core dumps, or save directly the core dumps without using another application.

## Configure _Apport_

To configure _Apport_ not to ignore crash reports of user applications, create configuration file called ``settings`` in folder ``~/.config/apport``. Most probably, the folder ``.config`` already exists, but you will need to create the ``apport`` folder:

```bash
cd ~/.config
mkdir apport
cd apport
vim settings
```
The content of the _Apport_ settings file is the following:

```config
[main]
unpackaged:true
```

Next time you have a core dump, you can use ``apport-cli``, and then option ``[K]`` to locate it:

```bash
> (rascapp:12147): GLib-CRITICAL **: 18:02:14.510: Source ID 17 was not found when attempting to remove it
> Segmentation fault (core dumped)
apport-cli
>
>*** Send problem report to the developers?
>
>After the problem report has been sent, please fill out the form in the
automatically opened web browser.
>
> What would you like to do? Your options are:
>   S: Send report (9.1 MB)
>   V: View report
>   K: Keep report file for sending later or copying to somewhere else
>   I: Cancel and ignore future crashes of this program version
>   C: Cancel
> Please choose (S/V/K/I/C): K
> Problem report file: /var/crash/_home_xxx_Documents_gtk-opencv-patterns_build_app_rascapp.1001.crash
```
Crash reports generated by _Apport_ are need to be unpacked it before you can access the contained core dump. I personally like to use a sub-folder in the temporary ``build`` directory of my work space because, as they get outdated as soon as you modify your source code, I don't want to keep them for long: 

```bash
cd ~/where/my/project/is/gtk-opencv-simple/build
rm -rf crash
mkdir crash
cd crash
apport-unpack /var/crash/_home_xxx_Documents_gtk-opencv-patterns_build_app_rascapp.1001.crash . 
```

This will create plenty of files in the selected folder, and one of them is called ``CoreDump``. This is the one you can open with ``gdb``:

```bash
gdb ../app/rascapp CoreDump
```

## Save core dumps in a file
Personally, I prefer the core dumps to be saved locally, besides the application that crashed. For this you can configure the ``core_pattern`` using a ``sysctl`` command (and you probably need to reset the ``ulimit -c``):

```bash
sudo sysctl -w kernel.core_pattern=core.%e.%p
ulimit -c unlimited
```

With the above configuration, when your application has a core dump a file named ``core.rascapp.19936`` appears within your current folder. If, like me, you run your application from the ``build`` temporary folder, then you can open the core dump with the following command:

```bash
gdb app/rascapp core.rascapp.19936
```

## core file size: cannot modify limit
Depending on your Linux distribution, you may find the following error when you modify the maximum core file size:

```
-bash: ulimit: core file size: cannot modify limit: Operation not permitted
```

The following article helps you to properly configure this limit:
- https://www.akadia.com/services/ora_enable_core.html

## Segmentation fault while compiling.
If you get an error like the following:

	[ 95%] Building CXX object modules/stitching/CMakeFiles/opencv_perf_stitching.dir/perf/opencl/perf_stitch.cpp.o

	c++: internal compiler error: Segmentation fault (program cc1plus)
	Please submit a full bug report,
	with preprocessed source if appropriate.
	See <file:///usr/share/doc/gcc-7/README.Bugs> for instructions.
	modules/stitching/CMakeFiles/opencv_perf_stitching.dir/build.make:62: recipe for target 'modules/stitching/CMakeFiles/opencv_perf_stitching.dir/perf/opencl/perf_stitch.cpp.o' failed
	make[2]: *** [modules/stitching/CMakeFiles/opencv_perf_stitching.dir/perf/opencl/perf_stitch.cpp.o] Error 4
	CMakeFiles/Makefile2:4438: recipe for target 'modules/stitching/CMakeFiles/opencv_perf_stitching.dir/all' failed
	make[1]: *** [modules/stitching/CMakeFiles/opencv_perf_stitching.dir/all] Error 2
	Makefile:162: recipe for target 'all' failed
	make: *** [all] Error 2

This is usually a problem with not having enough memory. If, like me, you're using a virtual Linux machine, then the solution is simply increasing the available memory. If not, then try not having multi-threaded compilation (don't use ``make -j`` option).

Se more about this issue: https://github.com/opencv/opencv/issues/8552

## NoExtraConfDetected: No .ycm_extra_conf.py file detected

The complete line, visible at the bottom of the _Vim_ window says:
- NoExtraConfDetected: No .ycm_extra_conf.py file detected, so no compile flags are available. Thus no semantic support for C/C++/ObjC/ObjC++

To fix this you need to have the ``compile_commands.json`` file in your ``build`` folder, plus a link to it from the source folder. Add the following lines in your main ``CMakeLists.txt`` file:

```cmake
...
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
...
```

After that, you may need to delete and recreate your ``build`` folder (see above for more indications). Then, create a symlink from the ``src`` folder into the ``build/compile_commands.json`` file:

```bash
ln -s build/compile_commands.json compile_commands.json
```
You should be good with all that.
