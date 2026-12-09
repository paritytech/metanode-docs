# Hardware requirements

**Hardware spec.** Scope is the Metanode v0.1 services in [setup.md](setup.md): relay-chain validator, Asset Hub
collator and People Chain collator, each also serving smoldot clients over WebRTC, plus the opt-in Bulletin
collator. None of them needs to serve public RPC.

**Current validator reference hardware is not sufficient.** Running relay chain and Asset Hub collators on minimum
validator requirements leaves inadequate resources for validation - light clients alone take three cores and up to 2.8
Gbit/s of network under stress.

| | Validator (Polkadot) | Asset Hub collator | People Chain collator | Bulletin collator (opt-in) | Single machine metanode requirements |
|---|---|---|---|---|---|
| **CPU** | x86-64, 8 physical cores @ 3.4 GHz<br>Intel Ice Lake or newer (Xeon or Core), AMD Zen3 or newer (EPYC or Ryzen)<br>SMT (Hyper-Threading) disabled<br>[Single-threaded performance](https://www.cpubenchmark.net/singleThread.html) over core count | 4+ cores (8+ for optimal performance) | 4+ cores (8+ for optimal performance) | 4+ cores | 16 physical cores @ 3.4 GHz minimum (24 for optimal performance) |
| **Memory** | 32 GB DDR4 ECC | 32 GB minimum (64 GB recommended) | 32 GB minimum (64 GB recommended) | 32 GB | 64 GB DDR4 ECC minimum (128 GB for optimal performance) |
| **Storage** | 2 TB+ NVMe SSD, latency over throughput<br>Grows with the chain | 200+ GB NVMe SSD, pruned<br>Fast disk I/O is critical for block production<br>No relay chain state (`--relay-chain-rpc-urls`) | 200+ GB NVMe SSD, pruned<br>Fast disk I/O is critical for block production<br>No relay chain state (`--relay-chain-rpc-urls`) | 8 TB, **not NVMe-only**: any SSD or attached network volume with **≥250 MB/s reads** (SATA SSD, NVMe or network block volume)<br>Separate from the 2.4 TB NVMe | 2.4 TB NVMe SSD, low latency, grows with the chains<br>Collators keep no relay chain state (`--relay-chain-rpc-urls`)<br>**With Bulletin: plus 8 TB of any storage with ≥250 MB/s reads.** Only the 2.4 TB needs low-latency NVMe |
| **Network** | 500 Mbit/s symmetric, public IP | Public IP<br>500+ Mbit/s, stable connection | Public IP<br>500+ Mbit/s, stable connection | 500 Mbit/s to 1 Gbit/s<br>Limits serving before the disk | 1 Gbit/s symmetric, public IP |

**Bulletin** is opt-in. **Only the 2.4 TB needs low-latency NVMe; Bulletin's 8 TB does not.** Any SSD or attached
network volume with ≥250 MB/s reads works ([Bulletin storage](bulletin-storage.md)). On a single machine, Bulletin adds
no cores or network to the metanode requirements. Serving at full load does not slow block production; the network
limits serving first.

## Deployment combinations

The services do not have to run on one machine. Each service has its own base path and ports ([setup.md](setup.md)), so
they can be split across machines and even regions. Pick what is cheap where you are:

| Combination | When it fits | Watch out for |
|---|---|---|
| **One machine, everything** | Simplest. Common in the EU and US, where big disks are cheap | In LATAM the 8 TB for Bulletin makes this the most expensive option |
| **One machine + network volume for Bulletin** | The provider sells block storage that attaches to your server | Needs ≥250 MB/s reads ([bulletin-storage.md](bulletin-storage.md)). Usually costs more than a local disk (AWS São Paulo: ~$1,300/month for 8 TB vs ~$550 local) and isn't offered everywhere |
| **Metanode + separate Bulletin server** | Big disks are cheap in a nearby region, or you want Bulletin isolated | Bulletin can be in another region: users fetching files see the extra latency (LATAM to Miami ~50-110 ms), block production does not |
| **One machine per service** | You already run a validator and want to keep it as is | Each machine needs the per-service spec in the table above. More machines to run |

## Example setups

Rented servers for the combinations above. Prices as of 7 Dec 2026 (EU, APAC), 4 Dec 2026 (US) and 1 Dec 2026 (LATAM),
USD/month, VAT excluded. Check stock, price and setup fees when ordering.

### EU

| Setup | Server | RAM | Price |
|---|---|---|---|
| Metanode only | OVH Rise-4, EPYC 16 cores, 2 × 3.84 TB NVMe, unmetered 1 Gbit/s | 128 GB | ~$294 |
| With Bulletin, one server | OVH Rise-4, 4 × 3.84 TB NVMe | 128 GB | ~$380 |
| With Bulletin, separate server | OVH Rise-4 + OVH Rise-1 (6 cores, 32 GB, 2 × 3.84 TB NVMe) | 128 GB + 32 GB | ~$442 |
| Metanode only | Scaleway EM-B430E, EPYC 16 cores, 2 × 3.84 TB NVMe | 128 GB | ~$248 |
| With Bulletin, one server | Scaleway EM-L520E, 16 cores, 4 × 3.84 TB NVMe | 128 GB | ~$486 |

Across ~12 EU providers that allow nodes, medians: metanode ~$300/month (from ~$250), with Bulletin ~$490 (from ~$380),
Bulletin's disk alone ~$180 (from ~$90). Hetzner is left out: it says nodes break its terms.

### US

| Setup | Server | RAM | Price |
|---|---|---|---|
| Metanode only | HostColor Dallas, Ryzen 5950X, 2 × 1.92 TB NVMe, 50 TB transfer, 12-month term | 128 GB | $349 |
| With Bulletin, one server | OVH ADVANCE-4 Vint Hill, EPYC 4584PX, 4 × 3.84 TB NVMe, unmetered 3 Gbit/s | 64 GB | $795 |
| With Bulletin, separate server | HostColor Dallas + OVH RISE-3 Hillsboro, 4 × 3.84 TB NVMe, unmetered | 128 GB + 32 GB | ~$651 |

### LATAM

| Setup | Server | RAM | Price |
|---|---|---|---|
| Metanode only | DataPacket Querétaro, unmetered 1 Gbit/s | 64 GB | $1,188 |
| Metanode only | DataPacket Querétaro, unmetered 1 Gbit/s | 128 GB | $1,468 |
| Metanode only | Latitude.sh f4.metal.medium, Mexico City / Buenos Aires, 20 TB egress | 128 GB | $796 |
| Metanode only | HostColor São Paulo, unmetered 1 Gbit/s, 12-month term | 192 GB | $799 |
| With Bulletin, one server | DataPacket Querétaro, 2 × 7.68 TB, unmetered | 64 GB | $1,734 |
| With Bulletin, one server | DataPacket Querétaro, 2 × 7.68 TB, unmetered | 128 GB | $2,014 |
| With Bulletin in Miami | Latitude.sh Mexico City + DataPacket Miami (6 cores, 32 GB, 2 × 3.84 TB NVMe, $588), ~52 ms round trip | 128 GB + 32 GB | $1,384 |
| With Bulletin in Miami | HostColor São Paulo + DataPacket Miami, ~108 ms round trip | 192 GB + 32 GB | $1,387 |

Round-trip latency measured with [WonderNetwork](https://wondernetwork.com/pings) on 1 Dec 2026.
Details: [latam-hosting.md](latam-hosting.md).

### APAC

Prices as of 7 Dec 2026. OVH APAC plans include 25 TB/month at 1 Gbit/s; unlimited is about +$450/month. Nothing
orderable was found in Tokyo.

| Setup | Server | RAM | Price |
|---|---|---|---|
| Metanode only | OVH Rise-4 Mumbai, EPYC 16 cores, 2 × 1.92 TB NVMe | 64 GB | $221 |
| Metanode only | OVH Advance-4 Singapore / Sydney, EPYC 16 cores, 2 × 960 GB + 2 × 1.92 TB NVMe | 64 GB | $481 |
| With Bulletin, one server | OVH Rise-4 Mumbai, 4 × 3.84 TB NVMe | 64 GB | $354 |
| With Bulletin, one server | OVH Advance-4 Singapore / Sydney, 4 × 3.84 TB NVMe | 64 GB | $757 |
| With Bulletin, separate server | OVH Mumbai: Rise-4 + Rise-2 (8 cores, 32 GB, 2 × 3.84 TB NVMe) | 64 GB + 32 GB | $435 |

**Operating system** (all machines): Linux, kernel 5.16 or later.

**How the single-machine spec is derived:** the services do not all reach peak load at the same time, so not every
single-machine figure needs the full sum of the per-service requirements: CPU and storage keep it (16 cores, 2.4 TB),
while network is lower (1 Gbit/s instead of 1.5 Gbit/s). RAM stays 64 GB minimum with Bulletin: in
a load test the host used about 15 GiB, and most of Bulletin's 32 GB is file cache the kernel can reclaim. Stress
testing validated this approach: under load, a machine running all services fits within these figures with some room to spare.

Storage is the part that does not grow much: **collators keep a slim relay chain structure with some subsystems rather
than a full relay chain database**, which removes about 95% of the database storage requirement. So the increase is
cores, RAM and network.

Later phases add services that raise the requirement - Bulletin's own storage growth, Cache, Mixnet, Inference, whatever
comes next. Hardware will be re-spec'd as services are added.
