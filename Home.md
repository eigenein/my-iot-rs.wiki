![as of 0.19.4](https://img.shields.io/badge/as%20of-0.19.4-green)

## What Is It?

I'm writing something similar to [Home Assistant](https://www.home-assistant.io/) from ground up for my tiny set of Wi-Fi enabled devices.

[[Home.png]]

## Getting Started

- [[Installation]] will help you to install My IoT
- [[Services Overview]] should give you an idea of the supported services
- [[Automation Recipes]] may inspire you to automate something
- [[NGINX Reverse Proxy]] will help you to access My IoT from the Internet

## Why?

- I want to learn [Rust](https://www.rust-lang.org/)
- I want it to be as less configurable as possible
- I want it to run fast on my [Raspberry Pi Zero W](https://www.raspberrypi.org/products/raspberry-pi-zero-w/)

## Stack

- [Rust](https://www.rust-lang.org/)
- [Rouille](https://github.com/tomaka/rouille)
- [markup.rs](https://github.com/utkarshkukreti/markup.rs)
- [Bulma](https://bulma.io/)

## Principles

- Clean code, because it's a learning project
- Stability, it should «just work»
- Easy installation on Raspberry Pi
- Good performance on [Raspberry Pi Zero W](https://www.raspberrypi.org/products/raspberry-pi-zero-w/)
- No plugins, [«batteries included»](https://en.wikipedia.org/wiki/Batteries_Included)
- Little configuration, good defaults, automatically discover peripherals and network devices