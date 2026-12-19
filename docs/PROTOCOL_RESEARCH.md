# Medisana BLE protocol research

Reviewed on **2026-11-15**. This report distinguishes protocol evidence from a
physical test of this integration. Only direct BLE measurement transfer is in
scope. It does not establish compatibility for every product carrying the same
model name.

## Results used in the implementation

| Device / family | Evidence | Result in this integration | Remaining validation |
| --- | --- | --- | --- |
| BU 550 connect | [Tanaskoska et al., AIIT 2019, pp. 55–57](https://eprints.uklo.edu.mk/id/eprint/2338/1/AIIT2019_ProceedingsFinal_Optimizing%20Bluetooth%20Communication.pdf) reports direct measurements through `1810`/`2A35` | Covered by the existing standard blood-pressure driver; compatibility table extended | Actual device/firmware test here |
| PM 150 connect, legacy BLE | The same paper describes the proprietary service, multiple notifications, start command and saturation/pulse; VitaDock+ independently confirms offsets and initialization | New experimental CDxx path, separate from SIG PLX | Real GATT capture and repeated transfers here; undocumented vendor fields/status remain undecoded |
| BU 572 connect | [jagula's tested integration](https://github.com/jagula/home-assistant-medisana-bu572#getestet) uses pairing and a time write before measurement subscription | Optional pairing and clock-before-notifications settings | Actual adapter/backend pairing and device behavior |
| BS 550 | [weegschaal issue 22](https://github.com/bwynants/weegschaal/issues/22) contains a working report and guest ID 255 | Guest weight retained with no assigned user; composition placeholders ignored | Device/firmware test here |
| BSA 45 | [BS440 issue 103](https://github.com/keptenkurk/BS440/issues/103) reports success with BS 444 settings, three-second timeout and more attempts | Configurable timeout and attempts; setting 3 seconds / 10 attempts reproduces those choices | Conditional report; clock and repeated transfers here |
| BSA 41 | [openScale issue 851](https://github.com/oliexdev/openScale/issues/851) reports operation with its BS 44x handler | Existing classic profile remains available | No independently captured packets were found; model remains a candidate |
| MediTouch 2 | AIIT 2019 reports a BLE device using the standard glucose endpoints; [Gluko-Smart](https://github.com/KathrinKollegger/Gluko-Smart-App/blob/master/app/src/main/java/com/example/gluko_smart/GlobalVariable.java) names that family | Existing standard glucose implementation | Exact connect/dual variants and successful transfers here remain unverified |

The blood-pressure and classic scale changes also retain older downloaded records
and records for other users in a bounded local history. Separate user entities do
not depend on the main sensor's global newest timestamp.

## Additional standard-profile candidates

[Tensana's Bluetooth documentation](https://www.tensana.app/en/faq/bluetooth-ble.html)
reports successful standard-GATT tests for **BW 300 connect, BU 530 connect,
BU 540 connect, BU A52 connect and SL 100 connect**, as well as several models
already listed here. This is external app interoperability evidence. No test of
those five models with Medisana BLE is claimed. Their exact advertisements,
firmware, user IDs and pairing requirements remain to be checked; `1810` is the
expected standard blood-pressure service, not a newly captured endpoint dump.

The existing standard driver is the first implementation to try. Adding a model
name to the README does not add a new driver or establish hardware support.
Earlier notes that no independent BU A52 report had been found are superseded
by this source.

## Legacy PM 150 facts

The legacy service starts with `ba11f08c-5f14-0b0d-`; its remaining UUID contains a
device-specific identifier and must not be published in diagnostics. The five
characteristics use the Bluetooth base UUID:

| Endpoint | Role implemented |
| --- | --- |
| `CD01`, `CD02`, `CD03` | Sequentially enable control notifications; contents are not interpreted as measurements |
| `CD04` | Measurement notification; zero-based byte 3 is saturation and byte 4 is pulse |
| `CD20` | Write `AA 55 04 B1 00 00 B5` after notification subscriptions complete |

The paper has ambiguous endpoint wording for the write. VitaDock+'s Java bridge
explicitly writes to `CD20`; its native command selection confirms the seven-byte
command for device type `OXYMETER`. The native measurement constructor reads
unsigned bytes at offsets 3 and 4. No app implementation was copied into this
project. The independent decoder accepts 5–20-byte GATT values, leaves unverified
vendor fields uninterpreted and publishes no invented device timestamp or quality
flags. A full service/characteristic check gates the start command.

The service prefix cannot be represented by Home Assistant's exact service-UUID
manifest matcher. Nearby-device selection can classify the variable UUID, and
manual address setup is supported. This path does not introduce a broad Bluetooth
matcher that would discover arbitrary nearby devices. Advertised names containing
`Sugar` are excluded from legacy-oximeter classification, matching the app's
explicit distinction for a different device family sharing this UUID prefix.

The locally installed VitaDock+ **2.9.42** iPad app's retained native iOS driver additionally
requests a notification subscription on `CD20` before its start write with a
response. The independent ESP32 fixture exposes this optional fifth CCCD while
retaining the four-subscription/write-without-response path. Both synthetic
measurement cases passed over real BLE with a Mac client. The Mac app attempt
itself reported Bluetooth Low Energy unsupported and did not complete the
handshake, so app acceptance and real-device behavior remain unconfirmed. See
the [PM150 test and limitations](TESTING.md#pm-150--legacy-cdxx-test-peripheral).

Inspection of the current iOS setup entry point found a separate limitation:
the generic oximeter setup calls the newer BLE helper, which selects standard
PLX service `1822` for both oximeter types `5` and `12`. The retained legacy
driver's `BA11…` recognition and CDxx initialization therefore do not prove it
is reachable through that setup flow. An iPhone running **2.9.42** saw the fixture
in nRF Connect but not in VitaDock+; no complete app handshake or synthetic
measurement occurred. This supports a discovery-path limitation without
establishing behavior for every physical PM 150 revision.

## Android analysis provenance

Static analysis used **VitaDock+ 2.9.42**, Android package
`de.medisana.vitadockplus`, version code **188**, retrieved on **2026-11-15**.
The installation bundle came from the
[APKPure download page](https://apkpure.net/vitadock-for-connect-devices/de.medisana.vitadockplus/download),
a third-party mirror. It was not downloaded directly from Google Play and was
not installed or run. The
[official Play listing](https://play.google.com/store/apps/details?id=de.medisana.vitadockplus)
identifies the application.

- XAPK SHA-256: `a606f8472ab9d040a5eb890ccbc9b164c790fa6575d39fc029bbaf37924de404`
- Base APK SHA-256: `368dfa744e4deafd7f81d4bfa8f63a8a4c76f140e13c5c1265dc37c6bff3f22f`
- ARM64 APK SHA-256: `06649adc2ef546eb1f6de4c0dc98542222f39dd662a97e0b423d302ef2cad46c`
- Base/ARM64 APK signatures: verified v2/v3 with Android's `apksigner`.
- Signing certificate SHA-256: `5822511878b0d3fef8340bedbf9de5d4b24750aa31c960b7f2fb04d61217fde7`
- Certificate subject: `O=Medisana, CN=Marc Ernst`.

[JADX 1.5.6](https://github.com/skylot/jadx/releases/tag/v1.5.6) was used for
selected BLE Java classes. [Cpp2IL pre-release 21](https://github.com/SamboyCoding/Cpp2IL/releases/tag/2022.1.0-pre-release.21)
parsed native IL2CPP metadata version 39 / Unity 6000.4.0b11. Targeted ARM64
inspection checked command selection and measurement offsets. Native algorithms,
SDKs, credentials and unrelated application behavior are not incorporated.
The installation files, decompiled classes and disassembly stay outside this
repository in the temporary research directory.

## Additional devices investigated

| Family | Findings | Why no new driver is claimed |
| --- | --- | --- |
| ViFit connect / MX3, ViFit Touch | App paths use `FFF0` with `FFF6`/`FFF7`, multi-step commands and per-day data. [Medisana's setup guide](https://medisana.zendesk.com/hc/en-us/articles/204084792-First-linking-via-Bluetooth-with-VitaDock-App) confirms BLE pairing for MX3 | Complete read-only handshake, packet/time semantics and real captures still need validation; the app also contains history-deletion commands, which were not adopted |
| Transtek tracker family | App path uses `7801`, `8A11`, `8A81`/`8A82` | Exact retail-model mapping and complete framing are not established |
| ViFit Run | [Official manual](https://cloud.vitadock.com/doc/download/79492_ViFit_Run_24lgs_WEB_V1_3_2021_10_13.pdf) confirms BLE; the app uses a separate multi-command flow | Device-specific command/response sequencing still needs validation; it cannot use the standard blood-pressure or scale parser |
| BP Watch | Separate app driver and native watch-data conversion | Retail-model mapping, framing and clock behavior remain unverified |
| BS 850 / Lefu 8-point family | Native app exposes `FFF0`, write `FFF1`, additional `FFF2` and notify `FFF4`; live `CF`, plaintext `BE` and encrypted `DF` paths. Body composition calls a native SDK; its failure codes include an invalid license key | No verified device capture or complete independent implementation here. Characteristic UUIDs alone do not establish final weight, user and unit semantics. The SDK/body-composition algorithm is not copied |
| Yolanda WLAN setup | App path shares advertisement `78B2`, name starting `000000`, and configuration endpoints `FFF0`/`FFF1`/`FFF2` | This path configures WLAN and does not demonstrate direct BLE measurement transfer; excluded from project scope |
| Other current BS models | Product naming or an app's device list alone does not establish packet compatibility | Remain unconfirmed until model-specific direct BLE measurements are established |

The BSA 41 report is useful family evidence but contains no raw capture. Likewise,
[openScale issue 1555](https://github.com/oliexdev/openScale/issues/1555) contains
suggested impedance decoding and an eventual working report, but it does not
establish a verified packet definition suitable for adopting those field offsets.
No estimated body-composition formula is substituted for a manufacturer's result.

## Runtime app cross-check

On 2026-11-15, an ESP32-S3 test peripheral sent a synthetic standard blood-pressure
record (**120/80 mmHg, pulse 65**) to VitaDock+ on iOS. ATT receipt and a controlled
end-of-transfer disconnect were logged; the user confirmed completed
synchronization and the visible test value. This corroborates that one simulated
exchange, not a physical model. A second ESP32 fixture implementing standard PLX
(`1822`, `2A5F` notifications and `2A5E` indications) sent **98% SpO2, pulse 65**;
the user also confirmed the displayed values and completed synchronization in
VitaDock+ on iOS. Both PLX test cases (98/65 and 97/72), reconnect and transfer
completion were independently checked over real BLE with a Mac client and this
integration's parser. The classic `78B2` scale fixture was also accepted by
VitaDock+ **2.9.42's iPad app running on an Apple Silicon Mac**: **65.4 kg, 25.0%
fat and 35.0% muscle** were visible with completed synchronization. This exposed
an app-specific framing requirement: a 20-byte profile followed by 19-byte weight
and 19-byte body packets, with body flags at offset 19 of the concatenated
38-byte record. Characteristic-by-characteristic HA decoding alone had missed
the misplaced padding. An iPhone scale result, the app's timestamp handling and
physical device firmware remain separate validation targets. See the
[test setup, result and limits](TESTING.md#esp32-bluetooth-proxy-hardware-as-a-test-peripheral).

## Source handling

The integration remains MIT licensed. Its existing classic scale adaptation
preserves the original MIT notice in
[THIRD_PARTY_NOTICES.txt](../custom_components/medisana_ble/THIRD_PARTY_NOTICES.txt).
The new PM 150 decoder and connection/history features are independently written.
GPL, noncommercial, unlicensed and proprietary implementations were consulted for
protocol evidence only; none of their implementation code or native libraries is
bundled. This report records provenance and implementation choices, not a blanket
legal assurance about every possible use of a device or application.
