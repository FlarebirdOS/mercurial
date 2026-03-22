pkgname=mercurial
pkgver=7.2
pkgrel=1
pkgdesc="A scalable distributed SCM tool"
arch=('x86_64')
url="https://www.mercurial-scm.org"
license=('GPL-2.0-or-later')
depends=(python)
makedepends=(
    'python-build'
    'python-installer'
    'python-wheel'
    'python-setuptools-scm'
    'python-docutils'
)
backup=(etc/mercurial/hgrc)
source=(https://www.mercurial-scm.org/release/${pkgname}-${pkgver}.tar.gz
    mercurial.profile)
sha256sums=(a250227eba47c6ad5aa32b9a72281343762f5d274ff38c53c2f43df5c63af3ec
    87427151713e689cd87dc50d50c048e0e58285815e4eb61962b50583532cbde5)

build() {
    cd ${pkgname}-${pkgver}

    python3 -m build -wn

    make CC="${CHOST}-gcc" -C contrib/chg

}

package() {
    cd ${pkgname}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl

    # Do not invoke install target because it invokes a soon to be deprecated
    # `setup.py install` and screws with shebang handling in PEP517 install above
    make DESTDIR=${pkgdir} PREFIX=/usr install-doc

    install -Dm644 contrib/zsh_completion ${pkgdir}/usr/share/zsh/site-functions/_hg
    install -Dm644 contrib/bash_completion ${pkgdir}/usr/share/bash-completion/completions/hg

    make -C contrib/chg DESTDIR=${pkgdir} PREFIX=/usr install

    install -Dm755 contrib/hg-ssh ${pkgdir}/usr/bin
    install -Dm755 contrib/hgk ${pkgdir}/usr/bin

    install -Dm644 -t ${pkgdir}/usr/share/emacs/site-lisp/ contrib/{mq.el,mercurial.el}

    install -Dm644 -t ${pkgdir}/usr/share/vim/vimfiles/syntax/ contrib/vim/HGAnnotate.vim

    # set some variables
    install -Dm644 ${srcdir}/mercurial.profile ${pkgdir}/etc/profile.d/mercurial.sh

    # FS#38825 - Add certs config to package
    cat <<-EOF | install -Dm755 /dev/stdin ${pkgdir}/etc/mercurial/hgrc
[web]
cacerts = /etc/ssl/certs/ca-certificates.crt
EOF
}
