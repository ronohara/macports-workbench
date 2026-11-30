# macports-workbench

The MacPorts source tree for the Statistician's Workbench, **Intel macOS**.

This is the counterpart of [`homebrew-workbench`](https://github.com/ronohara/homebrew-workbench),
and it is a separate repository for the reason D6 of the Intel plan records: a Homebrew
formula cannot serve Intel, and a Portfile has no keg-only formula, no `opt/<name>`
symlink and no `service do` block.

## What is in here

```
sysutils/workbench/Portfile     the port
```

**There is no `PortIndex` here, and that is deliberate.** MacPorts resolves a request
against a `PortIndex` rather than against the Portfile, so one has to exist on the
machine — but it is generated from the Portfile, and a committed copy is a second record
of the port's version that drifts silently. Measured 2026-11-30: the committed index still
named `0.12.1-5` while the Portfile named `0.12.1-12`, seven version numbers later, so a
consumer resolving against that index was told a version that is no longer published. A
generated file has one home, and it is not this repository.

Every consumer generates its own, in the tree it stages:

```
portindex .        # in the ports tree, before the first `port install`
```

The Intel panel does this itself — plan Item 7 runs `portindex` against the tree it
writes, which is why nothing here depends on a checked-in index.

## How a machine consumes it

MacPorts has no `brew tap`: there is no command that adds a third-party source by URL.
A source is a line in `sources.conf`, and MacPorts parses that file in order.

The Intel concierge writes the entry itself — plan Item 7 — so nobody has to edit a
root-owned file by hand:

```
file:///opt/local/var/macports/workbench-ports [nosync]
```

`[nosync]` because the panel owns every refresh of this tree; without it `port sync`
would try to sync a directory it does not manage.

## The version is a single fact

`${version}` expands inside `master_sites` and `distfiles`, so the URL moves with the
version. That property is deliberate and it is the difference from the Homebrew formula,
which carries the version twice — once in its `version` line and again inside the `url`
string — and had to have the second one edited by hand.

Measured: 1,171 Portfiles in the official MacPorts tree use `${version}` inside
`master_sites`.

## After a release

The artifact is built and published by `scripts/build-intel-artifact.sh` in the
`workbench-mac` repository, and that script's stage 7 writes `checksums sha256` here.
That is the whole release: the Portfile is the only file that changes, and it carries the
version once — `${version}` expands inside `master_sites` and `distfiles`, so the URL
moves with it.

**No step is owed here afterwards.** The index is generated where the port is installed,
not in this repository, so there is no generated file that can be left stale.

## What is not here yet

- **No `startupitem` block.** The Homebrew formula declares a `service do` block;
  MacPorts expresses that with `startupitem.create yes` plus a plist, and the plist is
  Item 16 of `workbench-mac`'s `docs/macos-intel-concierge-plan.html`. Adding the flag
  before the plist would give `port load` a job it cannot start.
- **No sample port.** `workbench-sample-bikestore` exists as a Homebrew formula; there
  is no Intel build of it yet, so `MacPortsInstaller.isSampleInstalled` is written and
  always false.
