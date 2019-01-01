# Introduction

_C++_, _OpenCV_ and _Gtk_ are a nice triplet to build applications that run on a Raspberry PI, taking images from the camera, process them, display them and have an unlimited user interface. In this article I will show you a naive path to display camera captures to a full screen window. In a second article I will amend some of the shortcomings of this too-simple method. I hope these two articles can help you through the boring problems you need to solve before reaching the place where you can have fun.

I assume that you know about coding but you are not familiar with _C++_, _Gtk_ or _OpenCV_. It was my case when I started this little project, and I spent a huge amount of time discovering the specifics of this rich language and its dependencies. As this is not a _C++_ tutorial, I will only name the concepts and provide links to the explanations.

Here you will find the project sources: [https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv](https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv). The master branch shows only the very first step of this tutorial. Further steps are in branches Step1, Step2, etc. To have the full version, you can check out the last step, or the last release.

An important element is to be able to build and test your project in your preferred desktop computer or notebook. _Raspberry Pi_ is meant to be an embedded system platform. It is an amazing one, but has not the right keyboard, mouse, monitor or amount of memory required to be a comfortable as a development tool.
I'm using the following technical stack:

 * **_Raspberry Pi_** - The ultimate goal is to launch the application on it.
 * **_CMake_** - This is the needed ingredient to make your code buildable on most of the platforms. It also exports your project to  Xcode, VisualStudio, Eclipse and a long list of others, so you will be able to choose your preferred IDE.
 * **_Mac OS X_, _Ubuntu_, _Windows_** - Where you can write and test your application.
 * **_C++_** - _Python_ is fashionable, young, efficient and well supported by Raspberry folks. But I happen to like _C++_ more. If _Python_ is your thing, then stop reading.
 * **_OpenCV_** - One very widely used open source (hence the Open) computer vision (hence the CV) library.
 * **_Gtkmm_, which is the _C++_ oriented port of _Gtk_** - Although _OpenCV_ lets you display images on screen, it is somewhat limited when interacting with the user. Being easily compatible, _Gtk / Gtkmm_ are a great complement to _OpenCV_ for building real user interfaces around computer vision applications.


# Installing your Development environment

The first thing you need is a working development environment. I've tried the three majors:
*  _Mac OS X_, _Windows_ and _Linux_. _Linux_ instructions also apply to _Raspberry_.

## Development environment for Mac OS

In Mac OS world, the default IDE is _Xcode_. The other packages are installed via _Homebrew_.

### C++ - Xcode

You have a Mac, so you're entitled to use _Xcode_ for free. I know that plenty of people who hate it, and they have their reasons. If you know better, then use the IDE you prefer. If not, then use _Xcode_:


 * From your Mac, open _App Store_.
 * Browse or search _Xcode_.
 * Get it or update it.
 * At first launch, it will propose to install more things. Accept them.


<img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/mac-os-x-cpp-xcode.png" alt="" width="100%" class="alignnone size-full wp-image-684718" />

### Homebrew

 It is a package manager for Mac OS X, and the easiest way to install the rest of packages you need.


 * Go visit [https://brew.sh/](https://brew.sh/)
 * Follow instructions


If you have already an installed version of _Homebrew_, now it is a good moment to verify, update and fix all that is needed. Following command will give you plenty of suggestions:

<pre>
$ brew update
$ brew doctor
</pre>

Follow instructions until you have all of them fixed (well, don't get too paranoid in any case; fix all that you can).

### pkg-config

This package helps to link your project to the _OpenCV_ and _GtK_ libraries (see [Wikipedia on pkg-config](https://en.wikipedia.org/wiki/Pkg-config)).

To install it:

<pre>
$ brew install pkg-config
</pre>

When installation is finished, you can check if all is right by typing:

<pre>
$ pkg-config --version
&gt; 0.29.2
$ pkg-config --list-all
&gt; zlib                                zlib - zlib compression library
&gt; ...                                 etc...
&gt; ...                                 etc...
&gt; ...                                 etc...
&gt; harfbuzz-icu                        HarfBuzz text shaping library ICU integration
</pre>

### OpenCV and GtK

We install _OpenCV_ with third parties contributions. You won't need them at the beginning, but they won't bother you either. And we use _Gtkmm3_, which is the _GtK_ for C++:

<pre>
brew install opencv3 --with-contrib
brew install gtkmm3
</pre>

To verify that libraries are now in place:

<pre>
$ pkg-config --list-all | grep opencv
&gt; opencv                              OpenCV - Open Source Computer Vision Library
$ pkg-config --list-all | grep gtkmm
&gt; gtkmm-3.0                           gtkmm - C++ binding for the GTK+ toolkit
</pre>

### Git
You probably had it installed when you ran _brew doctor_, and it required to execute the following:

<pre>
$ xcode-select --install
</pre>

To verify that you indeed have it:

<pre>
$ git --version
git version 2.17.2 (Apple Git-113)
</pre>

## Development environment for Windows

TODO

## Development environment for Linux (Debian)

To write this part, my initial intention after installing a fresh _Ubuntu_ distribution was to set up any well known IDE and click around until I could compile, debug and run the project. Boy, was I not naive! Several days later, I have had discarded _Clion_ because it is a paying application, I had unsuccessfully tried _Code::Blocks_, _Eclipse_, and lost my patience before trying _Qt Builder_ -- yet, I have not been able to find an acceptable IDE to just do the basic stuff with reasonable simplicity. And then I found this [Stack Oveflow question «C++ IDE for Linux?»](https://stackoverflow.com/questions/24109/c-ide-for-linux) where accepted and most voted answer states that _«UNIX is an IDE. All of it»_.

### C++ - Linux is an IDE

Let's accept that in Linux we are not going to get a fancy IDE and content ourselves with a text editor. Two popular choices are:

 * [Sublime Text](https://www.sublimetext.com/docs/3/linux_repositories.html)
 * Real hardcore geeks can [configure Vim to be an IDE](https://coderoncode.com/tools/2017/04/16/vim-the-perfect-ide.html).


The tool to debug code is _gdb_. It seems bleak, but you can actually do quite a job with it. Have a look on those videos:

 * [C Programming in Linux Tutorial #056 - GDB debugger (1/2)](https://www.youtube.com/watch?v=rlN3XI8kuhI)
 * [Quick Intro to gdb](https://www.youtube.com/watch?v=xQ0ONbt-qPs)
 * [CppCon 2015: Greg Law " Give me 15 minutes &amp; I'll change your view of GDB"](https://www.youtube.com/watch?v=PorfLSr3DDI)
 * [Hitchhikers guide to the gdb](http://apoorvaj.io/hitchhikers-guide-to-the-gdb.html)


In the first step, a little bit below, I will give short specific instructions for compiling with debug symbols, and debug the programs with _gdb_.

### apt-get

This is the official package manager of most _Linux_ distribution. Most popular applications are distributed through it and it is most usually pre-installed.

### pkg-config

In a linux distribution, there is the highest chance that _pkg-config_ is already installed. Anyway, you can give it a try; should it be already installed it will just tell you:

<pre>
sudo apt-get update
sudo apt-get install pkg-config
</pre>

### CMake

You will need it to compile _OpenCV_, so you better install it now:

<pre>
$ sudo apt-get install cmake
</pre>

### OpenCV

As a prerequisite, you need to have the following libraries from _apt-get_:

<pre>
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
</pre>

Once you've installed all prerequisites, fetch the latest version of _OpenCV_ sources, and unzip it:

<pre>
$ wget https://github.com/opencv/opencv/archive/3.4.1.zip
$ unzip 3.4.1.zip
</pre>

Prepare and compile:

<pre>
$ cd opencv-3.4.1
$ mkdir build
$ cd build
$ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..
$ make -j4  # Number of processors. Don't use more that you computer has.
</pre>

Go for a walk; this takes ages. If process breaks, you can launch again by just retyping:

<pre>
$ make -j4
</pre>

When compilation is done, complete the installation:

<pre>
$ sudo make install
$ sudo ldconfig
</pre>

To check if the library is available as a dependency:

<pre>
$ pkg-config --list-all | grep opencv
&gt; opencv                         OpenCV - Open Source Computer Vision Library
</pre>

You can now delete the sources folder; you don't need it any more:

<pre>
$ cd ..
$ cd ..
$ rm -rf opencv-3.4.1
$ rm 3.4.1.zip
</pre>

### Gtkmm

_Gtkmm_ is the _Gtk_ for _C++_:

<pre>
$ sudo apt-get install libgtkmm-3.0-dev
</pre>

To check if the library is available as a dependency:

<pre>
$ pkg-config --list-all | grep gtkmm
gtkmm-3.0                      gtkmm - C++ binding for the GTK+ toolkit
</pre>

### Git

To install _Git_:

<pre>
$ sudo apt-get install git
</pre>

And to verify that _Git_ is present:

<pre>
$ git --version
&gt; git version 2.7.4
</pre>

# The project's folder structure

There are several great articles that discuss about the best folder structure for a project built with _CMake_:


 * [https://arne-mertz.de/2018/06/cmake-project-structure/](https://arne-mertz.de/2018/06/cmake-project-structure/): I like this one because it discusses how to integrate those header-only libraries, and uses _Catch_ as an example.
 * [https://rix0r.nl/blog/2015/08/13/cmake-guide/](https://rix0r.nl/blog/2015/08/13/cmake-guide/): I like this one because it shows in detail how to configure CMake and why, and also acknowledges the difference between library (which is easily unit tested) and application (which is the user interface, and not very easy to unit test).


In this first stage (there is more on the second part of the article), I'm proposing a simplified folder structure. Projects having multiple executables and libraries need one folder per module, and the structure is much more complex. In this case, as there will be one single executable, I'm just having one root folder, called <code>src</code> and, in it, one folder for each type of file - sources, headers and resources.

<pre>
.gitignore  &lt;-- Ignore xcode, codeb, build folders.
/src  &lt;----- All sources are here
   CMakeList.txt  &lt;-- The CMake configuration file.
      /cpp  &lt;----- Contains the C++ source files.
      /hpp  &lt;----- Contains the C++ header files.
      /res  &lt;----- Contains resource files.
/build  &lt;----- Contains the temporary build files. 
                 Not under version control
/xcode  &lt;----- Contains the XCode project.
                 Not under version control.
/codeb  &lt;----- Contains the Code::Blocks project. 
                 Not under version control. 
</pre>

# Step 1 - A single-window application
In this first step we build a very simple single-window application using _CMake_ to configure the project and _Gtk_ to display windows. Source code is available as master branch at: [https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv](https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv). To retrieve it:

## Configure the project with _CMake_

This is the _CMakeLists.txt_ that goes on the _src_ folder:

<pre>
# src/CMakeLists.txt
cmake_minimum_required(VERSION 3.3 FATAL_ERROR)

# Project name and current version
project(rascam VERSION 0.1 LANGUAGES CXX)

# Enable general warnings
# See http://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall")

# Use 2014 C++ standard.
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Must use GNUInstallDirs to install libraries into correct locations on all platforms:
include(GNUInstallDirs)

# Pkg_config is used to locate headers and files for dependency libraries:
find_package(PkgConfig)

# Defines variables GTKMM_INCLUDE_DIRS, GTKMM_LIBRARY_DIRS and GTKMM_LIBRARIES.
pkg_check_modules(GTKMM gtkmm-3.0)

# Adds GTKMM_INCLUDE_DIRS, GTKMM_LIBRARY_DIRS to the list of folders the
# compiler and linker will use to look for dependencies:
link_directories( ${GTKMM_LIBRARY_DIRS} )
include_directories( ${GTKMM_INCLUDE_DIRS} )

# Declares a new executable target called rascapp
# and lists the files to compile for it:
add_executable(rascapp
    cpp/main.cpp    
    cpp/main-window.cpp
)

# Adds the folder with all headers:
target_include_directories(rascapp PRIVATE hpp)

# Link files:
target_link_libraries(rascapp
   ${GTKMM_LIBRARIES}  
)
</pre>

Let's review the commands one by one:


 * <code>cmake_minimum_required</code> requires a minimum version of _CMake_. This allows you do confidently use the features existing in the specified version, or show an explicit error message if installed version is too old. 
 * <code>project</code> declares the name of the global project, <code>rascam</code>, specifies the current version and list the languages that we are using, namely C++. Historically, the extension for _C++_ was <code>*.c++</code>, but in some context there are problems with «+», so they switched to <code>cpp</code> or <code>cxx</code>. In _CMake_, <code>CXX</code> means _C++_.
 * <code>set(CMAKE_CXX...)</code> sets a few flags that are appropriate for modern _C++_. 
 * <code>find_package(PkgConfig)</code> links to the <code>pkg-config</code> command, so we can use it later on.
 * <code>pkg_check_modules(GTKMM gtkmm-3.0)</code> does the same as executing <code>pkg-config gtkmm-3.0</code> in the terminal (try it, if you wish), and then copies each section of the answer into variables prefixed with the specified <code>GTKMM</code>. Therefore, after this command we have three variables named <code>GTKMM_LIBRARY_DIRS</code>, <code>GTKMM_INCLUDE_DIRS</code> and <code>GTKMM_LIBRARIES</code>.
 * Then we declare a target. One project can have multiple targets. In general, targets comprise executables or libraries which are defined by calling <code>add_executable</code> or  <code>add_library</code> and which can have many properties set (see [distinction between a “target” and a “command”](https://stackoverflow.com/questions/11971917/why-does-cmake-make-a-distinction-between-a-target-and-a-command)). As this is a single target project, it is perfectly convenient to define the target directly in the main <code>CMakeLists.txt</code> file. We list the source files to compile to create the target.
 * <code>target_include_directories</code> sets the list of folders where to look for the files referred in sources as <code>include "..."</code>.
 * <code>target_link_libraries</code> sets the list of libraries the linker (see about [what do linkers do](https://stackoverflow.com/questions/3322911/what-do-linkers-do)) has to link to complete the build.


In case you  want to read more about compilation steps:


 * [How C++ Works: Understanding Compilation](https://www.toptal.com/c-plus-plus/c-plus-plus-understanding-compilation)
 * [Stack Overflow - How does the compilation/linking process work?](https://stackoverflow.com/questions/6264249/how-does-the-compilation-linking-process-work)


## The _Gtk_ startup

All _C++_ executables need a <code>main</code> method as entry point. To launch a _GtK_ application, you need to specify a main window, which will act as a base for all other user interaction, including to open more windows.

[sourcecode language="CPP"]
#include "main-window.hpp"

int main(int argc, char* argv[])
{
    auto app
        = Gtk::Application::create(argc,
                                   argv,
                                   "raspberry-cpp-gtk-opencv");

    MainWindow mainWindow(300, 300);
    return app->run(mainWindow);
}
[/sourcecode]

Declaring a variable as <code>auto</code> specifies that [the type of the variable that is being declared will be automatically deduced from its initialiser](https://en.cppreference.com/w/cpp/language/auto). This is called [type inference](https://en.wikipedia.org/wiki/Type_inference).

The call to <code>Gtk::Application::create</code> initialises a new _GtK_ execution context, passes the [Program Arguments](https://www.gnu.org/software/libc/manual/html_node/Program-Arguments.html), and sets the [application id](https://developer.gnome.org/ChooseApplicationID/) (that can be anything, but convention says that it should contain your domain name in reverse, followed by its name, like in <code>ch.agl-developpement.cpp-tutorial.raspberry-cpp-gtk-opencv</code>)

Once you have a context ready you can use it to open a window. The window that can be an instance of any class that extends <code>Gtk::Window</code>. In this case our main window is called quite explicitly <code>mainWindow</code> and it is an instance of class <code>MainWindow</code>, that we will define later.

The way we define (see the difference between [define and declare](https://msdn.microsoft.com/en-us/library/0e5kx78b.aspx)) the <code>mainWindow</code> variable makes it an _automatic_ variable (not same as <code>auto</code> type inference modifier seen before). Automatic variables are initialised and allocated in memory at the point of definition, and uninitialised and deallocated automatically when their scope is ended (read more about [scope](https://en.wikipedia.org/wiki/Scope_(computer_science))). On a local variable, this happens at the closing '}' of their code block. We don't need to care about deleting automatic variables (see, in contrast, [Dynamic memory allocation with new and delete](https://www.learncpp.com/cpp-tutorial/69-dynamic-memory-allocation-with-new-and-delete/), or also [dynamic memory allocation here at geeks for geeks](https://www.geeksforgeeks.org/c-plus-plus/#Dynamic%20memory%20allocation)).

Whenever the type of variable is a class (as opposed to a basic type like <code>int</code>), the class constructor is called with the construction arguments and returns the initialised instance. In this case, construction arguments are the initial size of the window.

The call to <code>run</code> will return when the user closes the window. This gives to _Gtk_ execution context the opportunity to control the [exit status](https://en.wikipedia.org/wiki/Exit_status).

## The basic _GtK_ Window
In _Gtk_, all buttons, labels, checkboxes and elements that displays or interacts with the user are called _Widgets_. Here is a [gallery of _Widgets_](https://developer.gnome.org/gtk3/stable/ch03.html).

Then, _gtkmm_ adds its own sauce:

<blockquote>
_gtkmm_ arranges widgets hierarchically, using containers. A Container widget contains other widgets. Most gtkmm widgets are containers. Windows, Notebook tabs, and Buttons are all container widgets. There are two flavours of containers: single-child containers, which are all descendants of Gtk::Bin, and multiple-child containers, which are descendants of Gtk::Container. Most widgets in gtkmm are descendants of Gtk::Bin, including Gtk::Window

See [_Gtkmm_ official documentation](https://developer.gnome.org/gtkmm-tutorial/stable/sec-multi-item-containers.html.en).
</blockquote>

<h3><code>MainWindow</code> class declaration - the header</h3>

<code>class MainWindow : public Gtk::Window</code> declares <code>MainWindow</code> as [a class](https://www.geeksforgeeks.org/c-classes-and-objects/), and as descendant of, or inheriting from, <code>Gtk::Window</code>. The <code>public</code> modifier makes all public members of the ancestor to be also public members of the descendant. Public inheritance is the most usual way of extending a class (in contrast to [private inheritance](https://www.bogotobogo.com/cplusplus/private_inheritance.php)). We are providing <code>MainWindow</code> to the _Gtk_ execution context, which is expecting all functionalities of a <code>Gtk::Window</code> to be available, so we avoid restricting their access.

As a descendant of <code>Gtk::Window</code>, <code>MainWindow</code> is a single-child container that can only contain one <code>Gtk::Widget</code>. I choose it to be a <code>Gtk::Box</code>, which is a <code>Gtk::Container</code> so, in turn, it is able to contain several _widgets_. In this occasion I want them to be one <code>Gtk::Button</code> and two <code>Gtk::Label</code>, to illustrate the _Packing_ mechanism that _GtK_ uses to stack together a bunch of controls. For <code>MainWindow</code> to respond to clicks on the button, we declare a <code>buttonClick</code> method (could be any other name, but keep them meaningful) -- I'm explaining later how to connect the 'click' signal to it.

[sourcecode language="CPP"]
#ifndef MAIN_WINDOW_H
#define MAIN_WINDOW_H

#include <gtkmm.h>

class MainWindow : public Gtk::Window {
public:
    MainWindow(int width, int height);
    virtual ~MainWindow() = default;

private:
    void buttonClick();
    Gtk::Button m_button;
    Gtk::Box m_box;
    Gtk::Label m_label1, m_label2;
};

#endif
[/sourcecode]

The two first methods are the constructor and the destructor. As said before, constructor is called every time we declare a new instance of this class. This constructor accepts initial width and height of the window as parameters.

Whenever an instance is destroyed, the class destructor is called to perform all needed clean up tasks. This destructor has two important modifiers:

 * <code>virtual</code> means that, in case of inheritance, the method called will be that of the dynamic type. Read more about [what is dynamic type of object](https://stackoverflow.com/questions/7649649/what-is-dynamic-type-of-object), [virtual functions](https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_72/rzarg/cplr139.htm), and why most of the time it is a good idea to have [virtual destructors](https://www.geeksforgeeks.org/virtual-destructor/).
 * <code>default</code> means that we define this destructor to have a default implementation. The default implementation of a destructor is able to deallocate all defined members of the class, which are <code>m_box</code>, <code>m_button</code>, <code>m_label1</code> and <code>m_label2</code> (code&gt;buttonClick</code> is a method therefore it does not need allocation or deallocation). By specifying the default implementation, we spare ourselves the need to define the destructor.


The memory model of _C++_ has no [garbage collector](https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)). Reserving and freeing memory is relies on the presence of class constructors and destructors and on a strategy called [Resource Acquisition Is Initialisation, or RAII](https://www.tomdalling.com/blog/software-design/resource-acquisition-is-initialisation-raii-explained/).

<h3><code>MainWindow</code> class definition - the source</h3>

Declaration of <code>MainWindow</code> requires two further definitions - the class constructor and the <code>buttonClick</code> method. Here is the code:

[sourcecode language="CPP"]
#include "main-window.hpp"
#include <iostream>

MainWindow::MainWindow(int witdh, int height)
    : m_button("Hello World"), m_box(Gtk::ORIENTATION_VERTICAL), m_label1("First Label"), m_label2("Second Label")
{
    // Configure this window:
    this->set_default_size(witdh, height);

    // Connect the 'click' signal and make the button visible:
    m_button.signal_clicked().connect(
        sigc::mem_fun(*this, &MainWindow::buttonClick));
    m_button.show();

    // Make the first label visible:
    m_label1.show();

    // Make the second label visible:
    m_label2.show();

    // Pack all elements in the box:
    m_box.pack_start(m_button, Gtk::PACK_SHRINK);
    m_box.pack_start(m_label1, Gtk::PACK_SHRINK);
    m_box.pack_start(m_label2, Gtk::PACK_EXPAND_WIDGET);

    // Add the box in this window:
    add(m_box);

    // Make the box visible:
    m_box.show();
}

void MainWindow::buttonClick()
{
    std::cout << "Hello World" << std::endl;
}
[/sourcecode]

The full name of the constructor is <code>MainWindow::MainWindow</code>, meaning it is the function called <code>MainWindow</code> (the name of the constructor is the same as the class) that belongs to the class <code>MainWindow</code>. It takes <code>width</code> and <code>height</code> as parameters, and starts by calling the constructors of all declared members (read more about [constructor member initialiser lists](https://www.learncpp.com/cpp-tutorial/8-5a-constructor-member-initializer-lists/)).

Then we set the window's default size by calling <code>[this-&gt;set_default_size](https://developer.gnome.org/gtk3/stable/GtkWindow.html#gtk-window-set-default-size)</code>. The <a href="https://www.geeksforgeeks.org/this-pointer-in-c/"><code>this</code> is a pointer to the current class instance</a>. As it is a pointer, we use <code>-&gt;</code> to access its members. As class <code>MainWindow</code> extends <code>Gtk::Window</code>, this instance contain all public or protected members of this class and those of the the parent class. This is called <a href="https://www.geeksforgeeks.org/inheritance-in-c/" rel="noopener" target="_blank">inheritance</a>. The use of <code>this</code> pointer is actually optional, and the following snippet would also be valid:.

<pre>
// Configure this window (now, without the 'this'):
set_default_size(witdh, height);
</pre>

Next we want to react to the <code>m_button</code> being clicked. One way to achieve this is to connect a function to the click signal of the <code>m_button</code> instance (to see all available signals of a widget, you can check the official documentation, for example, the <a href="https://developer.gnome.org/gtkmm-tutorial/stable/sec-pushbuttons.html" rel="nofollow"><code>Gtk::Button</code> has only the _clicked_ signal</a>). Connecting functions to widget's signals allows to process the event from anywhere in the code, as long as you have access to the widget and you can provide the address of the function.

<pre>
m_button.signal_clicked().connect([address of the method to call]);
</pre>

The address of the function could be as simple as placing the function's name (see about the <a href="https://www.geeksforgeeks.org/address-function-c-cpp/" rel="noopener" target="_blank">address of a function</a>). Our case is more complex because the function we want to specify is a member of a class. Member functions need to be provided with the <code>this</code> pointer, so it can access other members of the same instance. To build the pointer to a method of a specific instance, we use <a href="http://www.cplusplus.com/reference/functional/mem_fun/" rel="nofollow" target="_blank"><code>sigc::mem_fun</code></a>:
<pre>
sigc::mem_fun(                    // Convert member function to function pointer.
   *this,                         // The address of the instance.
   &amp;MainWindow::buttonClick   // The address of the method.
);
</pre>

By default, widgets are not visible. We need to set their visibility explicitly by calling <code>show()</code>. We do this for all widgets, including the <code>m_box</code>.

Next, we pack all elements in the box. During initialisation we already set the box to <a href="https://developer.gnome.org/gtk3/stable/gtk3-Standard-Enumerations.html#GtkOrientation" rel="nofollow"><code>Gtk::ORIENTATION_VERTICAL</code></a>, which means that widgets will be positioned one below the other, using all available horizontal space. <code>pack_start</code> adds a new widget to the box, <code>Gtk::PACK_SHRINK</code> specifies that the widget's vertical size should be as small as possible (<code>Gtk::ORIENTATION_VERTICAL</code> already specifies that all widgets in the box should have a width as big as possible, so the result will be widgets very wide and very flat.)

In contrast, <a href="https://developer.gnome.org/gtkmm-tutorial/stable/sec-multi-item-containers.html" rel="nofollow"><code>Gtk::PACK_EXPAND_WIDGET</code></a> specifies that the widget should take all available space. This makes the <code>m_label2</code> to expand when the user expands the window (you can test this shortly).

The last step is to make the <code>m_box</code> itself visible.

As for the <code>buttonClick</code> method, we just display a message to the [standard output](https://www.geeksforgeeks.org/basic-input-output-c/).

## Launching application in XCode

Start by checking out the source code in some folder where you want place the project. Enter the checked out folder and create a <code>xcode</code> folder that will contain all working data for _Xcode_. Enter the working folder, create the _Xcode_ project:

<pre>
$ cd go-to-your-working-folder
$ git clone https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv.git
$ cd raspberry-cpp-gtk-opencv
$ mkdir xcode
$ cd xcode
$ cmake -G Xcode ../src
$ make
</pre>

Now open _Xcode_, from the menu, do a _File_ and _Open_ and navigate for the <code>xcode</code> folder, and open one file called <code>rascam.xcodeproj</code> (notice that <code>rascam</code> is the name of the project specified in _Cmake_. The navigator shall open, showing one folder per target. Some of the targets, like <code>ALL_BUILD</code> and <code>ZERO_CHECK</code> are _Xcode_ internals. There should be one target called <code>rascapp</code>, which is the name of the executable target in <code>Cmake</code>. You will find there your sources and headers. Open any one that you fancy, and place a break point. Then select the <code>rascapp</code> target in the non-descript drop list in the tool bar and, finally, play. If all is right, the application should execute. It is possible that the windows is not on top, so you don't see it directly.

<a href="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/mac-os-x-xcode-cpp-debug-cmake-project.jpg"><img src="https://cdncontribute.geeksforgeeks.org/wp-content/uploads/mac-os-x-xcode-cpp-debug-cmake-project.jpg" alt="" width="2162" height="1196" class="aligncenter size-full wp-image-712846" /></a>

## Launching application in VisualStudio

## Launching application in Linux

Clone the example project, configure it with [debug symbols](https://bytefreaks.net/programming-2/cc-how-do-you-set-gdb-debug-flag-g-with-cmake), and build it:

<pre>
$ cd go-to-your-working-folder
$ git clone https://github.com/cpp-tutorial/raspberry-cpp-gtk-opencv.git
$ cd raspberry-cpp-gtk-opencv
$ mkdir build
$ cd build
$ cmake -DCMAKE_BUILD_TYPE=Debug ../src
$ make
</pre>

To debug with _gdb_, assuming that you're still in <code>build</code> folder:

<pre>
$ gdb ./rascapp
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
</pre>

# Step 2 - A bit of refinement

This second step adds a couple of small improvements to the application. First one is to react to key events. As the application will be on the _Raspberry Pi_, and not always easily accessible via a mouse, it may be handy to have some keyboard shortcuts, in particular to toggle full size window or close application. The second improvement is to log events in the system log. Applications that run from command line can <code>cout</code> messages that are directly visible. However, if you launch your window application from a user desktop, you will not see the console, nor the result of <code>cout</code>.

## Logging to syslog

As window application are usually launched from the desktop, the content produced via <code>cout</code> is not easily visible. Instead, you can [submit syslog messages](https://www.gnu.org/software/libc/manual/html_node/Submitting-Syslog-Messages.html) (see also a [syslog example](https://www.gnu.org/software/libc/manual/html_node/Syslog-Example.html)). It is quite easy to do, and works across all platforms.

In _Linux_ (_Ubuntu_), you can see the system logs via the [System Log](https://www.howtogeek.com/117878/how-to-view-write-to-system-log-files-on-ubuntu/) application. In _Mac OS X_ it is the [Console](https://support.apple.com/en-en/guide/console/welcome/mac) application. In _Windows_ you can use the [Event viewer](https://www.howtogeek.com/123646/htg-explains-what-the-windows-event-viewer-is-and-how-you-can-use-it/).

## Reacting to keyboard events

Another way to react to events is to override a specific function in the Widget, that is called whenever that event happens. For example, to react to keyboard events in the <code>MainWindow</code> we have to override the <code>on_key_press_event</code> method. To [override a function in _C++_](https://www.geeksforgeeks.org/function-overloading-vs-function-overriding-in-cpp/):


 * The function has to be declared as <code>virtual</code> in one of the ancestors of our class.
 * We need to declare it again, in our class, with the exact same signature and accessibility.
 * We may add the <code>override</code> keyword on the function declaration, to acknowledge the fact that we're overriding an existing method from a parent class. The compiler shows an error when we use <code>override</code> on a method that doesn't exist or it is not <code>virtual</code>.


<code>on_key_press_event</code> is declared in class <code>Gtk::Widget</code> as follows:

<pre>
/// This is a default handler for the signal signal_key_press_event().
virtual bool on_key_press_event(GdkEventKey* key_event);
</pre>

In consequence, we have to re-declare it our class.

[sourcecode language="CPP"]
#ifndef MAIN_WINDOW_H
#define MAIN_WINDOW_H

#include <gtkmm.h>

#include "camera-drawing-area.hpp"

class MainWindow : public Gtk::Window {
public:
    MainWindow(int width, int height);
    virtual ~MainWindow() = default;

protected:
    bool on_key_press_event(GdkEventKey* event) override;

private:
    void buttonClick();
    bool probablyInFullScreen;
    Gtk::Button m_button;
    Gtk::Box m_box;
    Gtk::Label m_label1;
    CameraDrawingArea cameraDrawingArea;
};

#endif
[/sourcecode]

The Widget where the event is originated is the first to receive it on its <code>on_xx_xxx_event()</code> event handler. If it returns <code>true</code>, the event is considered handled and nothing more is done about it. On the contrary, if the handler cannot do anything about the event, it returns <code>false</code> making the event to be offered to the same handler of its parent widget, and parent's parent, and so on (see about [event propagation](https://developer.gnome.org/gtkmm-tutorial/stable/sec-keyboardevents-propagation.html) in the official documentation). The default implementation of handlers like <code>on_key_press_event</code> is to do nothing but returning <code>false</code>, so events are propagated unless otherwise specified.

[Ctrl] + [C]</code> exits the application, [F] or [f] toggle the full screen mode, and [esc] turns the full mode off:

[sourcecode language="CPP"]
#include "main-window.hpp"
#include <syslog.h>

MainWindow::MainWindow(int witdh, int height)
    : probablyInFullScreen(false), m_button("Hello World"), m_box(Gtk::ORIENTATION_VERTICAL), m_label1("First Label")
{
    // Configure this window:
    this->set_default_size(witdh, height);

    // Connect the 'click' signal and make the button visible:
    m_button.signal_clicked().connect(
        sigc::mem_fun(*this, &MainWindow::buttonClick));
    m_button.show();

    // Make the first label visible:
    m_label1.show();

    // Make the second label visible:
    cameraDrawingArea.show();

    // Pack all elements in the box:
    m_box.pack_start(m_button, Gtk::PACK_SHRINK);
    m_box.pack_start(m_label1, Gtk::PACK_SHRINK);
    m_box.pack_start(cameraDrawingArea, Gtk::PACK_EXPAND_WIDGET);

    // Add the box in this window:
    add(m_box);

    // Make the box visible:
    m_box.show();

    // Activate Key-Press events
    add_events(Gdk::KEY_PRESS_MASK);
}

void MainWindow::buttonClick()
{
    syslog(LOG_NOTICE, "Hello world!");
}

bool MainWindow::on_key_press_event(GdkEventKey* event)
{
    switch (event->keyval) {
    // Ctrl + C: Ends the app:
    case GDK_KEY_C:
    case GDK_KEY_c:
        if ((event->state & GDK_CONTROL_MASK) == GDK_CONTROL_MASK) {
            get_application()->quit();
        }
        return true;

    // [F] toggles fullscreen mode:
    case GDK_KEY_F:
    case GDK_KEY_f:
        if (probablyInFullScreen) {
            unfullscreen();
            probablyInFullScreen = false;
        }
        else {
            fullscreen();
            probablyInFullScreen = true;
        }
        return true;

    // [esc] exits fullscreen mode:
    case GDK_KEY_Escape:
        unfullscreen();
        probablyInFullScreen = false;
        return true;
    }

    return false;
}
[/sourcecode]

By default, the events are not captured. <code>add_events(Gdk::KEY_PRESS_MASK)</code> activates the capture of keyboard events.

The functions to toggle full screen are <code>fullscreen()</code> and <code>unfullscreen()</code>, both belong to the <code>Gtk::Window</code> class (here we're omitting the <code>this</code> pointer). The documentation warns that [you shouldn’t assume the window is definitely full screen afterward, because other entities](https://developer.gnome.org/pygtk/stable/class-gtkwindow.html#method-gtkwindow--fullscreen) (e.g. the user or window manager) could toggle it on or off again, and not all window managers honor those requests. That's why we have added a <code>probablyInFullScreen</code> status, that conveys the possibility that window is not in the expected state.

To exit the application we are not directly calling <code>exit()</code>, instead we use <code>get_application()-&gt;quit()</code> to tell the _Gtk_ execution context to call <code>exit</code>. It will, eventually, but first it is going to close all windows and open devices for us.

# Step 3 - Display camera capture - Rough way
To capture images we're using _OpenCV_. If you just want to capture an image from the camera, you could use other libraries, but the final objective is to apply computer vision algorithms to the captured image. Hence, _OpenCV_ is the best alternative.

## Bundling Mac OS X application

For security reasons, _Mac OS X_ forces applications to request user's permission before using the camera. The procedure for this is to include a <code>Info.plist</code> file with the necessary content:

 * Some indications about version number and author.
 * A key <code>NSCameraUsageDescription</code> with the description on why your application needs the camera. The message you write here is displayed to the user, who has to accept it. If he doesn't accept, the system terminates your application.


The procedure is to include a <code>MacOSXBundleInfo.plist.in</code> file, which is a template; some of the entries can be governed by properties in the <code>CMakeLists.txt</code> file, and others you can put yourself. The file is placed in <code>src/res</code> folder and has the following content:

<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;!DOCTYPE plist PUBLIC 
    "-//Apple Computer//DTD PLIST 1.0//EN" 
    "http://www.apple.com/DTDs/PropertyList-1.0.dtd"&gt;
&lt;plist version="1.0"&gt;
&lt;dict&gt;
    &lt;key&gt;CFBundleDevelopmentRegion&lt;/key&gt;
    &lt;string&gt;English&lt;/string&gt;
    &lt;key&gt;CFBundleExecutable&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_EXECUTABLE_NAME}&lt;/string&gt;
    &lt;key&gt;CFBundleGetInfoString&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_INFO_STRING}&lt;/string&gt;
    &lt;key&gt;CFBundleIconFile&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_ICON_FILE}&lt;/string&gt;
    &lt;key&gt;CFBundleIdentifier&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_GUI_IDENTIFIER}&lt;/string&gt;
    &lt;key&gt;CFBundleInfoDictionaryVersion&lt;/key&gt;
    &lt;string&gt;6.0&lt;/string&gt;
    &lt;key&gt;CFBundleLongVersionString&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_LONG_VERSION_STRING}&lt;/string&gt;
    &lt;key&gt;CFBundleName&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_BUNDLE_NAME}&lt;/string&gt;
    &lt;key&gt;CFBundlePackageType&lt;/key&gt;
    &lt;string&gt;APPL&lt;/string&gt;
    &lt;key&gt;CFBundleShortVersionString&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_SHORT_VERSION_STRING}&lt;/string&gt;
    &lt;key&gt;CFBundleSignature&lt;/key&gt;
    &lt;string&gt;????&lt;/string&gt;
    &lt;key&gt;CFBundleVersion&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_BUNDLE_VERSION}&lt;/string&gt;
    &lt;key&gt;CSResourcesFileMapped&lt;/key&gt;
    &lt;true/&gt;
    &lt;key&gt;NSHumanReadableCopyright&lt;/key&gt;
    &lt;string&gt;${MACOSX_BUNDLE_COPYRIGHT}&lt;/string&gt;
    &lt;key&gt;NSCameraUsageDescription&lt;/key&gt;
    &lt;string&gt;This app requires to access your camera to retrieve images and perform the demo&lt;/string&gt;
&lt;/dict&gt;
&lt;/plist&gt;
</pre>

These are some of the resources I used to found out how to do bundles in _Mac OS X_:

 * An official documentation, quite old, about [Bundles-And-Frameworks](https://gitlab.kitware.com/cmake/community/wikis/doc/cmake/platform_dependent_issues/Bundles-And-Frameworks)
 * The original [Info.plist template](https://github.com/Kitware/CMake/blob/master/Modules/MacOSXBundleInfo.plist.in).


## Linking to _OpenCV_

After installing _OpenCV_ following the previous instructions, you can link your application to it in _CMake_.

<pre>
# src/CMakeLists.txt
cmake_minimum_required(VERSION 3.3 FATAL_ERROR)

# Project name and current version
project(rascam VERSION 0.1 LANGUAGES CXX)

# Enable general warnings
# See http://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall")

# Use 2014 C++ standard.
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Must use GNUInstallDirs to install libraries into correct locations on all platforms:
include(GNUInstallDirs)

# Pkg_config is used to locate header and files for dependency libraries:
find_package(PkgConfig)

# Defines variables GTKMM_INCLUDE_DIRS, GTKMM_LIBRARY_DIRS and GTKMM_LIBRARIES.
pkg_check_modules(GTKMM gtkmm-3.0) 
link_directories( ${GTKMM_LIBRARY_DIRS} )
include_directories( ${GTKMM_INCLUDE_DIRS} )

# OpenCV can be linked in a more standard manner:
find_package( OpenCV REQUIRED )

# Compile files:
add_executable(rascapp
    cpp/main.cpp
    cpp/main-window.cpp
    cpp/camera-drawing-area.cpp
)

# Add folder with all headers:
target_include_directories(rascapp PRIVATE hpp)

# Link files:
target_link_libraries(rascapp
    ${GTKMM_LIBRARIES}
    ${OpenCV_LIBS}
)

# Apple requires a bundle to add a Info.plist file that contains the required
# permissions to access some restricted resources like the camera:
if (APPLE)
    set_target_properties(rascapp PROPERTIES
        MACOSX_BUNDLE TRUE
        MACOSX_FRAMEWORK_IDENTIFIER org.cmake.ExecutableTarget
        MACOSX_BUNDLE_INFO_PLIST ${CMAKE_CURRENT_SOURCE_DIR}/res/MacOSXBundleInfo.plist.in
    
        # This property is required:
        MACOSX_BUNDLE_GUI_IDENTIFIER "rascapp-${PROJECT_VERSION}"
    
        # Those properties are not required:
        MACOSX_BUNDLE_INFO_STRING "rascapp ${PROJECT_VERSION}, by jmgonet@agl-developpement.ch"
        MACOSX_BUNDLE_LONG_VERSION_STRING ${PROJECT_VERSION}
        MACOSX_BUNDLE_BUNDLE_NAME "rascapp"
        MACOSX_BUNDLE_SHORT_VERSION_STRING ${PROJECT_VERSION}
        MACOSX_BUNDLE_BUNDLE_VERSION ${PROJECT_VERSION}
    )
endif()
</pre>

## A graphic widget

<a href="https://developer.gnome.org/gtkmm-tutorial/stable/sec-draw-images.html" rel="nofollow"><code>Gtk::DrawingArea</code></a> is a widget that holds a graphic area to display custom drawings or bitmaps. We define a <code>CameraDrawingArea</code> that extends this widget, and copies the image captured from the camera into the graphic area:

[sourcecode language="CPP"]
#ifndef CAMERA_DRAWING_AREA_H
#define CAMERA_DRAWING_AREA_H

#include <gtkmm.h>
#include <opencv2/highgui.hpp>

class CameraDrawingArea : public Gtk::DrawingArea {
public:
    CameraDrawingArea();
    virtual ~CameraDrawingArea();

protected:
    bool on_draw(const Cairo::RefPtr<Cairo::Context>& cr) override;
    void on_size_allocate(Gtk::Allocation& allocation) override;

    bool everyNowAndThen();

private:
    sigc::connection everyNowAndThenConnection;
    cv::VideoCapture videoCapture;
    cv::Mat webcam;
    cv::Mat output;
    int width, height;
};
#endif
[/sourcecode]

We're going to extend this class and override two of its methods:


 * <code>void on_size_allocate(Gtk::Allocation&amp; allocation)</code> - This method is called every time the size of the widget changes. This happens the very first time it is displayed, and every time some action of the user or the system makes the size change.
 * <code>bool on_draw(const Cairo::RefPtr&amp; cr)</code> - This method is called every time the area, or part of the area, contained in the widget has to be redrawn. It receives a reference to a [_Cairo_ context](https://developer.gnome.org/gtkmm-tutorial/stable/sec-cairo-drawing-model.html). The method can use it to render any drawing or graphic. In our case we're going to use it to copy the image captured from the camera.


The <code>cv::Mat</code> is a class that contains a _OpenCV_ image. We're using two of those: one contains the image captured from the camera, and the other contains the image resized to the Widget current size.

The <code>width</code> and <code>height</code> contain the current Widget size.

<code>VideoCapture</code> is a _OpenCV_ access to the video camera.

<code>everyNowAndThenConnection</code> is a way to call <code>everyNowAndThen()</code> method at regular time intervals, similarly as we set the response to the button click, in previous steps.

This is the 
[sourcecode language="CPP"]
#include "opencv2/core.hpp"
#include "opencv2/highgui.hpp"
#include "opencv2/imgproc.hpp"

#include "camera-drawing-area.hpp"

CameraDrawingArea::CameraDrawingArea()
    : videoCapture(0)
{
    // Lets refresh drawing area very now and then.
    everyNowAndThenConnection = Glib::signal_timeout().connect(sigc::mem_fun(*this, &CameraDrawingArea::everyNowAndThen), 100);
}

CameraDrawingArea::~CameraDrawingArea()
{
    everyNowAndThenConnection.disconnect();
}

/**
 * Every now and then, we invalidate the whole Widget rectangle,
 * forcing a complete refresh.
 */
bool CameraDrawingArea::everyNowAndThen()
{
    auto win = get_window();
    if (win) {
        Gdk::Rectangle r(0, 0, width, height);
        win->invalidate_rect(r, false);
    }

    // Don't stop calling me:
    return true;
}

/**
 * Called every time the widget has its allocation changed.
 */
void CameraDrawingArea::on_size_allocate(Gtk::Allocation& allocation)
{
    // Call the parent to do whatever needs to be done:
    DrawingArea::on_size_allocate(allocation);

    // Remember the new allocated size for resizing operation:
    width = allocation.get_width();
    height = allocation.get_height();
}

/**
 * Called every time the widget needs to be redrawn.
 * This happens when the Widget got resized, or obscured by
 * another object, or every now and then.
 */
bool CameraDrawingArea::on_draw(const Cairo::RefPtr<Cairo::Context>& cr)
{

    // Prevent the drawing if size is 0:
    if (width == 0 || height == 0) {
        return true;
    }

    // Capture one image from camera:
    videoCapture.read(webcam);

    // Resize it to the allocated size of the Widget.
    resize(webcam, output, cv::Size(width, height), 0, 0, cv::INTER_LINEAR);

    // Initializes a pixbuf sharing the same data as the mat:
    Glib::RefPtr<Gdk::Pixbuf> pixbuf = Gdk::Pixbuf::create_from_data(
        (guint8*)output.data,
        Gdk::COLORSPACE_RGB,
        false,
        8,
        output.cols,
        output.rows,
        (int)output.step);

    // Display
    Gdk::Cairo::set_source_pixbuf(cr, pixbuf);
    cr->paint();

    // Don't stop calling me.
    return true;
}
[/sourcecode]

In the constructor we start by initialising <code>videoConstructor</code> to the default device. Then we set up a connection to call the <code>everyNowAndThen</code> method every 100ms (10 x per second). Later we call the connection to disconnect it during the destruction process. 

The <code>everyNowAndThen()</code> method invalidates the whole area of the widget. This is an indirect way to provoke a call to <code>on_draw</code>. 

<code>on_size_allocate</code> keeps track of the current size of the Widget. Just in case the parent class did implement something important in its own implementation, we call the parent method.

Everything we put in place before is so <code>on_draw</code> is called regularly, and we can use the reference to <code>Cairo::Context</code> to paste the image captured from the camera:

 * First we check that the current <code>width</code> and <code>height</code> are not zero. This may happen during startup phase. Calling <code>resize</code> with a 0 dimension would terminate instantly the application so we better avoid it.
 * <code>videoCapture.read(webcam)</code> copies the captured image into the provided <code>cv::Mat</code>, in this case <code>webcam</code>. If the provided material is not initialised, or it is not of the appropriate size, then the method will perform necessary tasks, and reserve needed memory.
 * <code>resize</code> copies the image from source (<code>webcam</code>) to destination (<code>output</code>), changing its size. If the destination is not initialised or not of the right size it performs necessary tasks and memory reservation. To keep the variable in scope, we also declared it as a class property: first call will initialise the variable, next calls can just reuse it.
 * Both <code>webcam</code> and <code>output</code> are class properties so they keep in scope as long as the class instance does. They will need to be initialised only during the first call to <code>on_draw</code> but will keep their values across the subsequent calls. This helps noticeably the performance.
 * <code>create_from_data</code> creates a new <code>Gdk::Pixbuf</code> object, which contains an image in a format compatible with _Cairo_. The long list of parameters are to be taken as a recipe to convert _OpenCV_'s <code>Material</code> to _Gtk_'s <code>Pixbuf</code>.
 * <code>set_source_pixbuf</code> sets the bitmap source to use for next call to <code>paint</code>
 * Finally, <code>paint</code> does the painting.


## Placing the drawing area
The last step is to place the widget we just created in the main window. We need to declare it in the <code>MainWindow</code> header:
[sourcecode language="CPP"]
#ifndef MAIN_WINDOW_H
#define MAIN_WINDOW_H

#include <gtkmm.h>

#include "camera-drawing-area.hpp"

class MainWindow : public Gtk::Window {
public:
    MainWindow(int width, int height);
    virtual ~MainWindow() = default;

protected:
    bool on_key_press_event(GdkEventKey* event) override;

private:
    void buttonClick();
    bool probablyInFullScreen;
    Gtk::Button m_button;
    Gtk::Box m_box;
    Gtk::Label m_label1;
    CameraDrawingArea cameraDrawingArea;
};

#endif
[/sourcecode]

And place it in the box, just the same as a label or a button:
[sourcecode language="CPP"]
#include <syslog.h>
#include <unistd.h>

#include "main-window.hpp"

MainWindow::MainWindow(int width, int height)
    : probablyInFullScreen(false), m_button("Hello World"), m_box(Gtk::ORIENTATION_VERTICAL), m_label1("First Label")
{
    // Configure this window:
    this->set_default_size(width, height);

    // Connect the 'click' signal and make the button visible:
    m_button.signal_clicked().connect(
        sigc::mem_fun(*this, &MainWindow::buttonClick));
    m_button.show();

    // Make the first label visible:
    m_label1.show();

    // Make the second label visible:
    cameraDrawingArea.show();

    // Pack all elements in the box:
    m_box.pack_start(m_button, Gtk::PACK_SHRINK);
    m_box.pack_start(m_label1, Gtk::PACK_SHRINK);
    m_box.pack_start(cameraDrawingArea, Gtk::PACK_EXPAND_WIDGET);

    // Add the box in this window:
    add(m_box);

    // Make the box visible:
    m_box.show();

    // Activate Key-Press events
    add_events(Gdk::KEY_PRESS_MASK);
}

void MainWindow::buttonClick()
{
    syslog(LOG_NOTICE, "User %d says 'Hello World'", getuid());
}

bool MainWindow::on_key_press_event(GdkEventKey* event)
{
    switch (event->keyval) {
    // Ctrl + C: Ends the app:
    case GDK_KEY_C:
    case GDK_KEY_c:
        if ((event->state & GDK_CONTROL_MASK) == GDK_CONTROL_MASK) {
            get_application()->quit();
        }
        return true;

    // [F] toggles fullscreen mode:
    case GDK_KEY_F:
    case GDK_KEY_f:
        if (probablyInFullScreen) {
            unfullscreen();
            probablyInFullScreen = false;
        }
        else {
            fullscreen();
            probablyInFullScreen = true;
        }
        return true;

    // [esc] exits fullscreen mode:
    case GDK_KEY_Escape:
        unfullscreen();
        probablyInFullScreen = false;
        return true;
    }

    return false;
}
[/sourcecode]

<h1>Installing on _Raspberry Pi_</h1>

Last but not least, you need to install the project on a _Raspberry Pi_.

## Activate camera
The easiest way is to do it from the desktop:
<ol>* _Raspberry_ --&gt; _Preferences_* Open _Interfaces_ tab.* _Enable_ the _Camera_

To check that the camera works, type:
<pre>
$ raspistill -f -t 0
</pre>

You should be able to see images from camera. Exit with _Ctrl+C_.

## Driver v4L2
In _Raspberry_, the v4L2 driver offers the standard interface to the camera that _OpenCV_ needs to capture images. The driver is installed by default, but not active. To activate it:

<pre>
$ sudo modprobe bcm2835-v4l2
$ ls /dev/video0
</pre>

If the device <code>/dev/vide0</code> is present, it means that the driver is active. To activate it by default when the Raspberry starts, edit file <code>/etc/modules</code> and add the following snippet at the bottom:

<pre>
bcm2835-v4l2
</pre>

## Install tooling
To be able to download and build the project, you need the same tooling as in your development platform: _Git_, _Cmake_, _pkg-config_ and the libraries _Gtk_ and _OpenCV_. To install them, follow the procedure for the _Linux_ environment, in this same article.

## Autorun
You may want _Raspberry Pi_ to launch your application at startup. The easiest way I found to auto-run a GUI application in Raspberry is to create a desktop file in the <code>autostart</code> directory. In a brand new installation, this directory doesn't exist and you need to create it:

<pre>
$ mkdir ~/.config/autostart
$ vim ~/.config/autostart/rascapp.desktop
</pre>

The content of ``rascapp.desktop`` should be similar to:

<pre>
[Desktop Entry]
Name=raspberry-pi-camera-display
Exec=/home/pi/raspberry-cpp-gtk-opencv/build/rascapp
Path=/home/pi
Type=application
</pre>

The <code>Path</code> key is the root folder for the application, when accessing files by a relative path.

 * See more about syntax here: <a href="https://specifications.freedesktop.org/desktop-entry-spec/latest/ar01s06.html" rel="nofollow"></a>
 * See original explanation here: <a href="https://www.raspberrypi.org/forums/viewtopic.php?t=18968" rel="nofollow"></a>


## Avoid console blanking
Console blanking affects you if you're using ssh to execute commands. If, for some time, you don't type anything
in the console, it will close. 

To avoid it, edit file <code>/boot/cmdline.txt</code> and append the paramter <code>consoleblank=0</code>

See original explanation here: https://www.raspberrypi.org/documentation/configuration/screensaver.md

## Avoid idle screen
Display-only applications, will typically have no user interaction, so screen may go idle leaving you in the dark. To prevent this, the simplest approach is to install a screen saver and then configure it to NOT run:

<pre>
$ sudo apt-get install xscreensaver
</pre>

After this, screensaver application is in _Preferences_, in desktop menu. Use the appropriate options to prevent screen saver.

## Enabling composite video out
If you're placing the Raspberry on board of some mobile device with a [FPV transmitter](https://www.propwashed.com/fpv-video-transmitter-buyers-guide/), you probably want to use the Analog Video Out. Edit the <code>/boot/config.txt</code> file and modify the entries as following:

<pre>
...
sdtv_mode=2
...
hdmi_force_hotplug=0
...
</pre>

When <code>hdmi_force_hotplug</code> is set to 1, the system assumes that there is a HDMI device present, so
it never activates video composite output.

When <code>hdmi_force_hotplug</code> is set to 0, the system will use composite video unless it detects HDMI device. So,
_Raspberry_ will still use the HDMI monitor if it is connected during boot sequence.

See more about this:
* Original article: [Force Rasperry Pi output to composite video instead of HDMI](https://bhavyanshu.me/tutorials/force-raspberry-pi-output-to-composite-video-instead-of-hdmi/03/03/2014)* Official doc: [Configure composite video](https://www.raspberrypi.org/documentation/configuration/config-txt/video.md)* More official: [Configuring the Rasperry Pi](https://www.raspberrypi.org/documentation/configuration/config-txt/README.md)


# Troubleshooting
I hope you don't need this section.

## Gtk-ERROR **: GTK+ 2.x symbols detected.

If you get this error message:

<pre>
Gtk-ERROR **: GTK+ 2.x symbols detected. 
Using GTK+ 2.x and GTK+ 3 in the same process is not 
supported
</pre>

You may accidentally linked _OpenCV_ with _Gtk2_. As this project uses _Gtk3_, there is a conflict. You need to be sure that _OpenCV_ is linked with _Gtk3_.

Start by uninstalling _Gtk2_ and ensuring _Gtk3_ is present:

<pre>
$ sudo apt-get remove libgtk2.0-dev
sudo apt-get install libgtk-3-dev
sudo apt-get auto-remove
sudo apt-get install libgtkmm-3.0-dev
</pre>

Build again _OpenCV_:


 * If you haven't done this yet, then remove the build directory of _OpenCV_.
 * Start again the building procedure as described above BUT...
 * Before launching <code>make</code>, check the <code>cmake</code> log, and verify the _Gtk_ version is linked with. Look for something like this:


<pre>
...
--   GUI: 
--     GTK+:                        YES (ver 3.22.11)
--       GThread :                  YES (ver 2.50.3)
--       GtkGlExt:                  NO
--     VTK support:                 NO
...
</pre>

# Conclusion
This example is a working proof of concept on how write a cross-platform application based on two very popular libraries, _OpenCV_ for processing computer vision and _Gtk_ for user interface. However, there are a list of shortcomings that need to be addressed before you can use it as a base for the more complex application that you may have in mind:


 * The more visible one is that the image is deformed to match the size of the window. This can be easily solved using a more sophisticated algorithm to calculate a size that would fit in the window but keep the original aspect ratio.
 * A second one, very annoying if you plan a [First Person View](https://en.wikipedia.org/wiki/First-person_view_(radio_control)) application is the perceptible lag between real life and the images stream. Lag seems variable depending on the camera and the light conditions. The reason is cameras having an image buffer; as we are retrieving one image every now and then, we're always consuming the oldest image in the buffer. To solve this we should let the capture process drive the window refresh, instead of using a timer. 
 * Code has a general [lack of decoupling](https://en.wikipedia.org/wiki/Coupling_(computer_programming)) that makes everything very dependent on everything else. This defect isn't very present in such a simple application, but it will show as soon as we try to solve the lag problem. Also, part of the code should be a pure _OpenCV_ process that you could copy/paste from some other blog, without needing to adapt it to the <code>CameraDrawingArea</code> that is dependent on both _OpenCV_ and _Gtk_ libraries.
 * Finally, you should be able to unit test the _OpenCV_ processing to increase the type-compile-debug cycle.


My next article covers those topics.