![as of 0.19.4](https://img.shields.io/badge/as%20of-0.19.4-green)

```bash
cargo install my-iot
```

or, [grab a pre-built release](https://github.com/eigenein/my-iot-rs/releases)

or, clone the repo and build it manually:

```bash
git clone https://github.com/eigenein/my-iot-rs.git
cd my-iot-rs
make
sudo make install
```

Then, you'll need to create a configuration file `settings.yml`. Proceed to [[Settings]] for more information.

Once configured, My IoT can be started by running `my-iot` binary.

## File capabilities

If you didn't use `sudo make install`, you may need to manually set capabilities on the produced binary:

```bash
setcap cap_net_raw+ep /home/pi/.cargo/bin/my-iot
```

This is needed to use some low-level protocols (for instance, [ICMP](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol) for the [[Ping]] service) as a non-root user.