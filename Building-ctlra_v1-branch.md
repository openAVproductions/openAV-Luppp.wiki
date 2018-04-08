# Dependencies

- meson
- ninja
- ctlra
- avtka
- tcc

## Building avtka
Clone it:
```git clone https://github.com/openAVproductions/openAV-Avtka.git```

Open `meson.build` in any Editor and replace GL by gl.

Build it:
```
cd openAV-Avtka
PKG_CONFIG_PATH=~/.local/lib/pkgconfig/ meson --prefix ~/.local build
ninja -C build
ninja -C build install
```


## Building ctlra
Clone it:
```git clone https://github.com/openAVproductions/openAV-Ctlra.git```

Build it:
```
cd openAV-Ctlra
PKG_CONFIG_PATH=~/.local/lib/pkgconfig/ meson --prefix ~/.local build
ninja -C build
ninja -C build install
```

# Building Luppp

Go to Luppp directory, checkout `ctlra_v1` branch

Build it:
```
PKG_CONFIG_PATH=~/.local/lib/pkgconfig/ meson --prefix ~/.local build
ninja -C build
ninja -C build install
```
# Run Luppp

```
cd /path/to/luppp/gcc
$ LD_LIBRARY_PATH=~/.local/lib/ ../build/luppp
```