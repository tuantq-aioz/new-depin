## AIOZ DePIN Worker

Official DePIN worker node implementation of the AIOZ Network.

## What is the AIOZ DePIN Worker?

The AIOZ DePIN Worker connects your machine to the AIOZ DePIN storage network. It stores encrypted
pieces of user data, serves them back on demand, and earns rewards for the capacity and bandwidth
it contributes.

A machine can contribute in two ways, each run by its own program:

- **Storage**: `worker-storage` holds encrypted pieces and serves them back, earning for disk space
  and bandwidth.
- **Transcode**: `worker-transcode` sells the machine's compute for video transcoding.
  It holds no pieces.

You can run either one, or both side by side on the same machine.
Four programs are published here:

| Binary | What it does |
| --- | --- |
| `worker-storage` | a storage node; `worker-storage start` runs it |
| `worker-transcode` | a transcode node; `worker-transcode start` runs it |
| `worker-updater` | optional supervisor that keeps one worker up to date |
| `keytool` | mints and manages a node identity and its wallet key |

Each node, storage or transcode, has an identity of its own.
A machine running both needs two identities.

> Upgrading from a release that shipped a single `worker` binary?
> See [Upgrading from the combined worker](#upgrading-from-the-combined-worker).

## Requirements

- Windows 10 version 22H2 64-bit or above
- Ubuntu 14.04 64-bit or above (amd64 or arm64)
- macOS Catalina version 10.15 or above (Apple Silicon or Intel)
- Disk space you are willing to allocate

No public IP address or port forwarding is required. A node behind NAT reaches the network
through AIOZ relays, and will opportunistically try a UPnP/NAT-PMP port mapping to become
directly dialable where the router allows it.

## Downloads

Each release publishes one archive per platform holding all four programs:

```
aioz-depin-worker_<os>_<arch>.zip
```

| Platform | Suffix |
| --- | --- |
| Linux x86_64 | `linux_amd64` |
| Linux ARM64 | `linux_arm64` |
| macOS Apple Silicon | `darwin_arm64` |
| macOS Intel | `darwin_amd64` |
| Windows x86_64 | `windows_amd64` |

The programs are also published individually as `<program>_<os>_<arch>.zip` if you only need
one of them. Both are covered by the `sha256sums` manifest and its signature `sha256sums.sig`.

## Getting started

### Linux and macOS

Substitute your platform suffix for `linux_amd64`.

```shell
BASE=https://github.com/AIOZNetwork/aioz-depin-worker/releases/download/v0.1.0
curl -LO $BASE/aioz-depin-worker_linux_amd64.zip
curl -LO $BASE/sha256sums
```

Verify what you downloaded before running it.

```shell
sha256sum -c sha256sums --ignore-missing
```

Extract it. The archive is flat, so this drops `worker-storage`, `worker-transcode`,
`worker-updater` and `keytool` into the current directory.

```shell
unzip -o aioz-depin-worker_linux_amd64.zip
chmod +x worker-storage worker-transcode worker-updater keytool
```

Verify the installation.

```shell
./worker-storage version
./worker-transcode version
```

The output should be the version of the AIOZ DePIN Worker.

### Windows

The scripts below are written for Windows PowerShell.

```shell
$base = "https://github.com/AIOZNetwork/aioz-depin-worker/releases/download/v0.1.0"
curl.exe -LO "$base/aioz-depin-worker_windows_amd64.zip"
curl.exe -LO "$base/sha256sums"
Expand-Archive -Path aioz-depin-worker_windows_amd64.zip -DestinationPath .
```

Verify the installation.

```shell
.\worker-storage.exe version
.\worker-transcode.exe version
```

### Verifying the signature

`sha256sums` is signed with [cosign](https://github.com/sigstore/cosign). If you have the AIOZ
release public key, you can check that the manifest itself was not tampered with.

```shell
curl -LO $BASE/sha256sums.sig
cosign verify-blob --key aioz-release.pub --signature sha256sums.sig sha256sums
```

## Setting up a storage node

The steps below set up a storage node with `worker-storage`.
To offer compute instead, or as well, follow them and then
[Setting up a transcode node](#setting-up-a-transcode-node).

### 1. Create the node identity

The identity is both the node's TLS credential on the network and the wallet that receives its
rewards. Creating one mines a node ID to a target difficulty, which takes a few minutes.

```shell
./keytool create worker --identity-dir ./identity --difficulty 36
```

This writes `ca.cert`, `ca.key`, `ca.nonce`, `identity.cert`, `identity.key` and `priv_key.json`
into `./identity/worker`.

Standard output carries one JSON object with the node ID, the difficulty, the CA nonce, the
mnemonic phrase and the wallet address.
Human-readable notes go to standard error, so the JSON can be piped straight into a tool such as
`jq`.

```json
{
  "dir": "./identity/worker",
  "node_id": "ab25549b-7df0-8d61-022c-adb805b8f001",
  "node_id_hex": "ab25549b7df08d61022cadb805b8f001",
  "difficulty": 36,
  "nonce": 1,
  "mnemonic": "<12 words>",
  "address": "aioz16lcdz7ynkfluflesr0793esmpmah9z25ngupf8",
  "address_hex": "0xD7f0D17893B27fC4fF301BFC58E61b0eFB728954"
}
```

`address_hex` is a standard EVM address.
Importing the private key into an EVM wallet such as MetaMask opens this same account.
If you import the mnemonic instead, the key sits at derivation path `m/44'/60'/0'/0/1`, which
MetaMask lists as the second account, not the first.

Add `--secrets-out <file>` to also copy the mnemonic into a file created with `0600` permissions.
Pass `--log.level debug` to see the internal steps.

#### Keeping the private key off disk

Add `--no-priv-key-file` to skip writing `priv_key.json`:

```shell
./keytool create worker --identity-dir ./identity --difficulty 36 --no-priv-key-file
```

The certificates and CA files are still written, so the node runs, earns, and can `balance` and
`withdraw` as usual.
The wallet key then exists only in the mnemonic printed on standard output, and standard error says
`Private key NOT written to disk (--no-priv-key-file)`.
Lose the mnemonic and the wallet is gone with it, so write it down before you close the terminal.

`worker-updater` signs its requests with `priv_key.json` and fails to start without it.
If you run the updater, either leave this flag off or put the key back later with
[`keytool recover`](#recover-only-the-wallet-key).

With `--overwrite`, a `priv_key.json` left over from the previous identity is removed, so it cannot
disagree with the new one.
`keytool new` and `keytool recover` accept the flag too.

To print the node ID of an existing identity:

```shell
./keytool id worker --identity-dir ./identity
```

Pass `--identity-dir` explicitly, as above, and use the same path everywhere. `keytool` and
the worker programs do not default to the same location, so relying on the defaults leaves the node unable to
find the identity you just made.

**IMPORTANT NOTE**

- Treat your `priv_key.json`, `identity.key` and mnemonic phrase as **wallet secrets**. Anyone who
  has them can **control your node rewards**.
- Write down the **mnemonic phrase**, and ideally the **nonce** and **difficulty** too.
  The identity is derived deterministically, so the mnemonic alone rebuilds the exact same node ID
  with `keytool create worker --mnemonic-file <file> --difficulty <d>`.
  Adding `--nonce <n>` skips the search and rebuilds it instantly.
  Backing up the whole `./identity/worker` directory works as well.
- Use a **dedicated key for each node**; **do not reuse** the key from your main wallet, exchange
  account, or other nodes. That includes a storage node and a transcode node on the same machine:
  each needs its own identity. Running two nodes from one key **will get them disqualified**. The node
  ID is derived from the key, so both machines present the same identity to the network, only one
  of them holds any given piece, and the audits that land on the other one fail. Enough audit
  failures disqualify the node, and **disqualification is permanent** - the node is out for good,
  along with the rewards it had not yet withdrawn.
- Store backups in an **offline, encrypted location** such as encrypted USB drives, air-gapped
  devices, or hardware security modules (HSM).
- **Never paste** your mnemonic or private key into websites, chats, or support tickets.

### 2. Write the config

```shell
./worker-storage setup --identity-dir ./identity/worker
```

This creates the configuration directory and writes `config.yaml` into it:

| OS | Configuration directory |
| --- | --- |
| Linux | `$XDG_DATA_HOME/aioznode`, or `~/.local/share/aioznode` |
| macOS | `~/Library/Application Support/Aioznode` |
| Windows | `%AppData%\Aioznode` |

These are the same directories the combined `worker` used, so an upgraded storage node finds its
existing configuration and data where they already are.

Both the configuration and the identity directory can be moved with the global `--config-dir` and
`--identity-dir` flags, which every command accepts.

Edit `config.yaml` to set at least:

- `worker.trust.sources` - where the node learns which coordinators to trust (see below)
- `worker.storage.path` - where pieces are stored
- `worker.storage.allocated-disk-space` - how much you are contributing, for example `500GB`

Leave the networking settings alone unless you know you need them.
`worker.server.have-public-address` defaults to `false`, which is the behind-NAT path: the node
reserves a circuit on a relay and is reachable through it.
Set it to `true`, and set `worker.contact.external-address`, only if the machine really does have
a public address other nodes can dial directly.

Every setting can also be given as an environment variable with the `AIOZ_WORKER_` prefix, which
takes precedence over `config.yaml`.
Drop the leading `worker.` and replace `.` and `-` with `_`.
For example `worker.storage.allocated-disk-space` becomes
`AIOZ_WORKER_STORAGE_ALLOCATED_DISK_SPACE=500GB`.

#### Trust sources

The node only accepts work from coordinators it trusts.
`worker.trust.sources` is a comma-separated list, and each entry is one of:

| Entry | Example |
| --- | --- |
| a trust file on disk | `/home/aioz/trust.txt` |
| a trust file served over HTTP(S) | `https://example.com/aioz-trust.txt` |
| a single coordinator URL | `<coordNodeID>@tcp:<host>:<port>` |

A trust file is the recommended form.
It holds one coordinator URL per line; blank lines and lines starting with `#` are ignored.

```text
# AIOZ DePIN trusted coordinators
# Format: <coordNodeID>@tcp:<host>:<port>
ab25549b-7df0-8d61-022c-adb805b8f001@tcp:coord1.example.com:7777
5c0e3f6a-91d2-4b7e-8a44-2f6d1e9b0c37@tcp:203.0.113.10:7777
```

- `<coordNodeID>` is the coordinator's node ID in UUID form, as `keytool id` prints it in
  `node_id`.
- The `tcp:` prefix is required.
  A URL written as `<coordNodeID>@<host>:<port>` is accepted without an error but leaves the node
  with no address to dial.

Point the node at the file, either in `config.yaml`:

```yaml
worker.trust.sources: /home/aioz/trust.txt
```

or at setup time, which writes the same line:

```shell
./worker-storage setup --identity-dir ./identity/worker --worker.trust.sources /home/aioz/trust.txt
```

or through the environment: `AIOZ_WORKER_TRUST_SOURCES=/home/aioz/trust.txt`.

The node re-reads its sources roughly every 6 hours, so a coordinator added to the file is picked
up without a restart; restart the node to apply a change immediately.
Run `./worker-storage start --log.level debug` once to confirm the file was read: the log shows
`Fetched URLs from source` with the file path and `count`, followed by `Coord is trusted` for each
entry.

### 3. Run the node

```shell
./worker-storage start --identity-dir ./identity/worker
```

Leave it running. On Windows, run it as a Windows Service so it starts at boot.

## Setting up a transcode node

`worker-transcode` sells the machine's compute for video transcoding.
It holds no pieces, so it is never picked for storing data, and it needs no disk allocation of its
own beyond room for the files of the tasks it is working on.

### 1. Create its own identity

A transcode node must not reuse a storage node's identity.
Mint a separate one in a separate directory:

```shell
./keytool create worker --identity-dir ./identity-transcode --difficulty 36
```

This writes the identity into `./identity-transcode/worker`.
The backup and secrecy rules in [Create the node identity](#1-create-the-node-identity) apply to it
just the same: it is a second wallet, with a mnemonic of its own.

> **Never run `worker-storage` and `worker-transcode` with the same identity.**
> The coordinator keeps one record per identity, so the two overwrite each other's role and
> address on every check-in, and the node keeps dropping out of both piece placement and
> transcode work.
> Both programs log `coordinator warning: this identity last checked in as ...` while this is
> happening.

### 2. Write the config

```shell
./worker-transcode setup --identity-dir ./identity-transcode/worker \
  --worker.trust.sources /home/aioz/trust.txt
```

It keeps a configuration directory of its own, separate from the storage node's:

| OS | Configuration directory |
| --- | --- |
| Linux | `$XDG_DATA_HOME/aioznode-transcode`, or `~/.local/share/aioznode-transcode` |
| macOS | `~/Library/Application Support/Aioznode-Transcode` |
| Windows | `%AppData%\Aioznode-Transcode` |

Trust sources, networking and environment variables work exactly as for a storage node (see
[Trust sources](#trust-sources)).
The transcode settings you may want to change in `config.yaml` are:

| Setting | Default | Meaning |
| --- | --- | --- |
| `worker.transcode.path` | `data` inside the configuration directory | databases, task files and the downloaded ffmpeg |
| `worker.transcode.allocated-disk-space` | `0`, the free space of the disk | most disk space the node may use under its path |
| `worker.transcode.max-concurrent-tasks` | `0`, one per four CPUs | most transcode tasks run at once |
| `worker.transcode.ffmpeg-path` | empty, use the pinned build | an ffmpeg binary to use instead of the one the node downloads |
| `worker.transcode.ffmpeg-mirror` | empty, the release page | where to download the pinned ffmpeg from; its sha256 is still checked |

On first start the node downloads the ffmpeg build it is pinned to, then runs a short probe to
measure what it can encode and advertises that to the coordinator.
If the release page is unreachable from the machine, set `worker.transcode.ffmpeg-mirror` or point
`worker.transcode.ffmpeg-path` at an ffmpeg you installed yourself.

#### Running storage and transcode on one machine

Both programs default to the same ports (`worker.server.address` `:7777`,
`worker.server.private-address` `127.0.0.1:7778`), so the second one to start fails with
`listen tcp :7777: bind: address already in use`.
Give the transcode node its own ports:

```shell
./worker-transcode setup --identity-dir ./identity-transcode/worker \
  --worker.trust.sources /home/aioz/trust.txt \
  --worker.server.address :7787 \
  --worker.server.private-address 127.0.0.1:7788
```

If the machine has a public address and you set `worker.server.have-public-address`, also set the
transcode node's `worker.contact.external-address` to that port (for example `<public-ip>:7787`)
and open it in your firewall.

### 3. Run the node

```shell
./worker-transcode start --identity-dir ./identity-transcode/worker
```

As with a storage node, leave it running under a service manager so it starts at boot.

## Usage

Storage and transcode nodes each have their own wallet, so run these commands with the program,
and the identity, of the node you are asking about.
The examples use `worker-storage`; replace it with `worker-transcode` for a transcode node.

### View what the node has earned

```shell
./worker-storage balance
```

Add `--json` for the raw response, and `--coord <nodeID>` if your node trusts more than one
coordinator.

### Withdraw rewards

```shell
./worker-storage withdraw 0x9A20600a143745404f1AA1C69Bd280f4bD5B4408 --amount 12.5
```

`--amount` is in **AIOZ**, the same unit `balance` reports, so you can withdraw a figure you
actually saw. Omit it to withdraw everything available. The coordinator records the request and an
operator sends the funds. Only one request may be pending at a time - `balance` shows a
pending one.

Useful flags: `--dry-run` to see what would be requested without requesting it, `-y` to skip the
confirmation prompt.

### Recover a node identity from a mnemonic phrase

```shell
./keytool create worker --identity-dir ./identity --mnemonic-file mnemonic.txt --difficulty 36
```

Use the difficulty the identity was created with, or add `--nonce <n>` to skip the search.
The result is the same node ID and wallet as the original.

`keytool create` without `--mnemonic-file` generates a new wallet, so it never reads the phrase
from standard input on its own.
To avoid writing the phrase to disk on Linux or macOS, point the flag at standard input:

```shell
./keytool create worker --identity-dir ./identity --mnemonic-file /dev/stdin --difficulty 36
```

Type or paste the phrase, then press Ctrl-D.

### Recover only the wallet key

```shell
./keytool recover worker --identity-dir ./identity --mnemonic-file mnemonic.txt
```

This restores `priv_key.json` into `./identity/worker` and prints the wallet address.
It does **not** restore the node's CA, so it is not a way to bring a node back: use
`keytool create` as shown above for that.
It is the way to add `priv_key.json` to an identity that was created with `--no-priv-key-file`.

The phrase is read from the file named by `--mnemonic-file` or, when the flag is left out, from
standard input.
It is never taken from a command-line argument, so that it cannot leak through your shell history
or the process list.

Run without the flag at a terminal, `keytool` prints `Reading mnemonic from stdin; finish with
Ctrl-D.` and waits: type or paste the phrase, then press Ctrl-D (Ctrl-Z then Enter on Windows).

```shell
./keytool recover worker --identity-dir ./identity
```

It can also be piped in, for example from a password manager:

```shell
pass show aioz/worker-mnemonic | ./keytool recover worker --identity-dir ./identity
```

Leading and trailing whitespace is trimmed; empty input fails with
`no mnemonic provided: pass --mnemonic-file or pipe it on stdin`.

The password that encrypts the printed key armor is prompted for on the terminal, not read from
standard input, so a phrase arriving on standard input does not get in its way.
Leave it empty to skip encryption, or pass `--password-file` to run non-interactively.
With no terminal at all, as in CI or a container started without `-t`, the password falls back to
standard input.
The phrase has already used all of it by then, so the password comes back empty and the key is
printed **unencrypted**.
Pass `--password-file` whenever the phrase is piped in without a terminal.

## Local console

Each worker can serve a small HTTP API on the machine it runs on, used by the DePIN Worker GUI.
It reports the node's identity, role, live throughput and what it is working on, reads earnings and
requests withdrawals.
On a storage node it also shows disk usage and edits the storage allocation; on a transcode node it
shows task slots, the measured ffmpeg capability and the task list, and edits the transcode limits.
It is off by default.

| Setting | Default | Meaning |
| --- | --- | --- |
| `worker.console.enabled` | `false` | serve the console |
| `worker.console.address` | `127.0.0.1:7780` for `worker-storage`, `127.0.0.1:7781` for `worker-transcode` | where it listens |
| `worker.console.public-url` | empty | the URL you reach it at, when that is not its listen address |

```shell
./worker-storage start --identity-dir ./identity/worker --worker.console.enabled
curl http://127.0.0.1:7780/api/v0/ping
```

The interactive API reference is at `http://127.0.0.1:7780/api/v0/docs` (`7781` for a transcode
node).
The two default ports differ, so a storage node and a transcode node on one machine can both serve
their console without extra settings.

> **The console has no authentication.**
> Anyone who can reach it can read the node's details and request a withdrawal.
> Keep `worker.console.address` on loopback and never expose it to the network.

### Reaching the console from another machine

To use the console of a remote node, forward it to your own machine rather than opening its port,
for example with SSH:

```shell
ssh -N -L 17780:127.0.0.1:7780 <user>@<node-host>
```

The console is then at `http://localhost:17780/api/v0/docs` on your machine.

Set `worker.console.public-url` to the address you open it at, as `scheme://host[:port]` with no
path:

```yaml
worker.console.public-url: http://localhost:17780
```

or `--worker.console.public-url http://localhost:17780`, or
`AIOZ_WORKER_CONSOLE_PUBLIC_URL=http://localhost:17780`.
It does two things:

- The API reference sends its "Try it out" requests to that URL.
  Left empty, they go to wherever the docs page was loaded from.
- Requests that change something (a new allocation, a withdrawal) are accepted when they arrive
  under that host name.
  Without it the console accepts them only under a loopback name such as `localhost` or
  `127.0.0.1`, so a local reverse proxy that serves it under its own name, for example
  `https://node.example.lan`, gets `request host is not this console` until `public-url` is set to
  `https://node.example.lan`.

`public-url` does not change where the console listens and does not make it safe to expose: it
still has no authentication.
A value with a path, such as `http://localhost:17780/ui`, is refused at startup with
`console: public-url "http://localhost:17780/ui" must be scheme://host[:port] and nothing else`.

## Automatic updates

`worker-updater` runs alongside a node, polls the AIOZ version control service, and replaces that
node's binary in place when a new release is rolled out to it.
One updater manages one worker; `--process-name` says which program sits at `--binary-location`.

```shell
./worker-updater run \
  --process-name worker-storage \
  --binary-location ./worker-storage \
  --identity-dir ./identity/worker \
  --version.server-address https://<versioncontrol-host> \
  --version.check-interval 15m
```

For a transcode node, run a second updater with `--process-name worker-transcode`,
`--binary-location ./worker-transcode` and `--identity-dir ./identity-transcode/worker`.
`--process-name` defaults to `worker-storage`, and an unknown name is refused rather than guessed,
so an updater can never install one program over the other.

The updater signs its requests with the node identity, so it needs the same `--identity-dir` the
node uses.
It also needs `priv_key.json` in that directory.
If the identity was created with `--no-priv-key-file`, restore the file first with
[`keytool recover`](#recover-only-the-wallet-key).

Rollouts are staged, and storage and transcode are rolled out separately, so a new release does not
reach every node at once. Your node updates when its rollout cursor reaches it.

Notes:

- Because the updater replaces the executable file on disk, the worker binary and its directory
  must be **writable** by the account the updater runs as.
- The node is stopped and restarted to apply an update. Run it as a Windows Service, a systemd
  unit, or under a supervisor so it comes back automatically.
- Automatic updating is still **experimental**. If you would rather control upgrades yourself, do
  not run `worker-updater`: download the new zip from this repository and replace the binary.

## Upgrading from the combined worker

Earlier releases shipped one `worker` binary that ran storage and, optionally, transcoding in the
same process.
It is replaced by `worker-storage` and `worker-transcode`.

- **Storage**: replace `worker` with `worker-storage` and run the same commands (`setup`, `start`,
  `balance`, `withdraw`) with the same flags.
  It reads the same configuration directory, identity and data, so the node keeps its node ID,
  its pieces and its earnings.
- **Transcode**: a node that transcoded inside the combined worker stops transcoding once it runs
  `worker-storage`.
  To keep offering transcoding, set up `worker-transcode` as in
  [Setting up a transcode node](#setting-up-a-transcode-node), with a **new** identity.
  Its disk cap is now `worker.transcode.allocated-disk-space`, which replaces
  `max-disk-fraction`.
  Leftover `worker.transcode.*` keys in the storage node's `config.yaml` are ignored; the node logs
  `Invalid configuration file key` for each and starts normally, so you can delete them at leisure.
- **Updater**: add `--process-name worker-storage` and point `--binary-location` at the
  `worker-storage` binary.
  An updater still passing `--process-name worker` keeps updating the storage node.

## License

Apache License 2.0. See [LICENSE](LICENSE).
