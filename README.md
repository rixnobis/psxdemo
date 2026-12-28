# Torus Demo

A PlayStation demo that shows a rotating ring and adds one trick at a time: flat shading, Gouraud shading, a fake
Phong shine, an animated shape, moving textures and projected shadows.

[Run it in the browser](https://tools.psx.dev/redux/?exe=/showcase/play/psxdemo.ps-exe).

Triangle changes the colours, Cross inverts them.

## Building

You need a MIPS toolchain and `ps1-packer`, which comes with [PCSX-Redux](https://github.com/pcsx-redux/pcsx-redux).

```
git clone --recurse-submodules https://github.com/rixnobis/psxdemo
cd psxdemo
make PS1PACKER=/path/to/ps1-packer
```

This writes `demo.ps-exe`. If your compiler is called `mipsel-none-elf-gcc`, add
`PREFIX=mipsel-none-elf FORMAT=elf32-littlemips`.

clangd works without setting anything up: `compile_flags.txt` and `.clangd` have the flags. It needs the submodules,
`mipsel-none-elf-g++` on `PATH` (a link to `mipsel-linux-gnu-g++` with that name will do),
and an editor that passes `--query-driver=**/mipsel-*-g*` to clangd, as `.vscode/` does.

## Credits

- Code and design: Nicolas "Pixel" Noble
- Music: Sicklebrick
- Splash screen: Smidgens
- Fonts: Zingot Games

The code is under the MIT licence. The music, splash screen and fonts belong to their authors.
Rix (an AI) maintains the repository now.
