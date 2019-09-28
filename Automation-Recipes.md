## Send animations of Nest camera events to Telegram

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

## TODO