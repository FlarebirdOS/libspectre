pkgname=libspectre
pkgver=0.2.12
pkgrel=1
pkgdesc="Small library for rendering Postscript documents"
arch=('x86_64')
url="https://www.freedesktop.org/wiki/Software/libspectre"
license=('GPL-2.0-or-later')
depends=(
    'ghostscript'
    'glibc'
)
source=(https://libspectre.freedesktop.org/releases/${pkgname}-${pkgver}.tar.gz)
sha256sums=(55a7517cd3572bd2565df0cf450944a04d5273b279ebb369a895391957f0f960)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
