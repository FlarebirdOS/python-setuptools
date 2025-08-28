pkgname=python-setuptools
pkgver=80.9.0
pkgrel=1
pkgdesc="Easily download, build, install, upgrade, and uninstall Python packages"
arch=('x86_64')
url="https://pypi.org/project/setuptools/"
license=('PSF')
depends=(
    'python'
    'python-packaging'
)
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
    'python-wheel'
)
source=(https://github.com/pypa/setuptools/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(f36b47402ecde768dbfafc46e8e4207b4360c654f1f3bb84475f0a28628fb19c)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
