**TODO**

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