# QuSpin-workspace

This workspace pins QuSpin and its two native dependencies for the macOS OpenMP build. Clone all three submodules with the workspace.

```sh
git clone --recurse-submodules https://github.com/htwei17/QuSpin-workspace.git
```

The Python package uses the `local-config` branch of [htwei17/QuSpin](https://github.com/htwei17/QuSpin). Both native packages use their `darwin-omp` branches. The workspace records the exact commits. After pulling workspace updates, run `git submodule update --init --recursive` to check out those commits.

See [quspin_include_flags.txt](quspin_include_flags.txt) for the local Homebrew compiler settings and installation order.
