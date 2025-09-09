pkgname=xorg-xev
pkgver=1.2.6
pkgrel=1
pkgdesc="Print contents of X events"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/app/xev"
license=('MIT')
groups=('xorg-apps' 'xorg')
depends=(
    'glibc'
    'libx11'
    'libxrandr'
)
makedepends=(
    'xorgproto'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(61e1c5e008ac9973aca7cdddf36e9df7410e77083b030eb04f4dc737c51807d7)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
