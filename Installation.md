# Installation

## Homebrew, on macOS

```sh
brew install arnelirobles/tap/baryovm
```

The qualified name works on a cold machine with no tap added. If you would rather add the tap once
and type less afterwards:

```sh
brew tap arnelirobles/tap
brew install baryovm
```

The plain `brew install baryovm` would need the formula in homebrew-core, which asks a
self-submitting owner for 90 forks, 90 watchers or 225 stars. BaryoVM is not there, so the tap is
the route for now. The tap can lag a release, so run `baryovm version` after installing and use the
release archive below if you need a newer one.

## A release archive, on Linux or without Homebrew

Every release carries linux and darwin builds for amd64 and arm64, plus `checksums.txt`.

```sh
VERSION=0.5.0; OS=$(uname -s | tr A-Z a-z); ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
curl -fsSLO https://github.com/BaryoDev/BaryoVM/releases/download/v$VERSION/baryovm_${VERSION}_${OS}_${ARCH}.tar.gz
curl -fsSLO https://github.com/BaryoDev/BaryoVM/releases/download/v$VERSION/checksums.txt
shasum -a 256 -c checksums.txt --ignore-missing
tar xzf baryovm_${VERSION}_${OS}_${ARCH}.tar.gz && sudo mv baryovm /usr/local/bin/
```

Verify the checksum before running it. That is what the file is for.

## From source

Needs Go 1.25 or newer.

```sh
go install github.com/BaryoDev/BaryoVM/cmd/baryovm@latest   # -> $(go env GOPATH)/bin
```

## What has to exist on your machine

`stack release` syncs your source to the VM. If **`rsync`** is on your PATH it uses that, with
**`ssh`** as its transport. If rsync is missing, it writes a tar archive with Go and streams it into
`tar -x` on the VM over the SSH session instead, so a machine without rsync can still release. The
tar transport needs a Linux host. There is no delta transfer under tar, so each release sends
everything in `sync`, and an `exclude` pattern it cannot match (character classes, a backslash,
`***`, a filter prefix) is refused rather than guessed.

- macOS ships rsync and ssh.
- Linux has rsync in every package manager, though a minimal image may not have it installed.
- Windows does not ship rsync. Run BaryoVM under WSL, or install rsync in Git Bash.

`ssh` is still checked by `doctor`. The release output says which transport ran, and under `-o json`
it is `data.transport`.

Everything else, `vm add`, `vm ping`, `stack add`, `stack deploy`, `stack backup`, needs neither.

```sh
baryovm doctor          # what is missing before your first release, and which transport it will use
baryovm doctor --fix    # install what BaryoVM knows how to install
```

`doctor` reports Docker and rsync as well, but does not fail a machine for lacking either. Every
docker call BaryoVM makes is remote, on the VM, over SSH, so a machine with ssh and no local Docker
can release. The exception is `baryovm scan`, which runs ZAP in Docker on the machine you run it
from. See [Scanning](Scanning). The `release transport` line says which transport a release will use.

## What has to exist on the VM

Docker, which `baryovm vm bootstrap <name>` installs if it is missing, and an account you can reach
by SSH key. That is all. Nothing is installed on the VM by BaryoVM itself, with one opt-in exception: `vm runner` installs
GitHub's own Actions runner when you ask for it. See [Concepts](Concepts).

A Windows VM (OpenSSH Server, administrator account) can be registered, but only `vm exec` works on it.

## Where state lives

`~/.baryovm/fleet.json`, owner-only (`0600`). Override the directory with `BARYOVM_HOME`. It holds
hostnames, usernames and **SSH key paths, never key material and never application secrets**.

The same directory holds `known_hosts`, also `0600`: the SSH host key of every machine BaryoVM has
connected to. Your own `~/.ssh/known_hosts` is read as a second source and never written.

The directory also holds `activity.jsonl`, a local log of what BaryoVM ran (`0600`, append-only).
See [Concepts](Concepts#activity-log) for what it records and how to turn it off.
