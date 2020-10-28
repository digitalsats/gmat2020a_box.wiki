Now that you've built GMAT, how do you view it?
GMATConsole is great for debugging GMAT scripts.
It is not much fun to watch, but the display version will give you access to
an interesting GUI.
There are 4 ways to display the GMAT GUI.
The list, below is in the order recommended:

* RDP - this is the easiest to use on Windows and OSx hosts. It is
supported by Vagrant. An **add\_rdpserver.sh** script file is
included in the repository file to install and configure gmat2020a\_box's RDP
server.
* VNC - this is almost as easy to use as RDP, but has to be invoked
from your host OS's VNC viewer. An **add\_vncserver.sh** script file is
included in the repository file to install and configure gmat\_build's VNC
server.
* Virtual Box Console - You will have to modify the Vagrantfile and your Ubuntu box via both VBoxManage and the VirtualBox GUI, to enable the Ubuntu console, see [VirtualBox Provided Console](https://github.com/digitalsats/gmat2020a_box/wiki/Viewing-the-GMAT-GUI/_edit#virtualbox-provided-console).
* X - if you are comfortable with configuring the X Windowing System and your host's X server and SSH daemon, X will work, over ssh the command, and run on all supported hosts.

# RDP

RDP was primarily a Windows feature, but its server and viewer will
run on all supported OSs.

## Install the Viewer for Your Host OS

### Windows

RDP comes installed with all modern versions of Windows.

### OSx

For OSx, download and install "Microsoft Remote Desktop" from the
Mac App Store.

### Linux

Although there a quite a few RDP clients supported on Linux systems,
vagrant supports either xfreerdp or rdesktop to access RDP from the
vagrant command. Both require X client support to be installed,
also.

## Install the RDP Server On the gmat2020a_box

From a Vagrant ssh console issue:

``` command
 /vagrant/add_rdpserver.sh
 ```

## Connect To the gmat2020a\_box Via RDP

From the gmat2020a\_box directory on your host machine, issue:

```
vagrant rdp
```

## Logging Into gmat2020a\_box Via RDP

After connecting to the gmat\_build box you will see the following login
page:

<img src="Pictures/10000201000007060000051676018827CB224FB2.png" style="width:6.9252in;height:5.0146in" />

The vagrant user password is vagrant.
The Ubuntu desktop will appear, running the Initial Setup
Application.

<img src="Pictures/1000020100000F40000008B466E74AA90A591FCC.png" style="width:6.9252in;height:3.9516in" />

Quit the Initial Setup Application by clicking on "Initial Setup" in the
upper left of the screen and selecting Quit.

The GMAT.Desktop icon may appear on the upper left of the window as
shown or may just say GMAT. In either case, double click on the
icon. Depending on the Ubuntu Gnome level, the following dialog box
may appear next:

<img src="Pictures/1000020100000518000001B02DB8CB02DAB336A0.png" style="width:6.9252in;height:2.2937in" />

Click on the "Trust and Launch" button. The icon will transform as
shown, below, and the GMAT GUI will launch. The dialog box will only
appear once.

<img src="Pictures/100002010000066E000003B6E6E91F460D787932.png" style="width:6.9252in;height:3.9965in" />

# VNC

VNC is an older communication protocol for viewing desktops.
Several VNC viewers are available on all supported OSs.
Like git, install one you are familiar with or like.

## Install the VNC Server On the gmat2020a_box

From a Vagrant ssh console issue:

``` command
 /vagrant/add_vncserver.sh
 ```

## Connect To the gmat2020a\_box Via a VNC Client

Enter "localhost:5901" to specify the gmat2020a\_box IP address and port in your VNC client.

## Logging Into gmat2020a\_box Via VNC

After connecting to the gmat\_build box you will see the following login
page:

<img src="Pictures/10000201000007060000051676018827CB224FB2.png" style="width:6.9252in;height:5.0146in" />

The vagrant user password is vagrant.
The Ubuntu desktop will appear, running the Initial Setup
Application.

<img src="Pictures/1000020100000F40000008B466E74AA90A591FCC.png" style="width:6.9252in;height:3.9516in" />

Quit the Initial Setup Application by clicking on "Initial Setup" in the
upper left of the screen and selecting Quit.

The GMAT.Desktop icon may appear on the upper left of the window as
shown or may just say GMAT. In either case, double click on the
icon. Depending on the Ubuntu Gnome level, the following dialog box
may appear next:

<img src="Pictures/1000020100000518000001B02DB8CB02DAB336A0.png" style="width:6.9252in;height:2.2937in" />

Click on the "Trust and Launch" button. The icon will transform as
shown, below, and the GMAT GUI will launch. The dialog box will only
appear once.

<img src="Pictures/100002010000066E000003B6E6E91F460D787932.png" style="width:6.9252in;height:3.9965in" />

# VirtualBox Provided Console

Your gmat2020a\_box console is also available on all supported OSs via the
VirtualBox GUI by performing the following steps.

## Modify the Vagrantfile

Add the following statements after the Vagrantfile vb.name
statement:

``` ruby
vb.gui = true
vb.customize modifyvm, :id, --vram [desired vramsize in MB]
```

Change the

``` ruby
vramsize = "3072"
```

As always after modifying and saving the Vagrantfile, issue:

``` command
 vagrant validate
 ```

from the gmat2020a_box directory on your host system to make sure your Vagrantfile is correct.

## Use VBoxManage to Modify gmat2020a\_box Display Settings

From your host machine, issue:

``` command
vagrant up
VBoxManage setextradata gmat2020a_box CustomVideoMode1 1920x1080x32
```

## Use the VirtualBox GUI to Modify Display Settings

Finally, modify the VirtualBox GUI to change the display settings to
increase the scale factor, as shown below:

<img src="Pictures/100002010000051A000004AE79B9C3D15917D6E0.png" style="width:6.9252in;height:6.352in" />

## Logging Into gmat2020a\_box Via the VirtualBox Console

From your host machine, issue:

``` command
vagrant halt  
vagrant up
```

Then log into gmat2020a\_box using the VirtualBox provided GUI.
The following desktop will appear:

<img src="Pictures/100002010000066E000003B6E6E91F460D787932.png" style="width:6.9252in;height:3.9965in" />

The GMAT.Desktop icon may appear on the upper left of the window as
shown or may just say GMAT. In either case, double click on the
icon. Depending on the Ubuntu Gnome level, the following dialog box
may appear next:

<img src="Pictures/1000020100000518000001B02DB8CB02DAB336A0.png" style="width:6.9252in;height:2.2937in" />

Click on the "Trust and Launch" button. The icon will transform as
shown, below, and the GMAT GUI will launch.

## Using X To Open the GMAT GUI

### Install an X Server On Your Host
#### Windows 10 Hosts

Follow the instruction on the [CygwinX Installation Page](https://x.cygwin.com/docs/ug/setup.html) to install and start CygwinX.

#### OSx

Go to the [XQuartz install page](https://www.xquartz.org) to install XQuartz).
 
#### Linux
 
Use your distribution's package manager to install xorg, xfce4 and xfce4-goodies.

### Invoking GMAT 

From the host's terminal/console app, issue:

``` command
vagrant up
vagrant ssh
```

From the vagrant ssh session issue:

``` command
./gmat/GMAT-R2020a-Linux-x64/bin/GMAT
```

The GMAT GUI application should start and display on your host.

