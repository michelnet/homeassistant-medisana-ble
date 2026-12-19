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

## Test approaches and limitations

Choose the smallest test that resolves the open question. Synthetic fixtures and
an independent device capture answer different questions:

This project has automated packet and simulated GATT-session tests, real-radio
checks against ESP32 fixtures and user-confirmed VitaDock+ iOS tests of synthetic
blood-pressure and standard-PLX transfers. The Android app has not been tested
at runtime.

| Approach | What it checks | What it cannot establish |
| --- | --- | --- |
| Synthetic packet tests | Decoding, units, flags, optional fields and malformed input | Whether the actual device sends that layout |
| Simulated GATT sessions | Discovery/configuration, subscription/write order, record association, restoration and Home Assistant entities | Real Bluetooth transport or firmware timing |
| Replay of real device/app captures | Our implementation against an independently observed exchange with known expected results | All radio, firmware and reconnect behavior |
| Simulated BLE peripheral against the original app | Whether the app accepts the advertised identity, handshake and test measurements | Whether a physical Medisana device behaves identically, or our integration handles it |
| Real device with this integration | Transfer, values, users, sleep/reconnect and restart behavior for that model/firmware | Every other firmware, model or adapter |

### Recommended first step: captured exchanges

When an actual device is available, record one successful transfer with its app
or a BLE inspection tool. Capture the advertised fields, services and properties,
characteristic UUIDs, subscriptions, writes, indications/notifications and their
order. Note the displayed values/units independently. Use those as replay inputs
and expected outputs for our parser and session tests; do not derive both from
the same guessed decoder.

Android provides [Bluetooth HCI snoop logging and bug-report extraction](https://source.android.com/docs/core/connect/bluetooth/verifying_debugging).
Full captures can contain measurements, device identifiers and unrelated Bluetooth
traffic; keep them local and extract only the reviewed records needed for testing.
Record whether a fixture comes from a capture or is synthetic. An HCI capture
cannot simply be retransmitted unchanged as a new Bluetooth connection: extract
the application values and recreate the GATT sequence with current handles and
subscriptions.

### Testing the original Android or iOS app

The app normally acts as a BLE client. A test sender must act as the device's
peripheral/GATT server, advertise the identity the app expects, expose the right
characteristics and properties, respond to writes and send indications or
notifications after subscription. Authentication, time synchronization and
record-access commands may also need implementation. Sending a hex string to an
arbitrary app endpoint is not equivalent to this exchange.

For standard profiles, a configurable GATT server such as
[nRF Connect for Android](https://github.com/nordicsemi/Android-nRF-Connect/blob/main/documentation/README.md)
can be a simpler first prototype on a phone supporting peripheral mode. Connect
the manufacturer app on a second phone. More complicated command/response flows
need a programmable peripheral, for example an ESP32 or a suitable host Bluetooth
adapter. Use artificial readings in a separate test profile/account so the test
does not alter a person's real measurement history.

A fully virtual Android route is also possible: Google's
[Bumble Android support](https://google.github.io/bumble/platforms/android.html)
connects a virtual GATT peripheral to an Android Emulator through Netsim. Use the
current [`android-netsim` transport](https://google.github.io/bumble/transports/android_emulator.html),
not the obsolete `android-emulator` transport. This requires a compatible Android
emulator/system image, an installable app build, and a peripheral implementation
for the chosen protocol. It is a feasible test setup, not a completed VitaDock+
test in this project.

For the original iOS app, an iPhone with the installed app and a BLE test peripheral
is the practical route. A downloaded App Store device build cannot simply be
installed in the iOS Simulator; see Apple's
[Simulator installation guidance](https://developer.apple.com/library/archive/documentation/IDEs/Conceptual/iOS_Simulator_Guide/InteractingwiththeiOSSimulator/InteractingwiththeiOSSimulator.html).
Apple also notes [hardware-specific simulator limitations](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices).
A compatible simulator build and its Bluetooth facilities would need separate
verification. The successful iOS test below used an iPhone and an ESP32 fixture.

Compare the same independently specified readings through the app and through our
integration in separate sessions. App acceptance is useful corroboration, but
mark it as an app test against a simulated peripheral. Only an actual device
tested with Medisana BLE can establish that device's hardware confirmation here.

### ESP32 Bluetooth-proxy hardware as a test peripheral

The four ESP32 test setups below document experiments with local hardware.
The packages, supporting headers and scripts under `examples/esphome/` are
kept locally and are excluded from the repository and releases. The
[automated tests](#automated-simulation) run without these files.

An ordinary [ESPHome Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/)
provides Home Assistant with a remote Bluetooth adapter. An iPhone cannot use
that proxy as a simulated medical device. Its ESP32 hardware can additionally
host a [BLE server](https://esphome.io/components/esp32_ble_server/), however.

The local ESPHome package `blood-pressure-test.yaml` preserves three active proxy slots
and allocates a fourth connection for one test client. The configuration target
is ESPHome **2026.10.2**, ESP-IDF and an ESP32-S3. Check available memory and the
existing board/network settings before installing; retain the original firmware
for restoration. A firmware update restarts the proxy and interrupts its current
connections.

The package advertises **Medisana TEST**, service `1810`, an indication-only
measurement characteristic `2A35`, the feature characteristic, writable Current
Time, battery level and device information explicitly identifying a test fixture.
It simulates a standard blood-pressure profile, not a particular model or the
other device families. One mmHg transfer was accepted in VitaDock+ on iOS as
described below; that result does not validate all profiles or app versions.

ESPHome 2026.10.2's
[characteristic implementation](https://github.com/esphome/esphome/blob/2026.10.2/esphome/components/esp32_ble_server/ble_characteristic.cpp)
downgrades indications to unconfirmed notifications. The local `test_indication`
component instead sends confirmed ATT indications through ESP-IDF, waits for a
confirmation before another send and clears subscriptions on disconnect. It
does not modify the installed ESPHome library.

Run `python3 examples/esphome/tests/check_indications.py` with a host C++ compiler
to check subscription handling, confirmed sends, the outstanding-indication
guard, unrelated confirmations, transport errors and disconnect/reset behavior
against a stub transport. The ESPHome firmware build checks the real API types;
neither check replaces an over-the-air app test.

On 2026-11-15, this package was built and installed on an ESP32-S3 proxy running
ESPHome 2026.10.2. A macOS Bleak client discovered **Medisana TEST**, checked the
indication-only property, read feature/battery/model characteristics, wrote the
clock, subscribed and received both fixtures listed below. Both payloads decoded
to the independently specified values with this integration's parser. The
unarmed-send guard also passed, and arming was turned off afterwards. The ESPHome
API remained reachable with all three proxy slots available. This is an actual
radio test against a simulated peripheral; VitaDock+ acceptance and physical
Medisana devices were not tested in that session.
Repeat this check with
`python3 examples/esphome/tests/check_over_air.py --host <proxy-ip>` in an
environment with `bleak` installed and local Bluetooth access. The script uses
the ESPHome web server to operate the test controls, emits the two artificial
readings, checks their received values and turns arming off afterwards. Close
VitaDock+ before running it so the single test-client slot is available.

To use the package:

1. Keep the existing ESPHome configuration and its board, Wi-Fi, API and OTA
   settings. Add this YAML as a package. Set the substitution
   `ble_test_components_path` to the accompanying `components` directory,
   relative to the main configuration or as an absolute path. Validate and build
   with the pinned ESPHome version before updating the device.
2. On an iPhone near the ESP32, open VitaDock+ with a separate test profile and
   use its Bluetooth / **My devices** screen to add a Medisana blood-pressure
   device. The app can display a device-family label instead of the raw BLE
   name: not seeing the text **Medisana TEST** alone does not establish that
   discovery failed. The reviewed Android implementation identifies this family
   by service `1810`, and the shared device-list code receives a type and address.
   The successful iOS attempt used the **1872B** identity; this does not prove
   that the alternate name was necessary.
3. Open the ESP32's web interface and wait for **BP TEST connection** to show
   **Subscribed / ready**. Enable **BP TEST armed** and press **BP TEST send
   120-80 and finish**. It sends one synthetic reading, waits for its ATT
   confirmation and closes this BLE connection one second later. This models a
   device finishing its transfer, without restarting the proxy or closing other
   proxy connections. Arming turns off once the one-shot send starts.
   No readings are sent merely by connecting; arming also resets off at reboot.
4. Compare the displayed result with these independently specified values:

   | Button | Systolic / diastolic | MAP | Pulse | Raw user ID | Device timestamp |
   | --- | --- | --- | --- | --- | --- |
   | mmHg | 120 / 80 mmHg | 93 mmHg | 65 bpm | 1 | 2026-11-15 10:00:00 |
   | kPa | 16.0 / 10.7 kPa | 12.5 kPa | 72 bpm | 2 | 2026-11-15 10:01:00 |

   The app may convert units or map raw user IDs to profiles. These timestamps
   are fixed fixture values and deliberately ignore clock writes from the app.
   Check the ESPHome logs for subscription, send and client confirmation. ATT
   confirmation alone does not prove that the app stored or displayed a reading.
   The two unit-specific **BP TEST send** buttons keep the session open for
   manual testing. After the final reading is confirmed, use **BP TEST finish
   transfer** to close that session. It refuses to close while an indication
   is still awaiting confirmation.
5. Close the app and test the same sender with Medisana BLE using **another**
   Bluetooth adapter/proxy in range. The emitting ESP32 cannot connect to its own
   peripheral through its proxy. Turn off test arming when finished and restore
   the original firmware to remove the temporary peripheral.

For discovery troubleshooting, verify VitaDock+'s Bluetooth permission and keep
the app open near the ESP32. A generic BLE scanner should show **Medisana TEST**
with service `1810`. The web control **BP TEST advertised name** can switch only
the advertised name to the known identifier **1872B** to investigate a possible
name filter; the GATT information continues to identify a synthetic test fixture.
The successful iOS attempt used **1872B**, but the role of the name in the initial
discovery issue was not isolated. The name returns to **Medisana TEST** after
reboot. When repeating the radio check with
the alternate name, pass `--name 1872B` to `check_over_air.py`.
The alternate-name firmware was also installed and tested over real BLE on
2026-11-15: discovery and both fixture transfers passed with **1872B** selected,
then test arming was turned off.

**User-confirmed VitaDock+ iOS result, 2026-11-15:** the ESP32-S3 fixture used name
**1872B**, service `1810` and indication-only characteristic `2A35`. It sent
**120/80 mmHg, pulse 65, raw user ID 1**. The ESPHome log recorded an ATT
confirmation followed by a controlled peripheral disconnect. The user then
confirmed that synchronization finished and the test value was visible in
VitaDock+. Keeping the initial fixture connected had left synchronization
running; the reviewed shared app code processes its data queue on disconnection.
The one-shot control reproduces this end of transfer without restarting the proxy.

The iPhone/app versions, displayed timestamp and user mapping were not recorded.
The kPa fixture was checked with the Mac client only. Persistence across app
restart, other device families and physical Medisana devices were not established
by this iOS test. Test arming was off and all three proxy slots were available
afterwards.

### PM 100 / standard-PLX test peripheral

The local package `pulse-oximeter-test.yaml` is an
alternative package for the same ESP32-S3 setup. Select one test package at a
time. It advertises **PM100 TEST**, service `1822`, and exposes:

- `2A5F`: continuous SpO2/pulse notifications.
- `2A5E`: final spot-check indications with a timestamp.
- `2A60`: read-only features, with timestamp support and no record storage.
- Battery, writable Current Time and device information marking a test fixture.

These roles follow the
[Bluetooth SIG PLX service](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/PLXS_v1.0.1/out/en/index-en.html).
The reviewed Android app path subscribes to both measurement characteristics and
uses the spot-check payload for a record. No app implementation was copied.
This fixture represents a standard-PLX exchange, not all PM 100 firmware behavior.
It does not simulate the legacy PM 150 CDxx protocol.

Use VitaDock+'s pulse-oximeter device category; the app may show its own device
label instead of the advertising name. On the ESP32 web interface, wait for
**PLX TEST connection** to show **Spot ready** and allow the app to finish its
subscriptions. Enable **PLX TEST armed** and press one of:

| Button | SpO2 | Pulse | Spot-check timestamp |
| --- | --- | --- | --- |
| PLX TEST send 98-65 and finish | 98% | 65 bpm | 2026-11-15 10:15:00 |
| PLX TEST send 97-72 and finish | 97% | 72 bpm | 2026-11-15 10:16:00 |

Each action sends one continuous notification if subscribed, then a final
spot-check indication. After confirmation, it closes the test connection and
turns arming off. No values are emitted on connection alone. The fixed test
timestamps do not follow client clock writes. Optional status, amplitude index
and stored-record operations are intentionally absent.

With VitaDock+ closed, run
`python3 examples/esphome/tests/check_plx_over_air.py --host <proxy-ip>` using a
local Bluetooth adapter and `bleak`. It checks service-filtered discovery,
characteristic properties, features, battery/model information, both independent
fixtures, notifications and indications, the unarmed-send guard, reconnect and
peripheral-initiated completion. App display and physical hardware remain
separate validation steps.

On **2026-11-15**, the ESP32-S3 fixture passed both cases over real Bluetooth with
a macOS Bleak client: each continuous notification and timestamped spot-check
indication decoded to the independently specified values; the peripheral closed
each session and accepted a new connection for the second case. Feature/battery/
model reads, the unarmed-send guard and automatic disarming also passed. The
encrypted API remained reachable with three proxy slots available.

**User-confirmed VitaDock+ iOS result, 2026-11-15:** the user connected to the PLX
fixture, and its spot-check subscription was observed. One synthetic **98% SpO2,
pulse 65** transfer was triggered. ATT confirmation and the end of the connection
were logged; the user confirmed that both values were visible and synchronization
finished. The 97% / 72 bpm case was tested with the Mac client only. The iPhone
and app versions, displayed timestamp and persistence across app restart were
not recorded. This confirms the simulated standard-PLX exchange; no physical
PM 100 or legacy PM 150 hardware confirmation is implied. Test arming was off
and all three proxy slots were available afterwards.

### PM 150 / legacy-CDxx test peripheral

The local package `legacy-oximeter-test.yaml`
implements an artificial legacy PM 150 exchange, separate from standard PLX.
Select one fixture package at a time. It advertises **PM150T** and a
`ba11f08c-5f14-0b0d-…` service with a deliberately artificial identifier suffix.
The included Bluetooth-only identity header keeps this peripheral separate from
the earlier scale fixture while preserving Wi-Fi and factory addresses.
The six-byte test name and 128-bit service UUID fit together in the primary
legacy advertisement. The package explicitly includes the name there, so
discovery does not depend on receiving a later scan response. The earlier
**PM150 TEST** name was initially absent from advertisements observed by a Mac
scanner. Device information and controls continue to identify synthetic TEST data.

For an iPhone test, keep VitaDock+ in the foreground and place the phone close
to the ESP32 itself. The proxy's network connection does not extend this
peripheral's Bluetooth advertising to the Mac or the phone's location.

The client must subscribe to notifications on `CD01`, `CD02`, `CD03` and `CD04`,
then write `AA 55 04 B1 00 00 B5` to `CD20`. Premature and malformed commands do
not authorize a measurement. `CD20` additionally exposes notifications and a
generated CCCD: the reviewed iOS native path subscribes to this fifth endpoint
before writing the start command with a response. The Android/integration path
uses the four preceding subscriptions and a write without response. No invented
password, authentication response or
control-channel status is emitted. Uninterpreted packet bytes are zero-filled
placeholders; only the published saturation/pulse offsets are represented.

Wait for **PM150 TEST connection → Ready**, enable **PM150 TEST armed**, then
press **PM150 TEST send 98-65 and finish** or **PM150 TEST send 97-91 and finish**.
The fixture disarms and queues one 20-byte `CD04` notification, with SpO2/pulse at
zero-based offsets 3/4. It closes the test connection after one second.
Notifications have no ATT receipt acknowledgement; queued transmission alone
does not establish receipt or app acceptance. No device timestamp, quality flag
or pulse amplitude index is claimed.

With VitaDock+ closed, run
`python3 examples/esphome/tests/check_pm150_over_air.py --host <proxy-ip>` using
a local Bluetooth adapter and `bleak`. It checks all five endpoints, both fixed
measurements against the independent integration decoder, premature/malformed
start rejection, subscription and arming guards, reconnect and completion.
An app result and physical PM 150 hardware remain separate checks.

On **2026-11-15**, both corrected 20-byte fixtures passed over real Bluetooth
with a macOS Bleak client: **98% / 65 bpm** and **97% / 91 bpm**. The client checked
characteristic properties, model/battery reads, premature and malformed start
rejection, a fresh accepted start after subscriptions, unarmed-send rejection,
exact payload bytes, decoder values, reconnect and peripheral completion. Arming
was off afterwards and all three proxy connection slots remained available.
The host transport tests cover explicit notification mode without inventing ATT
acknowledgements, and cancellation of delayed closes before a new connection.
All four fixture configurations validated and 49 focused integration tests passed.

**VitaDock+ iPad-app attempt on an Apple Silicon Mac, 2026-11-15:** version
**2.9.42**, build **1**, was tested through the **Pulsoximeter** setup category.
Bluetooth access was enabled in macOS privacy settings. The app did not complete
the fixture handshake and ultimately displayed that the current device did not
support Bluetooth Low Energy. The independent macOS BLE client did work, so this
message is recorded as an app/environment limitation, not absence of Bluetooth
hardware. No PM150 reading was sent by the guarded app probe and no PM150 value
was confirmed in this app session.

**iPhone discovery check, 2026-11-15:** the user confirmed that **PM150T** was
visible in nRF Connect near the ESP32, but VitaDock+ **2.9.42** still found no
device through its generic **Pulsoximeter** setup category. The guarded probe
observed no notification subscriptions or accepted start command and sent no
measurement. It finished disconnected with arming off. Brief BLE connections
without subscriptions were observed; their client identity was not established.

Static inspection of the locally installed iOS **2.9.42**, build **1**, explains
a likely discovery limitation: the current setup screen calls the newer BLE
helper, whose scan selection maps both oximeter types `5` and `12` to the standard
PLX service **`1822`**. The fixture advertises the separate legacy **`BA11…`**
service. The older native driver can classify that prefix and perform the CDxx
exchange, but its presence in the binary does not establish that this setup
screen reaches it. The remembered-device scan also routes these types through
the newer helper. The phone's matching version and the independent scanner
result are consistent with this explanation; no iPhone runtime trace was taken.
This result concerns the legacy fixture and this app path, not every physical
PM 150 revision. VitaDock+ acceptance remains unconfirmed.

The final radio check covers both the four-subscription/write-without-response
sequence and the iOS-style fifth `CD20` subscription/write-with-response sequence.
The fifth endpoint requirement was found by inspecting the locally installed
app's native GATT setup; no app code or control-response payload was copied.
Touch Alternatives were temporarily enabled with user approval for navigation
and restored to off afterwards. PM150 acceptance in VitaDock+ remains open;
neither this attempt nor the radio fixtures confirms physical hardware support.

### Classic BS scale test peripheral

The local package `classic-scale-test.yaml` models the
classic `78B2` exchange used by the BS 410/414/430/440/444 family. Use it instead of
the other test packages. The clock origin is **2010** for this fixture; it does
not establish all real models' clock variants. The advertised name is the
artificial identifier **0202B6000000000001**, following the prefix/name shape in
the [BS440 reference configuration](https://github.com/keptenkurk/BS440/blob/master/BS440.example.ini).
Device information and web controls explicitly mark the fixture as a test.

The local package also includes `classic_scale_identity.h`. At
boot it assigns a separate, locally administered Bluetooth interface address
before the controller starts. The Wi-Fi interface and factory addresses are
preserved. Add the scale as a new device after switching from another fixture;
an existing app entry may still refer to the previous Bluetooth identity. On the
ESP32-S3, the changed Bluetooth address, unchanged Wi-Fi address, forwarded raw
advertisements and three available proxy connection slots were verified. Restoring
the original firmware restores the original Bluetooth identity.

It exposes read-only `8A20`, profile indications on `8A82`, weight indications on
`8A21`, body-context indications on `8A22`, and a writable command endpoint `8A81`.
The feature value is a readable placeholder, not a captured feature bitfield from
a physical model. A five-byte `02` clock/download command enables the transfer;
other commands are logged by length and ignored. No readings are sent merely by
connecting or setting the clock.

Wait for **SCALE TEST connection → Ready**, then enable **SCALE TEST armed** and
press the matching **SCALE TEST send … and finish** button. The sender disarms
immediately, sends a 20-byte profile, a 19-byte weight packet and a 19-byte body
context, waiting for each ATT confirmation before the next packet. It closes the
test connection after the final confirmation. Missing acknowledgements stop the
sequence. Weight uses IEEE 11073 FLOAT with exponent -2; body values use SFLOAT.
The timestamps remain fixed despite clock writes.
The app concatenates these packets: its 38-byte measurement record expects body
flags at offset 19. Keeping the same total length with 20/18-byte measurement
packets passed the characteristic-based HA decoder but produced zero composition
values in the app. The fixture check now also verifies the concatenated layout.

| Test case | Weight | Fat / water / muscle | Bone | BMR | Profile | Derived BMI | Timestamp UTC |
| --- | --- | --- | --- | --- | --- | --- | --- |
| User 1 | 78.2 kg | 22 / 55 / 40% | 3.0 kg | 1700 kcal | Male, 40 years, 180 cm | 24.1 | 2026-11-15 11:00 |
| User 2 | 65.4 kg | 25 / 50 / 35% | 2.5 kg | 1450 kcal | Female, 35 years, 170 cm | 22.6 | 2026-11-15 11:01 |

These are predefined artificial values; no impedance measurements or proprietary
body-composition algorithm are simulated. Use a separate test profile in VitaDock+.
The app can ask to reconcile scale-user, gender and height settings. Review that
dialog before accepting changes to an existing app profile.

Run `python3 examples/esphome/tests/check_scale_over_air.py --fixtures-only` to
check both fixture layouts, app-compatible FLOAT encoding and the integration's
merged decoding without a device. With VitaDock+ closed, add `--host <proxy-ip>`
to check actual radio transfer. On **2026-11-15**, both users passed over BLE with
a macOS client: all three ordered indications, composition/BMI, fresh clock
requirements, rejection of a malformed clock command, the unarmed-send guard,
both subscription orders used by app/integration, reconnect and transfer completion.
The previous blood-pressure and PLX configurations also still validate after
enabling multiple indication-helper instances.

The original generic name **BS CLASSIC TEST** was visible in a service-filtered
Mac scan, but the user's VitaDock+ synchronization attempt did not reach an active
scale connection or complete its subscriptions/clock command. No app measurement
was sent in that attempt. Adding a fresh device with the reference-shaped name and
separate Bluetooth identity also timed out without an observed handshake from
the iPhone. An iPhone result remains unconfirmed.

**Observed VitaDock+ iPad-app result on an Apple Silicon Mac, 2026-11-15:** version
**2.9.42**, build **1**, connected through the **Körperanalysewaage** setup entry.
All three subscriptions and the clock command were observed. The initial layout
displayed **78.2 kg** and completed synchronization after the user approved
adopting the artificial height in the test profile, but composition was zero.
After correcting the measurement split to 19/19 bytes, the app displayed the
second artificial case, **65.4 kg, 25.0% body fat and 35.0% muscle mass**, with
**Daten erfolgreich synchronisiert**. Both corrected cases also passed the
independent macOS BLE check, including composition/BMI and connection guards.

Only the weight, fat and muscle values above were visually checked in the app.
Its displayed measurement time followed the test session rather than the fixed
fixture timestamp; timestamp handling needs a separate app check. App display of
water, bone mass and BMR, restart persistence and an isolated second-user app
mapping were not established. Close VitaDock+ during the independent radio check:
another active app connection can interfere with discovery and reconnect checks.
The sender was disarmed after testing and all three proxy slots were available.
This validates a synthetic exchange with the iPad app on macOS, not physical
BS-model compatibility or an iPhone result.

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
profiles introduced in 1.1.0 and the additions in 1.2.0 have simulated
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
- **BW 300 / BU 530 / BU 540 / BU A52 / SL 100 connect:**
  [Tensana](https://www.tensana.app/en/faq/bluetooth-ble.html) lists these models as
  successfully tested with the standard blood-pressure GATT profile. They are
  additional candidates for our existing driver, without a hardware test here.
  Check advertisement matching, optional fields, pairing and repeated transfers.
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
- **MediTouch 2 connect dual:** this review found no concrete independent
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
