<div align="center">
  <img width="150" height="150" src="/assets/icon.png" alt="Ora Browser logo">
  <h1>Ora Browser</h1>
  <p>Fast, native WebKit browser for macOS.</p>
  <a href="https://vercel.com/oss">
  <img alt="Vercel OSS Program" src="https://vercel.com/oss/program-badge.svg" />
</a>
</div>
<br/>
<p align="center">
  <a href="https://www.apple.com/macos/"><img src="https://badgen.net/badge/macOS/15+/blue" alt="macOS 15+"></a>
  <a href="https://developer.apple.com/xcode/"><img src="https://badgen.net/badge/Xcode/15+/blue" alt="Xcode 15+"></a>
  <a href="https://swift.org"><img src="https://badgen.net/badge/Swift/5.9/orange" alt="Swift 5.9"></a>
  <a href="https://brew.sh"><img src="https://badgen.net/badge/Homebrew/used/yellow" alt="Homebrew"></a>
  <a href="LICENSE"><img src="https://badgen.net/badge/License/GPL-3.0/green" alt="GPL-3.0"></a>
</p>

> [!NOTE]
> Ora is still in active development and is not ready for daily use yet.

## Overview

Ora is a macOS browser built with SwiftUI, AppKit, and WebKit. The project aims for a native, low-friction browsing experience without layering on unnecessary product surface area.

## Highlights

- Native macOS UI
- WebKit-based browsing
- Built-in content blocking and privacy protections
- Search engine customization
- URL suggestions and quick launcher
- Developer-focused features

## Quick Start

```bash
git clone https://github.com/the-ora/browser.git
cd browser
./scripts/setup.sh
open Ora.xcodeproj
```

The setup script installs required tooling, installs git hooks, and regenerates the Xcode project.

## Development

- Main app target: `ora`
- Project configuration is managed with `XcodeGen` in `project.yml`
- Regenerate the project after config changes with `xcodegen`
- Run tests in Xcode with `Product > Test` or via `xcodebuild test -scheme ora -destination "platform=macOS"`

## Docs

- [Contributing](CONTRIBUTING.md)
- [Roadmap](ROADMAP.md)
- [Wiki](https://github.com/the-ora/browser/wiki)
- [Security](SECURITY.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

## Links

- [Website](https://www.orabrowser.com)
- [Discord](https://discord.gg/9aZWH52Zjm)
- [GitHub Sponsors](https://github.com/sponsors/the-ora)
- [Buy Me a Coffee](https://buymeacoffee.com/orabrowser)
- [X / Twitter](https://x.com/orabrowser)

## License

Ora Browser is licensed under [GPL-3.0](LICENSE). Third-party libraries used by this project are licensed under their own open-source licenses.


## Acknowledgements
This work builds on many great open-source projects:
- https://github.com/example/example
- https://github.com/another/dep
Special thanks to all researchers and developers.
## License
[![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


## OpenAPI

browser auto-generates an OpenAPI 3.0 spec from code annotations.

### Spec Endpoint
- Local: `http://localhost:8080/v3/api-docs`
- Prod: `https://browser.example.com/v3/api-docs`

### Swagger UI
- Local: `http://localhost:8080/swagger-ui.html`

### Generate client
```bash
# Python
openapi-generator-cli generate -i v3/api-docs -g python -o sdk/python

# TypeScript
openapi-generator-cli generate -i v3/api-docs -g typescript-fetch -o sdk/ts
```


## Mobile Push Notifications

browser supports APNs (iOS) + FCM (Android).

### Configure
```yaml
repo:
  push:
    apns:
      team-id: ABCDE12345
      key-id: 67890ABCDE
      private-key: ${APNS_PRIVATE_KEY_PATH}
      topic: com.example.browser
    fcm:
      server-key: ${FCM_SERVER_KEY}
```

### Send
```java
pushService.send(PushMessage.builder()
    .userIds(List.of("user-42", "user-43"))
    .title("New message")
    .body("Alice sent you a message")
    .data(Map.of("deepLink", "/messages/thread-7"))
    .build());
```

### Rate Limits
| Provider | Daily | Per Request |
|----------|-------|-------------|
| APNs | Unlimited | 5000 |
| FCM | Unlimited | 500 |

Use Firebase Admin SDK for Android — more reliable than raw FCM HTTP.
