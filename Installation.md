## Pre-compiled binaries for Raspberry Pi Zero W

```sh
wget `curl -s https://api.github.com/repos/eigenein/my-iot-rs/releases/latest | grep -o "https://github.com/eigenein/my-iot-rs/releases/download/.*/my-iot-arm-unknown-linux-gnueabihf"` -O ~/bin/my-iot.new && chmod +x ~/bin/my-iot.new && sudo setcap cap_net_raw+ep ~/bin/my-iot.new && mv ~/bin/my-iot.new ~/bin/my-iot && sudo service my-iot restart
```

## Install from crates.io

```bash
cargo install my-iot
```

## Compile from sources

```bash
git clone https://github.com/eigenein/my-iot-rs.git
cd my-iot-rs
make
sudo make install
```

## Cross-compile for Raspberry Pi Zero W

```sh
make docker/build/arm-unknown-linux-gnueabihf
```

### File capabilities

You may need to manually set capabilities on the produced binary:

```bash
setcap cap_net_raw+ep /home/pi/.cargo/bin/my-iot
```

This is needed to use some low-level protocols (for instance, [ICMP](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol) for the [[Ping Service]]) as a non-root user.
