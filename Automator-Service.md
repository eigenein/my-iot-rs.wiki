![TODO](https://img.shields.io/badge/-TODO-orange)
![as of 0.19.4](https://img.shields.io/badge/as%20of-0.19.4-green)
[![Crates.io](https://img.shields.io/crates/v/my-iot?logo=rust)](https://crates.io/crates/my-iot)

## Example

```toml
[services.heartbeat]
type = "Clock"
interval_ms = 2000

[services.db]
type = "Db"
interval_ms = 2000

[services.automator]
type = "Automator"

[[services.automator.scenarios]]
description = "Re-emit heartbeat readings"

[[services.automator.scenarios.conditions]]
Or = [
    { Sensor = "db::size" },
    { Sensor = "heartbeat" },
]

[[services.automator.scenarios.actions]]
Message = "OneOff"
```