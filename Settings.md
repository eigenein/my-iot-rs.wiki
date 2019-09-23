![TODO](https://img.shields.io/badge/-TODO-orange)
![as of 0.19.4](https://img.shields.io/badge/as%20of-0.19.4-green)
[![Crates.io](https://img.shields.io/crates/v/my-iot?logo=rust)](https://crates.io/crates/my-iot)

My IoT is configured with a single [TOML](https://github.com/toml-lang/toml) file. By default, `my-iot.toml` is read from working directory.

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
