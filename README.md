# gpui_platform_apple with a build-script fix

This repository holds the published `gpui_platform_apple` 0.3.0 crate.
The source comes from `zed-industries/gpui` at commit
`531fd5df2f7fb9c6f8406f885c5254dfa5755ba9`, path `crates/gpui_platform_apple`.
One file changes: `build.rs`.

The original build script runs `cargo metadata` when it cannot find a sibling `gpui` checkout.
The parent Cargo process holds the package-cache lock.
The nested command waits for the same lock, so the build stops.
This is issue #1968 in `ewe-studios/ewe_platform`.

The patched script finds the `gpui` source from `CARGO_PKG_VERSION`, `CARGO_HOME`
and the registry layout. It starts no Cargo command.
`serde_json` leaves the build dependencies because the script does not parse metadata.

The upstream proposal is [zed-industries/gpui#402](https://github.com/zed-industries/gpui/pull/402).

Use this repository through a Cargo patch:

```toml
[patch.crates-io]
gpui_platform_apple = { git = "https://github.com/ewe-studios/gpui_platform_apple", rev = "<commit>" }
```

Remove this repository and return to the published crate when upstream ships a
release without the nested call.

License: Apache-2.0. The license file is unchanged from the published crate.
