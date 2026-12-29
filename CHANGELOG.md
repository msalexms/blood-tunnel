# Changelog

## 0.4.2

For Blood 0.0.26. It does the same as 0.4.1, which is the one for Blood 0.0.23.

## 0.4.1

For Blood 0.0.23. It does the same as 0.4.0, which is the one for Blood 0.0.19.

## 0.4.0

- Linux: `Forward.connections` works there too. It now needs `std.sys.Fs` besides `tunnel.WinTcpSys`.
- The tests run on Linux with every change.

## 0.3.0

- `parse_rule` and `rules_args`: every form of `-L`, `-R` and `-D` in ssh(1), Unix sockets included.

## 0.2.1

- `*:8080:host:80` listens on every address, as in ssh(1).

## 0.2.0

- `Forward.connections` counts the connections open through a tunnel on Windows. The dependency
  needs `allow_ffi: true` now.

## 0.1.0

First version, extracted from the Blood port of ams-term.
