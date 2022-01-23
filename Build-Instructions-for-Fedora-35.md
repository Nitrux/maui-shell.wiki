
## Fedora 35

Follow the steps below to compile MauiKit, MauiKit FileBrowsing, and Maui Shell in Fedora 35.

### Build MauiKit in Fedora 35 (Gnome)

```
git clone --depth 1 --branch master https://invent.kde.org/maui/mauikit.git
```

```
mkdir -p mauikit/build && cd mauikit/build
```

```
sudo dnf install cmake extra-cmake-modules
```

#### Qt5 Dependencies

```
sudo dnf install qt5-qtbase-devel \
qt5-qtx11extras-devel \
qt5-qtdeclarative-devel \
qt5-qtquickcontrols2-devel \
qt5-qtsvg-devel
```

#### KF5 Dependencies

```
sudo dnf install kf5-kwindowsystem-devel \
kf5-kcoreaddons-devel\
kf5-ki18n-devel \
kf5-kconfig-devel \
kf5-knotifications-devel \
kf5-kidletime-devel
```

#### XCB Dependences

```
sudo dnf install xcb-util-wm-devel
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

### Build Maui Shell Fedora 35

#### Qt5 Dependencies

```
sudo dnf install qt5-qtwayland-devel
```

#### KF5 Dependencies

```
sudo dnf install kf5-kservice-devel \
kf5-kio-devel \
kf5-kidletime-devel
```

#### Compile MauiKit FileBrowsing  (needs MauiKit and KIO)

```
git clone --depth 1 --branch master https://invent.kde.org/maui/mauikit-filebrowsing.git
```

```
mkdir -p mauikit-filebrowsing/build && cd mauikit-filebrowsing/build
```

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

#### Compile Maui Shell (needs MauiKit and MauiKit FileBrowsing)

```
git clone --depth 1 --branch master https://github.com/Nitrux/maui-shell.git
```

```
mkdir -p maui-shell/build && cd maui-shell/build
```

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
-DCMAKE_PREFIX_PATH="/usr/lib/x86_64-linux-gnu/cmake/MauiKit;/usr/lib/x86_64-linux-gnu/cmake/MauiKitFileBrowsing"  ..
```

```
make
```

```
sudo make install
```

### Runtime Dependencies

```
sudo dnf install bluedevil \
kf5-bluez-qt \
kf5-kirigami2 \
kf5-plasma \
plasma-nm \
plasma-pa
```
