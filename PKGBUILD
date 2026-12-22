# Maintainer: Radova Core Team
# Upstream: https://github.com/noctalia-dev/noctalia-greeter

pkgname=noctalia-greeter-radova
pkgver=1.r347.g35e9114
pkgrel=1
pkgdesc='Noctalia Greeter with Radova customizations'
arch=('x86_64')
url='https://github.com/noctalia-dev/noctalia-greeter'
license=('MIT')
options=('!debug')

depends=(
  cairo
  dbus
  fontconfig
  freetype2
  glib2
  greetd
  harfbuzz
  libglvnd
  libinput
  libjxl
  libwebp
  libxkbcommon
  librsvg
  libxml2
  nlohmann-json
  pango
  stb
  tomlplusplus
  wayland
  wlroots0.20
)

makedepends=(
  gcc
  git
  make
  meson
  ninja
  pkgconf
  wayland-protocols
)

optdepends=(
  'polkit: authorization for appearance management'
)

_upstream_url="${NOCTALIA_GREETER_UPSTREAM_URL:-https://github.com/noctalia-dev/noctalia-greeter.git}"
_upstream_branch="${NOCTALIA_GREETER_BRANCH:-main}"

source=(
  "noctalia-greeter::git+${_upstream_url}#branch=${_upstream_branch}"
  'noctalia-greeter-radova.patch'
  'radova-wallpaper-greeter.png'
)

sha256sums=(
  'SKIP'
  'SKIP'
  'SKIP'
)

pkgver() {
  cd "${srcdir}/noctalia-greeter"

  printf '1.r%s.g%s\n' \
    "$(git rev-list --count HEAD)" \
    "$(git rev-parse --short HEAD)"
}

prepare() {
  cd "${srcdir}/noctalia-greeter"

  git apply --3way --whitespace=nowarn \
    "${srcdir}/noctalia-greeter-radova.patch"
}

build() {
  meson setup "${srcdir}/noctalia-greeter/build" \
    "${srcdir}/noctalia-greeter" \
    --prefix=/usr \
    --buildtype=release

  ninja -C "${srcdir}/noctalia-greeter/build"
}

check() {
  meson test \
    -C "${srcdir}/noctalia-greeter/build" \
    --print-errorlogs
}

package() {
  # Install upstream application
  DESTDIR="${pkgdir}" \
    meson install -C "${srcdir}/noctalia-greeter/build"

  # Install Radova wallpaper
  install -Dm644 \
    "${srcdir}/radova-wallpaper-greeter.png" \
    "${pkgdir}/usr/share/noctalia-greeter/radova-wallpaper-greeter.png"

  # Install Radova greeter state directory
  install -dm755 \
    "${pkgdir}/var/lib/noctalia-greeter"

  # Install tmpfiles configuration
  install -Dm644 /dev/stdin \
    "${pkgdir}/usr/lib/tmpfiles.d/noctalia-greeter-radova.conf" <<'EOF'
d /var/lib/noctalia-greeter 0755 root root -
EOF

  # Install default greetd configuration example
  install -Dm644 /dev/stdin \
    "${pkgdir}/usr/share/noctalia-greeter/config.toml.example" <<'EOF'
[default_session]
command = "/usr/bin/noctalia-greeter-session"
user = "greeter"
EOF

  # Install license
  install -Dm644 \
    "${srcdir}/noctalia-greeter/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
