For now please refer to [Raspberry Pi systemd page](https://www.raspberrypi.org/documentation/linux/usage/systemd.md).

**TODO**

## Example

```sh
cat /lib/systemd/system/my-iot.service
```

```ini
[Unit]
Description = my-iot
After = network.target

[Service]
ExecStart = /home/pi/.cargo/bin/my-iot --silent
WorkingDirectory = /home/pi
StandardOutput = journal
StandardError = journal
Restart = always
User = pi

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl enable my-iot
sudo systemctl status my-iot
sudo systemctl start my-iot
sudo systemctl stop my-iot
sudo systemctl restart my-iot
```

## Logs

```sh
journalctl -f -u my-iot
```

See also: [How To Use Journalctl to View and Manipulate Systemd Logs](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs).

## Upgrade one-liner

```sh
RUSTFLAGS=-Ccodegen-units=1 cargo install --force my-iot && sudo systemctl restart my-iot
```