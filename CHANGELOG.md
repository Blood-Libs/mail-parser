# Changelog

All notable changes to `mail_parser` are documented in this file.

## [0.2.4] - 2026-12-31

### Performance
- **Eliminated `v0.2.3` native x86-64 code-bloat and i-cache/spill regressions (`parser.blood`, `headers.blood`, `transfer.blood`, `datetime.blood`, `types.blood`, `charset.blood`):**
  - Removed `@inline(always)` from 35+ non-trivial functions (`find_nl_dash_dash`, `intern_ct_lower`, `classify_mime`, `scan_encoded_word_at`, `decode_ew_*`, `read_rec_tok`, `delimiter_at_line_after_dd`, `match_canonical_text_ct_tag`, `resolve_part_charset`, `slice_known_utf8`, etc.), reducing `alwaysinline` IR functions from `81` to `19` and total native LLVM IR from `222,053` to `209,920` lines (smaller than `v0.2.2`'s `210,269`).
  - Removed `slice_known_utf8` and `*_utf8` parser duplicates (which called out-of-line `std.rt.str_slice_v2` with double boundary checks + deep byte copy while bloating IR across 20+ call sites), restoring direct `std.text.from_utf8_lossy` with inline ASCII fast path and SSO packing.
- **Compact flat-`match` `parse_header_block` (`parser.blood`):**
  - Replaced 13 duplicated `headers.push(Header { ... })` blocks and 3× inlined `std.bytes.find_byte` calls with a compact `classify_hot_header_tag` (`1..=11`), inline hoisted-`u8x32` `:`/`\n` scanning (`0` scanner bounds traps), a single flat `match htag` initializing `HeaderValue` once (`0` 312-byte `HeaderValue` temp copies, `1` 408-byte `Header` push), and `@cold parse_uncommon_header` fallback — cutting `parse_header_block` IR by **47.3%** (`5,065` → `2,669` lines, smaller than `v0.2.2`'s `3,187`).
  - Reverted `find_nl_dash_dash` from 128B `@inline(always)` (`929` lines) to a non-inlined 64B (`2x u8x32`) two-stage `'-'` → `'--'` → `'\n--'` scanner (`521` lines, `0` bounds traps) and added `bnd_last: u8` rejection alongside `bnd_first` on `ParseFrame` in `find_open_delimiter_at`.
- **Leaf SIMD Base64 (`u16x16` + `u32x8` + 8-line batching) & compact `u8x16` Quoted-Printable (`transfer.blood`):**
  - Replaced `i16x16.madd` (`7` insts) in `dec_b64_block32_std` with Blood stdlib's 3-instruction `u16x16` pair merge + `u32x8` `(w32 << 12) | (w32 >> 16)` using a caller-local non-escaping scratch buffer (`0` inner zero-init loops), batched 8×76-col CRLF lines (456 decoded bytes) per `.bitmask()` error check, and hoisted 76-col LF / 64-col PEM layouts out of `decode_base64_simd_runs` into `@cold decode_base64_simd_alt_lines` so the hot loop stays a pure leaf function (`1,363` → `819` lines, `0` inner-loop bounds traps). Removed `u8x16` tail constant-load overhead in favor of the 4-byte `B64_LUT` tail.
  - Rewrote `decode_quoted_printable_checked` to a single compact `u8x16` SIMD load-scan-store loop with inline `=XX` / `=\r\n` cluster decoding (`972` → `506` lines, `0` bounds traps, eliminating 32-byte split-line over-stores on short accented runs), skipping `copy_from_slice` when `first_eq < 16`.
- **Header parser fast-path fixes (`headers.blood`, `datetime.blood`):**
  - Fixed `parse_content_type_bounded` single-parameter fast path so quoted values containing `=` (e.g. `boundary="----=_Part_..."`) stay on the fast path unless `=?` (RFC 2047) appears; guarded `skip_ct_cfws` inline and moved general multi-param/RFC 2231 handling to `@cold parse_content_type_general` (`1,872` → `956` lines).
  - Added a direct inline single-word `=?UTF-8?B|Q?...?= <addr>` fast path, inline `trim_fws_range` guard on clean quoted names, byte-length capacity estimation (eliminating double `count_byte` scans), and single-exit `parse_address_list_general` bailout in `parse_address_list_bounded`.
  - Added bracketed IP fast path and first-byte/length guards before TLS version/cipher checks in `eval_received_token` while keeping in-place `parse_received_into` (`0` 312-byte `Option<Received>` `sret`); split medium date parsing to `@cold parse_date_bytes_medium` (`1,526` → `585` lines, `0` traps).

### Testing
- Added `v0.2.4` regression tests covering 8-line batched Base64 decoding across 10-line CRLF/LF/64-col inputs + batch rollback on line 1 and line 9, `u8x16` Quoted-Printable with `first_eq < 16` vs `>= 16`, single-param `Content-Type` containing `=` (`boundary="----=_Part_..."`) vs `=?` RFC 2047 fallback, inline `=?UTF-8?B|Q?...?= <addr>` address parsing + multi-word fallback, and `Received` bracketed IP fast path.

## [0.2.3] - 2026-12-30

### Performance
- **Pure-`u8x32` + `i16x16.madd`/`i16x8.madd` SIMD Base64 decoder (`transfer.blood`):**
  - Replaced per-block `[0u8; 32]` zero-initialized scratch arrays with a single hoisted scratch buffer and `std.simd.i16x16.madd` (`vpmaddwd` / WASM `i32x4.dot_i16x8_s`) + `std.simd.i16x8.madd` bit-packing.
  - Upgraded 76-column CRLF/LF MIME line loops to pure `u8x32` (`i`, `i+32`, overlapping `i+44` writing high 16B at `w+45`), checked `\r\n` via `load_u16_le == 0x0A0Du16`, replaced cross-shard `boolx32.any()` with `.bitmask() != 0u32`, moved `u8x16` tail constants into the tail branch, and added speculative per-block stores to eliminate AVX2 YMM register spills (`0` loop bounds checks across all Base64 SIMD + tail paths).
- **Upgraded `u8x32` SIMD Quoted-Printable decoder & RFC 2047 SWAR fast paths (`transfer.blood`):**
  - Upgraded `decode_quoted_printable_checked` main loop from `u8x16` to `u8x32` with inline `=XX` / `=\r\n` cluster decoding inside the SIMD hot loop, plus `u8x16` and scalar tails (`0` bounds traps).
  - Replaced 7-byte `=?utf-8?` scanning in `scan_encoded_word_at` with a single SWAR `load_u64_le` check, carried `is_utf8: bool` on `EncodedWordSpan` to skip charset resolution on multi-word UTF-8 headers, added 48-byte stack decoders (`decode_ew_b64_stack48` / `decode_ew_q_stack48`) for short display names, and marked hot RFC 2047/encoding helpers `@inline(always)`.
- **128-byte single-bitmask MIME boundary scanner & fused SWAR header dispatch (`parser.blood`):**
  - Upgraded `find_nl_dash_dash` to a 128-byte (`4x u8x32`) outer loop gated on a single combined `((c0 | c1) | (c2 | c3)).bitmask() != 0u32` (`0` bounds traps), added fast inline `\r\n`/`\n` advance in `delimiter_at_line_after_dd`, and replaced cross-shard `match_canonical_text_ct` (`sret`) with inline SWAR `match_canonical_text_ct_tag` + `apply_canonical_text_ct_tag` reusing CoW `ContentType`.
  - Inlined 32B/64B field-end scanning and fused inline SWAR dispatch for the 11 canonical RFC-cased hot headers (`Content-Type`, `MIME-Version`, `Content-Transfer-Encoding`, `Content-Disposition`, `From`, `Date`, `To`, `Received`, `X-Mailer`, `Subject`, `Message-ID`) directly in `parse_header_block`, eliminating cross-shard `classify_header_name_trimmed` `sret` copies, 312-byte intermediate `HeaderValue` copies, and spurious `str` retains; factored cold `.Empty` paths into `@cold push_empty_header`.
- **Zero-revalidation UTF-8 slicing, zero-loop Date, address LUT, single-param `Content-Type`, canonical `Message-ID`, and in-place `Received` (`types.blood`, `datetime.blood`, `headers.blood`, `charset.blood`):**
  - Added `@inline(always) slice_known_utf8` emitting `str_slice_v2(..., i1 false)` without redundant UTF-8 re-validation when the message input is already validated UTF-8.
  - Added a straight-line zero-loop fast path in `parse_date_bytes_bounded` for canonical RFC 5322 dates (`0` bounds traps).
  - Added a 256-byte `ADDR_UNQUOTED_LUT` in `parse_address_list_bounded_utf8` (`0` bounds traps), a clean single-parameter fast path in `parse_content_type_bounded_utf8`, a canonical `<id@host>` fast path in `parse_message_ids_bounded_utf8`, and `parse_received_into` (in-place struct writes eliminating 312-byte `Option<Received>` `sret`, folded `'"'` into `REC_CHAR_LUT`, in-pass KV skip, SWAR TLS 1.3 cipher matching, and guarded `ipv6:` prefix check).
  - Marked hot `HeaderValue`, `MessagePart`, `Message`, and `Charset` accessors `@inline(always)`; raised BIR loop bounds-check proof rate from `86.1%` (`2037/2363`) to `91.5%` (`2478/2712`).

### Testing
- Added `v0.2.3` regression tests covering pure-`u8x32`/`pmaddwd` 76-col CRLF/LF Base64 + speculative rollback on malformed blocks + 16B tail, `u8x32` QP across all 32 lane offsets + tails + malformed escapes, RFC 2047 SWAR `=?utf-8?` + 48B/128B decoders, zero-loop canonical dates, `ADDR_UNQUOTED_LUT`, single-param vs fallback `Content-Type`, canonical vs multi `Message-ID`, in-place `Received` with SWAR TLS 1.3 ciphers and IPv6, 128-byte boundary alignment across offsets `0..130`, all 8 canonical text `Content-Type` tags, custom `with_header` overrides, and malformed UTF-8 headers.

## [0.2.2] - 2026-12-30

### Performance
- **Hoisted Portable SIMD Base64 decoder (`transfer.blood`):**
  - Replaced per-line `std.enc.base64_decode_into` calls with an inline portable SIMD (`std.simd.u8x32` + `std.simd.u8x16`, `0 unsafe`) Muła-Lemire decoder (`decode_base64_simd_runs`) that hoists all lookup tables and masks once per body.
  - Decodes 76-column CRLF/LF MIME lines with `32 + 32 + overlapping 16` SIMD blocks (zero scalar tail), 64-column PEM lines with `32 + 32`, and arbitrary 32/16-byte chunks directly into a pre-sized `Vec.zeroed_u8` buffer (`84/84` BIR loop bounds checks proved).
- **Fused SIMD Direct-Store Quoted-Printable decoder (`transfer.blood`):**
  - Replaced `find_byte` + `Bytes.push_bytes`/`push_byte` with a fused `u8x16` SIMD load-scan-store loop writing directly into a pre-sized `Vec.zeroed_u8` buffer alongside the tight `=XX` / `=\r\n` cluster loop (`42/42` BIR loop bounds checks proved), eliminating thousands of per-run `memcpy` and capacity checks.
- **Unrolled 64-byte SIMD MIME boundary scanner & `Copy`-free `ParseFrame` (`parser.blood`):**
  - Added an inline 64-byte (`2x u8x32`) portable SIMD `find_nl_dash_dash` scanner fast-gated on `'-'` (`32/32` BIR bounds checks proved), skipping Base64 bodies at 1 vector load/compare per 32 bytes.
  - Removed owned `boundary: str` from `ParseFrame` (storing `bnd_len`/`bnd_first` and borrowing from `parts[f.part_id].boundary`) and moved `mp_boundary` into `MessagePart`, eliminating per-multipart boundary string clones and drop glue.
- **SWAR header/MIME dispatch, inline SIMD header line scanning & O(1) root header cache (`parser.blood`, `headers.blood`, `transfer.blood`):**
  - Replaced `memcmp` literal checks with SWAR `std.bytes.load_u64_le`/`load_u32_le` across `classify_header_name_trimmed` (`36/36` proved), `intern_ct_lower` (`20/20` proved), `intern_param_val_lossy`, `lookup_protocol_bytes`, `is_received_kv_key`, and `eval_received_token`.
  - Added inline `u8x32` SIMD probes for `:`/`\n` in `parse_header_block` and for `\n` in `find_field_end_from` (`15/15` proved), plus fused fast paths for canonical UTF-8 `text/plain` & `text/html` `Content-Type`, SWAR `Content-Transfer-Encoding` (`base64`, `quoted-printable`, `7bit`, `8bit`), `MIME-Version: 1.0`, and inline `.Raw`/typed header dispatch bypassing `parse_header_form_bounded` 312-byte sret copies.
  - Added an O(1) private root-header index cache (`idx_subject`, `idx_from`, `idx_to`, `idx_date`, `idx_message_id`) on `Message`, tuned initial `Vec` capacities (`headers`: `10`/`3`, `parts`: `6`, `parse_message_ids_bounded`: `1`, `parse_content_type_bounded`: conditional `1`/`0`), and eliminated double part lookups in `part_decoded`/`part_text`.
- **Zero-temporary address-list fast path, RFC 2047 stack decoders & HTML scan (`headers.blood`, `transfer.blood`, `html.blood`):**
  - Added a zero-temporary clean-mailbox fast path in `parse_address_list_bounded` with exact comma-based pre-sizing and `@cold` `parse_address_list_general` fallback.
  - Added zero-allocation stack decoders (`decode_ew_b64_stack` `45/45` proved, `decode_ew_q_stack` `17/17` proved) for single/multi-word RFC 2047 `B`/`Q` payloads and bulk trailing plain-text flushing.
  - Accelerated HTML tag-end scanning in `html_to_text` with `std.bytes.find_byte3`/`find_byte` and plain-text fast skips in `html_to_text`/`text_to_html`.

### Testing
- Added `v0.2.2` regression tests covering 64B/32B-aligned and false-positive MIME boundaries (`--abc` vs `--abcdef`), folded vs flat headers crossing 32B/64B probes, SWAR header/MIME dispatch and O(1) root-header cache (duplicates, missing, nested `message/rfc822`), clean-mailbox vs group/comment/escape address parsing, RFC 2047 stack B/Q + trailing text + ISO-8859-1/Windows-1252, SIMD Base64 (`+`/`/`, irregular wraps, malformed mid-line bytes), SIMD Quoted-Printable across all 16 lane offsets, and HTML quoted attributes.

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
