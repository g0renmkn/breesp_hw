# Breesp Hardware

Hardware design for Breesp, an ESP32-C6 Zigbee bridge that controls a ceiling
fan over radio using a CC1101 transceiver.

The schematic and PCB will be designed in KiCad 9. The companion firmware
and its build instructions are in the sibling `../breesp_fw` repository.

## ESP32-C6 symbol library

The schematic uses `PCM_Espressif:ESP32-C6` for U1. Install the Espressif
KiCad Library to place the symbol or update U1 from the library.

1. Open **Plugin and Content Manager** in the KiCad 9 project manager.
2. Find **Espressif KiCad Library** under **Libraries**, select **Install**,
   and apply the pending changes.

See the [Espressif installation instructions](https://github.com/espressif/kicad-libraries#installation-with-kicad-pcm).

U1 uses the standard KiCad footprint
`Package_DFN_QFN:QFN-40-1EP_5x5mm_P0.4mm_EP3.6x3.6mm`.
