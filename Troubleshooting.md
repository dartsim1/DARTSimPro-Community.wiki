# Troubleshooting

> 🚧 *This page is a work in progress. Content will be added soon. Want to help shape it? [Open an issue](https://github.com/dartsim1/DARTSimPro-Community/issues/new/choose).*

Common problems and how to resolve them. If your issue isn't here, [[Reporting a Bug]].

## App won't start / crashes
_TODO._

## Remote Control won't connect
On corporate, hospital, school, or public Wi‑Fi, the Remote app often can't discover or connect to PRO — usually because of **wireless client isolation** or **cross-subnet/VLAN separation**, not a port setting.

**Quick fix:** put both the PRO device and the Remote phone on a **Mobile Hotspot**, which creates a clean isolated network with no IT involvement.

- *"No apps found — waiting for beacons"* → discovery broadcast (UDP 8765) is blocked or devices are on different subnets.
- *Finds PRO but won't connect* → connection port (TCP 8766) or a firewall is blocking it.

See the full guide, port details, and per‑platform hotspot steps in **[[Remote Control App]]**.

## Bluetooth / CPR hardware not detected
_TODO._ See [[CPR Hardware and Bluetooth]].

## Licensing / activation problems
_TODO._ See [[Activation and Licensing]].

Still stuck? [[Reporting a Bug]] or [[Support and Contact]].

---
➡️ Also see: [[FAQ]] · [[Support and Contact]]
