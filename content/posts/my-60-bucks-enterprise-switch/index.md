---
title: "Resurrecting a $64 Switch, and the Rabbit Hole That Followed"
date: 2026-11-24
draft: false
description: "A $64 Aruba 2930F with no power supply, brought back with a DIY Mean Well feed — then all the way down the rabbit hole: firmware, SSH keys, SFP+ drama, GVRP, and a Haiku VM on a VLAN the switch learned by itself."
summary: "Sixty-four dollars, no PSU, and one very long evening: multimeter to Mega-Fit to GVRP to a BeOS-descendant VM on a VLAN nobody statically defined."
tags: ["homelab", "networking", "aruba", "gvrp", "haiku", "diy"]
categories: ["homelab"]
cover:
  image: "images/03-meanwell-wired-megafit.jpg"
  alt: "Mean Well RSP-200-48 with three leads screwed into the output terminals, feeding a 4-pin Mega-Fit plug"
  relative: true
---

I bought an HPE Aruba 2930F 8-port PoE+ (JL258A) off eBay for **$64**. The
listing was honest about one thing and quiet about another: it worked, and
it came **without its power supply**. The OEM external brick — a 54VDC /
180W unit (part `S3R22A`, or the Delta `ADP-180AR B` / `5066-5559`) — runs
$270 refurbished to $400 new. On a $64 switch, that math doesn't math.

![eBay listing: HPE Aruba 2930F JL258A 8G PoE+ 2SFP+ 8-Port Managed Switch, ENDED, $64.99](images/00-ebay-listing-64-dollars.png)
*The receipt. Sixty-four dollars and ninety-nine cents, sitting on a milk crate.*

What follows is the full descent: from a multimeter probing power pins to a
Haiku-based OS pulling DHCP on a VLAN the switch taught itself. Buckle up.

## Part 1 — Feeding a switch with no mouth

The 90W adapter I'd already bought for a 2530-8 (`5066-2164`, the
`PA-1900-2P-LF`) didn't even fit — wrong connector, physically smaller. The
2930F's input is a **4-pin Molex Mega-Fit** (5.70mm pitch, the one that
*looks* like a Mini-Fit Jr but a P4 CPU plug flops around loosely in).

![A black Mega-Fit plug seated in the switch's 54V 3.33A input port](images/01b-megafit-almost-fits.jpg)
*Almost fits.*

![Switch input labeled 54V 3.33A with a 4-pin connector, measured against a ruler](images/01-switch-input-54v-3a.jpg)
*The switch input: 54V ⎓ 3.33A, a 4-pin Mega-Fit — and a ruler, because the connector pitch is the whole ballgame.*

The barrel on the switch is labeled **54V ⎓ 3.33A** — ~180W. So the plan:
a **Mean Well RSP-200-48**. The LRS series only trims ±10% (tops out at
52.8V, not enough), but the RSP-200-48 has a **41–56V adjustment range** and
PFC. ~$45 at Digi-Key.

Set it on the bench, no load, trimpot to exactly **54.0V**:

![A cheap yellow multimeter reading 54.0 volts](images/02-multimeter-54v.jpg)
*54.0V on the nose. A $12 multimeter and a trimpot.*

Then the part where you can brick a $64 switch in one wrong move: the
**pinout**. The connector on the switch has **3 pins**, not 4:

- **bottom pin** → GND (0Ω continuity to the console USB shell)
- **top-left** → +54V
- **top-right** → a **signal pin that must be tied to GND**

That top-right pin is the gotcha. With just +54V and GND wired, the switch
stays dark. The OEM supply pulls that signal pin low internally to say
"I'm here." Short it to GND and the switch boots.

> Always measure polarity at the **plug face** before plugging into the
> switch — looking at the connector head-on flips left/right versus the
> wire side. That's where people fry things.

Mega-Fit housing `171692-0104` + pre-crimped leads `0797582037` (no crimp
tool needed), ~$10. The switch powered on. Half the port LEDs flickered
amber, POST ran, and we had a login prompt.

![Mean Well RSP-200-48 with three leads screwed into the output terminals, feeding a 4-pin Mega-Fit plug](images/03-meanwell-wired-megafit.jpg)
*The finished feed: two +54V and one GND off the RSP-200-48 into a Mega-Fit plug. The fourth cavity stays empty; the signal pin ties to GND.*

## Part 2 — The reset that wouldn't reset

This is the part every "just factory-reset it" guide waves away in one
sentence. It cost me the better part of an evening.

The previous owner left a password. Fine — console in, factory reset, move
on. Except the console dropped me straight to an **operator `>` prompt** with
no password, and `enable` kept failing:

```text
Username: admin
Password:
Unable to verify password
```

`manager`, blank, `admin`, blank — every combination bounced off the same
`Unable to verify password`. A switch that lets me run `show version` but
won't let me into `enable` with *any* credential is a confusing place to be.
Was it half-reset? Was there a RADIUS server it was trying to reach? Was the
flash corrupt?

I flailed. I typed commands at the wrong prompt level and got walls of
`Invalid input` because I kept sliding between `>`, `#`, and `(config)`
without noticing. At one point stray serial noise left `BfocR` sitting on the
command line and I genuinely wondered for a second if the switch had *printed
a password at me*. (It hadn't. That's not a thing. It was line garbage from
swapping the USB console port.)

The turning point was stepping back and **reading HPE's actual docs** instead
of guessing at button combos. The front-panel procedure is specific and the
order matters:

> Hold **Reset + Clear** together. Release **Reset**, keep holding **Clear**
> for ~5–6 seconds until the status LED blinks, then let go. The switch
> reboots clean.

And then the plot twist that explained the whole ordeal: after the wipe, the
switch didn't ask me to *log in* — it asked me to **create manager
credentials from scratch**:

```text
Configure the manager credentials :
Username:
```

There was never a password to "recover." The box came up expecting a
first-time setup, and `enable` was failing because there simply was no
manager account configured yet in a way the auth flow accepted. Once I
created the account, I was in. Lesson filed: on ArubaOS-Switch, `Unable to
verify password` at a passwordless operator prompt means *reset it properly
and let it re-provision* — stop trying to guess the old secret.

Firmware was `WC.16.10.0009` from 2020. I had `WC.16.11.0032` sitting in
Downloads. SCP needs file transfer explicitly enabled first:

```bash
# on the switch
configure
ip ssh filetransfer
```

```bash
# from the Mac — the "fsetstat: Operation unsupported" tail is cosmetic
scp WC_16_11_0032.swi admin@aruba:/os/secondary
```

```text
Primary Image   : WC.16.11.0032
Secondary Image : WC.16.11.0032   # copy flash flash primary
```

Boot ROM even bumped itself to `16.01.0010` along the way.

## Part 3 — SSH keys: three dead ends and a hidden path

ArubaOS-Switch really doesn't want you loading a client key. There is **no
`copy` destination** for it, and pasting it inline into
`ip ssh public-key manager "..."` fails with **`Invalid key`** — the
terminal wraps the long base64 blob and the parser chokes.

The path that actually works is SFTP to one exact, undocumented location:

```bash
sftp admin@aruba
put /Users/me/.ssh/aruba_rsa.pub /ssh/mgr_keys/authorized_keys
```

```text
# on the switch
show ip client-public-key   # key now listed
```

Then the client side bit me too — **`Too many authentication failures`**,
because ssh-agent was offering six other keys before the right one. Fix:

```bash
ssh -i ~/.ssh/aruba_rsa -o IdentitiesOnly=yes \
    -o PubkeyAcceptedAlgorithms=+ssh-rsa admin@aruba
```

(`ssh-rsa` because the switch still signs with SHA-1.) In.

## Part 4 — The SFP+ ports that wouldn't

Before any of the VLAN fun, the two 10G SFP+ ports (9 and 10) put up a
fight. Drop in a third-party module and you get:

```text
 Port    Type        ... 
 9          ??         ??         unsupported
 10         ??                    unsupported
 Port  9   Transceiver type not supported in this port.
 Port 10   Self test failure.
```

There's a magic global command to make the switch *accept* non-HPE optics:

```text
configure
allow-unsupported-transceiver
```

After that they at least show up — `10 * SFP+SR` with a "third-party
transceiver" asterisk. Progress. Except the ports stayed **Down**. A passive
DAC on port 9: Down. Fiber + SR on port 10 with a TrendNet on the far end:
Down. The telling symptom was a half-link — the **TrendNet saw the port up,
the Aruba saw it down**. Forcing `speed-duplex auto-10g` (there's no plain
`10g-full`), bouncing the port, re-seating — nothing.

The honest debugging move was to stop blaming the cables and *prove* them.
I moved the exact same fibers, SR module, and DAC onto my UniFi ↔ TrendNet
link. They linked instantly. So the optics were fine; the **Aruba's SerDes
just won't lock to uncoded generic modules**, even with
`allow-unsupported-transceiver` happily listing them.

`allow-unsupported-transceiver` makes the switch *list* a module. It does not
make the 10G PHY *negotiate* with hardware it doesn't recognize. Those are
different layers, and the second one doesn't care about your config.

Conclusion: on a 2930F, generic DAC + SFP is a coin flip, and this flip came
up tails. I ordered an **HPE-coded SFP+** — the thing that actually works —
and moved on. Sometimes the fix is a $20 part, not another hour of CLI.

## Part 5 — GVRP, and the member-port that unlocks everything

First I had to figure out where this switch even sat. LLDP sorted that out —
the Aruba's only neighbor was my **UniFi core (`US-SW-CORE`)**, and the UniFi
topology map dutifully drew the 2930F hanging off it as a bare MAC
(`18:7a:3b:bd:6d:00`, no pretty name, because it's not a UniFi device). A
couple of console hops across the UniFi gear later, the picture was clear:
Comcast → gateway → `US-SW-CORE` → (`US-AS-IOT`, the TrendNet `US-AS-SW02`,
and now the Aruba).

Fair warning: **this one ate most of a morning.** My TrendNet
(`US-AS-SW02`) already runs VLANs 2/5/10/100 with GVRP advertisement on. The
Aruba reaches it through the core, with the trunk landing on **port 8**.
GVRP *should* auto-sync VLANs between them. It didn't. The Aruba's
`show vlans` stubbornly listed exactly one VLAN — the default — no matter
what I poked.

So began the hypothesis parade, each one costing twenty minutes:

- **"It's a GVRP-vs-MVRP mismatch."** The 2930F supports both; maybe the
  TrendNet speaks one and the Aruba's listening for the other. I flipped the
  Aruba to MVRP, back to GVRP, chased the `mvrp disable` / `gvrp` dance.
  Nothing.
- **"The PDUs aren't even arriving."** Except the port counters showed
  multicast landing — GVRP rides `01:80:C2:00:00:21`, and the packets were
  there. You can even see the spike in the UniFi device-health graph:

![UniFi Device Health panel: Port 25 10 GbE, Errors 0, Dropped 0, Multicast 5.9K pkts, with a sharp purple multicast spike](images/06-unifi-console-anon.png)
*That purple multicast spike is the control-plane chatter — GVRP/MRP lives
here. (Inventory blurred; a homelab's device list is nobody's business but
its owner's.)*

- **"STP is blocking the link."** It wasn't — STP was off on the Aruba.

What finally cracked it was asking the **TrendNet** what it saw, instead of
staring at the Aruba. Its counters were unambiguous:

```text
GVRP Statistics for Port 2
  Total valid GVRP Packets Received: 6   (Join In: 1)
  Total valid GVRP Packets Transmitted: 20 (Join In: 20)
```

Both sides were speaking clean, valid GVRP in both directions. The protocol
was never the problem. My mismatch theories were all wrong. The real cause
was dumber, smaller, and nowhere in the obvious docs:

> **An Aruba port won't instantiate dynamic VLANs unless it's already a
> tagged member of at least one VLAN.** An access/untagged-only port
> receives the PDUs, counts them, and learns nothing.

Tag port 8 into one VLAN and the floodgates open:

```text
AS-SRUBA-01# show vlans
  2    GVRP_2    | Dynamic
  5    GVRP_5    | Dynamic
  10   GVRP_10   | Dynamic
  100  GVRP_100  | Dynamic
```

Four VLANs, learned automatically, zero manual definitions. (Also: GVRP and
MVRP can't both be enabled — `mvrp disable` then `gvrp`.)

## Part 6 — The surprise: Linux speaks GVRP too

I wanted to land VMs on those VLANs, and the host for them is gloriously
on-theme: an actual **2013 Mac Pro — the trash can** — the cylindrical
`MacPro6,1` with the Xeon E5-1650 v2, long since retired from macOS and now
running Fedora as a little hypervisor. A $64 switch feeding a $50 trash can.
The homelab aesthetic writes itself.

The catch: ArubaOS won't let you statically pin a host port into a *dynamic*
VLAN — `static-vlan` converts it, but then you lose the auto-propagation
magic.

Turns out the **Linux kernel is a GVRP participant** (applicant-only,
`CONFIG_VLAN_8021Q_GVRP`). Create the subinterface with `gvrp on` and the
host *registers the VLAN on the switch itself*:

```bash
ip link add link enp12s0 name enp12s0.100 type vlan id 100 gvrp on
ip link set enp12s0.100 up
```

```text
# on the Aruba, port 5 (the trash can), seconds later:
100  GVRP_100  | Dynamic  Tagged
```

The host told the switch "put me on VLAN 100," and the switch did. No static
config. The docs warn GVRP "should not" be used on bridge-member VLANs
(applicant-only model), but in practice, adding a bridge on top kept working:

```bash
ip link add br100 type bridge
ip link set enp12s0.100 master br100
ip link set br100 up
ip addr add 10.0.100.50/24 dev br100
ping 10.0.100.1   # 4ms — real traffic, end to end
```

Repeat for VLANs 2, 5, 10. The switch port goes from 1 VLAN to a full
dynamic trunk, all driven from the host.

## Part 7 — VMs on a VLAN the switch invented

libvirt on Fedora is modular now (`virtqemud`, `virtnetworkd`…). We don't
use libvirt networking — VMs attach **directly to the system bridges**.

First a Fedora Cloud image on VLAN 2, provisioned via cloud-init:

```bash
virt-install --name vm-server-01 --vcpus 2 --memory 2048 \
  --disk vm-server-01.qcow2,bus=virtio \
  --cloud-init user-data=/tmp/user-data \
  --network bridge=br2,model=virtio \
  --os-variant fedora-unknown --import --noautoconsole
```

```text
enp1s0  52:54:00:98:14:32  ipv4  10.0.2.24/24   # DHCP on VLAN 2 ✓
```

It just *worked*. The VM has no idea GVRP, dynamic VLANs, or any of this
exists. It was born on the right network.

## Part 8 — The payoff: Haiku on the fabric

The finale had to be on-brand. **RenkuOS** — an open-source OS "inspired by
BeOS and based off of Haiku" — has nightly ISOs. Haiku is picky in KVM, so:
SATA disk, `e1000` NIC, plain VGA, SeaBIOS, and the `haikunightly` osinfo
profile.

```bash
virt-install --name renku-01 --vcpus 2 --memory 4096 \
  --disk size=20,bus=sata \
  --cdrom RenkuOS-nightly.iso \
  --network bridge=br10,model=e1000 \
  --os-variant haikunightly --video vga \
  --graphics vnc,listen=0.0.0.0 --noautoconsole
```

It installed, booted, and pulled DHCP: **`10.0.10.122`, gateway
`10.0.10.1`** — VLAN 10, the one my *Fedora host* registered on the switch
via GVRP. I opened Firefox inside the Haiku VM and loaded the very chat where
I'd been working this out. A box running a BeOS descendant, browsing the
story of the network it was sitting on, on a VLAN a $64 switch learned by
itself.

![RenkuOS desktop in a VM, Firefox open on this write-up, Network panel showing ipro1000 connected with IPv4 10.0.10.122 on VLAN 10](images/04-renkuos-recursion.png)
*The payoff. RenkuOS (Haiku) with `ipro1000/0 connected, 10.0.10.122, gateway 10.0.10.1, SSH on` — a VLAN nobody statically defined, viewed from inside the VM that's living on it.*

## The chain, start to finish

- $64 switch, no PSU → **DIY Mean Well RSP-200-48**, pinout mapped by hand
- a factory reset that fought back → **firmware `16.11` on both flash images**
- **SSH key auth** via SFTP to `/ssh/mgr_keys/authorized_keys`
- **SFP+ drama** → generic optics link fine on UniFi, not on the Aruba →
  bought an HPE-coded module
- **GVRP interop** across the UniFi core to a TrendNet (the tagged-member
  unlock)
- **Linux host as a GVRP participant** — the trash-can Mac Pro registering
  VLANs on the switch itself
- bridges + **VMs on dynamically-learned VLANs**
- Fedora Cloud, then **RenkuOS/Haiku**, on a VLAN nobody statically defined

Total hardware spend to make it sing: ~$64 switch + ~$55 in power-supply
parts + ~$20 for the HPE-coded SFP+. Call it $140 for a managed L3 PoE+
switch doing tricks most people pay enterprise money for.

One honest caveat for anyone copying this: the host-side GVRP subinterfaces
and bridges are **runtime-only** — they evaporate on reboot. Persist them
with NetworkManager or systemd-networkd before you call it production.

*Rescue hardware. Learn the protocol the hard way. Put a weird OS on top.*
