# Install GMAT Dependencies

The /vagrant directory in the gmat\_build box will point to the directory containing the box's
Vagrantfile and all installation scripts.
You can use this for transferring files to and from the box.

On your host machine, issue:
``` command
vagrant ssh
```
from the gmat2020a_box directory, if not already logged into the gmat2020a_box.

All the shell scripts discussed in the rest of this document are designed to be restartable, as they may take a long time to run.
They are also designed to be run from any directory.
So they can be invoked by issuing:

``` command
/vagrant/[scriptname].sh
```
or

``` command
cd /vagrant
./[scriptname].sh
```

or

``` command
cd
cp -p /vagrant/*.sh .
./[scriptname].sh
```
or

Just about anything else.
The rest of this document will use the

``` command
/vagrant/[scriptname].sh
```
syntax, although any of the above can be used.

On the gmat\_build box issue:
``` command
/vagrant/gmat_dependencies.sh
```

This will install and build all the GMAT dependencies. This step may
take several hours. It should only have to be run once on each gmat2020a_box.

After the script completes, it might be a good place to take a snapshot, see
[Snapshots](https://github.com/digitalsats/gmat2020a_box/wiki/Host-Common-Setup#snapshots).

# Running cmake For the First Time

The buildGMAT.xh script is designed to be run after all dependencies are installed by gmat_dependencies.sh and 
every time a source alteration is made.

On your host machine, issue:

``` command
vagrant ssh
```

To create NASA GMAT executables, issue:

``` command
/vagrant/buildGMAT.sh
``` 

This will run the cmake and make commands against the "official" GMAT directory.
Two executables will be created in ~/gmat/application/bin.

* GMAT - The display version. This can be run from an an ssh session, if your host has an X server, an RDP/VNC desktop viewer, an XTerminal or from the virtual box's GUI terminal, see
[Viewing the GMAT GUI](Viewing the GMAT GUI|outline), below.
* GMATConsole - the line mode console version.

After the script completes, it might be a good place to take a snapshot, see
[Snapshots](https://github.com/digitalsats/gmat2020a_box/wiki/Host-Common-Setup#snapshots).