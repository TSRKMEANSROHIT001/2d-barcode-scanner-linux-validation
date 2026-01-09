# procedures/06-limitations.md (DO NOT ALTER THIS LOGIC)

```markdown
# Validation Limitations

## Parameters Not Observable via Linux OS
- Image sensor resolution
- Pixel count
- Frame rate (FPS)
- Optical decode pipeline

## Reason
The scanner exposes only decoded text via USB HID and does not present raw image or video data to the OS.

## Verification Method Required
- Vendor documentation
- SDK or engineering firmware
- Optical lab instrumentation

## Status
PENDING – awaiting hardware availability
