# Issue draft for SiliconLabs/simplicity_sdk

**Title:** CPC secondary + NcpCPC: stale/double write completion zeroes a frame that is still being resent (endless checksum rejects)

**Body:**

Multi-PAN RCP over CPC on EFR32MG21 (ZBDongle-E), UART 460800 without flow control. First seen with
SiSDK 2024.6.2; as far as I can tell the same code is still in 2026.6.2.

Roughly once an hour cpcd starts printing
`Host received a packet with an invalid checksum on ep 12` every few ms, and zigbeed and otbr-agent both
lose the radio until I restart the host stack.

I patched cpcd to dump the rejected frame. The payload is all zeros, but the checksum is that of real
data, and the same frame comes back thousands of times:

```
diag: bad payload #1 ep 12 seq 4 expected 4 len 45 fcs rx 833e calc 0000 hdr 140c2f0047ba50
      payload 0000…0000 3e83
```

How I read the code:

- `sl_cpc_write()` doesn't copy, it keeps the caller's buffer and computes the checksum once.
- On a reject from the host, `receive_sframe()` resends the head of the resend queue right away, with
  no limit.
- `NcpCPC` (`ncp_cpc.cpp`) has a single `mCpcTxBuffer`, and `HandleSendDone()` memsets it to 0.
- `re_transmit_timeout_callback()` checks that the popped frame is its own only with `EFM_ASSERT`, which
  is gone in release builds. So a late timer can pop the wrong frame, or one the UART driver still
  holds, and a frame can end up completed twice. The comment in `process_expired_retransmit()` already
  says an ack racing a resend is not handled.

So a late or second completion hits `HandleSendDone()` while the next frame sits in `mCpcTxBuffer`. The
buffer gets zeroed and that frame is resent with its old checksum forever. I didn't have a debugger on
the stick, so the exact path is my best guess, but the fix below made it go away.

What I changed:

1. `NcpCPC` passes a write counter as the completion argument and ignores completions for any other
   write. It doesn't zero the buffer anymore (nothing seems to need that).
2. `re_transmit_timeout_callback()` puts the frame back and returns if it isn't its frame or the driver
   still has it (`ref_count > 0`).
3. `submit_write_completion()` completes a frame only once.

Running since early November, 24 h soaks on both 2024.6.2 and 2026.6.2 builds, and the loop hasn't
come back. It would also be nice if cpcd gave up after N identical rejects instead of looping forever.

Patches: https://github.com/gradrix/zbdonglee-multipan/tree/main/patches-2026.6.2
Write-up: https://github.com/gradrix/zbdonglee-multipan/blob/main/docs/root-cause.md
