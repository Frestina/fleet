# Fleet

Small tools for people with a few Linux machines: a laptop, a desktop, a
server in the cupboard. Each tool does one thing across all of them, over
plain ssh, with nothing to install on the machines you reach beyond bash.

| Tool | Answers | Runs as |
| --- | --- | --- |
| [fleetwatch](https://github.com/Frestina/fleetwatch) | Are my machines healthy? | Omarchy bar widget and `fleetwatch` command |
| [fleetlog](https://github.com/Frestina/fleetlog) | Where did I leave my work? | `fleetlog` command, and an Omarchy bar panel |
| [fleetdrop](https://github.com/Frestina/fleetdrop) | Send this over there. | `fleetdrop` command on a keybinding |

Use one of them or all of them. None needs another; together they share one
list of your machines, so you write it once.

## One list of machines

Every Fleet tool reads `~/.config/fleet/hosts`:

```
# label      ssh target        hostname
laptop       local             laptop
desktop      desktop.lan       desktop
homeserver   me@192.0.2.10     homeserver
```

The first Fleet tool you run creates it with the machine you are on. Add the
others, and every tool sees them. The format is in [HOSTS.md](HOSTS.md).

## Where things live

```
~/.config/fleet/hosts            the shared list
~/.config/fleet/<tool>/          each tool's own settings
~/.cache/fleet/<tool>/           each tool's cache
~/.local/state/fleet/<tool>/     each tool's state
```

Removing a tool removes only its own folders. [CONVENTIONS.md](CONVENTIONS.md)
has the rules every Fleet tool follows.

## Licence

[MIT](LICENSE).
