For now please refer to https://www.raspberrypi.org/documentation/linux/usage/systemd.md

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
ExecStart = my-iot
WorkingDirectory = /home/pi
StandardOutput = journal
StandardError = journal
Restart = always
User = pi

[Install]
WantedBy=multi-user.target
```

## Logs

```sh
journalctl -f -u my-iot
```