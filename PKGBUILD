# Maintainer: Jonne Sotala

pkgname=fcitx5-hangul-dvorak-js
pkgver=5.1.10
pkgrel=1
pkgdesc="Hangul Wrapper for Fcitx5 with dvorak-js support"
arch=('x86_64')
url="https://github.com/fcitx/fcitx5-hangul"
license=('GPL')
depends=('fcitx5' 'libhangul')
makedepends=('git' 'cmake' 'extra-cmake-modules')
options=(!debug)

source=(
    "git+https://github.com/fcitx/fcitx5-hangul.git#tag=$pkgver?signed"
    "dvorak-js.patch"
)
validpgpkeys=('2CC8A0609AD2A479C65B6D5C8E8B898CBF2412F9') # Weng Xuetian <wengxt@gmail.com>
sha512sums=('SKIP' 'SKIP')

provides=("fcitx5-hangul=$pkgver")
conflicts=('fcitx5-hangul')

prepare() {
    cd "$srcdir/fcitx5-hangul"
    patch -Np1 -i "$srcdir/dvorak-js.patch"
}

build() {
    cmake -S "$srcdir/fcitx5-hangul" -B build \
        -DCMAKE_INSTALL_PREFIX=/usr

    cmake --build build
}

check() {
    ctest --test-dir build
}

package() {
    DESTDIR="$pkgdir" cmake --install build
}
