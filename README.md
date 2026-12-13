# AirPort-Protocol

Everything we've worked out about administering Apple's AirPort base stations and Time Capsules
without AirPort Utility: the three admin protocols they use, what each setting means, how to change
it safely, and which models have been tested.

Apple stopped making AirPorts in 2018 and AirPort Utility has been losing features since. Much of
this was undocumented; the aim here is to write it down properly so anyone can build tools for these
units, and so they stay useful.

## What's here

| | |
|---|---|
| [docs/PROTOCOL.md](docs/PROTOCOL.md) | How each generation is administered: ACP (802.11n/ac), ACP version 1 (Snow, 802.11g), and the Graphite's SNMP configuration block. Login, message formats, reading and writing safely, the Wi-Fi configuration, network modes (create / join / extend), router mode and DHCP, port mapping, Internet (DHCP, static, PPPoE, modem, AOL), timed access and MAC lists, file sharing and disk accounts, first-time setup (incl. the `ctim` "configured" marker), logging, SNMP, settings only AirPort Utility 5.6 shows, and the configuration file formats of AirPort Utility and AirPort Admin Utility |
| [docs/MODELS.md](docs/MODELS.md) | Every model with its model number and test status, and which settings each tested model reports |
| [data/acp-properties.json](data/acp-properties.json) | Property codes with their value types and meanings |
| [data/acp-values.json](data/acp-values.json) | What the values of key settings mean (security modes, radio modes, network mode, status light, file sharing flags, timed access format, problem codes) |
| [data/acp-label-only.json](data/acp-label-only.json) | Further codes AirPort Utility names, whose value types haven't been seen yet |
| [data/acp-v1-tags.json](data/acp-v1-tags.json) | Properties of ACP version 1 units (Snow, 802.11g Express and Extreme): types, which are obfuscated on the wire, which are secret |
| [data/graphite-config.json](data/graphite-config.json) | The Graphite's configuration block: OIDs, checksums, community handling, field offsets, and which fields have been written successfully |
| [data/models.json](data/models.json) | Tested models with protocol, product ID, model identifier and firmware, and the models still untested |

Everything marked **verified** was observed on real hardware. Anything else says where it came from.

## Status

| Family | Tested | Still to do |
|---|---|---|
| AirPort Base Station / Extreme | Graphite, Snow, 802.11g Extreme (A1034), 802.11n Extreme (A1143) | later 802.11n and 802.11ac Extremes |
| AirPort Express | all three generations (A1088, A1264, A1392) | none |
| Time Capsule | 4th gen (A1409) | 1st to 3rd gen, 802.11ac |

Mapped and verified since the first release: router mode, DHCP and reservations, port mapping, Internet
connection types (incl. the Graphite's PPPoE, modem and AOL modes), WPA Enterprise, IPv6 and dynamic
hostname, region and time zone, join / extend, first-time setup, Time Capsule disk accounts and guest
access, the 802.11g and Graphite MAC access lists, the settings only AirPort Utility 5.6 shows, and the
configuration file formats.

Still open: the Snow's router mode and port mapping table (captured, not yet decoded), USB printer
sharing, Time Capsule Archive, "share disks over the WAN port" (not readable on 7.8.1), wide channels
(AirPort Utility 5.6 doesn't change it on 7.8.1), and the untested models. See
[docs/MODELS.md](docs/MODELS.md) for the full table.

> Safety notes from testing: a base station that joins or extends a network must never also be cabled
> to it (a layer-2 loop took a whole network down), and AirPort Utility 5.6 switches 7.8.1 units to
> router mode when "Create a wireless network" is chosen in its window.

### Tested firmware

| Model | Firmware tested |
|---|---|
| AirPort Base Station "Graphite" (M5757) | 3.84 |
| AirPort Base Station "Snow" (M8440) | 4.0.9 |
| AirPort Extreme 802.11g (A1034) | 5.7 |
| AirPort Express 1st gen (A1088) | 6.3 |
| AirPort Express 2nd gen (A1264, AirPort4,107) | 7.6.9, 7.8.1 |
| AirPort Extreme 802.11n (A1143, AirPort5,105) | 7.8.1 |
| AirPort Express 3rd gen (A1392, AirPort10,115) | 7.8.1 |
| Time Capsule 4th gen (A1409, TimeCapsule6,113) | 7.8.1 |

Everything was tested only on the firmware versions above. **Some functionality may not work correctly on other firmware versions**, even on the same model: settings can move, change format or behave differently between releases. If something misbehaves on your unit, please open an issue with its model number and firmware version.

## Help test other models

Owners of untested models (especially the **802.11ac AirPort Extreme and Time Capsule**) can produce a report with the [Indigo-AirPort](https://github.com/durosity/Indigo-AirPort) plugin's **Create Diagnostic Report…** menu item, or the **Report** tab in [AirPort Web](https://github.com/durosity/AirPortLib). It records every setting the unit reports with passwords, names, serial numbers, MAC and IP addresses removed. Please attach it to an issue here or on Indigo-AirPort, with the model number from the base of the unit.

## Tools

The working implementation lives in [Indigo-AirPort](https://github.com/durosity/Indigo-AirPort): a
Python library (`airport_acp`, `airport_legacy`) used by an Indigo home automation plugin, plus the
development tools used to discover and verify all of this. A standalone cross-platform client is
planned.

## Contributing

Reports from models not yet tested are especially useful: open an issue with the model number,
firmware version, and what you tried. Please never include passwords, Wi-Fi keys, serial numbers or
your network's addresses.

## Credits

The ACP work started from [node-acp](https://github.com/samuelthomas2774/node-acp) by Samuel Elliott
(MIT), which built on [airpyrt-tools](https://github.com/x56/airpyrt-tools). Graphite and Snow details
were checked against Jon Sevy's AirPort configurators. Setting names follow the labels AirPort Utility
uses.

## Licence

Documentation and data: [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/).
See `LICENSE`.
