-   Modify the source as needed.
-   On a vagrant ssh session, enter:
-    cd $HOME
-    ./buildGMAT.sh
-   
-   The buildGMAT.sh script reruns cmake to pick up new source files,
    create or modify Makefiles, and then runs make against the generated
    Makefiles.
