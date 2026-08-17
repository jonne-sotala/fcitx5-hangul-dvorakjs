# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: csslayer <wengxt AT gmail com>

pkgname=fcitx5-hangul-dvorakjs
_pkgname=fcitx5-hangul
pkgver=5.1.10
pkgrel=1
pkgdesc="Hangul Wrapper for Fcitx5 with dvorak-js support"
arch=('x86_64')
options=(!debug)
url="https://github.com/fcitx/fcitx5-hangul"
license=('GPL')
depends=('fcitx5' 'libhangul')
makedepends=('git' 'cmake' 'extra-cmake-modules' 'ninja')
provides=("fcitx5-hangul=${pkgver}")
conflicts=("fcitx5-hangul")
replaces=("fcitx5-hangul")

source=(
  "${_pkgname}::git+https://github.com/fcitx/fcitx5-hangul.git#tag=${pkgver}"
  "dvorak-js.patch"
)
sha256sums=('SKIP'
            'SKIP')

prepare() {
  cd "${srcdir}/${_pkgname}"
  patch -Np1 -i "${srcdir}/dvorak-js.patch"
}

build() {
  cmake -S "${srcdir}/${_pkgname}" -B build \
    -DCMAKE_BUILD_TYPE=None \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -Wno-dev \
    -G Ninja
  cmake --build build
}

check() {
  ctest --test-dir build --output-on-failure
}

package() {
  DESTDIR="${pkgdir}" cmake --install build
}
