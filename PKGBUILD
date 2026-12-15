pkgname=emacs-git
pkgver=31.0.50
pkgrel=1
pkgdesc='GNU Emacs (git master) with PGTK (Wayland), native compilation (AOT), and tree-sitter'
arch=('x86_64')
url='https://www.gnu.org/software/emacs/'
license=('GPL-3.0-or-later')
provides=('emacs' 'emacs-wayland')
conflicts=('emacs' 'emacs-wayland')
depends=(
  'alsa-lib'
  'cairo'
  'dbus'
  'giflib'
  'gnutls'
  'gpm'
  'gtk3'
  'harfbuzz'
  'hicolor-icon-theme'
  'lcms2'
  'libgccjit'
  'libjpeg-turbo'
  'libotf'
  'libpng'
  'librsvg'
  'libtiff'
  'libwebp'
  'libxml2'
  'm17n-lib'
  'sqlite'
  'tree-sitter'
  'zlib'
)
makedepends=('git' 'mold' 'texinfo')
options=('!lto' '!debug')
source=('emacs-git::git+https://github.com/emacs-mirror/emacs.git')
sha256sums=('SKIP')

pkgver() {
  cd "$srcdir/emacs-git"
  printf "%s.%s" \
    "$(grep -oP 'AC_INIT\(\[?GNU Emacs\]?,\s*\[?\K[0-9.]+' configure.ac)" \
    "$(git rev-list --count HEAD)"
}

prepare() {
  cd "$srcdir/emacs-git"
  [[ -x configure ]] || ./autogen.sh
}

build() {
  cd "$srcdir/emacs-git"

  # 若仅针对特定本机 CPU（如 AMD Zen 3/3+），可将 x86-64-v3 改为 znver3
  export CFLAGS="-march=x86-64-v3 -O2 -pipe -fno-plt"
  export CXXFLAGS="$CFLAGS"
  export LDFLAGS="-Wl,-O1,--sort-common,--as-needed,-z,relro,-z,now -fuse-ld=mold"

  ./configure \
    --prefix=/usr \
    --sysconfdir=/etc \
    --libexecdir=/usr/lib \
    --localstatedir=/var \
    --mandir=/usr/share/man \
    --with-pgtk \
    --with-native-compilation=aot \
    --with-tree-sitter \
    --with-modules \
    --with-sqlite3 \
    --with-cairo \
    --with-harfbuzz \
    --with-rsvg \
    --with-webp \
    --with-gnutls \
    --with-xml2 \
    --without-gconf \
    --without-gsettings \
    --without-xaw3d \
    --with-gameuser=:games

  make -j"$(nproc)"
}

package() {
  cd "$srcdir/emacs-git"
  make DESTDIR="$pkgdir" install

  # 避免与 Arch 官方 ctags 包文件冲突 
  if [[ -e "$pkgdir/usr/bin/ctags" ]]; then
    mv "$pkgdir/usr/bin/ctags" "$pkgdir/usr/bin/ctags.emacs"
  fi
  if [[ -e "$pkgdir/usr/share/man/man1/ctags.1.gz" ]]; then
    mv "$pkgdir/usr/share/man/man1/ctags.1.gz" "$pkgdir/usr/share/man/man1/ctags.emacs.1.gz"
  fi

  chown -R root:root "$pkgdir"
}
