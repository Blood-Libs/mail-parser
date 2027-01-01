# mail_parser (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mail-parser/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mail-parser/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mail-parser@v0.2.4 --name mail_parser`
> **Docs & Benchmarks:** [blood-libs.github.io/mail-parser/](https://blood-libs.github.io/mail-parser/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.645 ms | 0.664 ms | **Blood 1.03× faster** |
| WASM32 `Oz` gz | 83.6 KiB | 121.0 KiB | -31% |
| Native ELF / RSS | 379.8 KiB / 2404 KiB | 702.0 KiB / 2788 KiB | -46% ELF |
| LLVM Tests | 59/59 passed (1.20s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Fault-tolerant RFC 5322 / MIME / Multipart email parser written in **Blood `v0.0.26`**, an independent idiomatic port of Rust's [`stalwartlabs/mail-parser`](https://github.com/stalwartlabs/mail-parser).

- **100% pure and memory-safe:** `caps: []` and **`0 unsafe`**, operating strictly on in-memory `[u8]` slices.
- **Native and freestanding `wasm32-unknown-unknown` ready:** zero syscalls, FS, threads, FFI, or host imports — ready for sandboxed environments and Edge/Email Workers.
- **Lazy decoding & DoS hardened:** message bodies and attachments are decoded on demand; explicit caps on MIME nesting depth, part count, header count, header block size, and transfer-encoded `message/rfc822` nesting defend against MIME bombs.

## Installation

```sh
blood pkg add github:Blood-Libs/mail-parser@v0.2.4 --name mail_parser
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_worker"
    version: "0.1.0"
    src: "."
    deps: [
        Dep {
            name: "mail_parser"
            source: .Git { url: "https://github.com/Blood-Libs/mail-parser.git", tag: "v0.2.4" }
            caps: []
        }
    ]
}
```

To run checks and tests locally with Blood `v0.0.26`:

```sh
blood check
blood test --engine native   # or --engine vm
blood lint
```

## Quick Start

### Full MIME parsing with attachments and nested `message/rfc822`

```blood
namespace example;

use mail_parser.{MessageParser, parse_str}

pub fn inspect(raw_email: str) -> Option<str> {
    let msg = parse_str(raw_email)?

    // Decoded headers (RFC 2047, addresses/groups, RFC 5322/3339 dates)
    let subject = msg.subject() ?? "(no subject)"
    let sender = if msg.from() is .Some(fr) {
        if fr.first() is .Some(mb) { mb.address ?? "" } else { "" }
    } else {
        ""
    }
    let iso_date = if msg.date() is .Some(dt) { dt.to_rfc3339() } else { "" }

    // Bodies with automatic HTML <-> plain-text fallback (RFC 8621)
    let text = msg.body_text() ?? ""
    let html = msg.body_html() ?? ""

    // Regular attachments vs inline CID attachments (multipart/related)
    for att in msg.attachments() {
        let name = att.attachment_name() ?? "unnamed"
        let bytes = msg.part_decoded(att.id)
        if att.is_message() {
            if msg.nested_message(att.id) is .Some(inner) {
                let _ = inner.subject()
                let _ = inner.body_text()
            }
        }
        let _ = (name, bytes)
    }

    for inl in msg.inline_attachments() {
        let _ = inl.content_id()
    }

    // SMTP trace (Received) and authentication (Authentication-Results / RFC 8601)
    let _ = msg.all_received()
    let _ = msg.authentication_results()

    let _ = (sender, iso_date, text, html)
    .Some(subject)
}
```

### Anti-MIME-bomb limits and fast `parse_headers` mode

```blood
namespace example;

use mail_parser.{HeaderForm, MessageParser}

pub fn route_headers_only(raw: [u8]) -> Option<str> {
    let parser = MessageParser.new()
        .with_max_depth(32)
        .with_max_parts(1024)
        .with_max_headers(256)
        .with_max_header_size(65536)
        .with_max_encoded_nesting(2)
        .with_header("X-Custom-Date", .Date)

    let msg = parser.parse_headers(raw)?
    msg.subject()
}
```

## Module Architecture

| File | Responsibility |
|---|---|
| `types.blood` | Public types (`Encoding`, `Charset`, `PartFlags`, `DecodeProblems`, `PartKind`, `PartRole`, `HeaderName`, `HeaderForm`, `HeaderValue`, `Header`, `DateTime`, `Mailbox`, `Group`, `Address`, `AddressList`, `ContentType`, `Received`, `AuthResults`). |
| `charset.blood` | UTF-8 transcoding: UTF-8, US-ASCII, ISO-8859-1 / Latin1, Windows-1252, ISO-8859-2..16, Windows-1250..1258, Windows-874, KOI8-R/U, Macintosh, IBM850, TIS-620, UTF-7, and UTF-16 (LE/BE/BOM with surrogate pairs). |
| `transfer.blood` | Fault-tolerant `base64`, `quoted-printable`, `7bit`/`8bit`/`binary`, percent-decoding (RFC 2231/5987), and RFC 2047 encoded-words (`B`/`Q`, adjacent concatenation, split multi-byte UTF-8 reassembly). |
| `html.blood` | `html_to_text` (strips `<head>`/`<style>`/`<script>`/`<template>` and comments; decodes HTML5 named/numeric/C1 entities) and `text_to_html`. |
| `datetime.blood` | RFC 5322/2822/822 date parsing, legacy formats (`ctime`, 2/3-digit years, comments), named and numeric timezones, RFC 3339, and pre-1970 Unix timestamps. |
| `headers.blood` | Header parsers: RFC 5322 addresses & groups, RFC 5233 subaddressing, `Content-Type`/`Content-Disposition` (RFC 2231/5987 + RFC 2047), `Message-ID`/`In-Reply-To`/`References`/`Content-ID`, `Received` (IPv4/IPv6/TLS), `Authentication-Results` (RFC 8601), and `thread_name` (RFC 5256). |
| `parser.blood` | Iterative MIME/multipart engine tolerant to CRLF/LF, delimiter fallback, RFC 8621 classification, nested `message/rfc822` and `message/global` (including transfer-encoded), DoS caps, and `Message`/`MessagePart`/`MessageParser` API. |

## Parity vs `stalwartlabs/mail-parser` (`1.1.2`)

| Area / RFC | Upstream Rust | Blood (`mail_parser`) | Notes |
|---|---|---|---|
| **RFC 5322 / 2822 / 822** (structure, CRLF/LF, folding/unfolding) | Full | Full | Iterative without unbounded recursion; tolerant to malformed inputs. |
| **RFC 2045–2049** (MIME, `base64`, `quoted-printable`, `7bit`/`8bit`/`binary`) | Full | Full | Lazy decoding + diagnostics via `DecodeProblems`. |
| **RFC 2047** (`=?charset?B\|Q?...?=`, adjacent words, split multi-byte) | Full | Full | Supports language tags (`*pt-br`), folded lines, and literal fallback. |
| **RFC 2231 / RFC 5987** (continued `*0*`/`*1*` and encoded params) | Full | Full | Reconstructs out-of-order sections and UTF-8 split across continuations. |
| **Addresses & Groups (RFC 5322 + RFC 5233)** | Full | Full | Preserves document order, escaped quotes, nested comments, and empty groups. |
| **Dates (RFC 5322 + legacy + RFC 3339)** | Full | Full | Includes `UTC`/`GMT`/named offsets, 2/3-digit years, `ctime`, and pre-1970 timestamps. |
| **`Received` (RFC 5321 / 3848)** | Full | Full | `from`, `from_ip` (IPv4/IPv6), `from_iprev`, `by`, `via`, `with`, `tls_version`, `tls_cipher`, `id`, `for`, `date`. |
| **`Authentication-Results` (RFC 8601)** | Raw text | Structured (`AuthResults`) | Extracts `authserv_id`, methods (`spf`, `dkim`, `dmarc`, `arc`), and `ptype.property=value`. |
| **MIME Tree** (`mixed`, `alternative`, `related`, `signed`, `digest`, `message/rfc822`, `message/global`) | Full | Full | Includes transfer-encoded `message/rfc822` and `body_text()`, `body_html()`, `attachments()`, `inline_attachments()`, `headers()`. |
| **RFC 8621 Classification + `html_to_text` / `text_to_html`** | Full | Full | Automatic text/HTML fallback + separation of regular vs inline CID attachments. |
| **Anti-MIME-bomb limits** (`max_depth`, `max_parts`, `max_headers`, `max_header_size`, `max_encoded_nesting`) | Full | Full | Sets `FLAG_LIMIT_REACHED`, `FLAG_HEADER_LIMIT`, `FLAG_NESTING_LIMIT` without trapping. |
| **Unicode & single-byte charsets** (35+ labels/aliases) | Full | Full | Resolved internally with zero external dependencies. |
| **Legacy CJK multi-byte charsets** (Shift_JIS, GBK, Big5, EUC-KR, ISO-2022-JP) | Optional `encoding_rs` feature | Not included (lossy UTF-8 fallback + `PROBLEM_UNKNOWN_CHARSET`) | Kept out of core to avoid >300 KB tables; pair with `Blood-Libs/xml-encoding` if needed. |
| **SIMD kernels** (AVX2/SSE2/NEON) | SIMD / `memchr` | Portable scalar Blood | `0 unsafe`, native + freestanding WASM32 ready. |

## Known Limitations

1. **Legacy CJK multi-byte charsets** (`Shift_JIS`, `GBK`/`GB18030`, `Big5`, `EUC-JP`, `EUC-KR`, `ISO-2022-JP`): reported in `PROBLEM_UNKNOWN_CHARSET` with safe lossy UTF-8 fallback (use [`Blood-Libs/xml-encoding`](https://github.com/Blood-Libs/xml-encoding) for full WHATWG CJK transcoding).
2. **Scalar scanning:** keeps `0 unsafe` and direct `wasm32-unknown-unknown` portability rather than hand-written SIMD intrinsics.
3. **Parser-only:** like `stalwartlabs/mail-parser`, does not build or serialize MIME messages.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.4` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `stalwartlabs/mail-parser` 1.1.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`1339984523120199110`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse 60 RFC 5322/MIME emails (571 KiB total: multipart/mixed + alternative, RFC 2047 B/Q headers, folding, Quoted-Printable, Base64 attachments) and decode bodies and attachments.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.645 ms/call | 0.664 ms/call | **Blood 1.03× faster** |
| **`v0.1.0` → `v0.2.4` speedup** | `2.299 ms` → **`0.645 ms`** | — | **3.57× faster** (3.23× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2404 KiB | 2788 KiB | -14% |
| **Native ELF binary** (stripped release) | 379.8 KiB | 702.0 KiB | -46% |
| **Release build time** (cold) | 4.0s | 5.8s | 1.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.056 ms/call | 0.945 ms/call | Rust 1.12× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 268.4 KiB / **101.3 KiB** | 401.8 KiB / 134.0 KiB | -24% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 193.1 KiB / **83.6 KiB** | 334.1 KiB / 121.0 KiB | -31% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=59 executed=59 passed=59 failed=0 skipped=0 refused=0` (1.20s) | — | 0 failed, 0 refused |

> **Honest note:** Across `v0.2.0`→`v0.2.4`, SIMD Base64, `u8x16` Quoted-Printable (0 traps), single-pass streaming `Received` parsing, 256B LUT address/header scanners, straight-line RFC 5322 date parsing, and `@overflow(wrap)` delivered a **3.57× speedup** over `v0.1.0` (`2.299 ms` → `0.645 ms`), flipping the lead to **Blood 1.03× faster natively** while Rust `mail-parser` still leads **1.12×** in WASM32, with `0 unsafe`, -46% ELF, -31% `Oz` gzipped WASM, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

- Inspired by the design and specification of [`stalwartlabs/mail-parser`](https://github.com/stalwartlabs/mail-parser) (Copyright © 2020 Stalwart Labs, `Apache-2.0 OR MIT`).
- See [`NOTICE.md`](./NOTICE.md) for upstream attribution and commit references.
- Distributed under the **Apache-2.0** license ([`LICENSE`](./LICENSE)).
