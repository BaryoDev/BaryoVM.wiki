# Troubleshooting

**First move, always.** Re-run with `-o json`. Failure envelopes carry the remote command BaryoVM
generated, and reading that command is usually the whole diagnosis.

```sh
baryovm stack release app -o json
```

## Permission denied on a stack's files

The compose directory or `.env` is root-owned, which is a fine posture for a file holding a database
password. Register the stack with `--sudo`:

```sh
baryovm stack add app --vm oracle --path /opt/app --sudo
```

Read the `--sudo` section of [Concepts](Concepts) first: three things change with it, including file
ownership after a sync.

## "sudo: a password is required"

Two different causes, and the message does not distinguish them.

Either the SSH user has no passwordless sudo at all, or it has passwordless sudo for *specific
commands* only. BaryoVM elevates a hook by running a whole shell as root, so a sudoers line granting
one program is refused. Grant the shell, or drop `--sudo` and put the elevation inside each command.

All sudo here is `sudo -n`, deliberately: without it, a host that wants a password hangs the session
until it times out instead of failing.

## "host key for ... changed"

The VM offered a different SSH host key from the one recorded on the first connection. The error
prints both fingerprints. Before 0.5.0 this could also appear for a host that was never rebuilt, when
the host offered several key types and BaryoVM compared an ECDSA key against a recorded ED25519 one
(for example one recorded by `ssh`) ([#118](https://github.com/BaryoDev/BaryoVM/issues/118)). BaryoVM now
asks for the key types it has on record first. If you still see it on 0.4.0 or older, upgrade before
you forget the key. A rebuilt VM is the usual reason, and so is someone else answering on that
address, and BaryoVM cannot tell them apart. If you rebuilt it, check the new fingerprint on the
machine, then:

```sh
baryovm vm forget-key demo
```

The next connection learns the new key. There is no flag that turns the check off.

## "no recorded host key ..., and strict host key checking is on"

Strict mode (`BARYOVM_STRICT_HOST_KEYS=1` or `--strict-host-keys`) refuses a host it has no key
for, which is what a CI job wants. The error prints the offered fingerprint and the `ssh-keyscan`
line that records it in `~/.baryovm/known_hosts`. For a non-default port the line passes it with
`-p`; before 0.5.0 the hint used `host:22`, which `ssh-keyscan` cannot resolve, and the strict-mode
line dropped the port. Check the fingerprint against the machine, record
it, and run again. Better, commit the expected `known_hosts` or keep it in a secret, so the pin is
reviewed rather than fetched on every run.

## "offered a host certificate", "marked @revoked", or "fix or remove the bad line"

New in 0.5.0, and each refuses something 0.4.0 accepted. BaryoVM checks plain host keys only.

- `offered a host certificate`: the host presented an SSH certificate instead of a plain key. It is
  refused, not trusted. Make the host offer its plain host key.
- `is marked @revoked`: the key is revoked in a known_hosts file, `~/.baryovm/known_hosts` or your own
  `~/.ssh/known_hosts`. Do not connect to it. If the host really changed keys, remove the line.
- `check the host key for ... fix or remove the bad line before connecting`: a known_hosts line
  BaryoVM cannot parse. The error names the file. Fix or delete that line. It stops the connection
  because the unreadable line might have held the key that should have refused this host.

## "refuses a Windows VM", or a command fails on a Windows host

Only `vm exec` works on a Windows VM, and every other command refuses it before connecting. Run
what you need through `vm exec`, as PowerShell. Check what BaryoVM recorded in `fleet.json`: `os` and,
for Windows, `shell`. If you changed the host's default OpenSSH shell, run `vm add` again. If an `os`
value is neither `linux` nor `windows`, the error gives the command that fixes it.

## `vm add` says the host could not be reached

`vm add` saves a host it cannot reach with no OS and warns. It reads as Linux. Run `vm add` again once
the host is up, or pass `--os windows` (and `--shell powershell` if its default shell is
powershell.exe). A host key mismatch is different: `vm add` fails and saves nothing.

## `vm runner` refuses

A repo that is not private is refused before BaryoVM connects. The runner needs `gh` logged in with
admin rights on the repo, and Docker on the VM (`vm bootstrap`). If `vm runner remove` cannot get a
removal token, it still removes the runner on the VM and tells you to delete the entry under the
repo's Settings, Actions, Runners page by hand.

## `stack release` fails at the sync

Check `baryovm doctor`. Since 0.5.0 a missing `rsync` is not a failure: the `release transport` line
says `rsync` or `tar over ssh`. `ssh` must still be on your **local** PATH. If the transport is tar,
the host must be Linux, and an `exclude` pattern with character classes, a backslash, `***` or a
filter prefix is refused before anything touches the host. Simplify the pattern or install rsync.
On Windows, run under WSL.

If the VM is on a non-standard SSH port, that was a real bug fixed in 0.3.0. Upgrade.

## `stack logs` shows nothing

Read `state` in the JSON, which exists precisely because empty and broken used to look identical:

- `read`, there are logs, here they are
- `silent`, containers are running and wrote nothing to stdout, typical of an app logging to a file
- `not-running`, nothing is up so there is nothing to log; try `stack deploy`
- `unknown`, the container check did not answer either; try `stack ps`

## `stack update --auto` refuses to run

By design, and the error says which of four rules it hit: no `autoUpdate`, no `healthUrl`,
`--no-backup` combined with `--auto`, or no database backup configured at all. Each exists so an
unattended update can tell a healthy start from a crash loop and go back when it cannot.

If the stack genuinely has no database, record that once rather than working around it:

```sh
baryovm stack set-update app --no-database
```

## A release fails with a container name conflict

Two causes, both handled since 0.4.0. A container an earlier recreate left renamed (`<id>_<name>`)
is removed and the up is tried once more ([#57](https://github.com/BaryoDev/BaryoVM/issues/57)). A
name held by a container started by hand with `docker run` is caught before any work, and the error
names the container and the `docker rm -f` that frees it; nothing is removed for you
([#1](https://github.com/BaryoDev/BaryoVM/issues/1)). On 0.3.0 or older, upgrade, or remove the
container on the VM and release again.

## A setting I passed to `stack add` disappeared

Before 0.4.0, re-adding a stack replaced the whole record, so any flag not passed again was cleared,
including the update policy. Since 0.4.0 re-adding changes only the fields its flags name
([#63](https://github.com/BaryoDev/BaryoVM/issues/63)). Upgrade, then set the policy again with
`stack set-update`.

## `scan` fails before it reports

`scan` runs ZAP in Docker on the machine you run it from, so Docker must be installed and running
there. It exits non-zero at or above `--fail-on`, which defaults to `high`. See [Scanning](Scanning).

## Parsing the JSON fails with "Extra data"

A failing command prints two envelopes today. Read the first, or split on the top-level object
boundary. Tracked as [#10](https://github.com/BaryoDev/BaryoVM/issues/10), and described in
[The JSON contract](JSON-contract).

## Still stuck

[Open an issue](https://github.com/BaryoDev/BaryoVM/issues/new/choose). Include the command, the
`-o json` envelope, and `baryovm version`. The envelope's remote command is the part that usually
answers it.
