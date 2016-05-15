Signing Under Mac OS X
======================

To sign command-line programs under Mac OS X you need 2 signing identities: one for the application and one for the installer.

For example in `build/make-macosx-pkg`
```actionscript3
var DEVELOPER_ID_APPLICATION:String = "3rd Party Mac Developer Application: Zwetan Kjukov (4AT3SFJR6C)";
var DEVELOPER_ID_INSTALLER:String   = "3rd Party Mac Developer Installer: Zwetan Kjukov (4AT3SFJR6C)";
```

Signing an Installer
--------------------

You basically use the `DEVELOPER_ID_INSTALLER` identity with the `pkgbuild` command-line tool.

For example to sign a `.pkg` (installer) file  
`$ pkgbuild --sign "3rd Party Mac Developer Installer: Zwetan Kjukov (4AT3SFJR6C)"`  
(yes you need to use the whole string)

A full command would look like
```
$ pkgbuild --root path/to/pkgdir \
           --identifier com.corsaair.helloworld \
           --version 1.2.3 \
           --ownership recommended \
           --sign "3rd Party Mac Developer Installer: Zwetan Kjukov (4AT3SFJR6C)"
```


Signing an Application
----------------------

There you use the `DEVELOPER_ID_APPLICATION` identity with the `codesign` command-line tool.

For the signing to work the executable have to be a Mach-O executable.

For example  
```
$ codesign --force \
           --sign "3rd Party Mac Developer Application: Zwetan Kjukov (4AT3SFJR6C)" \
           path/to/cli/executable
```

