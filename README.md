# Proto plugin for Stripe CLI

Install [Stripe CLI](https://github.com/stripe/stripe-cli) with [Proto](https://moonrepo.dev/proto).

## Install

```sh
proto plugin add stripe https://github.com/BarretoTech/proto-stripe-plugin/releases/download/v0.1.0/plugin.toml
proto install stripe 1.55.11
proto run stripe 1.55.11 -- version
```

Add the locator and tool version to `.prototools` to pin them for a project.

```toml
stripe = "1.55.11"

[plugins.tools]
stripe = "https://github.com/BarretoTech/proto-stripe-plugin/releases/download/v0.1.0/plugin.toml"
```

Install tests cover Linux x64 and ARM64, macOS Intel and Apple Silicon, and Windows x64 with Proto 0.63.2.

The plugin configuration is available under the [MIT License](LICENSE).
