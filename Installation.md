```sh
curl -s https://api.github.com/repos/eigenein/my-iot-rs/releases/latest | grep -o "https://github.com/eigenein/my-iot-rs/releases/download/.*/my-iot-arm-unknown-linux-gnueabihf"
```

### Other installation methods

```bash
cargo install my-iot
```

or [grab a pre-built release](https://github.com/eigenein/my-iot-rs/releases)

or clone the repo and build it manually:

```bash
git clone https://github.com/eigenein/my-iot-rs.git
cd my-iot-rs
make
sudo make install
```

Then, you'll need to create a configuration file. Proceed to [[Settings]] for more information.

Once configured, My IoT can be started by running `my-iot` binary.

## File capabilities

If you didn't use `sudo make install`, you may need to manually set capabilities on the produced binary:

```bash
setcap cap_net_raw+ep /home/pi/.cargo/bin/my-iot
```

This is needed to use some low-level protocols (for instance, [ICMP](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol) for the [[Ping Service]]) as a non-root user.

## `SIGSEGV`

On Raspberry Pi it's possible that `cargo install` will fail with the following message:

```text
error: failed to compile `my-iot v0.24.0`, intermediate artifacts can be found at `/tmp/cargo-install45LiY9`

Caused by:
  Could not compile `semver-parser`.

Caused by:
  process didn't exit successfully: `rustc --crate-name semver_parser /home/pi/.cargo/registry/src/github.com-1ecc6299db9ec823/semver-parser-0.7.0/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts --crate-type lib --emit=dep-info,metadata,link -C opt-level=3 -C metadata=d61c05a509e7bd82 -C extra-filename=-d61c05a509e7bd82 --out-dir /tmp/cargo-install45LiY9/release/deps -L dependency=/tmp/cargo-install45LiY9/release/deps --cap-lints allow` (signal: 11, SIGSEGV: invalid memory reference)
```

[The workaround](https://users.rust-lang.org/t/raspbian-buster-cargo-build-release-crash/33026) is to use `RUSTFLAGS=-Ccodegen-units=1`.

## Cross-compilation for Raspberry Pi

### Raspberry Pi Zero (W)

```sh
make docker/build/arm-unknown-linux-gnueabihf
```