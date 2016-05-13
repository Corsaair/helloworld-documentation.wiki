Building Basic
==============

Everything is command-line driven and structured around directories.

Doing like this allow to

  - run the build from the command-line  
    `$ make`  
    `$ ant`  
    `$ redbean`  
  - build in a similar manner for different type of projects  
    `$ redbean -f build-linux.as3`  
    `$ redbean -f build-macosx.as3`  
  - run remote build from the command-line  
    `$ ssh zwetan@beta "cd /work/helloworld-cli-linux/; redbean"`  
    `$ ssh zwetan@beta "cd /work/helloworld-cli-linux/; sudo build/make-linux-deb"`  
    `$ ssh zwetan@gamma "cd /cygdrive/c/work/helloworld-cli-windows/; build/make-windows-deb"`  

Organisation
------------

### Project structure
```
.          root directory
|_ assets  the shared assets (images, fonts, etc.)
|
|_ build   the build files and utilities
|
|_ src     the source code
|
|_ ...
```
