<img src="https://raw.githubusercontent.com/Hyper-Kepler-Language/hkl/main/icon/hkl.svg" alt="hkl" width="96">

# hkl-llvm-bootstrap

The compiler of hkl as LLVM IR, for each release: what it takes to build hkl from
source with nothing but clang.

The compiler of hkl is written in hkl, so it takes a compiler to build it. The usual
way is to download the compiler of a release (see `bootstrap.sh` in
[hkl](https://github.com/Hyper-Kepler-Language/hkl)). This repository is the other
way: the IR that the compiler of a release writes for its own source, which clang
turns into that same compiler.

- `VERSION` names the release, and each release is a tag here (`v0.2.0`).
- `hklc-<system>.ll` is for clang 15 and later, `hklc-<system>-typed.ll` for older
  ones (typed pointers). The systems are `windows`, `linux` and `macos`.

In hkl, this repository is the submodule `bootstrap/`. It is not fetched by default,
as it is large:

```
git submodule update --init --checkout bootstrap
./bootstrap.sh
```

`bootstrap.sh` then builds the compiler of the release in the file `stage0` from this
IR instead of downloading it.

By hand:

```
clang -w -O1 hklc-linux.ll -o hklc0 -lm -pthread          # Linux
clang -w -O1 hklc-macos.ll -o hklc0 -lm -pthread          # macOS
clang -w -O1 hklc-windows.ll -Wl,/STACK:8388608 -o hklc0.exe   # Windows
```

A new release comes here by itself: `.github/workflows/update.yml` looks for releases
of hkl that are not here yet and takes their IR (`hkl-llvm-ir.tar.gz`) from them.
