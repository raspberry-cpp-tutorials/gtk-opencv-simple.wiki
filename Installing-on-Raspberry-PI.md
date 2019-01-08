Assuming that you have a newly installed Raspberry PI, this is what you need to do:

- Activate the camera
- Enable V4L2
- Install development tooling
- Set up the autorun, avoid blank console and idle screen
- If you're using a FPV emitter, enabling composite video out.

# Activate camera
The easiest way is to do it from the desktop:
<ol>* _Raspberry_ --&gt; _Preferences_* Open _Interfaces_ tab.* _Enable_ the _Camera_

To check that the camera works, type:
<pre>
$ raspistill -f -t 0
</pre>

You should be able to see images from camera. Exit with _Ctrl+C_.

# Driver v4L2
In _Raspberry_, the v4L2 driver offers the standard interface to the camera that _OpenCV_ needs to capture images. The driver is installed by default, but not active. To activate it:

<pre>
$ sudo modprobe bcm2835-v4l2
$ ls /dev/video0
</pre>

If the device <code>/dev/vide0</code> is present, it means that the driver is active. To activate it by default when the Raspberry starts, edit file <code>/etc/modules</code> and add the following snippet at the bottom:

<pre>
bcm2835-v4l2
</pre>

# Install tooling
To be able to download and build the project, you need the same tooling as in your development platform: _Git_, _Cmake_, _pkg-config_ and the libraries _Gtk_ and _OpenCV_. To install them, follow the procedure for the _Linux_ environment, in this same article.

# Autorun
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


# Avoid console blanking
Console blanking affects you if you're using ssh to execute commands. If, for some time, you don't type anything
in the console, it will close. 

To avoid it, edit file <code>/boot/cmdline.txt</code> and append the paramter <code>consoleblank=0</code>

See original explanation here: https://www.raspberrypi.org/documentation/configuration/screensaver.md

# Avoid idle screen
Display-only applications, will typically have no user interaction, so screen may go idle leaving you in the dark. To prevent this, the simplest approach is to install a screen saver and then configure it to NOT run:

<pre>
$ sudo apt-get install xscreensaver
</pre>

After this, screensaver application is in _Preferences_, in desktop menu. Use the appropriate options to prevent screen saver.

# Enabling composite video out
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
