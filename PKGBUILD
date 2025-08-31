pkgname=json-c
pkgver=0.18
pkgrel=1
pkgdesc="A JSON implementation in C"
arch=('x86_64')
url="https://github.com/json-c/json-c/wiki"
license=('MIT')
depends=('glibc')
makedepends=(
    'cmake'
    'ninja'
)
source=(https://s3.amazonaws.com/json-c_releases/releases/${pkgname}-${pkgver}.tar.gz)
sha256sums=(876ab046479166b869afc6896d288183bbc0e5843f141200c677b3e8dfb11724)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -i 's/VERSION 2.8/VERSION 4.0/' apps/CMakeLists.txt
    sed -i 's/VERSION 3.9/VERSION 4.0/' tests/CMakeLists.txt
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=/usr/lib64
        -D BUILD_STATIC_LIBS=OFF
        -D ENABLE_RDRAND=OFF
        -D ENABLE_THREADING=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
