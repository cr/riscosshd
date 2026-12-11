# riscosshd: an SSH server for RISC OS 5

An SSH server for RISC OS 5, built on [libssh](https://www.libssh.org/)
(LGPL 2.1) and [mbedTLS](https://github.com/Mbed-TLS/mbedtls) (Apache 2.0),
cross-compiled with GCCSDK.  It runs as a Wimp task with an icon-bar icon
and accepts public-key logins only, apart from a one-time pairing code
for `ssh-copy-id`.  `ssh host '*Cat'` runs a command,
`ssh host` gives an interactive `*` command line in a TaskWindow, and
`sftp`/`scp` move files.  Keys are managed in a desktop window, including
an import that logs in to another machine and fetches its public keys.

Status: version 0.3.1, tested on RISC OS 5.27 in RPCEmu and 5.31 on a
Raspberry Pi (RISC OS Direct), and in RISC OS Open's PackMan repository.
See "Roadmap".

**Security model.**  Any key listed in `Choices:SSHd.authkeys` has full
control of the machine: every `*command`, and over SFTP every filing
system, `!Boot` included.  Only the user name `riscos` is accepted (the
`user` setting; empty accepts any), and it is a filter, not a factor: the
key decides.  That is the natural fit for a single-user RISC OS box; treat
the key list accordingly.  Pairing is on only for two minutes after a
click on **Pair**.  During that time, whoever types the code first can add
a key, and with it gets the same full control.

## Installation

SSHd needs RISC OS 5 (tested on 5.27 and 5.31, see `docs/systems.md`), a
configured network connection, and the CryptRandom and
SharedUnixLibrary modules, which the package pulls in.  The server listens on TCP port 22; if the machine sits
behind a router or an emulator's NAT, forward that port to reach it from
outside.

### With PackMan (recommended)

1. Open PackMan and click **Update lists**.  SSHd is in RISC OS Open's
   package repository, which PackMan reads by default.
2. Find **SSHd** in the Network section (or search for it), click
   **Install**, and accept CryptRandom and SharedUnixLibrary as
   dependencies.
3. PackMan offers to run SSHd at startup, because the package carries the
   `Run` component flag.  Accept it for a server that is there after every
   boot; it can be changed later in PackMan's component settings or in
   Configure > Boot > Run.
4. Upgrades arrive through **Update lists** like any other package.  Quit
   the running SSHd from its icon bar menu before installing an upgrade,
   then start the new one.  Settings and keys live in `Choices:SSHd` and
   survive upgrades and removal.

RISC OS Open picks up a new release overnight.  To get releases straight
away, or if SSHd is missing from your lists, add this project's own index
as a fallback: choose **Sources...** from PackMan's menu, add this line
and click **Update lists**:

    https://cr.github.io/riscosshd/pkg/index

### By hand

1. Download `SSHd_<version>.zip` from the
   [releases page](https://github.com/cr/riscosshd/releases).
2. Unpack it on RISC OS with something that turns the `,xxx` suffixes in
   the names into filetypes, such as !SparkFS; PackMan does this itself.
   Inside are `Apps/Network/!SSHd`, `RiscPkg/Control` and
   `RiscPkg/Copyright`.
3. Copy `!SSHd` to where you keep network applications, for example
   `$.Apps.Network`.
4. Install the CryptRandom module (PackMan, package "CryptRandom"); `!Run`
   loads `System:Modules.CryptRand` and SSHd refuses to start without it,
   since every key and nonce comes from it.
5. Install the SharedUnixLibrary module (PackMan, package
   "SharedUnixLibrary") unless the ROM has version 1.07 or later; the
   program cannot start without it.
6. To run it at startup, drag `!SSHd` into Configure > Boot > Run.

### From source

`make` builds the package in a GCCSDK container (see "Building"), and
`make install` copies `build/!SSHd` into a local RPCEmu's HostFS
(`docs/rpcemu.md` has the port-forwarding setup).  Install CryptRandom
and SharedUnixLibrary inside the emulator with PackMan.

### First start

1. Double-click `!SSHd`.  An icon appears on the icon bar; the first start
   generates the host key into `Choices:SSHd.hostkey` and writes
   `Choices:SSHd.Options` with every setting commented out at its default.
2. With no key configured the SSH Keys window opens by itself.  Add your
   public key in one of three ways: paste the content of your `id_*.pub`
   file into the field and click **Add**; drop the `.pub` file on the
   window; or use **Remote Import** with `user@host` (or `user@host:port`) and
   the password of a machine that already holds your keys.  Import logs in
   there as an SSH client, shows that machine's host key fingerprint for
   confirmation, and imports `~/.ssh/id_ed25519.pub`, `id_ecdsa.pub` and
   `id_rsa.pub`.  Keys live in `Choices:SSHd.authkeys`.

   Import needs an SSH server on the other machine (macOS: System
   Settings > General > Sharing > Remote Login; Linux: the openssh-server
   package).  Without one, copy `~/.ssh/id_ed25519.pub` to a disc, a
   network share or RPCEmu's HostFS folder and drop it on the SSH Keys
   window.

   Or use `ssh-copy-id` from the other machine: click **Pair** in the
   window's ssh-copy-id Pairing section, run the command it shows there,
   `ssh-copy-id riscos@<address>`, and give the code the window shows
   when it asks for a password.
   SSHd accepts no passwords otherwise; the code works for one login
   within two minutes, and that login can only add keys.  Once a key is
   authorized, `ssh-copy-id` adds further keys without pairing.
3. The window's Host Key Fingerprint section shows this server's own
   host key.  Compare it
   with what your client prints on its first connection.

```bash
ssh riscos@riscos-host Cat      # run a command, output streams back
ssh riscos@riscos-host          # interactive * command line; Ctrl-D ends it
sftp riscos@riscos-host         # or scp; paths look like /HostFS::HostFS.$/Public
```

**Which address.**  The log window shows the command to connect with,
for example `connect with: ssh riscos@192.168.1.20`, and the SSH Keys
window repeats it; `*Ifconfig -a` or your router's list of devices also tell you
the machine's address.

**Quoting `*`.**  The leading `*` of a command is optional.  If you type
it, quote the command (`'*Cat'`): a Unix shell would otherwise try to
expand `*Cat` as a file name, and zsh stops with "no matches found".

**The post-quantum warning.**  OpenSSH 10.1 and later warns on every
connection that the key exchange "is not using a post-quantum key
exchange algorithm": libssh 0.11 offers none.  To silence it for this
machine, add to `~/.ssh/config`:

    Host riscos-host
        WarnWeakCrypto no-pq-kex

### If it does not start

The log window (ADJUST on the icon) says why; the same lines go to
`Choices:SSHd.log`.  The usual causes: CryptRandom not installed, port 22
already taken by another server (or a second copy of SSHd, which reports
itself in a box and exits), or a network stack that is not up yet.  A
failed start keeps the icon on the bar with the log window open rather
than showing an error box, so a boot sequence that runs `!SSHd` never
stalls on it.  The exception is a missing SharedUnixLibrary module:
the program cannot start without it, so there is no icon and no log,
only an error box saying it requires version 1.07 of that module.

### Removing

Remove the package in PackMan, or delete `!SSHd` and its Boot > Run
entry.  `Choices:SSHd` (host key, authorized keys, settings, log) stays
until you delete it.

## Using it

`!Help` inside the application is the user's guide: the desktop, the
SSH Keys window, every setting and the command line options.  In short:

**Commands and sessions** run in a TaskWindow child, so they behave as in
Edit's task windows: line input, no Wimp applications.  A command is one
line of an Obey file: control characters other than tab and more than
1000 characters are refused, and Obey substitutes `%0`..`%9` (with
nothing) and `%%` (with `%`) before the command runs.  The exit status is
0 when the command completed and 1 when it raised a RISC OS error or was
interrupted.  RISC OS has no separate error stream, so a command's
errors arrive on stdout with the rest of its output; only SSHd's own
refusals go to stderr.  A child that prints
faster than the client reads is suspended until it catches up.  If the
server itself dies with a fatal error, any children keep running and
show in the Task Manager as "SSH" followed by the client's address and
user name; quit them there.

**Connections** that do not log in within 60 s, or sit logged in without
a session for 120 s, are dropped; at most 8 are held at once.  One
address may hold at most two that have not logged in yet and open at
most ten in any ten seconds.  The first three numbers are settings.

**SFTP and scp** use libssh's SFTP server, so `sftp` and modern `scp`
(OpenSSH 9 and later, which transfers over SFTP) both work; the legacy
`scp -O` protocol does not.  Paths are what UnixLib makes of RISC OS
names: the boot disc root is `/HostFS::HostFS.$/` on RPCEmu and
`/SDFS::ROdirect.$/` on a Raspberry Pi with RISC OS Direct, and
`dir.file/ext` appears as `/dir/file.ext`.  Permissions, owners and
timestamps are accepted and ignored, as RISC OS has nothing to map them
to; files cannot be read or written past 2 GB.  Filetypes follow the
HostFS convention: a `,xxx` suffix sets the type, other names are typed
through MimeMap, and listings show `,xxx` where the extension does not
imply the type (`!Help` has the details).

**Settings** live in `Choices:SSHd.Options`, written on first run with
every setting commented out at its default, and survive package
upgrades; Choices... on the icon bar menu opens it.  They take effect at
the next start.

## Building

Everything is driven by the `Makefile`, which builds inside the GCCSDK
container.  It needs Docker, Podman, or Colima (`brew install colima
docker` on a Mac); `tools/container-engine.sh` picks whichever works and
`make engine` starts Colima if it is installed but stopped.  The GCCSDK
image is amd64 only and runs under emulation on Apple Silicon.

```bash
make            # image (once), dependencies (once), sshd, !SSHd, dist/SSHd_<version>.zip
make install    # copy !SSHd into a local RPCEmu HostFS and authorize ~/.ssh/id_ed25519.pub
make smoke      # run *Time and an sftp listing against localhost:2222
make check      # host-side unit test of the key parser (needs libssh on the host)
```

The header of the `Makefile` lists every target and variable;
`docs/rpcemu.md` says how `make install` finds the emulator.

GitHub Actions (`.github/workflows/build.yml`) runs `make check` and
`make` on every push to main and every pull request.  `docs/design.md`
explains the design and the source layout, `docs/toolchain.md` the
toolchain and why build.riscos.online is not used.

## Package and publishing

`dist/SSHd_<version>.zip` is a RiscPkg/PackMan package:
`Apps/Network/!SSHd` plus `RiscPkg/Control` and `RiscPkg/Copyright`.  The
version comes from the `Version:` field in `riscos/RiscPkg/Control`, and
the component flags `(Movable LookAt Run)` let PackMan offer to run
`!SSHd` at boot.

A tag `v<version>` matching that field publishes the zip as a GitHub
release, and the PackMan index and the pointer file RISC OS Open reads
on GitHub Pages; "Releasing" in `CONTRIBUTING.md` has the steps.  Builds that are not a release show their
`git describe` in the Info window.

## Roadmap

1. Window-size and colour handling for the TaskWindow session.

## Licence

MIT for this repository, except `deps/patches/libssh-riscos.patch`,
which as a change to libssh is under libssh's LGPL 2.1.  The binary
statically links libssh (LGPL 2.1), mbedTLS (Apache 2.0) and GCCSDK's
UnixLib (LGPL with exceptions); the package's `RiscPkg/Copyright` carries
all their licence texts (libssh's BSD notice included), and the build
scripts here let anyone relink against a modified libssh or UnixLib as
the LGPL requires.
