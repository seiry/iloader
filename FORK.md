# Fork notes

This is an unofficial fork of [nab138/iloader](https://github.com/nab138/iloader). It installs
[seiry/LiveContainer](https://github.com/seiry/LiveContainer), whose
[FORK.md](https://github.com/seiry/LiveContainer/blob/main/FORK.md) explains the background.

## Differences from upstream

| Change | Files | Why |
|---|---|---|
| LiveContainer + SideStore comes from seiry/LiveContainer, for stable and nightly | `sideload.rs` | The upstream build drops app groups |
| `isideload` comes from [seiry/isideload](https://github.com/seiry/isideload), pinned to a commit | `Cargo.toml`, `Cargo.lock` | It assigns every declared app group |
| Own updater endpoint | `tauri.conf.json` | An upstream update would replace this fork |
| Device list honours `USBMUXD_SOCKET_ADDRESS` | `device.rs` | Needed for a virtual iPhone |
| Pairing continues when iOS 17.4 or later rejects `EnableWifiDebugging` | `pairing.rs` | Those versions pair remotely, and the virtual iPhone rejects the setting |

The updater endpoint has no release yet, so the app finds no update. Upstream's signing key is still configured:
publishing updates needs an own key pair.

## Follow upstream

```sh
git fetch origin
git merge origin/main
```

- `Cargo.toml` and `Cargo.lock` conflict when upstream raises `isideload`. Merge upstream into seiry/isideload first,
  then set the new commit in `[patch.crates-io]` and run `cargo update -p isideload`. The patch only applies while
  the version there satisfies the one iloader asks for.
- The two pairing and device changes are not specific to this fork. Drop them if upstream has its own version.
