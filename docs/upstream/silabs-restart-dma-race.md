# Issue draft for SiliconLabs/simplicity_sdk

**Title:** CPC UART (no HW flow control): restart_dma() races the LDMA descriptor load, RX dead in release builds

**Body:**

SiSDK 2026.6.2, `platform/service/cpc/src/sl_cpc_drv_uart.c`, `WITHOUT_HWFC` path.
EFR32MG21 (SONOFF ZBDongle-E), sample `openthread_app/ot-ncp/cpc/rcp-uart-802154`, 460800 baud, GCC 14.2.1 -Os.

Release builds of this sample never receive anything on my board. The chip boots and sends the reset
notification, then cpcd and the flasher just time out. If I define `DEBUG_EFM` the same build works.

I bisected the `DEBUG_EFM` define per file and then per function. The only thing that matters is the
`EFM_ASSERT(channel < DMA_CHAN_COUNT)` in `sl_hal_ldma_start_transfer()`. The assert never fires (I swapped
in one that counts and returns, still works). It just turns the function into a non-leaf one
(`push {r3,lr}` / `pop {r3,pc}`), and that delay is enough.

What I think is going on, in `restart_dma()`:

```c
sl_hal_ldma_init_transfer(LDMA_PERIPH, read_channel, &rx_config, rx_descriptor_head);
sl_hal_ldma_enable_interrupts(LDMA_PERIPH, (1u << read_channel));
sl_hal_ldma_start_transfer(LDMA_PERIPH, read_channel);   // LINKLOAD
sl_hal_ldma_enable_channel(LDMA_PERIPH, read_channel);
LDMA_PERIPH->CH[read_channel].LINK |= LDMA_CH_LINK_LINK;
LDMA_PERIPH->CH[read_channel].CTRL |= LDMA_CH_CTRL_DONEIEN;
```

LINKLOAD makes the LDMA fetch the descriptor into CH.CTRL/SRC/DST/LINK. If the two read-modify-writes
land before that fetch is done, the fetch overwrites them (the descriptors in RAM have link = 0 and
done_ifs = 0). The 7-byte header transfer then runs with no link to the payload descriptor and no done
interrupt, so the driver never sees a header and RX stays dead.

This is what I'm running now: wait until the fetch has replaced CH.LINK (init_transfer leaves the
descriptor's own address there) before touching the registers:

```c
for (uint32_t wait = 0u;
     wait < 1000u
     && (LDMA_PERIPH->CH[read_channel].LINK & _LDMA_CH_LINK_LINKADDR_MASK)
     == ((uint32_t)rx_descriptor_head & _LDMA_CH_LINK_LINKADDR_MASK);
     wait++) {
}
```

With that and no `DEBUG_EFM` it works: two test flashes and a 24 h run on the same stick, no issues.
Probably the proper fix is to not modify live channel registers after LINKLOAD at all, but you know
the driver better than I do.

Patch: https://github.com/gradrix/zbdonglee-multipan/blob/main/patches-2026.6.2/sisdk-2026.6.2-cpc-rx-descriptor-load.patch
Notes on the bisect: https://github.com/gradrix/zbdonglee-multipan/blob/main/docs/root-cause-rx-silence.md
