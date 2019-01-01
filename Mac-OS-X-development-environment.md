This article discusses how to configure your _Mac OS X_ to retrieve sources, build and debug such a project. 

# C++ - Xcode

In Mac OS world, the default IDE is _Xcode_. The other packages are installed via _Homebrew_.

In _Mac OS X_ world, the default IDE is _Xcode_. When you have a Mac it is free. I know plenty of people who hate it, and they have their reasons. If you know better, then use the IDE you prefer. If not, then use _Xcode_:


 * From your Mac, open _App Store_.</li>
 * Browse or search _Xcode_.</li>
 * Get it or update it.</li>
 * At first launch, it will propose to install more things. Accept them.</li>


<img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/mac-os-x-cpp-xcode.png" alt="" width="100%" class="alignnone size-full wp-image-684718" />

# Homebrew

_Homebrew_ is a package manager for _Mac OS X_. Most often, it is the easiest way to install developer tools:


 * Go visit [https://brew.sh/](https://brew.sh/)
 * Follow instructions</li>


If you have already an installed version of _Homebrew_, now it is a good moment to verify, update and fix all that is needed. Following command will give you plenty of suggestions:

```Bash
brew update
brew upgrade
brew doctor
```

Follow instructions until you have all of them fixed (well, don't get too paranoid in any case; fix all that you can).

Finally, you can remove old discarded packages with the following command:

```Bash
brew cleanup
```

# pkg-config

This package helps _CMake_ to link your project to the _OpenCV_ and _GtK_ libraries (see [Wikipedia on pkg-config](https://en.wikipedia.org/wiki/Pkg-config)).

To install it:

```Bash
brew install pkg-config
```

When installation is finished, you can check if all is right by typing (version number may vary):

```Bash
pkg-config --version
&gt; 0.29.2
pkg-config --list-all
&gt; zlib                                zlib - zlib compression library
&gt; ...                                 etc...
&gt; ...                                 etc...
&gt; ...                                 etc...
&gt; harfbuzz-icu                        HarfBuzz text shaping library ICU integration
```

# OpenCV and GtK

We install _OpenCV_ with third parties contributions. You won't need them at the beginning, but they won't bother you either. And we use _Gtkmm3_, which is the _GtK_ for C++:

```Bash
brew install opencv3 --with-contrib
brew install gtkmm3
```

To verify that libraries are now in place:

```Bash
pkg-config --list-all | grep opencv
&gt; opencv                              OpenCV - Open Source Computer Vision Library
pkg-config --list-all | grep gtkmm
&gt; gtkmm-3.0                           gtkmm - C++ binding for the GTK+ toolkit
```

# Git

You probably have it already because _brew doctor_ requires it. It comes with _Xcode_ selected tools, which you can verify with:

```Bash
xcode-select --install
```

To double-check that you indeed have it (version number may vary):

```Bash
git --version
git version 2.17.2 (Apple Git-113)
```

# CMake

Install it with _brew_:

```Bash
brew install cmake
```

# Setting up the project for simple build

The simplest way to build the project is to use terminal:

```Bash
cd navigate/to/your/project/folder
git clone https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv.git
cd raspberry-cpp-gtk-opencv
mkdir build
cd build
cmake ../src/
make
open -a rascapp
```

You can replace ``open -a [...]`` by navigating to the appropriate folder with _Finder_ and double-click the ``rascapp`` application.

If all is right, a dialog should ask your permission for the application to access the camera, and then you should see yourself in a window.

# Setting up the project for XCode

Open your terminal and type:

```Bash
cd navigate/to/your/project/folder
git clone https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv.git
cd raspberry-cpp-gtk-opencv
mkdir xcode
cd xcode
cmake -GXcode ../src/
```

Open _Xcode_, go to the main menu and _File_ &rarr; _Open..._, and look for the ``rascam.xcodeproj`` file:

<a href="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/xcode-open-cmake-project.png"><img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/xcode-open-cmake-project.png" alt="" width="1604" height="904" class="aligncenter size-full wp-image-770284" /></a>

The project will load:

 * Select the desired target from the list. You should find here all the targets declared in ``CMakeLists.txt`` configuration. Additionally, _ZERO CHECKS_ and _ALL BUILD_ are _CMake_ targets are always present when you load a _CMake_ project.</li>
 * Click on the project explorer tab. Again, there is one folder per target, plus the default _ZERO CHECKS_ and _ALL BUILD_.</li>
 * Expand the _rascapp_ folder, then the _Sources_ folder, open one of the files, and click on the side to set a break point</li>
 * Launch the application by clicking on the triangle button.</li>
 * If all goes well, you should find yourself debugging in the selected line.</li>


<a href="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/xcode-open-launch-debug-cmake-project.png"><img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/xcode-open-launch-debug-cmake-project.png" alt="" width="2804" height="1112" class="aligncenter size-full wp-image-770371" /></a>

# Troubleshooting

Hopefully, you don't need this section. It is by no means complete; I just described here the errors I've discovered in my own experience.

## Library not loaded

Sometimes, probably because of a new release in either _OpenCV_ or _Gtk_, a dependency is missing in the _Homebrew_ package. In that case, at launching or testing the application, you may encounter an error similar to the following:

```Bash
./lib/tst/rasctest 
dyld: Library not loaded: /usr/local/opt/glog/lib/libglog.0.3.5.dylib
  Referenced from: /usr/local/opt/opencv/lib/libopencv_sfm.3.4.dylib
  Reason: image not found
Abort trap: 6
```

The reason is the missing library. You can try to specifically install the missing library. Finding the right package name may be challenging, but most of the time it is very close to the library name:

```Bash
brew install glog
```

## No CMAKE_CXX_COMPILER could be found
When building the _Xcode_ project with the following command:

```Bash
cmake -GXcode ../src/
```

If you obtain the following error:

```Bash
-- The CXX compiler identification is unknown
CMake Error at CMakeLists.txt:5 (project):
  No CMAKE_CXX_COMPILER could be found.
```

Try resetting the ``xcode-select`` configuration with:

```Bash
sudo xcode-select --reset
```

Delete the ``xcode`` folder, and start again.

See more about [CMake error no CMAKE_C_COMPILER could be found using Xcode and GLFW](https://stackoverflow.com/questions/41380900/cmake-error-no-cmake-c-compiler-could-be-found-using-xcode-and-glfw).