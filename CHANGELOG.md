# Changelog

All notable changes to `mail_parser` are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **Base64 decoder (`transfer.blood`):** Single-allocation `Vec.zeroed_u8` output buffer with speculative 1-pass SIMD `<16 x i8>` decoding (`std.enc.base64_decode_into`) for standard 76/64-column MIME lines and a static 256-byte `B64_LUT` 4-byte fast loop for irregular/padded/tolerant inputs.
- **Quoted-Printable & Percent decoders (`transfer.blood`):** SIMD `std.bytes.find_byte` scanning with bulk chunk copies (`Bytes.push_bytes`), static `std.enc.HEX_VALUES` lookup, fast path when no `=`/`%` is present, and zero-copy `Bytes.into_vec`.
- **MIME boundary scanner & lazy decoding (`parser.blood`):** SIMD `std.bytes.find` scanning directly for `"\n--"` on `[u8]` slices with `std.bytes.eq` matching and `find_byte` line advances; eliminated redundant `first_field_end` scans across header parsers; zero-copy `Vec.into_str_lossy` transfer for UTF-8 and pure-ASCII bodies in `part_text`/`part_text_checked`; reverse header lookup without cloning `Header` structs in typed `Message` accessors; canonical static `raw_name` interning for RFC-cased headers.
- **Headers, RFC 2047, Dates & HTML (`headers.blood`, `datetime.blood`, `html.blood`):**
  - Zero-allocation ASCII case-insensitive dispatch in `HeaderName.from_bytes` for all 49 known headers.
  - Zero-allocation fast path in `decode_rfc2047` when `"=?"` is absent (direct UTF-8 or chunked unfolding) and direct decode into `ew_buf` with zero-copy `Bytes.into_str_lossy` transfer.
  - Zero-allocation stack-span tokenizer and table-free month/weekday/timezone matching in `parse_date_bytes`.
  - Zero-allocation keyword/protocol/TLS matching in `parse_received`, slice-range accumulation and fast `<addr>` path in `parse_address_list`, static MIME token interning and `@cold` RFC 2231 reassembly split in `parse_content_type`, and zero-alloc tag/entity fast paths in `html_to_text`.
- **Charset decoding (`charset.blood`, `types.blood`):** Zero-allocation fast path in `Charset.from_label` for common MIME charsets; direct `std.text.from_utf8_lossy` / `std.bytes.to_str` SIMD paths for UTF-8; `std.bytes.find_non_ascii` SIMD fast paths for US-ASCII, ISO-8859-1, and all single-byte charsets.

### Infrastructure & Testing
- Added GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, VM + native tests, `blood lint`, and purity audit (`caps: []`, `0 unsafe`).
- Added edge-case tests covering CRLF/LF MIME boundaries, Base64 76/64-col wrapping, whitespace/padding truncation, concatenated Base64 blocks, chunked Quoted-Printable soft line breaks, mixed-case headers, RFC 2047 fast paths, and ASCII/UTF-8 charset fast paths.

## [0.1.0] - 2026-12-29

### Added
- Initial pure-Blood (`caps: []`, `0 unsafe`) release of `mail_parser` targeting Blood `v0.0.26` (native x86_64/arm64 and freestanding `wasm32-unknown-unknown`).
- Fault-tolerant RFC 5322 / MIME / Multipart parser (`MessageParser`, `Message`, `MessagePart`) with lazy body decoding, RFC 8621 body/attachment classification, nested `message/rfc822`/`message/global` (including transfer-encoded), and anti-MIME-bomb limits.
- Base64, Quoted-Printable, RFC 2047 encoded-words (`B`/`Q`), RFC 2231/5987 parameter continuations, RFC 5322 addresses & groups, RFC 5322/3339 dates, `Received` (IPv4/IPv6/TLS), `Authentication-Results` (RFC 8601), `thread_name` (RFC 5256), `html_to_text` / `text_to_html`, and 35+ character sets.
