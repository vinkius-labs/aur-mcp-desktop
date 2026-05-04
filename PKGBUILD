# Maintainer: Vinkius Labs <labs@vinkius.com>

pkgname=mcp-desktop-bin
pkgver=0.1.0
pkgrel=1
pkgdesc="Desktop app to discover, install, and manage 3,400+ MCP servers for AI agents"
arch=('x86_64')
url="https://github.com/vinkius-labs/mcp-desktop"
license=('Apache-2.0')
depends=('webkit2gtk' 'gtk3' 'libappindicator-gtk3')
provides=('mcp-desktop')
conflicts=('mcp-desktop')
options=('!strip')
source=("${pkgname}-${pkgver}.AppImage::https://github.com/vinkius-labs/mcp-desktop/releases/download/v${pkgver}/Vinkius.Desktop_${pkgver}_amd64.AppImage")
sha256sums=('5c931272f055ed5439fd5032ef70007e9108b0eb80622a8d66c7097c0d7cd8b1')

prepare() {
    chmod +x "${srcdir}/${pkgname}-${pkgver}.AppImage"
    "${srcdir}/${pkgname}-${pkgver}.AppImage" --appimage-extract
}

package() {
    install -d "${pkgdir}/opt/${pkgname}"
    cp -r "${srcdir}/squashfs-root/"* "${pkgdir}/opt/${pkgname}/"

    install -d "${pkgdir}/usr/bin"
    ln -s "/opt/${pkgname}/AppRun" "${pkgdir}/usr/bin/mcp-desktop"

    # Desktop entry
    install -Dm644 "${srcdir}/squashfs-root/mcp-desktop.desktop" \
        "${pkgdir}/usr/share/applications/mcp-desktop.desktop" 2>/dev/null || true

    # Icons
    for size in 16 32 48 64 128 256 512; do
        if [ -f "${srcdir}/squashfs-root/usr/share/icons/hicolor/${size}x${size}/apps/mcp-desktop.png" ]; then
            install -Dm644 "${srcdir}/squashfs-root/usr/share/icons/hicolor/${size}x${size}/apps/mcp-desktop.png" \
                "${pkgdir}/usr/share/icons/hicolor/${size}x${size}/apps/mcp-desktop.png"
        fi
    done
}
