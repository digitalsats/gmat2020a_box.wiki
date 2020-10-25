To bring up the GMAT2020a Box perform the following steps for all platforms.

# Obtain the digitalsats/gmat2020a_box Repository

On your host machine use a web browser to navigate to the [digitalsats/gmat2020a_box repository](https://github.com/digitalsats/gmat2020a_box).

On the right side of the page, there will be a green Code button.
Click it and copy the web address of the repository to your clipboard, or 


cd \~  
git clone
\\https://github.com/digitalsats/Install\_Development\_Environment
\\gmat2020a\_box

This will create a gmat2020a\_box directory and clone the installation
repository to it.

<span id="anchor-40"></span>Vagrant Box Setup
---------------------------------------------

All of the scripts included in the GMAT Vagrant box repository, create
log files in the vagrant user's $HOME/GMAT\_Install\_Script\_Logs
directory, for tracking and debugging purposes. If you run into
difficulties or have questions, please check the log files first.

<span id="anchor-41"></span>Install GMAT Dependencies
-----------------------------------------------------

-   The /vagrant directory in the gmat\_build box will point to the
    *gmat\_build *directory on your host machine. You can use this for
    transferring files.
-   On your host machine, issue:
-    vagrant ssh
-   from the directory containing the Vagrantfile.
-   On the gmat\_build box issue:
-    cd
-    cp -p /vagrant/\*.sh .
-    ./gmat\_dependencies.sh
-   
-   This will install and build all the GMAT dependencies. This step may
    take several hours. It should only have to be run once per GMAT
    release.
-   This might be a good place to take a snapshot, see
    [Snapshots](#6.1.Snapshots|outline).

<span id="anchor-42"></span>Running cmake For the First Time
------------------------------------------------------------

-   On your host machine, issue:

-    vagrant ssh

-   from the directory containing the Vagrantfile.

-   To create NASA GMAT executables, issue:

    -   -   -   -    ./buildGMAT.sh

-   

-   This will run cmake and make against the "official" GMAT directory.
    Two executables will be created in GMAT-R2019aBeta1/application/bin:

-   GMAT - The display version, this must be run from an RDP/VNC desktop
    viewer, an XTerminal or from the virtual box's GUI terminal, see
    [Viewing the GMAT GUI](#7.Viewing the GMAT GUI|outline), below.

-   GMATConsole - the linemode console version.

-   This might be a good place to take a snapshot, see
    [Snapshots](#6.1.Snapshots|outline).
