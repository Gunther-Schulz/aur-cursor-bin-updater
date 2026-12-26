# Maintainer: Gunther Schulz <dev@guntherschulz.de>

pkgname=cursor-bin
pkgver=3.36.4
pkgrel=2
pkgdesc='AI-first coding environment'
arch=('x86_64' 'aarch64')
url="https://www.cursor.com"
license=('LicenseRef-Cursor_EULA')
# upstream uses Electron newer than internal VSCode
_electron=electron43
depends=(xdg-utils ripgrep nodejs
  'gcc-libs' 'hicolor-icon-theme' 'libxkbfile')
depends_x86_64=($_electron)
# no electron package on Arch Linux ARM: aarch64 ships Cursor's bundled Electron
depends_aarch64=('gtk3' 'nss' 'alsa-lib' 'libcups' 'systemd-libs' 'libxkbcommon' 'mesa')
options=(!strip !debug) # Don't break ext of VSCode
_commit=5bc9968f8fd296fb222e9752a5194c9ae05aa76c
source=("https://gitlab.archlinux.org/archlinux/packaging/packages/code/-/raw/main/code."{sh,mjs}
rg.sh)
source_x86_64=("https://downloads.cursor.com/production/${_commit}/linux/x64/deb/amd64/deb/cursor_${pkgver}_amd64.deb")
source_aarch64=("https://downloads.cursor.com/production/${_commit}/linux/arm64/deb/arm64/deb/cursor_${pkgver}_arm64.deb")
sha512sums=('937299c6cb6be2f8d25f7dbc95cf77423875c5f8353b8bd6cd7cc8e5603cbf8405b14dbf8bd615db2e3b36ed680fc8e1909410815f7f8587b7267a699e00ab37'
  '793f9ff6306e3992ac89802d98110cba288ea1181a901467333293b7d76182ef9792c2a39ff49d9347a18a174b1f42bc58862091dff583f4146c2704eea28033'
  'e79fe7659f59d1ae02fc68816399bfd31587315df6cdb6ccf1d0ca76f7cdc692c2a42b30591c0091147bd97ef14b1c7745dc26bd7cb3ea6bba45698e5044fa2a')
sha512sums_x86_64=('bc157726195ae83f6653004a23edca5320ed7aee570ca7354b4633c1ee1888a8ce57e2b5c19c939609f2c33499b58f7e7803c63deee07b6f7b6866a8709db22d')
sha512sums_aarch64=('3bc73495e898f7b4893c61669632199497656fd41e41258910f2bdc9d3b1bfe3639eb678518b01bbac4d882950f06635fd8e87102ad05f4fbf2c2734c53257dd')
noextract=("cursor_${pkgver}_"{amd64,arm64}.deb) # avoid double tarball
_app=usr/share/cursor/resources/app
package() {
  if [[ $CARCH = aarch64 ]]; then
    # keep bundled electron, there is no electron package on aarch64
    bsdtar -xOf "cursor_${pkgver}_arm64.deb" data.tar.xz | tar -xJf - -C "$pkgdir"
  else
    # Exclude electron
    bsdtar -xOf "cursor_${pkgver}_amd64.deb" data.tar.xz | tar -xJf - -C "$pkgdir" \
      --exclude 'usr/share/cursor/[^r]*' --exclude 'usr/share/cursor/*.pak'
  fi
  cd "$pkgdir"
  mv usr/share/zsh/{vendor-completions,site-functions}
  ln -sf /usr/bin/node ${_app}/resources/helpers/node
  install -Dm755 "${srcdir}/rg.sh" ${_app}/node_modules/@vscode/ripgrep/bin/rg
  ln -sf /usr/bin/xdg-open ${_app}/node_modules/open/xdg-open
  if [[ $CARCH = aarch64 ]]; then
    # launch through Cursor's own wrapper around the bundled electron
    install -d usr/bin
    ln -sf /usr/share/cursor/bin/cursor usr/bin/cursor
  else
    sed -e "1s|.*|#!/usr/lib/${_electron}/electron|" \
        -e "s|code-oss|cursor|g" -e "s|code.mjs|cursor.mjs|g" \
      "${srcdir}"/code.mjs | install -Dm644 /dev/stdin "${pkgdir}/${_app}/cursor.mjs"
    sed -e "s|code-flags|cursor-flags|" -e "s|/usr/lib/code|/${_app}|" -e "s|/usr/lib/code/code.mjs|/${_app}/cursor.mjs|" \
        -e "s|name=electron|name=${_electron}|" "${srcdir}"/code.sh | install -Dm755 /dev/stdin "${pkgdir}"/usr/share/cursor/cursor
    install -d "$pkgdir"/usr/bin
    ln -sf /usr/share/cursor/cursor "$pkgdir"/usr/bin/cursor
  fi
}
