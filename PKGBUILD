pkgname=squashfs-tools
pkgver=4.7.2
pkgrel=1
pkgdesc="Tools for squashfs, a highly compressed read-only filesystem for Linux"
arch=('x86_64')
url="https://github.com/plougher/squashfs-tools"
license=('GPL-2.0-or-later')
depends=(
    'glibc'
    'gcc-libs'
    'lz4'
    'lzo'
    'which'
    'xz'
    'zlib'
    'zstd'
)
makedepends=('help2man')
source=(https://github.com/plougher/squashfs-tools/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(4672b5c47d9418d3a5ae5b243defc6d9eae8275b9771022247c6a6082c815914)

build() {
    cd ${pkgname}-${pkgver}/${pkgname}

    local make_options=(
        GZIP_SUPPORT=1
        LZ4_SUPPORT=1
        LZMA_XZ_SUPPORT=1
        LZO_SUPPORT=1
        XATTR_SUPPORT=1
        XZ_SUPPORT=1
        ZSTD_SUPPORT=1
        CC="${CHOST}-gcc"
    )

    make "${make_options[@]}"
}

package() {
    cd ${pkgname}-${pkgver}/${pkgname}

    local make_install=(
        INSTALL_PREFIX=${pkgdir}/usr
        INSTALL_MANPAGES_DIR=${pkgdir}/usr/share/man/man1
        install
    )

    make "${make_install[@]}"

    install -vDm 644 ../Documentation/${pkgver}/* -t ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}

