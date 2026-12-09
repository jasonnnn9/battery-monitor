# Verification Records and Reproducibility Guide

This directory archives the software protocol verification records, SHA-256 source manifest, and hardware/IoT bench evaluation logs corresponding to the EEE414 Capstone Project II report (*IoT-Enabled Smart Battery Management System for Renewable Energy Storage*, Group 7, Xiamen University Malaysia).

All Wi-Fi passwords, Thinger.io device credentials, API tokens, and local production build artefacts are strictly excluded from version control.

## 1. Firmware Baseline

- **Board-tested STM32 & ESP-01S source baseline**: commit `01b831988fcc839ade55801c9a521c82b8bb66da` (zero C/C++ firmware source modifications in subsequent documentation/verification commits).
- **STM32 toolchain**: Arm GCC `15.2.1-1.1` (`xpack-arm-none-eabi-gcc-15.2.1-1.1`), OpenOCD `0.12.0-7`.
- **ESP-01S toolchain**: ESP8266 Arduino Core `3.1.2`, Thinger.io Arduino Library `2.49.0`, deployed firmware `bms-control-v1.1.2-ota`.

## 2. Archived Verification Files

| File | Description | Report Reference |
|---|---|---|
| `source_manifest.json` | SHA-256 checksums of the unaltered ESP-01S, shared `Protocol/bms_control.h`, and STM32 UART bridge sources | Appendix C.1 |
| `protocol_test_results.json` | Execution record for the 56 C++14 compile-time protocol `static_assert` checks (`27` telemetry + `29` control/CRC-16) | Section 4.4.4, Appendix C.1 & C.4 |
| `bench_verification_20261209.json` | Credential-free experimental dataset from the 9 December 2026 live V9 bench & Thinger.io trials (`72.5 min` continuous stability, `10` paired OLED–cloud readings, `5000 ms` `NRST` stale-data check, `1.804 s` acknowledged remote threshold update + power-cycle Flash retention, and physical `ESP-01S` removal offline protection & reconnection) | Sections 3.8.1, 4.4.1–4.4.5, Appendix C.4 |

*(STM32 host verification scripts and outputs for the 384-case protection-logic matrix, 3 restart checks, and 4,096-code 12-bit ADC conversion sweep referenced in Sections 4.1, 4.3, and Appendix B can be placed under `verification/stm32_logic_384/` and `verification/stm32_adc_4096/`.)*

## 3. Reproducing the Compile-Time Protocol Checks

From the repository root, run with Arm GCC `15.2.1-1.1`:

```powershell
arm-none-eabi-g++ -std=c++14 -Wall -Wextra -Werror -I Protocol -fsyntax-only iot/esp01s/tests/telemetry_test.cpp
arm-none-eabi-g++ -std=c++14 -Wall -Wextra -Werror -I Protocol -fsyntax-only iot/esp01s/tests/control_test.cpp
```

Both commands exit with code `0` when all 56 compile-time assertions pass.
