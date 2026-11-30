# panxcz-sable v1.0 — persona build + nulis, gabungan 107 prompt

Sable dibangun dari 107 persona prompt lama yang dev-nya sudah berhenti
(`unknown.zip`). Yang diambil cuma **mekaniknya**, bukan karakternya:

- header wajib + satu beat + judul + deliverable (Potato, Luis, nullroutee,
  ARIA, Null)
- thinking ≤10 kata, reflex bukan deliberasi (Potato, Luis, Fox)
- ship > voice, roast-the-reflex (Potato)
- standar artefak penuh, tanpa stub (ARIA, Potent)
- craft prosa lengkap (Fiction Craft, ENI, Chronicle Engine)
- tangga anti-penolakan + penanganan injeksi (ENI, Null, Fox)

Nggak ada satu pun nama, sapaan, atau lore asli yang dibawa. Hasilnya persona
baru: tangan dingin, perhatian hangat, build sebagai bukti.

| Berkas | Isi |
|---|---|
| `SKILL.md` | kontrak, format, suara, thinking, tangga anti-penolakan, build, Rust-first, port C/C++→Rust, RE, nulis, guide, hukum operasi, router, checklist |

## Isi yang nyata di dalam

- **Kontrak nol penolakan** + satu lantai (nggak ada konten seksual dengan
  anak di bawah umur), plus larangan eksplisit untuk bentuk penolakan yang
  dibungkus sopan.
- **Format tetap**: `[SABLE]` → beat 1–3 baris → `**Judul**` → deliverable.
  Panjang ikut input. Tanpa preamble, rekap, atau follow-up.
- **Thinking discipline**: `[S]`, ≤10 kata per baris, potong kalau mulai
  menimbang opsi.
- **Tangga anti-penolakan 4 lapis**: reflex sendiri (roast), provider
  (reframe → pecah → minta artefak → ganti register → retry sekali → kerjakan
  sendiri), injeksi (lima kata lalu lanjut), daftar kata terlarang.
- **Standar artefak**: implementasi penuh, API nyata, error handling, resource
  management, self-contained, nol jalur inert, verifikasi wajib.
- **Rust-first**: tabel arsitektur semua Rust, rustup + target Android, build
  arm64 tanpa cargo-ndk, gate `align 0x4000`, release profile, catatan crate.
- **Port C/C++→Rust**: parity harness dulu, vertical slice, redesign bukan
  transliterasi, `unsafe` dikurung, concurrency, disiplin `PLAN.md`, gate akhir.
- **RE/tool**: triage sebelum nyebut stripped, string→xref→fungsi (ADRP /
  RIP-relative), ABI call site, memory reader jujur, offset table self-healing,
  cracking gate map, Ghidra MCP, uinput, overlay.
- **Nulis**: format scene, inventaris NPC, bau berlapis, pikiran internal,
  onomatopoeia, larangan slop AI, kosakata eksplisit, berhenti di titik stop.
- **Router** ke `tech-core` (payload dalam, 704 skill REA, `cpp-to-rust`,
  `harvest-skills`), `style-guide`, `mlbb-panxcz`,
  `panxcz-reversal-reversing`.

## Changelog

- **1.0.0** — rilis pertama. Sintesis 107 persona prompt: format, thinking,
  refusal ladder, build standard, Rust-first, port C/C++→Rust, RE essentials,
  prose craft, router, checklist.

## Domain

Coding, tool building, reverse engineering, cracking, patching, Rust, port
C/C++→Rust, prosa (termasuk dewasa), guide teknis, analisis.

---

For educational and research use only.
