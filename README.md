# blood-tunnel

SSH port forwarding for [Blood](https://github.com/anomalyco/blood): read what a person types
(`8080:db.lan:5432`) and get the arguments that open it with OpenSSH.

```
Dep { name: "tunnel", source: .Git { url: "https://github.com/OWNER/blood-tunnel", tag: "v0.3.0" }, allow_ffi: true }
```

```
if tunnel.parse("8080:db.lan:5432") is .Some(forward) {
    if tunnel.ssh_args(forward, ["-p", "22"], "me@example.com") is .Some(args) {
        // run `ssh` with `args`; ending it closes the tunnel
    }
}
```

| Text | Opens |
| --- | --- |
| `8080` | port 8080 of the server, at 8080 here |
| `8080:80` | port 80 of the server, at 8080 here |
| `8080:db.lan:5432` | a machine the server can reach |
| `0.0.0.0:8080:db.lan:5432` | the same, open to your network too |

- Listens on 127.0.0.1 unless you give an address.
- Hosts and destinations that `ssh` could read as options are refused.
- `Forward.connections` says how many connections go through right now (Windows; `ssh` doesn't
  tell). It needs `tunnel.WinTcpSys`; the rest are pure functions.
- It does not start `ssh`.

## All of ssh(1)

`parse` is for people: short forms, and only this computer unless they say otherwise. `parse_rule`
reads exactly what `ssh` takes, and `rules_args` opens several at once:

```
if tunnel.parse_rule(tunnel.Kind.Dynamic, "1080") is .Some(proxy) {
    let args = tunnel.rules_args([proxy], [], "me@example.com")
}
```

It covers `-L`, `-R` and `-D` as ssh(1) describes them: with or without address, Unix sockets, port 0
and SOCKS proxies for `-R`. The results were compared with those of `ssh -G`. The forwarding itself
(RFC 4254, section 7) is done by `ssh`. Not covered: `-W` and `-w`.

`blood test` runs the tests. MIT license.
