This page says how to build RustXMALab yourself from its source code. You need this only if no ready-made download suits your computer (see [Getting Started](Getting-Started)), or if you want to change the program.

## What you need

- **The source**, from [https://github.com/pfalkingham/RustXMALab](https://github.com/pfalkingham/RustXMALab): download it as a ZIP file from that page, or clone it with git.
- **A Rust toolchain**, installed with `rustup` from [https://rustup.rs](https://rustup.rs). The program uses the 2024 edition of the language, so a recent version of Rust is needed; `rustup update` brings yours up to date.

That is all. RustXMALab is written entirely in Rust: no C or C++ compiler is needed, and no system libraries have to be installed for the build, apart from what the operating system's window system and graphics drivers already provide. (The project checks this: every library it uses is pure Rust, except the toolkit's connections to each system's windows and graphics.)

On a freshly installed Linux system those connections may need their development packages before the build will link. The project's own automatic build on Ubuntu 24.04 installs these first:

```
sudo apt-get install libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libwayland-dev libegl1-mesa-dev libgl1-mesa-dev
```

## Building

In a terminal, in the folder of the source:

    cargo build --release

The first build downloads the Rust libraries the program uses and takes several minutes; later builds are faster. It gives two programs in the folder `target/release/`:

- `rustxmalab` (`rustxmalab.exe` on Windows): the window program described in this manual;
- `xma` (`xma.exe`): the command-line program ([Command-Line Program xma](Command-Line-Program-xma)).

Leave out `--release` for a quicker build of a much slower program; that is for development only.

You can run the programs from `target/release/`, or copy them anywhere. To start the window program on a project directly from the source folder:

    cargo run --release -p xma-app --bin rustxmalab -- project.xma

Videos other than uncompressed or MJPEG AVI, `.cine` and image sequences also need FFmpeg's `ffmpeg` and `ffprobe` programs on the computer (see [Getting Started](Getting-Started)); they are not part of the build.

## The Linux release archive

On Linux,

    cargo xtask dist

builds the programs and packs them into `target/dist/rustxmalab-<version>-<arch>-linux.tar.gz`, with the menu entry and its picture, an `INSTALL.txt` that says how to install them, and the licence texts of everything the programs contain. The archive needs a C library (glibc) at least as new as that of the computer it was built on.

## Checking a build

Developers run

    cargo xtask check

which checks the formatting, runs the code checks and the tests, and verifies that no library outside the allowed list has been added. It takes a while.
