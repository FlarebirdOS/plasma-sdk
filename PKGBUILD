pkgname=plasma-sdk
pkgver=6.5.0
pkgrel=1
pkgdesc="Applications useful for Plasma development"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'bash'
    'gcc-libs'
    'glibc'
    'karchive'
    'kcmutils'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kdbusaddons'
    'kdeclarative'
    'ki18n'
    'kiconthemes'
    'kio'
    'kirigami'
    'kitemmodels'
    'knewstuff'
    'kpackage'
    'ksvg'
    'ktexteditor'
    'kwidgetsaddons'
    'libplasma'
    'plasma5support'
    'qt6-qt5compat'
    'qt6-qtbase'
    'qt6-qtdeclarative'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(bc244c3d631735ea68eee425adc7d60b09f17128ba653f7cea303134606bdb81)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
