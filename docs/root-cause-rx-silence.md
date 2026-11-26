# Root cause: SiSDK 2026.6.2 RCP builds silent without `DEBUG_EFM`

## Symptom

Every SiSDK 2026.6.2 CPC UART build of Silicon Labs' multi-PAN RCP sample (no flow control,
460800 baud) on the ZBDongle-E (EFR32MG21) boots and announces its reset, but never answers the
host: cpcd, the flasher and both host stacks time out. The same build with `DEBUG_EFM` and
`DEBUG_EFM_USER` defined (the SDK's asserts on) works, which is how `v2026.6.2-cpcfix.1` was built.

## How it was found

Test flashes on one dongle, each build checked by whether the host stack comes up:

1. Asserts on in all files works; asserts off everywhere is silent (2026-11-08..10).
2. Asserts on per source file (CMake `COMPILE_DEFINITIONS` on single files): only
   `platform_core/platform/peripheral/src/sl_hal_ldma.c` matters (2026-11-22).
3. Asserts on per function in that file: only `sl_hal_ldma_start_transfer` matters, i.e. the
   single check `EFM_ASSERT(channel < DMA_CHAN_COUNT)` (2026-11-23, repeated 2026-11-24).
   An assert that counts and returns instead of resetting works too, so the assert never fires.
4. That check compiles to `cmp; push {r3,lr}; bls` before the function body and `pop {r3,pc}`
   instead of `bx lr` at the end. Four NOPs at the start of the function instead of the check:
   silent. Reading a channel register back before the start (to make earlier writes complete):
   silent. So the effect is after the function returns, not before the start.

## Mechanism

`restart_dma()` in `cpc/src/sl_cpc_drv_uart.c` (only built without hardware flow control) is
called at start-up and whenever the driver resynchronises:

```c
sl_hal_ldma_init_transfer(LDMA_PERIPH, read_channel, &rx_config, rx_descriptor_head);
sl_hal_ldma_enable_interrupts(LDMA_PERIPH, (1u << read_channel));
sl_hal_ldma_start_transfer(LDMA_PERIPH, read_channel);   // LINKLOAD: LDMA fetches the descriptor
sl_hal_ldma_enable_channel(LDMA_PERIPH, read_channel);
LDMA_PERIPH->CH[read_channel].LINK |= LDMA_CH_LINK_LINK;  // read-modify-write of live registers
LDMA_PERIPH->CH[read_channel].CTRL |= LDMA_CH_CTRL_DONEIEN;
```

`init_transfer` writes the descriptor's own address into `CH.LINK`; `LINKLOAD` makes the LDMA
fetch the descriptor from RAM into `CH.CTRL`, `CH.SRC`, `CH.DST` and `CH.LINK`. The two
read-modify-writes follow a few CPU cycles later. If they land before the fetch completes, the
fetch overwrites both bits: the header transfer (7 bytes) runs without the link to the payload
descriptor and without the done interrupt, so the driver never hears that a header arrived and
RX is dead for good. Transmit is unaffected, which is why the reset announcement still goes out.

The descriptors in RAM keep `link = 0` and `done_ifs = 0` on purpose (the header ISR relies on
it), so the bits cannot simply move into the descriptor. The hardware-flow-control path builds its
descriptor completely before starting and is not affected.

With asserts on, `sl_hal_ldma_start_transfer` is no longer a leaf function and returns through a
stack pop, which delayed the read-modify-write just enough. (Four NOPs after the `LINKLOAD` store
alone were not enough, so the exact margin is not known; the fix below does not depend on it.)

## Fix

[patches-2026.6.2/sisdk-2026.6.2-cpc-rx-descriptor-load.patch](../patches-2026.6.2/sisdk-2026.6.2-cpc-rx-descriptor-load.patch):
before the read-modify-write, wait until `CH.LINK` no longer holds the descriptor's own address
(the fetch replaces it with the descriptor's link word), bounded to 1000 reads. With it, a build
without `DEBUG_EFM` answers (two test flashes 2026-11-24). `build-2026.6.2.sh` no longer defines
`DEBUG_EFM` and no longer needs `efmreset.c` (the reset-on-assert handler of `cpcfix.1`).
