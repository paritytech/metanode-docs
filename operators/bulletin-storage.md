# Bulletin storage

**Bulletin's 8 TB does not need NVMe.** Any SSD or attached network volume with **≥250 MB/s reads** keeps blocks on
time. At the 1 Gbit/s metanode link the link limits serving before the disk. Only the 2.4 TB for the relay chain, Asset
Hub and People needs low-latency NVMe ([hardware.md](hardware.md)).

All five Bulletin loads at once for 120 s, measured on Scaleway (one 16-core host, slower disks matched to real Scaleway
SATA and block volumes, data kept out of RAM):

| | NVMe | Network ~670 MB/s | SATA | Network ~250 MB/s |
|---|---|---|---|---|
| Storage proof per block (2 s budget) | 69 ms | 99 ms | 197 ms | 404 ms |
| Bitswap downloads | 200 MB/s | 130 MB/s (-35%) | 66 MB/s (-67%) | 25 MB/s (-88%) |
| `chain_getBlock` | 77/s | 55/s (-28%) | 36/s (-54%) | 18.5/s (-76%) |
| HOP items stored + claimed (0 errors) | 5,073 | 5,235 | 5,412 | 4,995 |
| Peer sync (one new node) | 3.8 blk/s | 3.95 blk/s | 3.8 blk/s | 1.6 blk/s (-58%) |
| Disk busy | 34% | 92% | 94% | 98% |

Load clients ran on the same host, so the link was not a limit. Behind a 1 Gbit/s link, NVMe and the ~250 MB/s volume
gave the same results.
