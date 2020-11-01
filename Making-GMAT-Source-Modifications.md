To make GMAT source modifications or to add additional source modules, perform. the following steps on the gmat2020a_box:
1. vim is already installed on the gmat2020a_box.
If you prefer a different editor/development environment, feel free to install it.
1. Make source code changes.
1. Enter:
```command
cd $HOME
/vagrant/buildGMAT.sh
```
 
The buildGMAT.sh script reruns cmake to pick up new or changed source files,
create or modify Makefiles, and then runs make against the generated Makefiles.
