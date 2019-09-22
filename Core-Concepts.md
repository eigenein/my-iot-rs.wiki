![as of 0.19.4](https://img.shields.io/badge/as%20of-0.19.4-green)

This page is intended for people who want to contribute to the project and/or make advanced configurations.

## Service

**Service** is an entity that provides a «_message producer-consumer_» interface to something that is usually a third-party web service or a real device.

TODO

## Sensor

TODO

## Message

TODO

## Interaction Example

Let's see how all of this could work in real life. Say, we want to turn on a fan when ambient temperature reaches a particular value:

1. Weather or thermostat service, for instance [[Nest]] or [[Buienradar]], sends `Actual` message with value of `Celsius(…)`.
2. [[Automator]] consumes the message, checks the condition and produces `Control` message to turn on fan.
3. Fan service consumes the latter message and makes actual API request to turn on device.