<p align="center"><img src=".github/header.svg" alt="blood-tunnel: SSH -L, -R and -D rules, turned into arguments for OpenSSH" width="100%"></p>

# blood-tunnel

[![CI](https://github.com/msalexms/blood-tunnel/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-tunnel/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-tunnel?color=d3202f)](https://github.com/msalexms/blood-tunnel/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms: Linux, Windows](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**SSH port forwarding rules for Blood.**

It reads what a person types (`8080:db.lan:5432`), or any `-L`, `-R` or `-D` rule, and gives the
arguments that open it with OpenSSH. Hosts and destinations that `ssh` could read as options are
refused, and it can count the connections going through a local forward, which `ssh` doesn't tell.

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.4.1`](https://github.com/msalexms/blood-tunnel/tree/v0.4.1); with Blood 0.0.19, [`v0.4.0`](https://github.com/msalexms/blood-tunnel/tree/v0.4.0). Blood is pre-alpha, so expect this library to change with it.

## Features

- Short forms for people, listening on 127.0.0.1 unless they say otherwise.
- Every form of `-L`, `-R` and `-D` in ssh(1), Unix sockets included.
- Several rules in one `ssh` connection.
- Arguments as a list, to run `ssh` without a shell.
- Open connections of a forward, on Windows and Linux.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "tunnel", source: .Git { url: "https://github.com/msalexms/blood-tunnel", tag: "v0.4.2" }, caps: [.Fs], allow_ffi: true }
]
```

Then run `blood pkg lock`. `.Fs` is only for `Forward.connections` on Linux. Without it a program that doesn't call it still builds, but `blood check` refuses the library.

## Quick start

```blood
if tunnel.parse("8080:db.lan:5432") is .Some(forward) {
    if tunnel.ssh_args(forward, ["-p", "22"], "me@example.com") is .Some(args) {
        // run `ssh` with `args`; ending it closes the tunnel
    }
}
```

It does not start `ssh`: you run it with `args`.

## Guide

### What `parse` reads

| Text | Opens |
| --- | --- |
| `8080` | port 8080 of the server, at 8080 here |
| `8080:80` | port 80 of the server, at 8080 here |
| `8080:db.lan:5432` | a machine the server can reach |
| `0.0.0.0:8080:db.lan:5432` | the same, open to your network too |
| `*:8080:db.lan:5432` | the same, on every address of this computer |

IPv6 addresses go in brackets.

### All of ssh(1)

`parse` is for people: short forms, and only this computer unless they say otherwise. `parse_rule`
reads exactly what `ssh` takes, and `rules_args` opens several at once:

```blood
if tunnel.parse_rule(tunnel.Kind.Dynamic, "1080") is .Some(proxy) {
    let args = tunnel.rules_args([proxy], [], "me@example.com")
}
```

With no address, a rule listens where `ssh` does by default.

### Counting connections

`Forward.connections` says how many connections go through right now. It needs `tunnel.WinTcpSys`
(on Linux too) and `std.sys.Fs`; the rest of the library is pure functions.

### Without OpenSSH

To open the tunnel with no other program, give the ports it reads to `open_direct` or `listen` of
[blood-ssh](https://github.com/msalexms/blood-ssh).

## API

| Name | What it does |
| --- | --- |
| `parse(text)` | a local `Forward`, or `.None` |
| `Forward.spec`, `ssh_args(forward, options, destination)` | the value of `-L`, and all the arguments of `ssh` |
| `Forward.connections` | connections open now, or `.None` when the system doesn't say |
| `parse_rule(kind, text)` | a `Rule` of `Kind.Local`, `Remote` or `Dynamic` |
| `Rule.flag`, `Rule.spec`, `rules_args(rules, options, destination)` | the option, its value, and the arguments for several rules |

## Platforms

Linux and Windows. Every change is tested on Linux.

## Standards

The syntax is that of `-L`, `-R` and `-D` in [ssh(1)](https://man.openbsd.org/ssh); the results were
compared with those of `ssh -G`. The forwarding itself
([RFC 4254](https://www.rfc-editor.org/rfc/rfc4254#section-7), section 7) and the SOCKS proxy are
done by `ssh`. Not covered: `-W` and `-w`.

## Limits

- `connections` is for a `Forward`, not for a `Rule`.
- It counts the established connections of one address family: IPv6 when the listening address is in
  brackets, IPv4 otherwise. With `*` or `localhost`, connections over IPv6 are not counted.
- It counts by local port, whatever program holds the connection.

## Development

```sh
blood test
```

## Related

- [blood-ssh](https://github.com/msalexms/blood-ssh): opens the forward with no external program.
- [blood-sessions](https://github.com/msalexms/blood-sessions): the saved SSH sessions to open it through.

## Licence

MIT, see [LICENSE](LICENSE).
