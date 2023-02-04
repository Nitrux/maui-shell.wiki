Maui Shell cannot be built in Fedora currently (tested with Fedora 37), as Fedora needs a package that provides the following file(s).

```
Qt5SystemInfoConfig.cmake
qt5systeminfo-config.cmake
```

This/These file(s) are necessary to build Maui Manager, which is necessary to build Maui Shell. 