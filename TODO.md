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
- [ ] Report to Silicon Labs: the CPC secondary resend timer (`re_transmit_timeout_callback`) relies
  on a compiled-out `EFM_ASSERT`, and `NcpCPC::HandleSendDone` zeroes a buffer CPC may still send.
  Include the frame dump from docs/root-cause.md.
- [ ] Offer the host patch's loop detection to cpc-daemon (exit or reset after N identical
  checksum rejects instead of looping forever).
- [ ] Let Nerivec/silabs-firmware-builder know: their v2024.6.2 multi-PAN builds for other sticks
  likely have the same bug.

## Firmware
- [x] Port the patch to SiSDK 2026.6.2: [patches-2026.6.2/](patches-2026.6.2/) (applies to the
  SDK root as installed by `slt`). Tested on hardware in the 2026.6.2 build (`build-2026.6.2.sh`).
  That build needs `DEBUG_EFM`, see the next item.
- [ ] Port to 2025.12.x if a bisect needs it.
- [ ] Find why SiSDK 2026.6.2 CPC UART builds stay silent on EFR32MG21 without `DEBUG_EFM` (TXPEN/RXPEN ruled out).
  Biggest driver change since 2025.6.3: DMADRV → `sl_dma_manager` and emlib USART → `sl_hal_usart`.
  Prepared: [tools/diag.c](tools/diag.c), a diagnostic add-on for the 2026.6.2 sample (build with
  `DEBUG_EFM_USER` and `DEBUG_EFM` defined and `diag_report()`/`diag_tick()` called from `app_init`/
  `app_process_action`): prints the reset cause at boot, `ASSERT file:line`, `HARDFAULT`, and every 2 s
  for 60 s a snapshot of USART0, its GPIO route and all 8 LDMA channels as the CPC driver left them.
  Capture with any serial reader at 460800 8N1. Then a bisect with each SDK's own sample
  (2024.6.2 control, 2025.6.3). Results will land here.
  First run (2026-11-05, no host connected): the main loop starts, then one repeating
  `ASSERT sl_cpc_drv_uart.c:1051` (`buffer_handle != NULL` in the TX-complete ISR). That one is
  caused by the add-on itself: the driver enables the USART TXC interrupt, and the add-on's polled
  characters set TXC with no CPC frame queued. diag.c now masks TXC while it prints; second run
  (2026-11-06): clean, main loop running, no assert, USART0/GPIO routes and RX/TX enable as in 2024.
  **The build answered the host**: universal-silabs-flasher detected CPC 4.9.2 over the UART. That
  build used the same CPC queue sizes (10/10/15/15) and HFXO CTUNE (128) as the working v2024.6.2
  manifest; the earlier silent builds used the SDK defaults and CTUNE 140. So the silence was most
  likely a build-settings effect, not a driver bug. Third run (2026-11-07): the same build without the
  add-on but with OpenThread log output to the host on (`OPENTHREAD_CONFIG_LOG_OUTPUT_APP`, WARN) was
  silent again. Fourth run (2026-11-08): log output off, no add-on: silent too, so the log output is
  not the cause; something the add-on brings makes the build work. Next, one per night: the build with
  only `DEBUG_EFM`/`DEBUG_EFM_USER` (bare `assertEFM`), then with only the add-on's early USART0/PB1
  setup in `app_init_early`. One silent-failure path to check: `uart_drv_init` returns
  `SL_STATUS_ALLOCATION_FAILED` without a trace when `sli_cpc_get_receive_queue_item` fails.
  Fifth run (2026-11-09): **with only `DEBUG_EFM`/`DEBUG_EFM_USER` (and a bare `assertEFM`) the build
  answers** (CPC 4.9.2, both host stacks read the RCP version). Compiler flags differ only by the two
  defines; no source outside the assert macros and memory-manager bookkeeping tests them, and RAM
  layout equals a silent build's, so the cause is still open (ordering/timing in the generated assert
  code?). Candidate for the port: these defines plus an `assertEFM` that resets the chip
  (`NVIC_SystemReset`) so a failed assert reboots the RCP instead of hanging it; next a test flash of
  that, then a live soak. Sixth run (2026-11-10): that build (defines + reset-on-assert `assertEFM`)
  answers too (CPC 4.9.2, RCP 3.1.2.0). It went live on the reference setup 2026-11-11 and passed the
  24-hour soak (Verdict), so it is the 2026.6.2 release. Next, offline before any flash: a
  function-by-function disassembly diff of a silent build and an answering one (same flags apart from
  the defines), then the memory manager's `DEBUG_EFM` paths and the silent `ALLOCATION_FAILED` return in
  `uart_drv_init`; a test flash only once that names a specific candidate. Goal: a targeted patch
  instead of the defines.
- [ ] Build for other EFR32MG21/MG24 multi-PAN sticks (Nerivec's v2024.6.2 manifests: SkyConnect,
  Yellow, ZB-GW04, SLZB-06M/07, MGM240P, …), untested.
- [ ] Hardware-flow-control variant for sticks that wire RTS/CTS.
- [x] Report how often the guards fire: done in the 2026.6.2 port (OpenThread log stream, see
  README). Not in the 2024.6.2 build yet (that needs another flash of a working dongle).

## Project
- [ ] Release automation: check the first tag build in GitHub Actions; attach build logs.
- [ ] Test with Home Assistant's former Silicon Labs Multiprotocol add-on.
- [ ] A short migration guide from an EmberZNet NCP to zigbeed (frame counter, IEEE address).
