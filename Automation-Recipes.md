## Send animations of [Nest](https://nest.com/) camera events to [Telegram](https://telegram.org/)

This snippet will tell [[Automator Service]] to capture any `animated_image_url` changes and sends them out to specified Telegram chat:

```toml
[services.nest]
type = "Nest"
token = …

[services.telegram]
type = "Telegram"
token = …

[services.automator]
type = "Automator"

[[services.automator.scenarios]]
description = "Send backyard camera snapshots to Telegram"

[[services.automator.scenarios.conditions]]
Sensor = "nest::camera::<camera_id>::animated_image_url::change"

[[services.automator.scenarios.actions]]
action = "Repeat"
target_type = "Control"
target_sensor = "telegram::<chat_id>::animation"
```

### Match any camera

Match any sensor that relates to a Nest camera and `animated_image_url` change:

```toml
[[services.automator.scenarios]]
description = "send any camera snapshots to Telegram"

[[services.automator.scenarios.conditions]]
SensorStartsWith = "nest::camera::"

[[services.automator.scenarios.conditions]]
SensorEndsWith = "::animated_image_url::change"
```

## TODO