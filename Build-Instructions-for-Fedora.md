
## Fedora

Follow the steps below to compile MauiKit, MauiKit FileBrowsing, and Maui Shell in Fedora.

### Build MauiKit in Fedora (Gnome)

```
git clone --depth 1 --branch master https://invent.kde.org/maui/mauikit.git
```

```
mkdir -p mauikit/build && cd mauikit/build
```

```
sudo dnf install \
cmake \
extra-cmake-modules
```

#### Qt5 Dependencies

```
sudo dnf install \
qt5-qtbase-devel \
qt5-qtx11extras-devel \
qt5-qtdeclarative-devel \
qt5-qtquickcontrols2-devel \
qt5-qtsvg-devel
```

#### KF5 Dependencies

```
sudo dnf install \
kf5-kwindowsystem-devel \
kf5-kcoreaddons-devel \
kf5-ki18n-devel \
kf5-kconfig-devel \
kf5-knotifications-devel \
kf5-kidletime-devel
```

#### XCB Dependences

```
sudo dnf install \
xcb-util-wm-devel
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

### Build MauiKit FileBrowsing Fedora

```
git clone --depth 1 --branch master https://invent.kde.org/maui/mauikit-filebrowsing.git
```

```
mkdir -p mauikit-filebrowsing/build && cd mauikit-filebrowsing/build
```

#### KF5 Dependencies

```
sudo dnf install \
kf5-kio-devel
```

#### Compile MauiKit FileBrowsing  (needs MauiKit and KIO)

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

### Build Maui Shell Fedora

```
git clone --depth 1 --branch master https://github.com/Nitrux/maui-shell.git
```

```
mkdir -p maui-shell/build && cd maui-shell/build
```

#### Qt5 Dependencies

```
sudo dnf install \
qt5-qtwayland-devel
```

#### KF5 Dependencies

```
sudo dnf install \
kf5-kactivities-devel \
kf5-kactivities-stats-devel \
kf5-karchive-devel \
kf5-kcrash-devel \
kf5-kdbusaddons-devel \
kf5-kdeclarative-devel \
kf5-kded-devel \
kf5-kdesu-devel \
kf5-kdoctools-devel \
kf5-kglobalaccel-devel \
kf5-kiconthemes-devel \
kf5-kidletime-devel \
kf5-kinit-devel \
kf5-kio-devel \
kf5-kitemmodels-devel \
kf5-knotifyconfig-devel \
kf5-kpeople-devel \
kf5-krunner-devel \
kf5-kservice-devel \
kf5-ktexteditor-devel \
kf5-kunitconversion-devel \
kf5-kwallet-devel \
kf5-kwayland-devel \
kf5-prison-devel \
phonon-qt5-devel \
polkit-devel \
polkit-qt5-1-devel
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
sudo dnf install \
bluedevil \
kf5-bluez-qt \
kf5-kirigami2 \
kf5-plasma \
plasma-nm \
plasma-pa
```
