# AndroidLibXrayLite — Bray-Core

Android gomobile wrapper for [Maolaohei/Bray-Core](https://github.com/Maolaohei/Bray-Core).

## Releases

The [Build libv2ray for Bray-Core](.github/workflows/main.yml) workflow resolves the latest
Bray-Core release, builds `libv2ray.aar` with the matching source, and publishes these assets
on the repository release:

- `libv2ray.aar`
- `libv2ray-sources.jar`

The workflow runs on pushes to `main`, on `workflow_dispatch`, and weekly on Monday (18:00 UTC).
Before building it compares the latest Bray-Core release with the existing `bray-<tag>` releases
and skips the build when there is no new release. A new release is published as
`bray-<Bray-Core release tag>`; a manual run can pass `release_tag` to force a build under that name.

`go.mod` keeps `github.com/xtls/xray-core` as the import path because Bray-Core retains the
Xray-core module path, and redirects it to the Bray-Core fork with a `replace` directive. The
workflow updates that replace target to the release tag's commit before building.

## Mobile network changes

`libv2ray.NotifyNetworkChanged()` forwards to `core.NotifyNetworkChanged()` from Bray-Core.
Call it from the Android `ConnectivityManager.NetworkCallback` (see v2rayNG's
`NetworkMonitor`) so pooled XHTTP connections, DNS cache and multiplex workers bound to the
old network are discarded. Calling it also enables Bray-Core's mobile fast-fail timeouts.

## Build requirements

* JDK
* Android SDK
* Android NDK
* Go 1.27+
* gomobile (same version as `golang.org/x/mobile` in `go.mod`)

## Build instructions

1. `git clone https://github.com/Maolaohei/AndroidLibXrayLite-Bray-Core- && cd AndroidLibXrayLite-Bray-Core-`
2. `go install golang.org/x/mobile/cmd/gomobile@$(go list -m -f '{{.Version}}' golang.org/x/mobile)`
3. `go install golang.org/x/mobile/cmd/gobind@$(go list -m -f '{{.Version}}' golang.org/x/mobile)`
4. `gomobile init`
5. `go mod tidy -v`
6. `gomobile bind -v -androidapi 24 -target=android -bootclasspath "$ANDROID_HOME/platforms/android-37.0/android.jar" -trimpath -ldflags='-s -w -buildid= -checklinkname=0' -o libv2ray.aar ./.`
