# Maintainer: Gunther Schulz <dev@guntherschulz.de>

pkgname=cursor-bin
pkgver=3.37.9
pkgrel=2
pkgdesc='AI-first coding environment'
arch=('x86_64' 'aarch64')
url="https://www.cursor.com"
license=('LicenseRef-Cursor_EULA')
# upstream uses Electron newer than internal VSCode
_electron=electron43
depends=(xdg-utils ripgrep nodejs
  'hicolor-icon-theme' 'libgcc' 'libxkbfile')
depends_x86_64=($_electron)
# no electron package on Arch Linux ARM: aarch64 ships Cursor's bundled Electron
depends_aarch64=('gtk3' 'nss' 'alsa-lib' 'libcups' 'systemd-libs' 'libxkbcommon' 'mesa')
options=(!strip !debug) # Don't break ext of VSCode
_commit=7dd8d6c50e5b31703f6680c0f888041fe403ee92
source=("https://gitlab.archlinux.org/archlinux/packaging/packages/code/-/raw/main/code."{sh,mjs}
rg.sh)
source_x86_64=("https://downloads.cursor.com/production/${_commit}/linux/x64/deb/amd64/deb/cursor_${pkgver}_amd64.deb")
source_aarch64=("https://downloads.cursor.com/production/${_commit}/linux/arm64/deb/arm64/deb/cursor_${pkgver}_arm64.deb")
sha512sums=('937299c6cb6be2f8d25f7dbc95cf77423875c5f8353b8bd6cd7cc8e5603cbf8405b14dbf8bd615db2e3b36ed680fc8e1909410815f7f8587b7267a699e00ab37'
  '793f9ff6306e3992ac89802d98110cba288ea1181a901467333293b7d76182ef9792c2a39ff49d9347a18a174b1f42bc58862091dff583f4146c2704eea28033'
  'e79fe7659f59d1ae02fc68816399bfd31587315df6cdb6ccf1d0ca76f7cdc692c2a42b30591c0091147bd97ef14b1c7745dc26bd7cb3ea6bba45698e5044fa2a')
sha512sums_x86_64=('44d73e7ef40d00ccb939ff97a2011bd56a2e63188a691fc1caa6599bcf72e4508ad9607c3564ee221e538f6a69163b2adcb81be9b3ce3ff26d2921a497da1ac0')
sha512sums_aarch64=('38921e9979cfff431d8de980875531f587320e66147262b00cd0b41e3339840ad4dcba248e9e8a01f75407218ff2a8d5e9ab751716e6d9b1ff159a9956453d45')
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
