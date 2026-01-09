# procedures/05-live-monitoring-analysis.md

```markdown
# Live Kernel Monitoring Analysis

## Commands
```bash
sudo dmesg -C
sudo dmesg -w

Observations:
1)Plug/unplug events logged
2)HID driver binding visible
3)No USB resets during scanning

Important Note:
Barcode scanning does not generate kernel log entries, as decoded data flows through the input subsystem.

Status : PASS

## Status
PENDING – awaiting hardware availability

