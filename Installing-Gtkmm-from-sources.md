# Why?
Fortunately, most of the time you don't need it. I did (and still do) most of my development with a _Gdk_ library installed from binaries with _brew_, _apt-get_ or _pacman_. But, sooner or later you're going into some kind of unsolvable mystery and you will need to debug through _Gdk_ code to understand it. If this moment comes, here is the procedure, tested by myself on a _Linux Ubuntu_ distribution.

# Official procedure
To build _Gdk_, and any other _Gnome_ project, from sources, you better use the _JHBuild_ tool, which takes care of retrieving the dependencies (and there are a lot). So, before compiling _Gdk_, you need to install _JHBuild_:

The official procedure is described in the official web sites:

- Official procedure to install _JHBuild_:
  - https://wiki.gnome.org/Projects/Jhbuild/Introduction
- Describes the specifics of building _Gtkmm_, but it is slightly outdated concerning the installation and configuration of _JHbuild_:
  - https://developer.gnome.org/gtkmm-tutorial/stable/chapter-working-with-source.html.en

# Install _JHBuild_

Before compiling _Gdk_ you need to install _JHBuild_:

> JHBbuild is a tool designed to ease building collections of source packages, called “modules” [...] 
> JHBuild is not intended as a replacement for the distribution's package management system. Instead, it makes it easy to build software into a separate install prefix without interfering with the rest of the system.
> (From the [official introduction](https://developer.gnome.org/jhbuild/unstable/introduction.html.en))

This is the command sequence to install _JHBuild_ :

```bash
sudo apt install apt-file docbook docbook-xsl build-essential git-core gettext libtext-csv-perl autotools-dev autoconf gettext pkgconf autopoint yelp-tools libjson-pp-perl libfile-copy-recursive-perl
sudo apt-file update
mkdir -p ~/jhbuild/checkout
cd ~/jhbuild/checkout
git clone https://gitlab.gnome.org/GNOME/jhbuild.git
cd jhbuild
./autogen.sh --simple-install
$ make
$ make install
```

Sequence below didn't work:
```bash
git clone https://github.com/GNOME/jhbuild
cd jhbuild
./autogen.sh
make
make install
```

Verify that ``jhbuild`` script is indeed in folder ``~/.local/bin``:

```bash
ls -la ~/.local/bin/
```

And verify that ``$HOME/.local/bin`` is indeed in the path variable by editing the ``.profile`` file:

```bash
vim ~/.profile
```

The content of the file should contain something like:
```
# set PATH so it includes user's private bin directories
PATH="$HOME/bin:$HOME/.local/bin:$PATH"
```

# Set up _JHBuild_

Again, this comes from official documentation; extract ``.jhbuildrc`` from the examples folder, and edit it:

```bash
cp examples/sample.jhbuildrc ~/.jhbuildrc
vim ~/.jhbuildrc
```

The two concerned lines are the ``moduleset`` and ``modules``, and should look like:

```
moduleset = 'gnome-suites-core-deps-3.22'
modules = [ 'gtkmm' ]
```
To establish the exact version number (mine is 3.22), verify the version number that _cmake_ displays when you build your compilation folder.

# Installing and Using the git version of gtkmm

As per documentation, run the bootstrap and the sanity check:

```bash
jhbuild bootstrap
jhbuild sanitycheck
```

Then you can install dependencies. For that, _JHBuild_ needs the help of _apt-file_, so you have to install it first:

```bash
sudo apt-get install apt-file
$ sudo apt-file update
$ jhbuild sysdeps --install
```


# Troubleshooting

## ``jhbuild`` command is not available after ``make install``
Following above instructions, you just did a ``make install``, but the ``jhbuild`` command is unknown:

```bash
jhbuild
> Command 'jhbuild' not found, but can be installed with:
> sudo apt install jhbuild
```

I assume that you already verified that ``$HOME/.local/bin`` is indeed in the path variable by editing the ``.profile`` file, as described above.

Another cause could be the terminal application that you're using is not configured to run commands as a login shell, in which it would not load the ``~/.profile`` file. Check this by looking something similar to <<Run command as a login shell>> in the preferences.

## Errors at sanity check

```
Could not find DocBook XML DTD V4.1.2 in XML catalog (usually part of package 'docbook-xsl')
Could not find DocBook XSL Stylesheets in XML catalog (usually part of package 'docbook-xsl')
flex not found
bison not found
python-gobject not found
dbus-python not found
```

To solve (mind the inversion of ``python-dbus`` package name):

```
sudo apt-get install docbook-xsl
sudo apt-get install flex
sudo apt-get install bison 
sudo apt-get install python-gobject
sudo apt-get install python-dbus
```

## _JHBuild_ requires some sign in

```
fatal: unable to update url base from redirection:
  asked for: https://git.gnome.org/browse/libsigcplusplus/info/refs?service=git-upload-pack
   redirect: https://gitlab.gnome.org/users/sign_in
*** Error during phase checkout of libsigcplusplus: ########## Error running git clone https://git.gnome.org/browse/libsigcplusplus -b libsigc++-2-10 *** [2/21]

  [1] Rerun phase checkout
  [2] Ignore error and continue to configure
  [3] Give up on module
  [4] Start shell
  [5] Reload configuration
  [6] Go to phase "wipe directory and start over"
```
