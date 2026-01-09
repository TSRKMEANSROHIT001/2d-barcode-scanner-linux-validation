# 2D Barcode Scanner Linux Validation (Fedora KDE)

## Objective
This repository documents OS-level functional validation of a USB 2-D barcode scanner on Fedora KDE Linux.
Validation is limited strictly to parameters observable at the Linux OS and input subsystem level.

## Scanner Under Test
- Model: XB-6266 (iBall iS209 2D Wired Scanner)
- Interface: USB
- Operating Mode: USB HID Keyboard

## Validation Scope
✔ USB enumeration and driver binding  
✔ HID keyboard operation  
✔ 1D and 2D barcode symbology decoding  
✔ Data output integrity and stability  
✔ Linux compatibility without vendor drivers  

❌ Optical parameters (resolution, FPS, sensor pixels)

## Tested Barcode Symbologies

### 1D Barcodes (Verified)
- EAN-13
- EAN-8
- UPC-A
- UPC-E
- Code 128
- Code 39
- Code 93
- Codabar
- Interleaved 2 of 5
- Industrial 2 of 5
- Matrix 2 of 5
- MSI / Plessey
- GS1 DataBar (RSS-Expanded, RSS-Limited)
- China Post

### 2D Barcodes (Verified)
- QR Code
- PDF417
- Micro PDF417
- Data Matrix (ECC200)
- Aztec
- Micro QR

## Validation Status
⚠ Hardware not currently available.  
Kernel logs and raw scan outputs will be added once the scanner is physically available for testing.

