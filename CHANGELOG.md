# Changelog

All notable changes to the extension will be documented here. Inspired
by [keep a changelog](https://keepachangelog.com/en/1.0.0/)

## Unreleased

### Changed

- Updated to Ghidra 12.2: requires a Java 25 JDK and Gradle 9.8 (the committed Gradle wrapper now pins 9.8)
- Map RISC-V chips (C2/C3/C5/C6/H2/P4) to the non-deprecated `RISCV:LE:32:default` language; Ghidra 12 deprecated the per-variant `RV32IMC` ID (both resolve to the same `riscv.ilp32d.sla`, so disassembly is unchanged)
- Corrected the supported-chips list in the README (added S3 and the partially supported C2/C6/H2/P4/C5)

### Fixed

- Ported to the Ghidra 12.2 loader/option API: dropped the removed `Writeable` interface, `PartitionOption` now extends `StringOption` and overrides the new `getCustomEditorComponent(AddressFactoryService)` signature, and the boolean options use the new `Option` builder API (the old `Option` constructors are deprecated for removal in 12.3)

## [v1.0.0](https://github.com/saibotk/ghidra-esp32-flash-loader/tree/v1.0.0) (2024-11-04)

### Added

- Support for the ESP32-C3
- Automatic suggestion for the correct languages for the image on import
- Detection and parsing of extended header information in the image
- Uniquely name the code blocks in Ghidra to avoid conflicts
- ROM files for all currently available ESP32 chips
- Use the official SVD files from Espressif for the peripherals of all ESP32 chips

### Changed

- Refactored large portions of the code
- Dedicated ChipId enum to easier handle the different ESP32 chips
- Correctly loaded the offsets, especially for when loading a full flash image with a partition table

### Removed

- SVD loader Ghidra scripts, if you need them download them separately
- ESP32Analyzer, which only annotated the application image info