# Maintainer: Jarek Miszczak <jarek@miszczak.com>
# This PKGBUILD needs a deb downloaded from https://account.wolfram.com/products/downloads/wolframscript
# placed in the same directory

pkgname=wolframscript15
pkgver=1.0.0
pkgrel=1
pkgdesc="WolframScript 15"
arch=('x86_64')
license=('LicenseRef-Wolfram-Mathematica-License-Agreement')
source=("local://WolframScript_15_LINUX64_amd64.deb")
md5sums=('4ef4c732a0f0bfbd43c4a525e8b7c737')

package() {
	cd "${srcdir}"
	ar x WolframScript_15_LINUX64_amd64.deb
	tar Jxf data.tar.xz
	install -Dm 0755 opt/Wolfram/WolframScript/bin/wolframscript -t "${pkgdir}"/usr/local/bin/
	install -D opt/Wolfram/WolframScript/share/man/man1/wolframscript.1 -t "${pkgdir}"/usr/local/share/man/man1
	cp -r --no-preserve=ownership "${srcdir}/usr/share/" "${pkgdir}/usr/local/share"   

}
