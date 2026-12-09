# Validator bandwidth

**The validator must always get at least 500 Mbit/s of the uplink, in both directions, whatever the collators do.**
On a single machine metanode the collators share that bandwidth, and serving light clients can fill it.

## Ways to reserve it

- **The validator on its own uplink**, the strongest option: its own machine, or its own NIC with its own guaranteed
  bandwidth. Nothing on the collator side can take its share. Two NICs behind one provider cap are still one uplink.
- **An uplink the collators can't fill:** above 10 Gbit/s, no setup is needed. Under [stress](hardware.md), light
  clients reached 2.8 Gbit/s on the reference machine, nowhere near filling such a link.
- **All services on one machine:** Linux traffic control, as [below](#how-traffic-control-reserves-it). An HTB class
  guarantees the validator 500 Mbit/s, and whatever the validator leaves idle goes to the collators.

## How traffic control reserves it

**HTB**, the hierarchical token bucket ([`tc-htb(8)`](https://man7.org/linux/man-pages/man8/tc-htb.8.html)), is the
Linux queueing discipline that makes the reservation. It divides an interface's outbound bandwidth into classes. Each
class is guaranteed its `rate`, can borrow what other classes leave unused up to its `ceil`, and classes with a
lower `prio` get spare bandwidth first. So the validator gets its 500 Mbit/s whenever it needs them, can use the whole
link while everything else is quiet, and everything else can use the validator's share while it is idle.

The tree, on the uplink interface:

```
root qdisc 1: htb, default class 1:20
└─ 1:1   rate LINK
   ├─ 1:10  validator        rate VALIDATOR_MBIT         ceil LINK  prio 0  → fq_codel
   └─ 1:20  everything else  rate LINK - VALIDATOR_MBIT  ceil LINK  prio 1  → fq_codel
```

**Rates.** The script needs one input, the uplink's committed rate: the bandwidth your provider guarantees, not the port
speed. The settings at the top of the script turn it into the tree:

- `SHAPE_PERCENT` (95): the tree is shaped at 95% of the committed rate, `LINK`, so the queue builds on the machine,
  where HTB orders it, and not in the provider's network.
- `VALIDATOR_MBIT` (500): the validator is guaranteed 500 Mbit/s, and everything else the rest of `LINK`.
- `BURST_US` (1000): each class may send 1 ms of its rate in one go, see below.

| Committed rate | `LINK` | Validator | Everything else |
|---|---|---|---|
| `1gbit`, the single machine minimum | 950 Mbit/s | 500 Mbit/s, burst 62,500 bytes | 450 Mbit/s, burst 56,250 bytes |
| `10gbit` | 9,500 Mbit/s | 500 Mbit/s, burst 62,500 bytes | 9,000 Mbit/s, burst 1,125,000 bytes |

**Why the burst matters.** The burst is how much a class may send back to back, at full interface speed, before HTB
holds it to its rate. When HTB gets to a class later than planned, the class catches up by sending the tokens that built
up in the meantime, but only up to its burst. With a burst of a packet or two it can't catch up, and at gigabit rates it
falls short of its rate. With 1 ms of its rate, it makes up for delays of up to 1 ms. The burst comes from the class's
own rate, not from `LINK`, so the classes together never send more than 1 ms of `LINK` at once: with 1 ms of `LINK`
each, they could send 2 ms back to back. If your provider drops short bursts, lower `BURST_US`.

## Set it up

1. Install `tc` and `nft`. On Debian and Ubuntu:

   ```bash
   sudo apt install iproute2 nftables
   ```

2. Verify that the validator runs as `polkadot`, the user in the Polkadot
   docs' [systemd unit](https://docs.polkadot.com/node-infrastructure/run-a-validator/onboarding-and-offboarding/start-validating/#run-a-validator-using-systemd):

   ```bash
   systemctl show -p User polkadot-validator  # prints User=polkadot
   ```

3. Create a user for the collators, stop the collators, and give the new user their base paths
   from [setup.md](setup.md#2-run-an-asset-hub-collator). Stop them first: a collator still running as `polkadot` can't
   create new database files once the paths change owner.

   ```bash
   sudo useradd -r -s /usr/sbin/nologin polkadot-collator
   sudo systemctl stop polkadot-asset-hub-collator polkadot-people-collator
   sudo chown -R polkadot-collator:polkadot-collator INSERT_ASSET_HUB_BASE_PATH INSERT_PEOPLE_CHAIN_BASE_PATH
   ```

   If the opt-in [Bulletin collator](setup.md#4-run-a-bulletin-collator-opt-in) runs on this machine, do the same for
   it. The `chown` takes a while on the Bulletin disk. If it runs on its own machine, skip this.

   ```bash
   sudo systemctl stop polkadot-bulletin-collator
   sudo chown -R polkadot-collator:polkadot-collator /var/lib/polkadot-bulletin-collator
   ```

4. Run the collators as `polkadot-collator`: in their systemd units, like the one in
   the [collator docs](https://docs.polkadot.com/node-infrastructure/run-a-collator/), set `User=polkadot-collator`
   and `Group=polkadot-collator` instead of `polkadot`. Reload systemd, or it starts them with the old user, then start
   them:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl start polkadot-asset-hub-collator polkadot-people-collator
   ```

   If the Bulletin collator runs on this machine, set the same in its unit and start it:

   ```bash
   sudo systemctl start polkadot-bulletin-collator
   ```

   Then check that nothing but the validator runs as `polkadot`:

   ```bash
   ps -o comm= -u polkadot  # lists only the validator's processes
   ```

5. Create `/etc/metanode/qos.nft`, which puts the validator's packets in class 1:10. Create the directory first,
   with `sudo install -d /etc/metanode`:

   ```
   # Loading this file replaces the table, so it can be re-run.
   table inet metanode_qos
   delete table inet metanode_qos

   table inet metanode_qos {
       chain egress {
           type filter hook output priority mangle; policy accept;
           meta skuid "polkadot" meta priority set 1:10
       }
   }
   ```

6. Create `/usr/local/sbin/metanode-qos`, which builds the tree from the committed rate and loads `qos.nft`. It shapes
   the default-route interface, or the one in `DEV`, and `metanode-qos status` shows the class counters:

   <details>
   <summary>Show the script</summary>

   ```sh
   #!/bin/sh
   # Reserve bandwidth on the uplink for the validator.
   # Usage: metanode-qos start RATE | stop | status
   #   RATE is the uplink's committed rate, for example 1gbit, 2.5gbit or 1000mbit.
   #   The uplink is the default-route interface; set DEV to choose another one, or one of several.
   set -eu

   # Settings
   VALIDATOR_MBIT=500               # bandwidth guaranteed to the validator, in Mbit/s
   SHAPE_PERCENT=95                 # share of RATE to shape at, so the queue builds here, not at the provider
   BURST_US=1000                    # HTB burst, in microseconds of traffic at each class's rate (1000 = 1 ms)
   MIN_RATE_MBIT=1000               # single machine minimum, in Mbit/s; a lower RATE only gets a warning
   NFT_RULES=/etc/metanode/qos.nft  # nftables file that puts the validator's packets in class 1:10
   NFT_TABLE=metanode_qos           # name of the table in NFT_RULES

   die() {
       echo "metanode-qos: $*" >&2
       exit 1
   }

   # Prints the default-route interfaces, separated by spaces, or DEV if it is set.
   uplink() {
       if [ -n "${DEV:-}" ]; then
           echo "$DEV"
           return
       fi
       for family in -4 -6; do
           ip "$family" route show default 2>/dev/null
       done | awk '{
           for (i = 1; i < NF; i++)
               if ($i == "dev" && !seen[$(i + 1)]++) devs = devs (devs ? " " : "") $(i + 1)
       } END { print devs }'
   }

   # Prints RATE in Mbit/s, or fails if it isn't a number followed by mbit or gbit.
   to_mbit() {
       echo "$1" | awk '{
           r = tolower($0)
           if (r !~ /^[0-9]+(\.[0-9]+)?(mbit|gbit)$/) exit 1
           n = r + 0
           if (r ~ /gbit$/) n *= 1000
           printf "%d\n", n
       }'
   }

   case "${1:-}" in
   start | stop | status) ;;
   *)
       echo "usage: $0 start RATE | stop | status" >&2
       exit 2
       ;;
   esac

   dev=$(uplink)
   [ -n "$dev" ] || die "no default route found; set DEV to the uplink interface"
   case "$dev" in
   *" "*) die "the default routes use more than one interface ($dev); set DEV to the one to shape" ;;
   esac

   case "$1" in
   start)
       rate_mbit=$(to_mbit "${2:-}") || die "RATE must look like 1gbit, 2.5gbit or 1000mbit, not '${2:-}'"
       link_mbit=$((rate_mbit * SHAPE_PERCENT / 100))
       other_mbit=$((link_mbit - VALIDATOR_MBIT))
       # A class's burst is BURST_US of its rate, and its cburst BURST_US of its ceil, which is LINK for every class.
       link_burst=$((link_mbit * BURST_US / 8))  # Mbit/s times microseconds is bits; / 8 gives bytes
       validator_burst=$((VALIDATOR_MBIT * BURST_US / 8))
       other_burst=$((other_mbit * BURST_US / 8))
       [ "$other_mbit" -gt 0 ] || die "$2 leaves nothing beyond the validator's $VALIDATOR_MBIT Mbit/s"
       [ "$rate_mbit" -ge "$MIN_RATE_MBIT" ] ||
           echo "metanode-qos: $2 is below the $MIN_RATE_MBIT Mbit/s single machine minimum" >&2
       echo "metanode-qos: $dev: link ${link_mbit}mbit, validator ${VALIDATOR_MBIT}mbit, everything else ${other_mbit}mbit"

       # Keep our own running tree. Any other root goes first: HTB can't replace an HTB root in place
       # ("Change operation not supported"), not even another one with handle 1:.
       tc qdisc show dev "$dev" root | grep -Eq '^qdisc htb 1: root .* default (0x)?20 ' || {
           tc qdisc del dev "$dev" root 2>/dev/null || true
           tc qdisc add dev "$dev" root handle 1: htb default 20
       }
       # quantum 200000 is the kernel's maximum; HTB's default, the rate / 10, is above it here and makes tc warn.
       tc class replace dev "$dev" parent 1: classid 1:1 htb rate "${link_mbit}mbit" \
           burst "$link_burst" cburst "$link_burst" quantum 200000
       tc class replace dev "$dev" parent 1:1 classid 1:10 htb rate "${VALIDATOR_MBIT}mbit" ceil "${link_mbit}mbit" \
           burst "$validator_burst" cburst "$link_burst" quantum 200000 prio 0
       tc class replace dev "$dev" parent 1:1 classid 1:20 htb rate "${other_mbit}mbit" ceil "${link_mbit}mbit" \
           burst "$other_burst" cburst "$link_burst" quantum 200000 prio 1
       tc qdisc replace dev "$dev" parent 1:10 handle 10: fq_codel
       tc qdisc replace dev "$dev" parent 1:20 handle 20: fq_codel
       nft -f "$NFT_RULES"
       ;;
   stop)
       nft delete table inet "$NFT_TABLE" 2>/dev/null || true
       tc qdisc del dev "$dev" root 2>/dev/null || true
       ;;
   status)
       tc -s class show dev "$dev"
       ;;
   esac
   ```

   </details>

7. Make the script executable:

   ```bash
   sudo chmod +x /usr/local/sbin/metanode-qos
   ```

8. Create `/etc/systemd/system/metanode-qos@.service`, which applies the script at boot with the committed rate taken
   from the unit's instance name. It also follows the firewall if that is `nftables.service`, which
   loads `/etc/nftables.conf`. That file usually begins with `flush ruleset`, which deletes every table, including the
   one that tags the validator. So the unit applies the script again whenever that firewall restarts or reloads, starts
   with it, and stops when it stops. With another firewall, or none, the `nftables.service` lines do nothing:

   ```ini
   [Unit]
   Description=Reserve uplink bandwidth for the validator (committed rate %i)
   Wants=network-online.target
   After=network-online.target nftables.service
   Before=polkadot-validator.service
   # The firewall's flush ruleset deletes the tag table: stop, restart and reload with it.
   PartOf=nftables.service
   ReloadPropagatedFrom=nftables.service

   [Service]
   Type=oneshot
   RemainAfterExit=yes
   ExecStart=/usr/local/sbin/metanode-qos start %i
   ExecReload=/usr/local/sbin/metanode-qos start %i
   ExecStop=/usr/local/sbin/metanode-qos stop

   [Install]
   # Start with the firewall too, which PartOf= doesn't do.
   WantedBy=multi-user.target nftables.service
   ```

   Also create `/etc/systemd/system/nftables.service.d/metanode-qos.conf`, for an `nftables.service` that starts while
   the reservation already runs, for example one you enable later. Starting a running unit does nothing, so the firewall
   would still delete the table. The drop-in reloads the reservation once the firewall has started, and never runs if
   you don't use `nftables.service`. Create the directory first,
   with `sudo install -d /etc/systemd/system/nftables.service.d`:

   ```ini
   [Service]
   # --no-block: the reload waits for the firewall to finish starting. "-": never fail the firewall.
   ExecStartPost=-/usr/bin/systemctl --no-block try-reload-or-restart 'metanode-qos@*.service'
   ```

9. Start the reservation:

   9.1 Set the uplink, if it isn't the default-route interface: run `sudo systemctl edit metanode-qos@.service` and
   add `Environment=DEV=eth1` under `[Service]`. Also set it if the default routes use more than one interface, for
   example IPv4 through `eth0` and IPv6 through `eth1`. Without `DEV`, the script stops in that case rather than guess.
   Only the interface in `DEV` is shaped, so the validator's traffic through the others has no guarantee.

   9.2 Enable the unit with your committed rate as the instance name, for example for 1 Gbit/s:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now metanode-qos@1gbit
   ```

10. If your firewall is `nftables.service`, reload it with `sudo systemctl reload nftables` from now on, not
    with `nft -f /etc/nftables.conf`. The unit only follows the firewall through systemd: after an `nft -f`, nothing
    puts back the table that tags the validator, and the validator silently loses its guarantee until you
    run `sudo systemctl reload metanode-qos@1gbit`.

## Verify it

1. Verify that the tag is loaded: `sudo nft list table inet metanode_qos` shows the `meta skuid` rule. Then reload or
   restart your firewall the way you usually do, and check again: the table should still be there.
2. Verify the rates: `journalctl -u metanode-qos@1gbit` shows them, for
   example `link 950mbit, validator 500mbit, everything else 450mbit`.
3. Start two `iperf3 -s` servers, on ports 5201 and 5202, on a host outside your provider with more than the committed
   bandwidth. Run the next steps before the validator is in the active set, or in a quiet window.
4. Run a test as the validator's user alone. It should get close to `LINK`, borrowing the idle share:

   ```bash
   sudo -u polkadot iperf3 -c INSERT_IPERF3_SERVER -p 5202 -t 20
   ```

5. Run a test as another user and as the validator's user at the same time. The validator's user should keep about its
   500 Mbit/s, and the other run should get the rest of `LINK`, and close to all of it in the seconds it runs alone:

   ```bash
   iperf3 -c INSERT_IPERF3_SERVER -p 5201 -P 8 -t 40 &
   sleep 5; sudo -u polkadot iperf3 -c INSERT_IPERF3_SERVER -p 5202 -t 20
   wait
   ```

6. Check the counters with `sudo metanode-qos status`: class 1:10 carried the validator's traffic, and 1:20 the rest,
   including the Bulletin collator's.

## Notes

**Kernels.** This setup is not supported on Linux 6.19.x and 7.0.0 to 7.0.9, because
of [CVE-2026-53079](https://nvd.nist.gov/vuln/detail/CVE-2026-53079). All current longterm, stable and mainline kernels
are unaffected.

**Rates and CPU.** Software HTB sends every packet through one lock, and its CPU cost grows with the packet rate. For
this two-class tree on links up to 10 Gbit/s that is rarely the bottleneck, and above that the reservation isn't needed
at all, see [Ways to reserve it](#ways-to-reserve-it).

1. Restart the unit when the interface is re-created, for example by a driver
   reload: `sudo systemctl restart metanode-qos@1gbit`.
2. Change the committed rate by swapping instances: run `sudo systemctl disable --now metanode-qos@1gbit`,
   then `sudo systemctl enable --now metanode-qos@10gbit`.
