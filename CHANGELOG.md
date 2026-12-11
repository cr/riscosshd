# Changelog

Release notes for each package version.  A `v<version>` tag publishes the
section of the same version as its GitHub release notes; the build fails
when that section is missing.

## 0.3.1-3 - 2026-12-11

- The package depends on SharedUnixLibrary, which SSHd needs to start
  and which is not in every ROM.
- The README no longer says that RISC OS errors go to stderr: RISC OS
  has one output stream, so they arrive on stdout with the rest of the
  output; the exit status of 1 is what marks them.

## 0.3.1-2 - 2026-11-16

- Packaging only: the maintainer address is cr@23bit.net, and each
  release publishes a pointer file for RISC OS Open's PackMan repository.

## 0.3.1-1 - 2026-11-15

- Select on the icon-bar icon opens the SSH Keys window, Adjust the log.
- The log window wraps lines at its width, with the time in bold, and
  its toggle-size icon makes it as tall as the screen.
- The pairing section shows the ssh-copy-id command to run, with this
  machine's user, address and port.
- "Authorized" is spelt with a z, as in OpenSSH's authorized_keys.

## 0.3.0-1 - 2026-11-14

- `ssh-copy-id` works.  SSHd recognises its install command and adds the
  keys it sends; with no key authorized yet, the SSH Keys window's new
  ssh-copy-id Pairing section gives a one-time code to type as the
  password.  The code works for one login within two minutes, and that
  login can only add keys.  Password logins stay off otherwise.
- `ssh host exit` succeeds, as ssh-copy-id expects when it checks
  whether a key is already authorized.
- The SSH Keys window shows keys added over the network straight away.
- The connect hint prefers a real address to a self-assigned 169.254 one.
- Read-only fields in the Info and SSH Keys windows are grey, with a gap
  between fields; the Info values are centred.

## 0.2.1-1 - 2026-11-13

- A system variable that is not set no longer turns into an empty part of
  a path.  With `Choices$Write` unset, SSHd used to keep its settings in
  `.SSHd`, inside whatever the current directory was; now it stops with a
  message naming the missing variable.  The SFTP start directory and the scrap directory are checked
  the same way.
- Tested on RISC OS Direct 5.31 on a Raspberry Pi as well as in RPCEmu;
  `docs/systems.md` records how the two differ.

## 0.2.0-2 - 2026-11-13

- The package installs on native filing systems (SDFS, ADFS): files carry
  their RISC OS filetypes instead of ,xxx names, which only HostFS
  understood.  0.2.0-1 failed on a Raspberry Pi with "File ...!Run not
  found".

## 0.2.0-1 - 2026-11-13

- SFTP renames never lose a file, case-only renames included.
- Unauthenticated clients can no longer make the server verify an unlimited
  number of signatures; RSA keys over 4096 bits are refused.
- Channel handling is safe when a multiplexing client closes and opens
  channels in one burst.
- Uploads are about 2.4 times faster.
- Login refusals are logged with their reason; disconnects tell the client
  why; SHA-1 RSA signatures are no longer accepted.
- The Keys window is now SSH Keys, in four titled sections (Host Key
  Fingerprint, Public Key Import, Remote Import, Authorized Keys) with
  their instructions wrapped inside; it shows the command to connect with
  and fingerprints as ssh prints them; Return adds a key; the import
  fields are labelled.
- Interactive sessions: cursor keys no longer type junk, `exit` and Ctrl-D
  end the session, RISC OS screen codes are translated for the terminal.
  A pasted block ending in `exit` runs in full before the session ends.
- Desktop: Style Guide menu (Help..., Choices...), Info box, message
  boxes, Quit confirmation, a log window menu, centred windows, a greyed
  icon after a failed start, texts in a Messages file.
- The log file is rotated to `log-old` instead of being emptied.
- Reproducible builds.

## 0.1.0-3 - 2026-11-12

- First package that PackMan lists: the `OSDepends` field, which libpkg
  reads as a list of required modules, is gone.

## 0.1.0-2 - 2026-11-12

- First tagged release on the PackMan source; hidden by PackMan because
  of the `OSDepends` field.
