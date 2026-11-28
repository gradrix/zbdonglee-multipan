# TODO

## Verdict
- [x] 24-hour soak on the reference setup (2026-11-03 08:00 → 2026-11-04 08:17 UTC): no
  `diag: bad payload` line, no stack restart, Zigbee probe 2016/2016. Four isolated OpenThread
  "radio tx timeout" events, each recovered in ~50 ms (not the checksum loop). Released as a
  full (latest) release on GitHub 2026-11-04: `v2024.6.2-cpcfix.1`.
- [x] SiSDK 2026.6.2 build, 24-hour soak on the same setup (2026-11-11 01:56 → 2026-11-12 01:47 UTC): no
  `diag: bad payload`, no stack restart, no failed-assert reset (cpcd connected once, at the flash), no
  OpenThread "radio tx timeout" (the 2024.6.2 build: ~5 a day), Zigbee probe 99.9 % (without one wall
  switch that loses power: 1717/1718), mean probe latency 208 ms (2024.6.2 build: 204 ms), Thread role
  steady. Released as `v2026.6.2-cpcfix.1` 2026-11-12 (full, latest release).
- [x] Rare OpenThread "radio tx timeout" (4 in 24 h, self-recovering) in the 2024.6.2 build: none in
  8.8 days on the 2026.6.2 build (2026-11-11 to 11-19), so treated as fixed upstream; not chased further in 2024.6.2.
- [x] Longer run (7 days) against plain EmberZNet NCP firmware (2026-11-10, 2024.6.2 build): probe timeouts
  0.49 % (NCP) vs 0.52 %, no offline events on either side, mean latency 177 vs 204 ms. The 2026.6.2 build
  then ran 8.8 days at 99.98 % (203 ms) with no radio error.

## Upstream
- [x] Reported to Silicon Labs 2026-11-28: [SiliconLabs/simplicity_sdk#74](https://github.com/SiliconLabs/simplicity_sdk/issues/74)
  (text: [docs/upstream/silabs-cpc-stale-completion.md](docs/upstream/silabs-cpc-stale-completion.md)): the CPC secondary resend timer (`re_transmit_timeout_callback`) relies
  on a compiled-out `EFM_ASSERT`, and `NcpCPC::HandleSendDone` zeroes a buffer CPC may still send.
  Include the frame dump from docs/root-cause.md.
- [ ] Offer the host patch's loop detection to cpc-daemon (exit or reset after N identical
  checksum rejects instead of looping forever).
- [ ] Let Nerivec/silabs-firmware-builder know: their v2024.6.2 multi-PAN builds for other sticks
  likely have the same bug.

## Firmware
- [x] Port the patch to SiSDK 2026.6.2: [patches-2026.6.2/](patches-2026.6.2/) (applies to the
  SDK root as installed by `slt`). Tested on hardware in the 2026.6.2 build (`build-2026.6.2.sh`).
  `cpcfix.1` needed `DEBUG_EFM`; `cpcfix.2` has the actual fix (next item).
- [ ] Port to 2025.12.x if a bisect needs it.
- [x] Find why SiSDK 2026.6.2 CPC UART builds stay silent on EFR32MG21 without `DEBUG_EFM` (found
  2026-11-24): a race in `restart_dma()` between the LDMA's descriptor load and the driver's
  read-modify-write of the live channel registers; one assert in `sl_hal_ldma_start_transfer` hid it.
  Bisect (per file, then per function), mechanism and fix: [docs/root-cause-rx-silence.md](docs/root-cause-rx-silence.md).
  The earlier diagnostic runs (2026-11-05..10) used [tools/diag.c](tools/diag.c).
- [x] Release `v2026.6.2-cpcfix.2` (fix, no `DEBUG_EFM`): two test flashes 2026-11-27, 24-hour soak passed
  2026-11-28 (no radio tx timeout, no stack restart, Zigbee probe 100 % on reachable targets, 198 ms). Released 2026-11-28 (full, latest release).
- [x] Reported the `restart_dma` race to Silicon Labs 2026-11-28:
  [SiliconLabs/simplicity_sdk#73](https://github.com/SiliconLabs/simplicity_sdk/issues/73) (text: [docs/upstream/silabs-restart-dma-race.md](docs/upstream/silabs-restart-dma-race.md)).
- [ ] Build for other EFR32MG21/MG24 multi-PAN sticks (Nerivec's v2024.6.2 manifests: SkyConnect,
  Yellow, ZB-GW04, SLZB-06M/07, MGM240P, …), untested.
- [ ] Hardware-flow-control variant for sticks that wire RTS/CTS.
- [x] Report how often the guards fire: done in the 2026.6.2 port (OpenThread log stream, see
  README). Not in the 2024.6.2 build yet (that needs another flash of a working dongle).

## Project
- [ ] Release automation: check the first tag build in GitHub Actions; attach build logs.
- [ ] Test with Home Assistant's former Silicon Labs Multiprotocol add-on.
- [ ] A short migration guide from an EmberZNet NCP to zigbeed (frame counter, IEEE address).
