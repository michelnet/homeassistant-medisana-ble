# Testing Medisana BLE

Only direct BLE measurement transfer is in scope. Use a Home Assistant Bluetooth
adapter or Bluetooth proxy. Devices that expose BLE solely for WLAN setup are
excluded; WLAN and cloud data transfer are not part of this project.

## Automated simulation

Create the development environment described in the [README](../README.md) using
Python 3.14.2 or newer. The official `pytest-homeassistant[bluetooth]` package
provides fixtures and Bluetooth test dependencies for Home Assistant 2026.11.1.
Then run the complete suite:

```sh
.venv/bin/python -m pytest
.venv/bin/ruff check .
.venv/bin/ruff format --check .
```

Tests exercise protocol parsing, Home Assistant discovery and configuration,
connection sessions, sensor values and restored state. Bluetooth communication is
simulated. Test packets are synthetic inputs, not recordings of a person's
measurements. Passing tests do not verify radio range, pairing behavior or
physical device transmission timing.

The focused end-to-end tests can be run with:

```sh
.venv/bin/python -m pytest tests/test_end_to_end.py tests/test_profile_sessions.py -v
```

These use Home Assistant's discovery matching, configuration entries, coordinator
and sensor platform with a simulated Bluetooth transport.

## Marketplace installation and migration

On Home Assistant 2026.11 or newer, check the distribution separately from the
simulated Bluetooth tests:

1. Open **Settings → Marketplace**, accept its first-use notice and add
   `https://github.com/michelnet/homeassistant-medisana-ble` using **Add from link**.
   Connect GitHub if requested and select **Integration** if a type is needed.
2. Install **Medisana BLE**. Follow any restart prompt, then verify that
   **Medisana BLE** appears under **Settings → Devices & services → Add integration**.
3. Complete the physical-device checks below.
4. For an installation upgraded from HACS, confirm that Medisana BLE remains
   installed and its custom repository and update entity have migrated. Existing
   device configuration and entity IDs should be preserved without reinstallation.
5. Install an available integration update through the Marketplace and restart
   Home Assistant. Confirm that the configured devices and retained readings
   remain available.

The repository must retain `hacs.json` at its root and the complete integration
under `custom_components/medisana_ble`, including its versioned manifest,
translations and `brand` images. The existing `hacs/action` and Hassfest CI jobs
validate publisher requirements; the Marketplace performs its own checks during
installation. See the [official validation reference](https://contributors.home-assistant.io/marketplace/reference/validation/).

## Physical device checks

The original profiles have completed successful Home Assistant hardware tests:

- **BU-570 / BU 570 connect:** automatic discovery, setup and blood-pressure
  measurement transfer were successful.
- **TM 750 connect:** automatic discovery as `TS42B`, setup and temperature
  measurement transfer were successful.

These results validate the listed models. They do not establish compatibility
with other Medisana devices. The new classic scale, pulse-oximeter and glucose
profiles introduced in 1.1.0 and the additions prepared for 1.2.0 have simulated
validation in our own tests. The [compatibility table](../README.md#device-compatibility)
lists additional user reports, including BS 414 and BU 572 connect.
The following checklist can be used to repeat the
physical tests on another Home Assistant installation:

1. Check the Home Assistant version (2026.9.0 or newer), install the component
   using the README instructions, and restart Home Assistant if newly installed.
2. Confirm that a Home Assistant Bluetooth adapter is available. Close VitaDock+
   and make sure no other integration is connected to the device.
3. Wake the device and start its measurement or Bluetooth transfer. Check
   **Settings → Devices & services** for its discovery card and confirm it.
   If missing, try **Add integration → Medisana BLE → Find a nearby device**. For
   manual setup, enter its Bluetooth address and select the correct device type.
4. Check the sensors for the selected device type:
   - **Blood pressure:** compare systolic pressure, diastolic pressure and pulse
     with the monitor. Check the timestamp and user ID when transmitted.
   - **Thermometer:** compare the temperature with the device in the same unit.
     Check the timestamp and `temperature_type` attribute when available.
5. Check battery level and device information when the device supplies them.
6. Let the device disconnect. Its last values should stay visible. Start another
   measurement or transfer and verify that the values and reception time update.
7. Restart Home Assistant while the device is asleep. Previous readings should
   restore, then update again on the next transfer.
8. For a blood pressure or scale user filter, check the received user ID before
   selecting it. A filter change should clear old readings until a matching
   record arrives. Thermometers should offer no user filter.

For a blood pressure model that needs time synchronization, enable
**Configure → Synchronize device clock**. Check that the device exposes writable
Current Time 2A2B, receives the correct local time and continues sending 2A35
measurements. This option is disabled by default; a missing or read-only time
characteristic must not prevent measurement reception.

For a **classic scale**, choose **2010** for BS 410/414/444 or **1970** for
BS 430/440 during setup. Confirm that the weighing timestamp is
correct. The clock is set before stored records are requested. Stand on the scale
until it recognizes a user slot and completes body analysis; guest weighings may
contain only weight. The connection starts after a configurable delay (12 seconds
by default); allow about 15–20 seconds after weighing. Compare weight, fat, water,
muscle, bone mass and basal metabolism with the scale/app. BMI requires a
transmitted height. Test two users and confirm composition is not carried into a
different weighing that supplies weight only. Repeat with the scale's saved
readings arriving in another order.

For a **standard PM 100 connect / PLX oximeter**, verify service 1822 and either
2A5E or 2A5F. Compare oxygen saturation and pulse with the display; test optional
pulse amplitude index when available. Check the `measurement_type`,
`measurement_status` and `device_sensor_status` attributes. Device-marked invalid,
unavailable, demonstration/testing readings must not become normal numeric values.
For an **older PM 150 connect**, use nearby-device search or manual setup and
select Pulse oximeter. Confirm its variable `ba11f08c-5f14-0b0d-…` service exposes
CD01/CD02/CD03/CD04 notifications and writable CD20. All subscriptions must finish
before the seven-byte start command is sent. Compare saturation and pulse over
several wakeups. Control acknowledgements must never create measurements. The
experimental legacy path supplies no device timestamp or decoded quality flags.
Its device-specific service UUID suffix must be redacted in diagnostics.

For a **MediTouch 2 connect / dual protocol candidate**, verify service 1808 and
measurement 2A18; check optional 2A34 context and 2A52 RACP. Model and firmware
compatibility still need physical validation. Check concentration and native
units, device timestamps, sequence number and meal marker against the meter/app.
Test automatic transfer without RACP if the device uses it. RACP requests report
stored records without deleting them; authentication requirements can prevent
stored-record retrieval. A context packet for a different sequence must not be
joined to the reading. Fault-marked and control-solution values remain unknown.
The driver carries the time offset during each session and orders records by
sequence number rather than a possibly adjusted device clock.

Older records cannot overwrite newer device timestamps within the same running
integration for pressure, temperature and scales; glucose uses sequence numbers.
After a restart, restored blood-pressure data also prevents the exact
same or older stored records from being accepted again. Different records sharing
a device timestamp remain valid. The integration does not import a complete device
history into Recorder using its original timestamps.

## External evidence and remaining checks

External sources reviewed on **2026-11-15**, with user reports added in
December 2026. A report in another integration establishes what
worked there, with its own connection handling and device firmware. The README
therefore keeps external evidence separate from validation of this integration.

- **BU 572 connect** — [Issue #4](https://github.com/michelnet/homeassistant-medisana-ble/issues/4)
  confirms reception on firmware 1.2 with the parser fix, pairing and clock sync
  after subscription. The synthetic test covers the reported 19-byte `2A35`
  layout with flags `0x5E`. Compare readings with the display and check repeated
  transfers and both users. [Jagula's integration](https://github.com/jagula/home-assistant-medisana-bu572#getestet)
  reports raw user IDs 0 and 1 and sets the clock before subscription.
- **BU 546 / BU 575 connect:** [Rudertier's supported-device list](https://github.com/Rudertier/medisana_blood_pressure#readme)
  reports both models tested, and a [BU 575 user report](https://github.com/Rudertier/medisana_blood_pressure/issues/9)
  describes successful repeated transfers with a nearby ESP32 proxy. The external
  endpoint and flag layout match the standard driver; radio and retry behavior
  still need validation here.
- **BW 360 connect:** [bkbilly/medisanabp_ble PR 12](https://github.com/bkbilly/medisanabp_ble/pull/12)
  documents a physical two-user device, `1810`/`2A35`, writable Current Time and
  records replayed oldest first, grouped by user. Its real-device test uses HA
  2026.9.4 and an ESPHome proxy. The report applies to the proposed branch, which
  was open when reviewed. This driver's bounded sessions, user filter and timestamp
  ordering address the same mechanisms but do not substitute for a hardware test.
- **BU 580 connect:** a [positive report](https://github.com/bkbilly/medisanabp_ble/issues/4#issuecomment-2582846944)
  coexists with [repeat synchronization failures](https://github.com/bkbilly/medisanabp_ble/issues/6).
  Treat this as evidence of BLE measurement transfer, not reliable repeated
  operation. Test several wakeups and a multi-record memory transfer here.
- **BS 414** — [Issue #3](https://github.com/michelnet/homeassistant-medisana-ble/issues/3)
  confirms operation with the **2010** clock origin. The report does not list
  individual measurements or describe user assignment.
- **BS 410 / 430 / 440 / 444:** the [BS 410 debugging thread](https://github.com/keptenkurk/BS440/issues/56#issuecomment-311601018),
  [BS 444 owner confirmation](https://github.com/keptenkurk/BS440/issues/40#issuecomment-280841093),
  [original BS440 implementation](https://github.com/keptenkurk/BS440#readme) and
  [ESPHome support list](https://github.com/bwynants/weegschaal#support) document
  these models at different evidence levels. The characteristic family matches
  `78B2` with `8A21`/`8A22`/`8A81`/`8A82`. Check clock origin, address handling,
  timing, packet markers and user assignment for each model. In particular,
  external implementations infer clock variants differently; validate BS 440
  timestamps against the device rather than relying on its model name alone.
- **BS 550:** [issue 22](https://github.com/bwynants/weegschaal/issues/22)
  reports successful operation after setting up a recognized scale user. It also
  documents unassigned user ID 255. The decoder now accepts it as an unassigned
  weight and ignores its composition fields. Assigned scale IDs remain 0–8;
  personal groups are created only for 1–8. Physical validation is still pending.
- **BSA 45:** [issue 103](https://github.com/keptenkurk/BS440/issues/103)
  reports working operation using BS 444 settings, a three-second connection
  timeout and more attempts. Configurable per-attempt timeout and retry count
  now allow 3 seconds / 10 attempts. The scale's separate pre-connect delay still
  applies. The report remains conditional until repeated hardware tests here.
- **BSA 41 connect:** [openScale issue 851](https://github.com/oliexdev/openScale/issues/851)
  reports successful use through the BS 44x family handler. It does not include a
  packet capture establishing compatibility with this parser; keep the model a
  candidate here.
- **PM 100 connect:** [frankhommers' tested-device list](https://github.com/frankhommers/ha-pulse-oximeter#tested-devices)
  identifies ChoiceMMed MD300C208S and the standard PLX profile. Its endpoints and
  SFLOAT field layout match the implemented profile. The report does not cover
  the separate legacy PM 150 CDxx path.
- **BUA 52 and MediTouch 2 connect dual:** this review found no concrete independent
  working report. The [Gluko-Smart source](https://github.com/KathrinKollegger/Gluko-Smart-App/blob/master/app/src/main/java/com/example/gluko_smart/GlobalVariable.java)
  names MediTouch 2 and the standard glucose endpoints; it does not establish a
  tested connect/dual variant or a complete successful measurement exchange.

- **BU 550 and PM 150 connect:** the
  [2019 AIIT paper](https://eprints.uklo.edu.mk/id/eprint/2338/1/AIIT2019_ProceedingsFinal_Optimizing%20Bluetooth%20Communication.pdf)
  reports independent direct BLE measurements. The BU 550 standard endpoint is
  already supported; PM 150 now has an experimental CDxx implementation.
  [Protocol research](PROTOCOL_RESEARCH.md) records app cross-checks, source
  handling and unresolved older tracker/Lefu families.

No external GPL, noncommercial or unlicensed implementation was added. The
classic scale adaptation retains its existing MIT provenance; the legacy decoder
uses independently implemented protocol facts.

## User groups, retention, events and diagnostics

The focused tests are in `test_history_users_diagnostics.py` and
`test_legacy_oximeter.py`; transport and packets are simulated.

1. Enable separate user sensors on a blood-pressure device or scale. Send records
   for two users in both date orders. The main group obeys its configured filter;
   each user group keeps its own latest reading. Confirm raw ID 0 for supported
   blood-pressure monitors without translating it to display user 1.
2. For a BS 550 guest record (raw 255), confirm weight with unknown user ID and no
   composition/BMI or personal child device. Verify that a subsequent assigned
   record is not contaminated by the guest record.
3. Restart/reload and verify per-user groups restore independently, also with
   retention disabled or their last record outside the history limit.
4. Set a small history limit. Replay older and newer records and confirm retention
   keeps the newest device times. Download CSV as an administrator; original
   measurement times, reception times, units and other-user records must remain
   distinct. A non-administrator must receive an authorization error.
5. Set retention to zero and confirm the previous integration history is removed;
   Recorder remains independent. Removing the integration entry must also remove
   its private record store. No public `/config/www` CSV file is created.
6. Listen for `medisana_ble_measurement`. Repeated timestamped records already in
   retained history should not fire again. Scale body/profile enrichment uses the
   same record ID with `updated: true`. Thermometer indications remain separate
   even with identical values, device times and reception times.
7. Tune timeout/attempts and confirm actual connection attempts honor the timeout,
   rather than merely passing it to a connector that overrides it. Pairing is
   opt-in; unsupported adapters must produce an error category and allow cleanup.
8. Download diagnostics before and after a connection. Check firmware, GATT
   endpoints and connection counters. Confirm no raw measurements, MAC, serial
   number or device-specific legacy service suffix is present.

## Reporting a result

Open a [device confirmation issue](https://github.com/michelnet/homeassistant-medisana-ble/issues/new?title=Device%20confirmation%3A%20MODEL)
after checking a physical device with this integration. Replace `MODEL` in the
title with its exact model name and copy this template into the issue:

```text
Device model / article number / country variant:
Device firmware (if available):
Home Assistant version:
Medisana BLE version:
Bluetooth adapter model or proxy model/firmware:
Setup: automatic discovery / nearby-device search / manual address
Settings changed: user filter, separate users, scale clock/delay, timeout, pairing, clock sync
Values and units match device display: yes / partly / no
Device timestamp: correct / incorrect / not supplied / not tested
New readings transfer after sleep on repeated attempts: yes / no / not tested
Values restore and new transfers work after HA restart: yes / no / not tested
Other features checked: users, composition, battery, history, CSV, events
Failures, limitations or workarounds:
```

Record only the functions actually checked. A successful discovery or connection
does not confirm measurement transfer, and one working sensor does not confirm
every optional feature. An unsuccessful or partial test is useful too: describe
whether values never arrived or stopped updating after the first transfer.

For a newly tested profile, include service/characteristic UUIDs if available
from diagnostics, with device identifiers removed. Review any attachment before
posting; personal health values, MAC addresses and serial numbers are not needed.
Models with Lefu BLE or other BLE packet layouts should remain unconfirmed until
their direct measurement format has been established. A device with BLE used
only for WLAN setup must be excluded rather than added as a future measurement
driver candidate.

For a failed test, enable debug logging from the integration's menu, repeat the
transfer, then disable debug logging to collect the log. Inspect logs before
sharing them and omit passwords, access tokens and measurements you do not wish
to share.
