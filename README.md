# herdr-link-picker

Keyboard link picker for [herdr](https://herdr.dev). Press a key, get a popup
listing the links on screen, pick a row to open or copy one.

Each row is one link: its URL, each URL listed once. Move with the arrow keys
or `j`/`k`, press `Enter` to open or `y` to copy, `Esc` to quit.

## Why this one

It finds URLs that a terminal app wrapped **itself**, not only the ones the
terminal soft-wrapped. Claude Code, for example, breaks a long URL one column
short of the pane and indents the rest:

```
    "https://api.example.com/api/worker-manager/start-task/sync-elas
  tic"
```

Other pickers list `…/sync-elas`; this one lists the whole
`…/sync-elastic`.

## Install

Needs herdr 0.9.2+ on Linux or macOS.

```sh
herdr plugin install IlyaIvanchikov/herdr-link-picker
```

The install step downloads a prebuilt `picker` binary for your system from
this repository's GitHub release and checks its SHA-256 against the release's
`checksums.txt`. If it fails (no network, an unsupported CPU), build from
source as below.

Bind a key in `~/.config/herdr/config.toml`, then run
`herdr server reload-config`:

```toml
[[keys.command]]
key = "prefix+f"
type = "plugin_action"
command = "herdr-link-picker.hints"
description = "pick a link in the focused pane"
```

Update with `herdr plugin update herdr-link-picker` (herdr 0.9.4+). Running
plugin panes keep their old files; the next run picks up the update with no
config reload.

## Troubleshooting

- **Nothing happens on the key:** check the binding with
  `herdr plugin action list` and that `herdr server reload-config` ran.
- **Enter does nothing:** the picker opens links with `xdg-open` on Linux and
  `open` on macOS; check that one opens a URL from your shell.
- **Debug log:** set `HINTS_DEBUG=/tmp/link-picker.log` in the environment
  herdr starts plugins with, run the picker, read the file.

## Build from source

Needs Go 1.24+.

```sh
go build -trimpath -o picker .
herdr plugin link /path/to/herdr-link-picker
```

Checks run by CI: `gofmt -l .`, `go vet ./...`, `go test -race ./...`,
`golangci-lint run`.

## License

[MIT](LICENSE)
