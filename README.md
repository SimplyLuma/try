# Try Luma

The release home for **Try Luma** on macOS, Windows and Linux. Try Luma
Desktop, Tablet, Mobile and TV locally, with persistent workspaces and snapshots.

![Try Luma in Try mode, running Luma Desktop with Photos open](assets/luma-tester-try.webp)

The app downloads a prepared VM image when needed and boots directly into Luma
with automatic login. One x86-64 image and one ARM64 image serve Desktop, Tablet,
Mobile and TV. Images are hosted on Luma’s download server; application packages
belong in this repository’s GitHub Releases.

## Download

Latest preview: [Try Luma 0.7.9](https://gitlab.com/simplyluma/tools/try/-/releases/v0.7.9).

- [macOS Apple silicon](https://media.simplyluma.com/releases/try/v0.7.9/Try.Luma-0.7.9-macos-arm64.dmg)
- [Windows x86-64](https://media.simplyluma.com/releases/try/v0.7.9/Try-Luma-0.7.9-windows-x86_64.zip)
- [Linux x86-64](https://media.simplyluma.com/releases/try/v0.7.9/Try-Luma-0.7.9-linux-x86_64.AppImage)
- [Linux ARM64](https://media.simplyluma.com/releases/try/v0.7.9/Try-Luma-0.7.9-linux-aarch64.AppImage)

The macOS download is Developer ID signed and Apple notarized, with approval
tickets stapled to the app and disk image. Windows packages are unsigned.
Checksums and corresponding source are attached to the release. Mac guest graphics
use software rendering with complete-frame streaming and improved display refresh.

Downloaded images can be removed from the action bar’s image picker using the trash button. Confirming deletion also removes any saved workspace and snapshots listed in the confirmation. Active images are protected; original files imported from outside Try Luma are preserved.

## Preview login

The sidebar shows the preview credentials in both Try and Developer modes:
username **luma**, password **TryLuma**, with a clickable password that copies to the clipboard. Use this
password when installing apps or unlocking the preview. Fresh previews disable
automatic locking and idle sleep. SSH requires a key.

## Source and builds

The application and shared LumaUI implementation are maintained together in
[SimplyLuma/luma](https://gitlab.com/simplyluma/luma):

- Application: `src/luma-tester`
- Linux, macOS and Windows packagers: `scripts/tester`
- Build guidance: `docs/developer-platform/tester.md`

This repository holds the cross-platform release home and the curated image
channel. It does not fork the OS or shared UI platform. Generated applications
and multi-gigabyte OS images must not be committed to Git.

## Image channel

[`channels/images.json`](channels/images.json) approves exactly one prepared
preview image per CPU architecture. Both support Desktop, Tablet, Mobile and TV.
Generation 8 includes the complete sizes, SHA-256 checksums and immutable URLs
of the verified direct-boot images. Unapproved historical downloads are hidden;
local imports and saved workspaces remain available. Legacy ISO approvals are
retained for older-client compatibility. See [the channel contract](channels/README.md).

## Application updates

Try Luma checks the Hub catalog for app updates. New packages must also be entered
into the signed Tester release index before that catalog can offer them. A newer package is selected for the host
OS and CPU, independently of the guest being emulated. Downloaded packages are verified and revealed for
installation; Try Luma does not replace a running app or restart an active VM.

Release packages require native validation and the authorized signing/publication
workflow. Their immutable URLs, sizes and checksums then enter the signed release
index. Publishing an OS image does not require publishing an app update.
