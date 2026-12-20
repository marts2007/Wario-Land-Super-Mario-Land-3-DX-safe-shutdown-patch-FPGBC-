# Wario Land DX — Safe Shutdown Patch

A patch for **Wario Land: Super Mario Land 3 DX** designed to prevent save corruption when powering off the FunnyPlaying FPGBC.

## Background

I was experiencing frequent save corruption while playing Wario Land DX on my FPGBC using a reflashed Perfect Dark cartridge.

To investigate, I used a custom test ROM and a known SRAM data pattern. I powered off the console with SRAM access enabled and disabled, then compared the resulting SRAM dumps against the original data.

- **SRAM access enabled:** save data was corrupted every time during my tests.
- **SRAM access disabled:** save data remained intact.

Based on these findings, I developed this patch. Since then, I have continued playing without experiencing further save corruption.

## Required base ROM

Apply the patch to the already colorized **Wario Land: Super Mario Land 3 DX** ROM, not the original monochrome Game Boy ROM.

| Property | Expected value |
| --- | --- |
| CRC32 | `C6C2F80A` |
| SHA-1 | `8b67b7ed370e3514cf82ac950ad70d9634fd163b` |
| ROM size | 2,097,152 bytes (2 MiB) |
| Game Boy global checksum | `3FDD` |

Verify the CRC32 before applying the patch.

## Installation

1. Back up your existing ROM and save file.
2. Apply the Safe Shutdown patch to your compatible Wario Land DX ROM using a ROM patching tool.
3. Flash the patched ROM to your cartridge.

## How to use

1. Finish playing and allow the game to complete any save operation.
2. Press **A + B + START + SELECT** simultaneously.
3. Once the game halts, turn off the console.

The patch disables SRAM access and halts the CPU before power-off. Restart the console to resume playing.

## Compatibility

Tested on the FPGBC 1.14 with a reflashed Perfect Dark cartridge. Other hardware configurations and DX ROM revisions have not been verified. This patch addresses the observed save corruption issue; it is not a general fix for crashes or other hardware issues.

