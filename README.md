# Metanode operator guides

Guides for Polkadot validators who run a metanode. A metanode is your validator plus the services Polkadot apps need
from it, run on one machine or spread over several.

In Metanode v0.1 you:

- collate on Asset Hub and People Chain, and on Bulletin Chain if you opt in
- serve smoldot light clients over WebRTC for the relay chain and those chains
- run the statement store DHT on your People Chain collator

You don't need to serve public RPC. Apps reach the network through light clients.

v0.1 ships in Fellowship runtimes 2.8.0, planned to be enacted on Polkadot on **4 Jan 2027**. Use Polkadot SDK
`stable2612` or later for every binary. You can set up and sync your nodes now, but register collator keys only after
the upgrade is enacted. The [setup guide](operators/setup.md#timing-for-v01) explains why.

## Guides

| Guide | What's in it |
|---|---|
| [Setup](operators/setup.md) | Running the validator and the Asset Hub, People and Bulletin collators: flags, ports, keys, timing |
| [Hardware](operators/hardware.md) | Requirements per service and for a single machine, deployment options, example servers and prices |
| [Bandwidth](operators/bandwidth.md) | Keeping 500 Mbit/s for the validator when collators share its uplink |
| [Bulletin storage](operators/bulletin-storage.md) | Why Bulletin's 8 TB doesn't need NVMe, with benchmark numbers |
| [LATAM hosting](operators/latam-hosting.md) | Where to rent a metanode in Latin America, and where to put Bulletin's disk |

## News and discussion

Announcements, rewards and everything else that isn't an operator guide go on the
[Polkadot forum](https://forum.polkadot.network/). The rewards proposal is
[here](https://forum.polkadot.network/t/proposal-to-recalibrate-validator-rewards-for-a-smaller-set-and-the-move-to-metanodes/19231).

Found something wrong or unclear in a guide? Open an issue or a pull request.
