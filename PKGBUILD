# Maintainer: SSRVodka <sjtuxhw@gmail.com>
# Contributor: Jonas Bögle <aur@iwr.sh>

_pkgname=typora
pkgname="$_pkgname-voxel193"
pkgver=1.9.3
pkgrel=1
pkgdesc="A minimal markdown editor and reader."
arch=('x86_64' 'aarch64')
license=('custom:"Copyright (c) 2015 Abner Lee All Rights Reserved."')
url="https://typora.io/"
depends=('gtk3' 'libxss')
options=('!debug')
optdepends=(
	'noto-fonts-emoji: Or some other emoji font to see emojis'
	'pandoc: Import/export for extra file formats')
source=("$_pkgname.sh")
provides=("$_pkgname")
conflicts=("$_pkgname")
download_url=("https://github.com/SSRVodka/typora-aur-1.9.3-1/releases/download/1.9.3")
source_x86_64=("${download_url}/${_pkgname}_${pkgver}_amd64.deb")
source_aarch64=("${download_url}/${_pkgname}_${pkgver}_arm64.deb")
sha256sums=('889410bffb83a27f3c427e012eedf5aac7e087bc6700867b43c547123dcac2d7')
sha1sums_x86_64=('f4780590cf073c14f20e34393d52035a1c3b0da9')
sha1sums_aarch64=('3130eab4cc27cb0c0ab68ba757789b8a9bf4d271')

package() {
	bsdtar -xf data.tar.xz -C "$pkgdir/"
	# remove lintian overrides
	rm -rf "$pkgdir/usr/share/lintian/"
	chmod 4755 "$pkgdir/usr/share/typora/chrome-sandbox"
	# replace bin link with custom launch script
	rm -rf "$pkgdir/usr/bin/$_pkgname"
	install -m755 "$srcdir/$_pkgname.sh" "$pkgdir/usr/bin/$_pkgname"
	# move license to correct path
	install -Dm644 "$pkgdir/usr/share/doc/$_pkgname/copyright" "$pkgdir/usr/share/licenses/$_pkgname/LICENSE"
	# delete previous copyright path
	rm "$pkgdir/usr/share/doc/$_pkgname/copyright"
	# delete doc dir if empty
	rmdir --ignore-fail-on-non-empty "$pkgdir/usr/share/doc/$_pkgname" "$pkgdir/usr/share/doc"
	# Remove write permission for group/other
	chmod -R go-w "$pkgdir/usr/share/typora/resources/node_modules"
	# remove change log from application comment
	sed -i '/Change Log/d' "$pkgdir/usr/share/applications/typora.desktop"
	find "$pkgdir" -type d -exec chmod 755 {} \;
}
