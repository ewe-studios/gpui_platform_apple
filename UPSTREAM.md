# Upstream note

Source crate: `gpui_platform_apple` 0.3.0
Source repository: https://github.com/zed-industries/gpui
Source commit: `531fd5df2f7fb9c6f8406f885c5254dfa5755ba9`
Source path: `crates/gpui_platform_apple`

Change: replace the `cargo metadata` fallback in `build.rs` with a filesystem
lookup of the `gpui` source. Remove the `serde_json` build dependency.

Reason: a build script must not run Cargo. The parent Cargo process holds the
package-cache lock and the nested command waits for the same lock, so the build
stops. The issue is #1968 in `ewe-studios/ewe_platform`.

Upstream proposal: https://github.com/zed-industries/gpui/pull/402

Delete this repository when upstream publishes a release without the nested
call.
