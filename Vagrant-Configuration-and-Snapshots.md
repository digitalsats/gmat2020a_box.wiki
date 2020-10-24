# Directories

Vagrant expects to be invoked from a directory that contains a
Vagrantfile. This is what it uses to identify its boxes (VMs). If there
is no Vagrantfile in the current directory, the vagrant command will
search for a Vagrantfile in all directories leading to the host system's
root. A Vagrantfile for the GMAT build Ubuntu box is supplied in the
digitalsats/gmat2020a_box repository.

# Snapshots

Many of the steps in the [Host Machine Setup] section take hours to run. It is a good idea
to periodically issue the following commands from the same directory
that the Vagrantfile is in.

``` command
vagrant halt  
vagrant snapshot save [name]  
vagrant up  
vagrant ssh
```

If for some reason, you wish to revert to a saved snapshot, issue the
following sequence from the same directory the Vagrantfile is in.

``` command
vagrant halt  
vagrant snapshot restore [name]  
vagrant up  
vagrant ssh
```