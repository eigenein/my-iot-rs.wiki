My IoT is configured with a single [TOML](https://github.com/toml-lang/toml) file. By default, `my-iot.toml` is read from working directory.

**TODO**

## Example

```toml
http_port = 8080

[services.heartbeat]
type = "Clock"
interval_ms = 2000

[services.db]
type = "Db"
interval_ms = 2000

[services.buienradar]
type = "Buienradar"
station_id = 6240
```
