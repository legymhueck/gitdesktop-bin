# Maintainer: MicLeh <micleh at proton dot me>
pkgname=gitdesktop-bin
pkgver=0.8.0
pkgrel=1
pkgdesc="AI-native, keyboard-first Git desktop client (Tauri-based)"
arch=('x86_64')
url="https://github.com/theBGuy/GitDesktop"
license=('Apache-2.0')
depends=('gtk3' 'webkit2gtk-4.1' 'libappindicator-gtk3' 'libayatana-appindicator' 'openssl' 'curl' 'wget' 'file' 'hicolor-icon-theme')
optdepends=('git: core version control'
            'github-cli: GitHub PR/Actions integration'
            'glab: GitLab integration'
            'atlassian-bitbucket-cli: Bitbucket integration')
provides=('gitdesktop')
conflicts=('gitdesktop')
options=(!strip !debug)
source=("GitDesktop_${pkgver}_amd64.deb::https://github.com/theBGuy/GitDesktop/releases/download/v${pkgver}/GitDesktop_${pkgver}_amd64.deb")
sha256sums=('93364f6621c45c32eb36b834fa8025e887c4a4c5aee59a4967e4e433393c9172')

prepare() {
    ar x "GitDesktop_${pkgver}_amd64.deb"
}

package() {
    tar -xf data.tar.gz -C "${pkgdir}"
}