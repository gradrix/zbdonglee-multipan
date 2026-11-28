# Issue draft for SiliconLabs/simplicity_sdk

**Title:** CPC UART driver (no flow control): `restart_dma()` races the LDMA descriptor load, RX never starts in release builds

**Body:**

SiSDK 2026.6.2, `platform/service/cpc/src/sl_cpc_drv_uart.c`, `SL_CPC_DRV_UART_FLOW_CONTROL_TYPE == WITHOUT_HWFC`.
Seen on EFR32MG21 (SONOFF ZBDongle-E) with the `openthread_app/ot-ncp/cpc/rcp-uart-802154` sample
(OpenThread Zigbee CMP - RCP UART), 460800 baud, GCC 14.2.1 `-Os`.

**Symptom.** A release build boots and sends its reset notification, but never receives anything: cpcd
and universal-silabs-flasher time out. The same build with `DEBUG_EFM` defined works.

**Cause.** `restart_dma()` does:

```c
sl_hal_ldma_init_transfer(LDMA_PERIPH, read_channel, &rx_config, rx_descriptor_head);
sl_hal_ldma_enable_interrupts(LDMA_PERIPH, (1u << read_channel));
sl_hal_ldma_start_transfer(LDMA_PERIPH, read_channel);   // LINKLOAD
sl_hal_ldma_enable_channel(LDMA_PERIPH, read_channel);
LDMA_PERIPH->CH[read_channel].LINK |= LDMA_CH_LINK_LINK;
LDMA_PERIPH->CH[read_channel].CTRL |= LDMA_CH_CTRL_DONEIEN;
```

`LINKLOAD` makes the LDMA fetch `rx_descriptor_head` into `CH.CTRL/SRC/DST/LINK`. The two
read-modify-writes follow a few cycles later. When they land before the fetch completes, the fetch
overwrites them: the 7-byte header transfer runs without the link to the payload descriptor and
without the done interrupt, so the driver never learns that a header arrived and RX stays dead. The
descriptors in RAM keep `link = 0` / `done_ifs = 0` on purpose, so the fetch always clears both bits.

`DEBUG_EFM` hides it: `EFM_ASSERT(channel < DMA_CHAN_COUNT)` in `sl_hal_ldma_start_transfer` makes it a
non-leaf function (`push {r3,lr}` … `pop {r3,pc}`), which delays the read-modify-write enough. Found by
bisecting `DEBUG_EFM` per source file, then per function: only that one assert matters; an assert that
returns instead of resetting works too, so it never fires.

**Workaround (tested: two test flashes plus a 24-hour soak on hardware).** Before the read-modify-write,
wait until the fetch has replaced `CH.LINK` (which `init_transfer` set to the descriptor's own address):

```c
for (uint32_t wait = 0u;
     wait < 1000u
     && (LDMA_PERIPH->CH[read_channel].LINK & _LDMA_CH_LINK_LINKADDR_MASK)
     == ((uint32_t)rx_descriptor_head & _LDMA_CH_LINK_LINKADDR_MASK);
     wait++) {
}
```

A cleaner fix would avoid changing live channel registers after `LINKLOAD`, e.g. by preparing the first
descriptor with the link and done-interrupt bits and adjusting the header ISR accordingly.

Patch and full write-up: https://github.com/gradrix/zbdonglee-multipan/blob/main/patches-2026.6.2/sisdk-2026.6.2-cpc-rx-descriptor-load.patch,
https://github.com/gradrix/zbdonglee-multipan/blob/main/docs/root-cause-rx-silence.md
