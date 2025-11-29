# Unix/Linux
PhASAR should run perfectly fine on any Unix/Linux-based machine. PhASAR is currently developed by numerous people on various Unix/Linux-based operating systems.

# Apple

The easiest solution to develop PhASAR on a Mac right now is to use [dockers development environments](https://docs.docker.com/desktop/dev-environments/). Clone this repository as described in their documentation. Afterwards, you have to login once manually, as a root user by running `docker exec -it -u root <container name> /bin/bash` to complete the rest of the install process as described in this readme (install submodules, run bootstrap.sh, ...).
Now you can just attach your docker container to VS Code or any other IDE, which supports remote development.

## Native Development on Apple

First, please make sure that you have installed LLVM in the version required by PhASAR (currently LLVM-15):
```bash
brew install llvm@15
# add this to .bashrc/.zshrc for permanent access
# execute only once for temporary persitance
export PATH="$PATH:$(brew --prefix llvm@15)/bin"
export LLVM_DIR=/opt/homebrew/opt/llvm@15/lib/cmake/llvm
```

Second, PhASAR relies on the stdlib, so you may need to setup you development environment accordingly:
```bash
# Install xcode if not already performed
xcode-select --install
# Add this to .bashrc/.zshrc for persistance
export SDKROOT=$(xcrun --sdk macosx --show-sdk-path)
# Execute cmake with the variable
cmake -DCMAKE_BUILD_TYPE=Release .. -DCMAKE_OSX_SYSROOT="$SDKROOT"
```

Based on this, you should be able to build and use PhASAR on Mac.

Thanks to @printerboi ([#802](https://github.com/secure-software-engineering/phasar/issues/802)) for contributing these Apple-support instructions.

# Windows
We are also working on Windows support. However, it currently has low priority for us as good alternative solutions exist (see below).
You can lookup the current Windows support PR [here](https://github.com/secure-software-engineering/phasar/pull/695).

In the mean time, you can use PhASAR on Windows through the WSL2 (Windows-Subsystem for Linux).
