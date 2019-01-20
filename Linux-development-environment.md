I believe the lack of IDE in _Linux_ is because of its _Unix_ ancestor:

> *Unix* is a family of multitasking, multi-user computer operating systems that derive from the original AT&T Unix, development starting in the 1970sUnix systems are characterized by a modular design that is sometimes called the "Unix philosophy". This concept entails that the operating system provides a set of simple tools that each performs a limited, well-defined function, with a unified filesystem (the Unix filesystem) as the main means of communication, and a shell scripting and command language (the Unix shell) to combine the tools to perform complex workflows.
> See https://en.wikipedia.org/wiki/Unix

As a result, _Linux_ tends to rely on the scripting languages and filesystem to integrate the different tools. If don't know yet how to make yourself comfortable with _Vim_ and _Gdb_, then see how [Linux is an IDE (all of it)](Linux-is-an-IDE-(all-of-it)).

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