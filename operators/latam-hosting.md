# LATAM hosting

Where to rent a metanode in Latin America, and where to put Bulletin's 8 TB.

**How to choose:**

- Metanode only: Latitude.sh if traffic stays under 20 TB/month, otherwise an unmetered plan (HostColor, DataPacket).
- With Bulletin, cheapest: a separate Bulletin server in Miami. A second server inside LATAM costs more than one bigger
  server.
- With Bulletin, one machine: DataPacket in Querétaro with 2 × 7.68 TB.

Prices as of 1 Dec 2026, USD/month, tax excluded.

## Metanode only

| Provider, location | RAM | Price | Egress |
|---|---|---|---|
| [Latitude.sh](https://www.latitude.sh/pricing/f4-metal-medium) f4.metal.medium, Mexico City / Buenos Aires | 128 GB | $796 ($557 yearly) | metered, 20 TB included |
| [HostColor](https://www.hostcolor.com/dedicatedhosting/sao-paulo-brazil-dedicated-servers.html), São Paulo | 192 GB | $799 (12-month term) | unmetered 1 Gbps |
| [DataPacket](https://www.datapacket.com/server-configuration?region=latin-america&location=queretaro), Querétaro | 64 GB | $1,188 | unmetered 1 Gbps |
| DataPacket, Querétaro | 128 GB | $1,468 | unmetered 1 Gbps |

## Metanode with Bulletin

| Layout | Setup | RAM | Price | Egress |
|---|---|---|---|---|
| Separate | HostColor São Paulo + [DataPacket Miami](https://www.datapacket.com/server-configuration?region=north-america&location=miami) | 192 GB | **$1,387** | unmetered |
| Separate | Latitude.sh Mexico City + DataPacket Miami | 128 GB | $1,384 ($1,145 yearly) | metanode metered |
| One server | DataPacket Querétaro, 2 × 7.68 TB | 64 GB | $1,734 | unmetered |
| One server | DataPacket Querétaro, 2 × 7.68 TB | 128 GB | $2,014 | unmetered |

The Bulletin server in Miami: EPYC 4245P 6 cores, 32 GB, 2 × 3.84 TB NVMe, 1 Gbps unmetered, $588.

Latency from LATAM to Miami: ~50-110 ms.

## Traffic

1 MiB/s sustained is about 2.6 TB/month.

- **Metanode:** the largest consumer. A 500-user stress test pushed 108-322 MiB/s out of the
  metanode, far above Latitude.sh's 20 TB/month. Prefer unmetered bandwidth unless traffic is known to be low.
- **Bulletin:** writes are capped by the chain (~1.5 MB/s), so replication stays under ~12 TB/month. Reads grow with
  users (~10-20 MiB/s per 500 users at stress rates). A new node syncing from you takes ~3.5 TB.

## Limits in LATAM

- Network storage for the 8 TB: ~$1,300/month (AWS São Paulo, the only option) vs ~$550 for local disks.
- A Bulletin-only server costs ~2x more than in Miami.
- Same server costs 27-51% more than in the US; bandwidth ~2x.
- São Paulo: ~60-day wait for a 16-core server.
