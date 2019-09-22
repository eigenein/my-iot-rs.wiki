![TODO](https://img.shields.io/badge/-TODO-orange)
![as of 0.19.4](https://img.shields.io/badge/as%20of-0.19.4-green)
[![Crates.io](https://img.shields.io/crates/v/my-iot?logo=rust)](https://crates.io/crates/my-iot)

## Example

```yaml
services:
  heartbeat:
    Clock:
      interval_ms: 2000
  automator:
    Automator:
      scenarios:
        - description: re-emit heartbeat readings
          conditions:
            - Sensor: heartbeat
          actions:
            - Message: OneOff
```