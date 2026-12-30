# Changelog

All notable changes to `mail_parser` are documented in this file.

## [0.2.1] - 2026-12-30

### Performance
- **Header block & MIME dispatch (`parser.blood`, `headers.blood`):**
  - Fused canonical RFC-cased header name dispatch (`classify_header_name_trimmed`) returning `(HeaderName, static_raw_name, default_form)` in a single pass with zero heap allocations.
  - Inverted `parse_header_block` to locate `:` / `\n` before scanning folded continuations (eliminating double scans of header names), added printable-start & blank-line fast paths, fused `Content-Transfer-Encoding` parsing + interned text output, interned common `raw_value` literals (`" base64\r\n"`, `" quoted-printable\r\n"`, `" 7bit\r\n"`, `" 8bit\r\n"`, `" 1.0\r\n"`) and `"1.0"` (`MIME-Version`), deferred `part_has_name` to leaf parts, and fast-pathed `seek_next_delimiter` & `resolve_part_charset`.
  - Rewrote `parse_received_bounded` as a single-pass zero-allocation streaming parser using a 256-byte `REC_CHAR_LUT` (eliminating the `;` pre-scan and heap `Vec<RecToken>`), with `std.bytes.eq` fast checks before case-insensitive comparison and fast TLS1_2/TLS1_3 matching.
  - Added 256-byte lookup tables (`ADDR_BYTE_LUT`, `ADDR_ANGLE_LUT`, `QUOTED_SCAN_LUT`, `CT_TOKEN_STOP_LUT`, `CT_KEY_STOP_LUT`) across address-list and `Content-Type`/`Content-Disposition` parsers, tracked `*` and `=?` in-pass to eliminate secondary scans, interned `"utf-8"`/`"UTF-8"` parameter values, and prioritized `std.bytes.eq` before `std.bytes.eq_ignore_ascii_case`.
- **Dates, RFC 2047, Base64 & Quoted-Printable (`datetime.blood`, `transfer.blood`):**
  - Added a straight-line zero-tokenizer fast path in `parse_date_bytes_bounded` for canonical RFC 5322 dates (`[Dow, ]D[D] Mon YYYY HH:MM[:SS] ±HHMM`), moving the general parser to `@cold`.
  - Added a single-encoded-word zero-`Bytes` stack SIMD Base64 fast path and `=?UTF-8?B|Q?` prefix fast check in `decode_rfc2047_bounded` without re-scanning multi-word headers.
  - Added tight inner loops for consecutive 76/64-column MIME Base64 lines in `decode_base64_checked` and consecutive `=XX=YY` UTF-8 hex escapes + `=\r\n` soft line breaks in `decode_quoted_printable_checked`.
- **Zero-trap arithmetic (`parser.blood`, `headers.blood`, `transfer.blood`, `datetime.blood`, `charset.blood`, `html.blood`, `types.blood`):** Applied `@overflow(wrap)` across all provably bounded parsing and decoding hot loops.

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
