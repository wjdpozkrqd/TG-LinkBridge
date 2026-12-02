# TG LinkBridge

Telegram Media Link Converter for Android.

## Project Status

Version: 0.1.0-alpha

Status: Initial project setup.

## Core Goals

- Telegram account authorization
- Public and private message resolution
- Telegram media extraction
- Local HTTP streaming
- HTTP Range support
- Multi-thread download coordination
- Smart media caching
- Third-party downloader integration
- Optional Root and LSPosed enhancements

## Technology Stack

- Kotlin
- Android SDK
- TDLib
- JNI
- Local HTTP Server
- KernelSU
- LSPosed

## Build

GitHub Actions is used for Android builds.

## Privacy

Telegram sessions and credentials must remain local.
Never commit API credentials, session databases,
or authentication tokens to the repository.
