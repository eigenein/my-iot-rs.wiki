![TODO](https://img.shields.io/badge/-TODO-orange)
![as of 0.19.4](https://img.shields.io/badge/as%20of-0.19.4-green)
[![Crates.io](https://img.shields.io/crates/v/my-iot?logo=rust)](https://crates.io/crates/my-iot)

My IoT is configured with a single [YAML](https://en.wikipedia.org/wiki/YAML) file which must contain exactly one `Settings` object.

## Example

```yaml
http_port: 8080
services:
  heartbeat_clock:
    Clock:
      interval_ms: 2000
      suffix: heartbeat
  database:
    Db:
      interval_ms: 2000
  schiphol_buienradar:
    Buienradar:
      station_id: 6240
```
