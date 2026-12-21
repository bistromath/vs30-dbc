# vs30-dbc
DBC file for CAN B on the VS30 Sprinters

[DBC](https://docs.openvehicles.com/en/latest/components/vehicle_dbc/docs/dbc-primer.html) is the industry-standard file format to describe [CAN bus](https://en.wikipedia.org/wiki/CAN_bus) messages. This repo is a work in progress to decode CAN bus B of a 2020 Sprinter (VS30). Its applicability to other vehicles is unknown.
The CAN interface used to gather the data used to reverse-engineer the DBC was the CAN B interface on the PSM wiring harness under the driver's seat; I believe this interface is firewalled from the actual CAN B bus, but the messages should be the same wherever they are gathered. This interface is 250kbps and the connector pinout can be found [here](https://www.mbvans.com/content/dam/mb-vans/us/upfitter/bulletins/my19/sprinter-psm.pdf).

## Decoded signals

Use [vs30_canb_psm.dbc](vs30_canb_psm.dbc) for the main definitions. The table covers the powertrain, distance and navigation signals alongside the existing door, window, locking and handbrake messages.

| CAN ID | Contents |
| --- | --- |
| `0x098` | Higher-rate road speed in km/h |
| `0x0A1`, `0x0A3` | Left and right wheel speeds and directions |
| `0x0B1` | Engine RPM and observed operating phase |
| `0x122` | Supply voltage |
| `0x25E` | Fuel gauge in percent and litres |
| `0x2B9`, `0x42E` | Coolant temperature in °C, with a second fuel volume reading on `0x42E` |
| `0x309` | Total distance in km and road speed in km/h |
| `0x30B`, `0x3EF` | Local and UTC date and time respectively |
| `0x3ED`, `0x3F3` | GPS speed in m/s, course in degrees and fix status |

### Updating older decoders

- **Wheels** — `WheelSpeedLeft` (`0x0A1`) and `WheelSpeedRight` (`0x0A3`) replace the old rear and front message names. Each message contains `WheelSpeedFront` and `WheelMovingFront` at bits 16 and 30, then `WheelSpeedRear` and `WheelMovingRear` at bits 40 and 54. The original wheel scale gave about 3% less distance than integrated road speed on the test van. Use `VehicleSpeedFast` or `VehicleSpeed` for road speed.
- **Odometer** — `OdometerFrame` moved from `0x375` to `0x309`. The first three bytes are a little-endian count in tenths of a kilometre. Byte 3 changes independently. The old field changed with the wheels stopped.

Check the signal comments before using decoded values. Some decoders return scaled numbers for unavailable data. Reject raw 4095 for road speed and raw 65535 for each GPS motion field. Check the GPS fix and discard implausible jumps during reacquisition. Coolant can report 0 °C at key-off.

## PSM signal research

The [field guide](psm/README.md) covers validation and the [721-entry PSM receive catalog](psm/can_b_rx.csv). Load [experimental.dbc](psm/experimental.dbc) separately for unverified fields. Some arbitration IDs occur in both files.

## Usage

There are a bunch of tools out there to work with DBC files and parse CAN messages. Here's an example using the Python [cantools](https://pypi.org/project/cantools/) module.
```
  $ python3
  >>> import cantools
  >>> db = cantools.database.load_file('vs30_canb_psm.dbc')
  >>> db.decode_message(0x3a5, b"\x00\x10\x01\x00\x00\x00\x00\x00")
  {'SlidingDoorState': 'Closed'}
  >>>
```

With cantools installed, run `python -m unittest discover -s tests` from the repository root to check the layouts against synthetic payloads.

As I figure out more messages they will be added to the DBC. Contributions are welcome!
