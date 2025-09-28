pkgname=libde265
pkgver=1.0.16
pkgrel=1
pkgdesc="Open h.265 video codec implementation"
arch=('x86_64')
url="https://github.com/strukturag/libde265"
license=('LGPL-3.0-or-later')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'ffmpeg'
    'qt6-qtbase'
    'sdl12-compat'
)
source=(https://github.com/strukturag/libde265/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz
    libde265-qt6.patch)
sha256sums=(b92beb6b53c346db9a8fae968d686ab706240099cdd5aff87777362d668b0de7
    cb975026efabc16c1fc889362c55276f512bdc17d4f9bfd603f918a6c42f52f8)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/libde265-qt6.patch

    ./autogen.sh
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-static=no
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    # Remove useless tests binary
    rm ${pkgdir}/usr/bin/tests
}
