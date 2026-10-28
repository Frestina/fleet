# The hosts file

The one list of machines every Fleet tool reads. This document is the
contract: each tool has its own small parser for it, and no tool reads or
writes it in a way this document does not describe.

## Where it is

`$XDG_CONFIG_HOME/fleet/hosts`, or `~/.config/fleet/hosts` when
`XDG_CONFIG_HOME` is not set.

## Format

Plain text, one machine per line:

```
<label>  <ssh target>  [<hostname>]  [ignored...]
```

- Fields are separated by spaces or tabs.
- `#` starts a comment, at the start of a line or after the fields. Blank
  lines are ignored.
- **label**: the name the tools show and that you type, such as
  `fleetdrop clip desktop`. Unique in the file. No spaces.
- **ssh target**: whatever you would type after `ssh`: a `Host` from
  `~/.ssh/config`, `user@address`, or an address. `local` means the machine
  the file is read on.
- **hostname**, optional: what `uname -n` prints on that machine. It is how a
  tool finds the line for the machine it runs on, so the same file can be
  copied to every machine.
- **Anything after the hostname** is ignored today and reserved for later
  fields. A tool must not fail on it, so a newer file never breaks an older
  tool.

A line with a label and no target is an error, and the tool says which line.

## This machine

A line is the machine the tool runs on when its target is `local`, or its
hostname equals `uname -n` or the part of it before the first dot. A tool
reads that machine directly, without ssh, and leaves it out where only other
machines make sense (fleetdrop's menu).

## Creating it

A tool that needs the file and finds none creates it, and never writes to it
after that:

```
# Your machines, one per line, read by every Fleet tool:
#
#   <label>  <ssh target>  [<hostname>]
#
# The target is whatever you would type after `ssh`. The line whose hostname
# is the machine a tool runs on is read there without ssh, so the same file
# works when copied to your other machines. Format: <link to HOSTS.md>

<short hostname>  <short hostname>  <uname -n>
```

It is created with `open(..., "x")` (or `set -o noclobber` in bash), so two
tools starting at once cannot overwrite each other, and a file that is there,
or a link to one, is never replaced.

## What a tool may not do

- Rewrite, reorder or reformat the file.
- Keep a second list of the same machines. A setting that only one tool needs
  (a machine it should skip, or one only it reads) goes in that tool's own
  config, by label.
- Remove it on uninstall while another Fleet tool's folder is still in
  `~/.config/fleet/`. When none is left, the uninstall asks.
