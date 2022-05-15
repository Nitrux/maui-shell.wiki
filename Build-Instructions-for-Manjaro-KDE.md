## Manjaro KDE

Manjaro KDE already comes with many KF5 and Qt5 packages needed to compile MauiKit, MauiKit FileBrowsing, and run Maui Shell.

### Build MauiKit Manjaro KDE

```
git clone --depth 1 --branch master https://invent.kde.org/maui/mauikit.git
```

```
mkdir -p mauikit/build && cd mauikit/build
```

```
sudo pacman -S \
cmake \
extra-cmake-modules \
gcc make
```

#### Compile MauiKit

```
cmake \
-DCMAKE_INSTALL_PREFIX=/usr \
-DENABLE_BSYMBOLICFUNCTIONS=OFF \
-DQUICK_COMPILER=ON \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_SYSCONFDIR=/etc \
-DCMAKE_INSTALL_LOCALSTATEDIR=/var \
-DCMAKE_EXPORT_NO_PACKAGE_REGISTRY=ON \
-DCMAKE_FIND_PACKAGE_NO_PACKAGE_REGISTRY=ON \
-DCMAKE_INSTALL_RUNSTATEDIR=/run "-GUnix Makefiles" \
-DCMAKE_VERBOSE_MAKEFILE=ON \
-DCMAKE_INSTALL_LIBDIR=/usr/lib/x86_64-linux-gnu ..
```

```
make
```

```
sudo make install
```

### Build MauiKit FileBrowsing Manjaro KDE

```
git clone --depth 1 --branch master https://invent.kde.org/maui/mauikit-filebrowsing.git
```

```
mkdir -p mauikit-filebrowsing/build && cd mauikit-filebrowsing/build
```

#### Compile MauiKit FileBrowsing

```
cmake \
-DCMAKE_INSTALL_PREFIX=/usr \
-DENABLE_BSYMBOLICFUNCTIONS=OFF \
-DQUICK_COMPILER=ON \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_SYSCONFDIR=/etc \
-DCMAKE_INSTALL_LOCALSTATEDIR=/var \
-DCMAKE_EXPORT_NO_PACKAGE_REGISTRY=ON \
-DCMAKE_FIND_PACKAGE_NO_PACKAGE_REGISTRY=ON \
-DCMAKE_INSTALL_RUNSTATEDIR=/run "-GUnix Makefiles" \
-DCMAKE_VERBOSE_MAKEFILE=ON \
-DCMAKE_INSTALL_LIBDIR=/usr/lib/x86_64-linux-gnu \
-DCMAKE_PREFIX_PATH=/usr/lib/x86_64-linux-gnu/cmake/MauiKit ..
```

```
make
```

```
sudo make install
```

### Build Maui Shell Manjaro KDE

```
git clone --depth 1 --branch master https://github.com/Nitrux/maui-shell.git
```

```
mkdir -p maui-shell/build && cd maui-shell/build
```

#### KF5 Dependencies

```
sudo pacman -S \
kinit \
pkgconf
```

#### Compile Maui Shell (needs MauiKit and MauiKit FileBrowsing)

```
cmake \
-DCMAKE_INSTALL_PREFIX=/usr \
-DENABLE_BSYMBOLICFUNCTIONS=OFF \
-DQUICK_COMPILER=ON \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_SYSCONFDIR=/etc \
-DCMAKE_INSTALL_LOCALSTATEDIR=/var \
-DCMAKE_EXPORT_NO_PACKAGE_REGISTRY=ON \
-DCMAKE_FIND_PACKAGE_NO_PACKAGE_REGISTRY=ON \
-DCMAKE_INSTALL_RUNSTATEDIR=/run "-GUnix Makefiles" \
-DCMAKE_VERBOSE_MAKEFILE=ON \
-DCMAKE_INSTALL_LIBDIR=/usr/lib/x86_64-linux-gnu \
-DCMAKE_PREFIX_PATH="/usr/lib/x86_64-linux-gnu/cmake/MauiKit;/usr/lib/x86_64-linux-gnu/cmake/MauiKitFileBrowsing" ..
```

```
make
```

```
sudo make install
```