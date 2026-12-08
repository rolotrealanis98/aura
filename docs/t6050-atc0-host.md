# T6050: the left-back port (ATC0) as an OS host port

aura exports each T6050 USB-C PHY's tunables from the ADT into the device tree (`t6050_setup_atc()` in
`src/kboot_atc.c`). Port 0 (left-back, next to MagSafe) was always skipped: it carries aura's debug link (the USB
proxy, on request) and, on the J716s daily, the OS's USB tether gadget. A J716s device tree that makes port 0 an OS
host port (`t6050-atc0-enable.dtsi` in the kernel: the PHY node `status = "okay"` with `apple,guest-port-reserved`)
needs port 0's tunables like the other ports'.

Rule: port 0 is exported exactly as ports 1-5 when its `apple,t6050-combo-phy` node is enabled and carries
`apple,guest-port-reserved`, unless a debug host took aura's proxy window in this run. `t6050_usb_for_os()` (the USB2
hand-off that keeps the kernel from wedging) is unchanged.

## Failure modes (written before the code)

| Failure | Expected outcome |
|---|---|
| The daily DTB (port 0 PHY disabled, no `apple,guest-port-reserved`) | port 0 skipped as before; the exported DT is byte-for-byte what the old aura exported (`FDT: T6050 ATC0 tunables skipped (disabled)`) |
| The node is enabled but lacks `apple,guest-port-reserved` (a DT that did not ask for the loader's decision) | skipped, as disabled |
| The ADT lacks one of port 0's tunables or registers (another machine, another firmware) | all or nothing as for the other ports: every port 0 tunable property removed, `unavailable` logged; the kernel's PHY driver then does not bind and the port stays as aura left it |
| A host took the proxy window (a debug session over port 0) | skipped (`skipped (debug host)`): the port stays the debug host's; no PHY tables, so the PHY driver does not bind |
| The DT reg banks do not match the ADT for port 0 | `t6050_export_atc()` fails, all of port 0's tunables removed, `unavailable` logged |
| The USB2 hand-off runs after the export and the kernel takes port 0 as a host | unchanged order: the export only writes DT properties; the hand-off parks the PIPE on the dummy producer, which the kernel's combo PHY accepts at its first reset (as for ports 1/2) |

## E2E

On the J716s (kernel record `/Volumes/m5pro/bench/requests/tbnet-1-left-rear.md`): boot 1 with the daily DTB (the
exported DT unchanged, the tether up), boot 2 with `t6050-j716s-hdmi-atc0.dtb` (`ATC0 tunables copied`, port 0 a USB
and Thunderbolt host).
