# Prerequisites
## [Nix](https://nixos.org/download/)

The easiest way to get all dependencies is to use the provided development shell in `flake.nix`.
You can use a tool like [`direnv`](https://github.com/direnv/direnv) to automatically load the environment for this repository.

The shell will setup:

- The rust nightly toolchain (nightly is required currently for ebpf because of the unstable [`build-std`](https://doc.rust-lang.org/cargo/reference/unstable.html#build-std) feature)
- The [`bpf-linker`](https://github.com/aya-rs/bpf-linker/)
- The Android SDK and NDK
- The [`cargo-ndk`](https://github.com/bbqsrc/cargo-ndk) package for compiling for rust for android
- The [`protobuf`](https://protobuf.dev/) programs for generating grpc server and client code

## [OCI Container](https://opencontainers.org/)

We use the same input that go into the development shell for building a layered docker image.
This image is used for the ci, so it supports building the project as well, however you graphical applications like the android emulator require custom setups depending on your OS.

The container image is built via nix and can be automatically uploaded to the registry via `nix run .#dockerBuilder.copyToRegistry`.
It is currently hosted in the github registry under `ghcr.io/fhilgers/ziofa-builder`.

For a working emulator inside the docker image, you will need some form of X11 forwarding.
Installing nix and using the development shell is the recommended approach for development.

# Build & Deploy
## Client Application
The simplest way to build and test everything is the following command inside of `frontend/`:
```
./gradlew build
```

This will give you all apks in `frontend/app/build/outputs/apk/`.

To install the application on your device or emulator, run the following:
```
./gradlew app:installRealDebug
```

In order to view the full list of tasks configured in gradle, run
```
./gradlew tasks
```

## Daemon
### AIO deploy
If you'd like to build and run the daemon all in one command, you can use
```
cargo xtask daemon
```
After building this will ask you for root privileges to run the built executable.

By running
```
cargo xtask daemon --android
```
the executable won't start on your device but instead on an adb reachable android device or emulator by pushing it to `/data/local/tmp/backend-daemon` on the device and running it with root.

### DIY deploy
To just build the daemon, run the following command inside of `rust/` for your desired architecture:
```
AYA_BUILD_EBPF=true cargo ndk -t x86_64 build --package backend-daemon
AYA_BUILD_EBPF=true cargo ndk -t arm64-v8a build --package backend-daemon
```
You can then proceed to copy the executable (`rust/target/debug/backend-daemon`) to wherever you like and run it. You need root privileges in order to run it.