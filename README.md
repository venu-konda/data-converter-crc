# Universal Data Converter & CRC Tool

A single-page, browser-only tool for converting byte data between formats and computing checksums, hashes and CRCs. No server, no build step, no dependencies. Everything runs locally in your browser, so no data ever leaves your machine.

**Live site:** https://venu-konda.github.io/data-converter-crc/

## Features

### Conversions
Paste data in any one of these formats and see it in all the others at once:

- Hex (spaced, continuous, `0x`-prefixed, or as a C array)
- Decimal (unsigned 0–255 or signed -128..127)
- Octal
- Binary
- Base64 (standard and URL-safe)
- ASCII / UTF-8 text (control bytes are shown as `\xNN`)
- Reversed byte order, bit-reversed bytes and inverted (bitwise NOT) bytes
- Byte-swapped 16-bit and 32-bit words (endianness swap of register data)
- Hex dump view: offset, 16 bytes per row, ASCII column

Click any output box to copy it to the clipboard. **Load file…** reads raw bytes from a file and **Download .bin** saves the current bytes.

Large inputs (for example a flash or NVM image loaded with **Load file…**) are handled without slowing the page down: each output box shows the first 3072 bytes (the hex dump shows 512 rows) and says how many bytes there are in total; clicking the box still copies the complete value. Files larger than 1 MiB are kept in memory instead of being written into the input box as hex; the input box's placeholder says which file is loaded, typing replaces it and **Clear** removes it.

### Numeric views
- Data length in bytes and bits
- Unsigned and signed 8-bit values
- 16/32/64-bit integers and IEEE 754 float32/float64, in both big-endian and little-endian
- All 16-bit and 32-bit words in the data, with selectable byte order

### Simple checksums
- Sum-8 (mod 256) and two's-complement checksum
- XOR-8 (LRC / BCC)
- Sum-16 (mod 65536) and Sum-32 (mod 2^32)
- Internet checksum (RFC 1071 one's-complement, as used by IP/UDP/TCP)
- Fletcher-16
- Adler-32

### Hashes
- MD5, SHA-1, SHA-256 and SHA-512 of the whole input (SHA via the browser's Web Crypto API, MD5 built in)

### CRC
- Catalog of 104 algorithms with widths from 3 to 32 bits, grouped by width, including CRC-8 (SMBus, MAXIM, SAE-J1850, AUTOSAR, Bluetooth, …), CRC-15/CAN, CRC-16 (CCITT-FALSE/CCSDS, XMODEM, KERMIT, X-25, ARC, MODBUS, USB, DNP, GENIBUS, PROFIBUS, T10-DIF, …), CRC-17/21 CAN-FD, CRC-24 (OpenPGP, BLE, FlexRay, …) and CRC-32 (ISO-HDLC/zlib, Castagnoli, BZIP2, MPEG-2, JAMCRC, POSIX, AUTOSAR, …)
- The dropdown opens on “Default • CRC-8/SMBUS (ITU-T)” (polynomial 0x07); any other catalog entry or Custom… can be chosen
- Custom CRC: any width from 1 to 32 bits with your own polynomial, init, XOR-out, and reflect-in/out settings
- CRC result shown as hex, decimal, binary, and as bytes in both byte orders
- **Range:** compute the CRC over a sub-range of the input (for example, skip a start-of-frame byte or stop before a trailer)
- **Append mode:** produces "Data + CRC" in hex and Base64, ready to send, plus **Download Data + CRC (.bin)**
- **Verify mode:** tick "CRC is already appended to input" to check a received frame. The tool reports a match, a mismatch, or a match in the other byte order. Bytes after the CRC are ignored, so trailers are fine
- **Identify:** given a frame with an unknown CRC appended, lists every catalog algorithm (and byte order) that reproduces it
- **C code:** generates a ready-to-compile C function for the selected algorithm, either table-driven (256-entry lookup table) or bitwise (no table), with the parameters and check value in a comment
- Built-in self-test checks every catalog algorithm against the standard check value for `"123456789"`, plus the checksums and hashes

## Usage

1. Open the live site, or open `index.html` directly in any modern browser.
2. Pick the input format, paste or type the data, or use **Load file…** to read raw bytes from a file.
3. Results update as you type. Press `Ctrl+Enter` (or `Cmd+Enter`) to convert manually if auto-convert is off.
4. Choose a CRC algorithm and the byte order you need for append or verify. Set the range if the CRC does not cover the whole input.
5. For a frame whose CRC type you do not know, paste the whole frame and press **Identify**.
6. Pick a C code style and click the code box to copy it into your firmware.

Accepted separators for numeric input: space, comma, semicolon, colon, newline. Hex may also be one continuous string.

## Running locally or offline

The whole tool is the single file `index.html`. Download it and double-click it, or keep a copy on a shared drive. It works with no network connection. SHA hashes use the Web Crypto API, which browsers only enable on `https://`, `localhost` or a local file; everything else works anywhere.

## Updating the site

The site is served by GitHub Pages from the `main` branch of this repository. To publish a change, edit `index.html` and push to `main`. GitHub rebuilds the site automatically, usually within a minute.

## Hosting and availability

GitHub Pages has no expiry date. The site stays online for as long as this repository exists, remains public, and the owning account is active. There is nothing to renew.

GitHub applies soft usage limits to Pages sites (100 GB bandwidth per month, 1 GB site size), which a single 45 KB page will never approach.

## Browser support

Any current version of Chrome, Edge, Firefox, or Safari, on desktop or mobile. The tool uses standard Web APIs only (`TextEncoder`, `DataView`, `BigInt`, Clipboard API, Web Crypto).

The layout is responsive: on phones and narrow windows the sections stack into a single column, buttons stretch to full width, tables scroll sideways when needed, and inputs use a 16 px font so iOS does not zoom the page when a field is focused.

## License

MIT. See [LICENSE](LICENSE).
