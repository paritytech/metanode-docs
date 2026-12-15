# Metanode setup guide

*How to run the Metanode v0.1 services: relay-chain validator, Asset Hub collator and People Chain collator, plus the
opt-in Bulletin collator.*

## What is a metanode operator?

In Metanode v0.1, a metanode operator is a validator operator who also provides the minimum services needed by the
Polkadot Products Platform. On top of their existing validator responsibilities, metanode operators:

1. Build blocks for Asset Hub, People Chain and Bulletin Chain.
2. Serve smoldot clients over WebRTC for the relay chain, Asset Hub, People Chain and Bulletin Chain.
3. Run the statement store DHT on the People Chain collator.

**Metanodes don't need to serve public RPC.** Apps reach the network through light clients over WebRTC. The RPC
endpoints in this guide are for your own use: key rotation, monitoring, and your collators reading relay chain data from
your validator.

## How to run all metanode services

The services can be run on multiple machines or on a single machine if the single machine metanode requirements are met.
Each service has its own base path and ports, so the commands in this guide also work when they all run on the same
machine.

Before you start, check your machines against the [hardware requirements](hardware.md).

### Timing for v0.1

Metanode v0.1 ships in Fellowship runtimes 2.8.0 and is planned to be enacted on Polkadot on **4 Jan 2027**, if the
referendum passes.

- **Now:** set up the nodes in this guide and let the collators sync.
- **After the 4 Jan enactment:** register your collator session keys on each chain you collate on. The upgrade adds an
  authority discovery key to the session keys on Asset Hub, People and Bulletin, so keys generated before it must be
  rotated and set again anyway.
- **Register keys only when the collator is synced and running.** Each era, collators are drawn at random, up to a cap,
  from the active validators with keys on that chain. A drawn validator with no running collator leaves its turns empty for the whole era, so the chain makes fewer blocks and
  the validator earns no points for them. Nothing drops it automatically
  yet.
- **Old keys count too.** If your stash has session keys on Asset Hub, People or Bulletin from an earlier setup and you
  don't run a collator there, remove them with `session.purgeKeys` on that chain.

### 1. Run a validator

#### Prerequisites

- Read
  the [validator requirements](https://docs.polkadot.com/node-infrastructure/run-a-validator/requirements/#prerequisites).
- Meet
  the [minimum bond](https://docs.polkadot.com/node-infrastructure/run-a-validator/requirements/#minimum-bond-requirement)
  and the 10,000
  DOT [minimum self-stake](https://docs.polkadot.com/node-infrastructure/run-a-validator/requirements/#minimum-validator-self-stake).
- Install an NTP client and make sure Landlock is
  enabled ([initial setup](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/set-up-validator/#initial-setup)).

#### Install

Install all three binaries, `polkadot`, `polkadot-prepare-worker` and `polkadot-execute-worker`, using one of
the [install options](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/set-up-validator/#install-the-polkadot-binaries),
then [verify the installation](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/set-up-validator/#verify-installation). Use `stable2612` or later, the release Metanode v0.1 is built on.

#### Before the first start

1. Generate
   the [node key](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/key-management/#set-the-node-key)
   and save it as `/var/lib/polkadot-validator/node.key`. The command below passes it with `--node-key-file`.
2. Open TCP and UDP `30333` in the firewall (UDP is for WebRTC, see [Ports](#ports)). Behind NAT, forward both.

#### Run

```bash
polkadot --validator \
  --sync=warp \
  --name="INSERT_NODE_NAME" \
  --base-path=/var/lib/polkadot-validator \
  --node-key-file=/var/lib/polkadot-validator/node.key \
  --public-addr=/ip4/INSERT_PUBLIC_IP/udp/30333/webrtc-direct \
  --experimental-rpc-endpoint="listen-addr=127.0.0.1:9944,methods=safe" \
  --experimental-rpc-endpoint="listen-addr=127.0.0.1:9945,methods=unsafe,cors=http://localhost:9945"
```

`--sync=warp` is much faster than a full sync of the relay chain, which can take a day or more.

The node runs two RPC servers. `9944` allows only safe methods and is the one your collators read relay chain data
from. `9945` allows unsafe methods for key rotation, listens on localhost only and must never be proxied. The endpoint
settings match the `--rpc-*` flags described
in [RPC configurations](https://docs.polkadot.com/node-infrastructure/run-a-node/relay-chain/full-node/#rpc-configurations).

To run it as a systemd service,
see [Run a Validator Using Systemd](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/start-validating/#run-a-validator-using-systemd).

#### After the first start

- Once the node is
  synced, [bond DOT](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/start-validating/#bond-dot)
  and [activate the validator](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/start-validating/#activate-using-polkadotjs-apps)
  in Polkadot.js Apps with "Bond & Validate".
- Then generate [session keys](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/key-management/#set-session-keys)
  with `author_rotateKeysWithOwner`, sent to the local unsafe endpoint at `http://localhost:9945`, and register them
  with `stakingRcClient.setKeys` on Asset Hub. For a stash that isn't a validator yet, `setKeys` fails
  with `NotValidator`, so bond and validate first. A `StakingOperator` proxy can do this, and also the collator
  `session.setKeys` below.
- If your collators run on other machines, they need to reach `9944`. Put an SSL proxy (nginx or Apache) in front
  of `localhost:9944`, as
  in [Set Up Secure WebSocket](https://docs.polkadot.com/node-infrastructure/run-a-node/relay-chain/secure-wss/), and
  allow only your collators' addresses. Don't open it to the public.
- Check that WebRTC is reachable: look for `WebRTC certhash: uEi...` in the startup logs and run the STUN probe from
  the [WebRTC guide](https://github.com/paritytech/polkadot-sdk/blob/master/docs/sdk/src/guides/webrtc.md) from another
  machine.
- [Upgrade the node](https://docs.polkadot.com/node-infrastructure/run-a-validator/operational-tasks/upgrade-your-node/)
  when new releases come out.

### 2. Run an Asset Hub collator

#### Prerequisites

- Your validator's stash
  account, [funded](https://docs.polkadot.com/node-infrastructure/run-a-collator/#account-requirements) on this chain
  for the on-chain transactions and the `session.setKeys` storage deposit.

#### Install

Install the `polkadot-parachain` binary, or use the `parity/polkadot-parachain` Docker
image ([install steps](https://docs.polkadot.com/node-infrastructure/run-a-collator/#install-dependencies)).
Use `stable2612` or later, the release Metanode v0.1 is built on.

#### Before the first start

1. Generate the [node key](https://docs.polkadot.com/node-infrastructure/run-a-collator/#generate-node-key). The command
   below passes it with `--node-key-file`.
2. Download the Asset Hub chain spec from
   the [chainspecs collection](https://paritytech.github.io/chainspecs/) ([obtain chain specification](https://docs.polkadot.com/node-infrastructure/run-a-collator/#obtain-chain-specification)):

   ```bash
   curl -sL -o chain-spec.json \
     https://paritytech.github.io/chainspecs/polkadot/parachain/asset-hub/chainspec.json
   ```

3. Copy `chain-spec.json` and `node.key` to `/var/lib/polkadot-asset-hub-collator`.
4. Open TCP and UDP `30334` and TCP `30335` in the firewall (UDP is for WebRTC, see [Ports](#ports)). Behind NAT,
   forward them.

#### Run

[Start the collator](https://docs.polkadot.com/node-infrastructure/run-a-collator/#run-the-collator):

```bash
/usr/local/bin/polkadot-parachain \
  --collator \
  --authoring=slot-based \
  --sync=warp \
  --chain=/var/lib/polkadot-asset-hub-collator/chain-spec.json \
  --base-path=/var/lib/polkadot-asset-hub-collator \
  --port=30334 \
  --public-addr=/ip4/INSERT_PUBLIC_IP/udp/30334/webrtc-direct \
  --experimental-rpc-endpoint="listen-addr=127.0.0.1:9946,methods=safe" \
  --experimental-rpc-endpoint="listen-addr=127.0.0.1:9947,methods=unsafe,cors=http://localhost:9947" \
  --prometheus-port=9616 \
  --node-key-file=/var/lib/polkadot-asset-hub-collator/node.key \
  --name="INSERT_NODE_NAME" \
  --blocks-pruning=256 \
  --state-pruning=256 \
  --database=paritydb \
  --relay-chain-rpc-urls=INSERT_VALIDATOR_RPC_URL \
  -- \
  --chain=polkadot \
  --port=30335 \
  --prometheus-port=9617 \
  --disable-webrtc
```

`--relay-chain-rpc-urls` points the collator at your validator's RPC. Use `ws://127.0.0.1:9944` when the collator runs
on the validator's machine, or the validator's private WSS endpoint, for example `wss://INSERT_VALIDATOR_DOMAIN`, when
it runs on another machine. The flag accepts several URLs and fails over to the next one in order. Without it, the
collator starts an embedded relay chain node and syncs its own copy of the relay chain database. That copy takes extra
disk space for no benefit, since the validator already has the data.

`--authoring=slot-based` is required: Asset Hub, People Chain and Bulletin build one relay block behind the tip, and the
default `lookahead` authoring can't author there (each turn fails with `InvalidNumberOfDescendants`).

`--sync=warp` syncs the parachain in minutes instead of hours.

`--disable-webrtc` after `--` turns off WebRTC on the collator's relay chain node only, because your validator already
serves WebRTC for the relay chain. The parachain side keeps WebRTC on, so light clients can reach the collator over UDP.

The collator also runs two RPC servers. `9946` allows only safe methods, for your own monitoring and tools. `9947`
allows unsafe methods for key rotation, listens on localhost only and must never be proxied. The endpoint settings match
the `--rpc-*` flags described
in [RPC configurations](https://docs.polkadot.com/node-infrastructure/run-a-node/relay-chain/full-node/#rpc-configurations).

#### After the first start

- Generate [session keys](https://docs.polkadot.com/node-infrastructure/run-a-collator/#generate-session-keys)
  with `author_rotateKeysWithOwner`, sent to the local unsafe endpoint at `http://localhost:9947`.
- Once the collator is synced, and after the v0.1 enactment (see [Timing for v0.1](#timing-for-v01)),
  [register the collator](https://docs.polkadot.com/node-infrastructure/run-a-collator/#register-collator-for-selection)
  by submitting `session.setKeys` on the parachain with your validator's stash account. This makes your validator
  eligible. Whether it collates in an era depends on the cap and the draw, see
  [Timing for v0.1](#timing-for-v01).
  - A `StakingOperator` proxy can submit `session.setKeys` and `session.purgeKeys` on all three chains, also in a
    `utility` batch ([polkadot-fellows/runtimes#1415](https://github.com/polkadot-fellows/runtimes/pull/1415)).
    A `Staking` proxy can do the same.
  - On People Chain and Bulletin the stash adds the proxy once per chain. Either it adds the `StakingOperator`
    proxy directly, or it adds a `Staking` proxy, which can then add, replace or remove the `StakingOperator` proxy
    without the stash signing again.
  - A stash that is a pure proxy can't sign on People Chain or Bulletin. Its controller sends an XCM from Asset Hub
    that teleports DOT for fees, aliases to the same account on the target chain and calls `proxy.addProxy` there.
    The proxy then works directly.
- Check that WebRTC is reachable: look for `WebRTC certhash: uEi...` in the startup logs and run the STUN probe from
  the [WebRTC guide](https://github.com/paritytech/polkadot-sdk/blob/master/docs/sdk/src/guides/webrtc.md) from another
  machine.
- [Upgrade the node](https://docs.polkadot.com/node-infrastructure/run-a-collator/#updates-and-upgrades) when new
  releases come out.

### 3. Run a People Chain collator

Follow the same steps as for the [Asset Hub collator](#2-run-an-asset-hub-collator), prerequisites included, with these
differences:

| | Asset Hub | People Chain |
|---|---|---|
| Chain spec | `chainspec.json` from the chainspecs collection | `people-polkadot.json` from the polkadot-sdk repository, see below |
| Base path (`--chain`, `--base-path`, `--node-key-file`) | `/var/lib/polkadot-asset-hub-collator` | `/var/lib/polkadot-people-collator` |
| Parachain P2P port (`--port`, `--public-addr`, firewall TCP and UDP) | `30334` | `30336` |
| Relay chain P2P port (`--port` after `--`, firewall TCP) | `30335` | `30337` |
| Safe RPC endpoint (localhost only) | `9946` | `9948` |
| Unsafe RPC endpoint (session keys, localhost only) | `9947` | `9949` |
| Prometheus ports (parachain, relay chain) | `9616`, `9617` | `9618`, `9619` |
| Statement store | not needed | `--enable-statement-store` before `--`, plus `--statement-dht` (see below) |

Download `people-polkadot.json`, the file name listed in
the [system parachain table](https://docs.polkadot.com/node-infrastructure/run-a-node/parachain-rpc/#spin-up-a-node),
from the polkadot-sdk
repository ([obtain chain specification](https://docs.polkadot.com/node-infrastructure/run-a-collator/#obtain-chain-specification)):

```bash
curl -sL -o chain-spec.json \
  https://raw.githubusercontent.com/paritytech/polkadot-sdk/master/cumulus/parachains/chain-specs/people-polkadot.json
```

**Statement store DHT.** Metanodes run the statement store over DHT, which spreads statements across Metanodes. It's
off by default. Turn it on for your People Chain collator
by adding `--enable-statement-store --statement-dht` before `--`. `--statement-dht` is hidden from `--help`. Keep the
default `litep2p` network backend: the DHT needs it.

### 4. Run a Bulletin collator (opt-in)

Bulletin Chain stores data for apps and serves it to them over Bitswap and light clients. It's opt-in: only validators
can join, by registering Bulletin session keys, and they can leave at any time. Every collator stores all data of the
last 14 days, so put its base path on its own disk, see [Bulletin storage](bulletin-storage.md).

Follow the same steps as for the [Asset Hub collator](#2-run-an-asset-hub-collator), prerequisites included, with these
differences:

| | Asset Hub | Bulletin |
|---|---|---|
| Chain spec | `asset-hub/chainspec.json` | `bulletin/chainspec.json` from the chainspecs collection, see below |
| Base path (`--chain`, `--base-path`, `--node-key-file`) | `/var/lib/polkadot-asset-hub-collator` | `/var/lib/polkadot-bulletin-collator`, on the Bulletin disk |
| Parachain P2P port (`--port`, `--public-addr`, firewall TCP and UDP) | `30334` | `30338` |
| Relay chain P2P port (`--port` after `--`, firewall TCP) | `30335` | `30339` |
| Safe RPC endpoint | `9946` | `9950`, localhost only, no WSS proxy |
| Unsafe RPC endpoint (session keys, localhost only) | `9947` | `9951` |
| Prometheus ports (parachain, relay chain) | `9616`, `9617` | `9620`, `9621` |
| Block pruning | `--blocks-pruning=256` | `--blocks-pruning=221760` |
| Database | `--database=paritydb` | `--database=rocksdb` |
| Bitswap | not needed | `--ipfs-server` before `--` |
| Transaction pool | default | `--pool-kbytes=65536` before `--` |

```bash
curl -sL -o chain-spec.json \
  https://paritytech.github.io/chainspecs/polkadot/parachain/bulletin/chainspec.json
```

- Fund the stash on Bulletin by teleporting DOT from Asset Hub, for the existential deposit and the `session.setKeys`
  fee.
- `--blocks-pruning` must cover the 14-day retention period (201,600 blocks), or the node refuses to start. `221760`
  adds a 10% margin.
- Warp sync works with `stable2612`, but the node can author only once it has the last 14 days of
  data ([sdk#12917](https://github.com/paritytech/polkadot-sdk/pull/12917)). Register keys after that, or it misses its
  turns.
- `--ipfs-server` serves the stored data over Bitswap on the P2P port.
- Don't add `--enable-hop`. HOP is RPC-only and stays on the invulnerable collators for now.
- Registering keys makes the validator eligible; whether it collates depends on the cap and the draw, as on the other
  chains.
- As on the other chains, register keys after the v0.1 enactment, see [Timing for v0.1](#timing-for-v01).
- To stop, remove your Bulletin keys (`session.purgeKeys`). The collator stops within two session rotations, and no data
  is lost.

## Ports

Each service has its own ports, so they can all run on the same machine.

| | Validator | Asset Hub collator | People Chain collator | Bulletin collator |
|---|---|---|---|---|
| P2P, TCP | `30333` | `30334` | `30336` | `30338` |
| WebRTC, UDP | `30333` | `30334` | `30336` | `30338` |
| Collator's relay chain P2P, TCP | not needed | `30335` | `30337` | `30339` |
| Safe RPC, localhost | `9944` | `9946` | `9948` | `9950` |
| Unsafe RPC, localhost | `9945` | `9947` | `9949` | `9951` |
| Prometheus, localhost | `9615` (default) | `9616`, relay chain `9617` | `9618`, relay chain `9619` | `9620`, relay chain `9621` |

Open the P2P, WebRTC and relay chain P2P ports in the firewall, and forward them behind NAT:

- **P2P** connects the node to the other nodes of its chain.
- **WebRTC** is how smoldot light clients connect. It reuses the P2P port number on UDP, and validators and collators
  only listen on it. Behind NAT, also put your public IP in `--public-addr`.
- **Collator's relay chain P2P** is for the relay chain node inside each collator, set up after `--`. That node reads
  relay chain data from your validator's RPC (`--relay-chain-rpc-urls`) and keeps no relay chain state, but it still
  joins the relay chain network to send the collator's blocks to the validators. It runs with `--disable-webrtc`, since
  the validator already serves WebRTC for the relay chain, so it only needs TCP.

The other ports listen on localhost only and need no firewall rule. Never expose the unsafe RPC ports. If your collators
run on a different machine from the validator, they need to reach the validator's safe RPC, through a proxy that only
allows your collators.

## Bandwidth

**It is important that the validator always gets its recommended 500 Mbit/s**, even when the collators and the light
clients they serve are busy. They share the uplink, and light-client load can fill it. [bandwidth.md](bandwidth.md)
explains how to guarantee it.

## CPU and memory

**On a single machine, give the validator priority over the collators** when CPU or memory runs short. With systemd, add
these settings to the validator's unit as a drop-in, with `sudo systemctl edit polkadot-validator`, and restart the
validator:

```ini
[Service]
CPUWeight=1000
MemoryLow=32G
OOMScoreAdjust=-900
ManagedOOMPreference=avoid
```

The memory protection only works if the validator's parent slice is protected too:

```bash
sudo systemctl set-property system.slice MemoryLow=32G
```

- `CPUWeight=1000`: when the CPUs are busy, the validator gets ten times a collator's share (the default is 100). It has
  no effect while CPUs are idle.
- `MemoryLow=32G`: under memory pressure the kernel reclaims from the collators before the first 32 GiB the validator
  uses, its [minimum](hardware.md). It reserves nothing.
- `OOMScoreAdjust=-900`: if memory runs out, the kernel stops a collator rather than the validator. It is set when the
  validator starts, hence the restart.
- `ManagedOOMPreference=avoid`: the same protection against systemd-oomd, which on some distributions kills by memory
  pressure before the kernel does and ignores the score above.

