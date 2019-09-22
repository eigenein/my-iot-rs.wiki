![as of 0.19.4](https://img.shields.io/badge/as%20of-0.19.4-green)
[![Crates.io](https://img.shields.io/crates/v/my-iot?logo=rust)](https://crates.io/crates/my-iot)

This page is intended for people who want to contribute to the project and/or make advanced configurations.

## Service

**Service** is an entity that provides a «_message producer-consumer_» interface to something that is usually a third-party web service or a real device.

## Sensor

![TODO](https://img.shields.io/badge/-TODO-orange)

## Message

![TODO](https://img.shields.io/badge/-TODO-orange)

## Interaction Example

Let's see how all of this could work in real life. Say, we want to turn on a fan when ambient temperature reaches a particular value:

1. Weather or thermostat service, for instance [[Nest Service]] or [[Buienradar Service]], sends `Actual` message with value of `Celsius(…)`.
2. [[Automator Service]] consumes the message, checks the condition and produces `Control` message to turn on fan. It also produces `OneOff` message to notify you.
3. Fan service consumes the `Control` message and makes actual API request to turn on device.
4. Notification service, for instance [[Telegram Service]] consumes the `OneOff` message and sends out a notification that the fan has been turned on.