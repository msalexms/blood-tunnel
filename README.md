# blood-tunnel

SSH port forwarding for [Blood](https://github.com/anomalyco/blood): read what a person types
(`8080:db.lan:5432`) and get the arguments that open it with OpenSSH.

```
Dep { name: "tunnel", source: .Git { url: "https://github.com/OWNER/blood-tunnel", tag: "v0.2.1" }, allow_ffi: true }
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
- Local forwarding only (`-L`); no `-R` or `-D`.
- Hosts and destinations that `ssh` could read as options are refused.
- `Forward.connections` says how many connections go through right now (Windows; `ssh` doesn't
  tell). It needs `tunnel.WinTcpSys`; the rest are pure functions.
- It does not start `ssh`.

The text is what `ssh -L` takes in ssh(1), plus the two short forms. An empty address and Unix
sockets are refused. The forwarding itself (RFC 4254, section 7) is done by `ssh`.

`blood test` runs the tests. MIT license.
