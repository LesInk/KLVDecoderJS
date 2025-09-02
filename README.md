# MISB 0601 KLV Decoder (JavaScript)

This project provides a simple **JavaScript-based decoder** for KLV (Key-Length-Value) metadata streams that follow the **MISB ST 0601 Local Set** specification. It is implemented entirely in a single HTML page with a text input, a canvas visualization, and a detailed dump of parsed tags.

## What is MISB 0601?

**MISB ST 0601** is a standard published by the Motion Imagery Standards Board (MISB). It defines how to encode and transmit metadata alongside motion imagery (video). This metadata includes things like:

* Timestamps
* Platform position, altitude, and heading
* Sensor fields of view
* Target locations
* Security and classification info

It is encoded as a **Local Set** of Key-Length-Value triplets. Each tag ID (the Key) corresponds to a specific field, the Length indicates how many bytes follow, and the Value contains the raw data.

## How this tool works

1. **Hex Input**: Paste a hex string of a MISB 0601 KLV stream into the text box at the top.
2. **Decode**: Click the **Decode** button. The JavaScript will:

   * Parse each Tag-Length-Value (TLV) triplet.
   * Interpret known tag IDs (1–143) with human-readable names.
   * Convert values to numbers or strings when possible.
   * Fallback to showing raw bytes if no type hint is defined.

3. **Output**:

   * The first ~20 decoded items are rendered onto a `<canvas>` for quick visual feedback.
   * A full structured dump is shown in the `<pre>` section below.

## Features

* Supports parsing of **all 143 tags** defined in MISB ST 0601.
* Includes type hints for common fields (timestamps, angles, strings, etc.).
* Handles BER (Basic Encoding Rules) length encoding.
* Ultra-compatible: avoids BigInt and modern JS features so it runs in almost any browser.

## Example

Sample input (from the spec):

```
02 08 00 00 00 00 07 5B CD 15 03 07 4D 49 53 53 49 4F 4E 04 06 54 41 49 4C 30 31 05 02 27 10 0D 04 00 00 00 6F 0E 04 FF FF FF 22 0F 02 05 DC 01 02 9F E6
```

Decodes to fields such as:

* **Tag 2** – UNIX Time microseconds
* **Tag 3** – Mission ID = "MISSION"
* **Tag 4** – Platform Tail Number = "TAIL01"
* **Tag 5** – Platform Heading Angle

## How to use

1. Open `index.html` in a modern browser.
2. Paste a hex-encoded KLV stream.
3. Click **Decode**.
4. Scroll the output to inspect all parsed fields.

## Notes

* This decoder provides a basic demonstration. It does not apply all scaling factors from the MISB spec (e.g., mapping raw integers into real-world degrees/meters for every field). Adding full scaling requires implementing each tag’s conversion formula as defined in the spec.
* The checksum field (Tag 1) is not currently validated.
* For production use, refer to the latest **MISB ST 0601 documentation**.

---

## License

This project is released under the MIT License.

