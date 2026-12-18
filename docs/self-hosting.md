# Hosting your own server

The server is a single Node.js program. It needs Node.js 24 or later and no other software.

## Install

Make one folder for the server and keep your world data outside the versioned server folders:

```sh
mkdir -p ~/the-far-blue-server/world-data
cd ~/the-far-blue-server
curl -LO https://github.com/Ur-Solutions/the-far-blue-releases/releases/download/v1.2.3/the-far-blue-server-1.2.3.tgz
curl -LO https://github.com/Ur-Solutions/the-far-blue-releases/releases/download/v1.2.3/SHA256SUMS
grep the-far-blue-server-1.2.3.tgz SHA256SUMS | shasum -a 256 -c
tar -xzf the-far-blue-server-1.2.3.tgz
ln -s the-far-blue-server-1.2.3 current
```

Replace `1.2.3` with the [latest release](https://github.com/Ur-Solutions/the-far-blue-releases/releases/latest). The folder now looks like this:

```text
the-far-blue-server/
  current -> the-far-blue-server-1.2.3
  the-far-blue-server-1.2.3/
  world-data/
```

## Run

```sh
node current/server.mjs --port 7420 --data ./world-data
```

`node current/server.mjs --version` prints the server version and its network protocol. Players can join when their game speaks the same protocol. Run the server under your usual service manager, such as launchd or systemd, with `current/server.mjs` as the program and the server folder as its working directory.

## Update

```sh
node current/update.mjs --check
node current/update.mjs
```

`--check` reports whether a newer server is published and exits with status 10 when one is. Without `--check`, the updater asks before it installs anything.

The updater:

- only accepts a release description signed with the server key, and only downloads from this repository;
- checks the download's size and SHA-256 checksum, and that the unpacked server reports the version it was published as;
- unpacks the new version next to the old one, for example `the-far-blue-server-1.2.4/`, then switches `current` to it in one step;
- never touches `world-data/` or the old version's folder.

The running server keeps running the old version. Restart it to use the new one. If anything fails, `current` still points at the version you had, and the updater says so.

A release that changes the network protocol will not install unless you pass `--allow-protocol-change`. Players need an updated game to join after that, so pick a moment that suits them.

To go back, point `current` at the previous folder and restart:

```sh
ln -sfn the-far-blue-server-1.2.3 current
```

Back up `world-data/` before a protocol change. Delete old version folders whenever you no longer need them.

## Network

The server listens on the port you choose. Open that port in your firewall or router for players outside your network. The updater contacts `raw.githubusercontent.com` and `github.com`.
