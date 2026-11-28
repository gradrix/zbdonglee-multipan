# Issue draft for SiliconLabs/simplicity_sdk

**Title:** CPC secondary + OpenThread NcpCPC: late or double write completion zeroes a frame CPC is still resending (endless checksum-reject loop)

**Body:**

Seen with SiSDK 2024.6.2 (multi-PAN RCP over CPC, EFR32MG21, UART 460800 without flow control); the same
code is unchanged in SiSDK 2026.6.2. About once an hour cpcd logs
`Host received a packet with an invalid checksum on ep 12` every ~3 ms and both host stacks (zigbeed,
otbr-agent) lose the radio until the host stack restarts.

A cpcd patched to dump the rejected frame shows the payload all zeros with the checksum of real data,
resent identically thousands of times:

```
diag: bad payload #1 ep 12 seq 4 expected 4 len 45 fcs rx 833e calc 0000 hdr 140c2f0047ba50
      payload 0000…0000 3e83
```

Mechanism:

- `sl_cpc_write()` does not copy: it links the caller's buffer and computes the payload checksum once.
- A checksum reject from the host makes `receive_sframe()` resend the head of the resend queue at once,
  with no retry limit.
- OpenThread's `NcpCPC` (`protocol/openthread/platform-abstraction/ncp/ncp_cpc.cpp`) uses one buffer,
  `mCpcTxBuffer`, and `HandleSendDone()` runs `memset(mCpcTxBuffer, 0, …)`.
- `re_transmit_timeout_callback()` pops the head of the resend queue and checks that it is its own
  frame only with `EFM_ASSERT` (compiled out in release builds). A late timer can therefore take the wrong
  frame, or one the UART driver still holds, off the queue, and one frame can be completed twice. The
  comments in `process_expired_retransmit()` already note that an acknowledgement racing a resend "is
  not handled".

So a stale or second completion reaches `HandleSendDone()` while the next frame is in `mCpcTxBuffer`; the
buffer is zeroed and that frame is resent with its old checksum forever.

Fix we run (24-hour soaks on 2024.6.2 and 2026.6.2, no recurrence since 2026-11-03):

1. `NcpCPC` passes a write token as the completion argument and ignores completions for any other
   write; it no longer zeroes the buffer.
2. `re_transmit_timeout_callback` puts the popped frame back and does nothing when it is not its frame
   or the driver still holds it (`ref_count > 0`).
3. `submit_write_completion` completes a frame only once.

It would also help if the host side (cpcd) did not loop forever on identical checksum rejects.

Patches and analysis: https://github.com/gradrix/zbdonglee-multipan/tree/main/patches-2026.6.2,
https://github.com/gradrix/zbdonglee-multipan/blob/main/docs/root-cause.md
