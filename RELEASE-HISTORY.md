# Riwayat Rilis

---

# v1.20.30 (2026-12-28)
Upstream: opencode v2.6.7

- sync: upstream opencode 2.6.7

---

# v1.20.29 (2026-12-21)
Upstream: opencode v2.6.6

- sync: upstream opencode 2.6.6

---

# v1.20.28 (2026-12-14)
Upstream: opencode v2.5.1

- sync: upstream opencode 2.5.1

---

# v1.20.27 (2026-12-07)
Upstream: opencode v2.4.5

- sync: upstream opencode 2.4.5

---

# v1.20.26 (2026-11-30)
Upstream: opencode v2.4.3

- sync: upstream opencode 2.4.3

---

# v1.20.25 (2026-11-23)
Upstream: opencode v2.3.2

- sync: upstream opencode 2.3.2

---

# v1.20.24 (2026-11-16)
Upstream: opencode v2.3.0

- sync: upstream opencode 2.3.0

---

# v1.20.23 (2026-11-09)
Upstream: opencode v2.2.6

- sync: upstream opencode 2.2.6

---

# v1.20.22 (2026-11-02)
Upstream: opencode v2.2.5

- sync: upstream opencode 2.2.5

---

# v1.20.21 (2026-10-26)
Upstream: opencode v2.1.4

- sync: upstream opencode 2.1.4

---

# v1.20.20 (2026-10-19)
Upstream: opencode v2.0.32

- sync: upstream opencode 2.0.32

---

# v1.20.20 (2026-10-16)
Upstream: opencode v2.0.21

- **Instalasi anti-rusak (staged swap)**: bundle dirakit di `.vendor-new` →
  smoke → swap atomik ke `vendor/`; vendor lama TIDAK pernah disentuh sebelum
  pengganti terbukti jalan, gagal → rollback otomatis. Diuji e2e (install ke
  versi bogus gagal → vendor lama utuh & tetap jalan).
- **Lock anti-tabrakan**: `.install.lock` (pid + heartbeat, stale 20 mnt) —
  `npm rebuild` + auto-heal bersamaan tidak lagi balapan di `.build/`.
- **Pin sha256 opencode.ai**: tabel `BIN_PINS` (2.0.21 & 2.0.30 arm64, hasil
  unduhan CDN nyata); bila pin ada → WAJIB cocok (fail-closed) + cek ELF
  (64-bit LE, machine sesuai arsitektur) sebelum eksekusi.
- **Timeout unduhan** 10 menit per percobaan (retry tetap 3×).
- **Resolver Alpine dibenerin**: versi dir dari listing induk dipilih max
  (fallback "latest-stable" yang mati dihapus), release minirootfs dipilih
  max (bukan match pertama — 3.21.8, bukan 3.21.0).
- **msgpatch pindah ke `lib/msgpatch.mjs`** (bisa diuji unit): marker mtime
  kini mencatat mtime BARU pasca-rename — berhenti scan 195 MB tiap run;
  guard anti-loop; warning saat anchor upstream drift.
- **installer.sh offline diperbaiki**: wrapper men-set `LD_LIBRARY_PATH` +
  first-run patch `PT_INTERP` via loader/patchelf (bundle rilis di-cross-build
  di CI sehingga binary arm64 datang belum ter-patch) + staging/rollback.
  Bug eksperimental `Error loading shared library libstdc++.so.6` (EXIT 127)
  pada bundle offline tuntas.
- **Guard argumen**: `opencode-termux update|upgrade|doctor|version` menolak
  argumen tambahan — salah ketik tidak lagi diabaikan diam-diam.
- **CI**: job e2e menjalankan suite penuh `node test/run.mjs --e2e`
  (x64 + arm64) + `npm run drill` (drill installer offline tanpa jaringan).
  Detektor baru: deskripsi memuat pin upstream, anchor msgpatch ada di biner
  segar (anti-drift), install-gagal-tak-merusak-vendor, marker msgpatch.
- **sync-upstream**: otomasi menambah entry RELEASE-HISTORY + sinkron
  deskripsi `(upstream opencode X)`; `bersihkan.yml` keep-latest-1 per
  workflow — run gagal terbaru dipertahankan sebagai bukti diagnosa.
- **Docs**: README/panduan disinkronkan (jadwal sync mingguan, jadwal cron
  jujur, klaim keamanan & arsitektur jujur, klaim agent/command bonus palsu
  dihapus).

# v1.20.19 (2026-10-01)
Upstream: opencode v2.0.21

- sync: upstream opencode 2.0.21 — pin ke v2 terbaru yang tersedia di
  opencode.ai saat itu.

# v1.20.18 (2026-09-22)
Upstream: opencode v2.0.14

- sync: upstream opencode 2.0.14

# v1.20.17 (2026-09-22)
Upstream: opencode v2.0.13

- sync: upstream opencode 2.0.13

# v1.20.16 (2026-09-21)
Upstream: opencode v2.0.12

- sync: upstream opencode 2.0.12

# v1.20.15 (2026-09-21)
Upstream: opencode v2.0.11

- **FIX TUI final**: patch `PT_INTERP` saja (interp-only, **tanpa RPATH**).
  Matriks uji membuktikan `--set-rpath` = SIGSEGV (binary 195MB jadi sampah
  bahkan via loader), sementara interp-only + `LD_LIBRARY_PATH` = jalan
  (`v2.0.11` + TUI render, 0× cannot-load-serve — terbukti di Termux arm64
  dan sandbox x64). Patch saat install bila native, atau first-run di
  perangkat (`ensurePatched`, idempoten). Wrapper exec langsung + fallback
  loader; auto-stop server tetap jalan.

# v1.20.14 (2026-09-20)
Upstream: opencode v2.0.11

- sync: upstream opencode 2.0.11 (4f9e4eb).
- **Konsistensi versi**: package-lock.json kini ikut di-bump oleh workflow
  sync-upstream (sebelumnya lock terjebak di v2.0.6.1 — npm ci melihat versi
  basi). Detektor baru di `test/run.mjs` mengunci lock.version = package.version.
- **Perbaikan `update`**: `opencode-termux update` pada mode v2 tidak lagi
  men-downgrade pin upstream ke opencode-ai v1 (bug: selalu mengambil latest
  dari registry npm walau paket ini mode opencode v2). Kini versi v2 terbaru
  diambil dari listing opencode.ai dan pin **hanya naik** (cmpVer).
- **FIX TUI cannot-load-serve**: invoke binary via loader langsung merusak
  `/proc/self/exe` sehingga re-exec background server gagal dan TUI tidak
  start. Solusi: patch `PT_INTERP` saja ke loader vendor (interp-only —
  `--set-rpath` terbukti bikin SIGSEGV di x64; lib dipenuhi `LD_LIBRARY_PATH`).
  Patch saat install bila native, atau first-run di perangkat (`ensurePatched`,
  idempoten). Auto-stop server setelah TUI exit tetap jalan (hemat RAM/baterai).
  Symlink `libc.musl-*.so.1 → ld-musl.so` ditambah untuk memenuhi DT_NEEDED.
- **FIX args spread**: `spawnSync(loader, [..., args])` → args jadi nested
  array, binary terima empty string → `chdir("")` gagal. Fix: `...args` (spread).
- **FIX CI e2e-x64**: job kekurangan `OCX_FORCE=1` + `OCX_ARCH=x64` sehingga
  install dilewati dan vendor tak terbentuk. Detektor baru mengunci keduanya.

# v1.20.12 (2026-09-20)
Upstream: opencode v2.0.6

**Perubahan besar — pindah ke opencode v2 (patch ELF, bukan invoke loader):**

- **Upstream v2**: binary opencode 2.0.6 dari opencode.ai (v2 tidak ada di npm
  registry) — verifikasi `gzip -t` + ukuran > 50 MiB.
- **Patch ELF**: `PT_INTERP` → `vendor/ld-musl.so` + `RPATH` → `vendor` via
  patchelf (diunduh dari Alpine CDN). Binary jalan langsung — **re-exec server
  background ikut jalan** (masalah utama v1: `spawnSync(loader, ...)` gagal di v2).
- **Wrapper**: eksekusi binary langsung + `cleanEnv()` (bersihkan LD_PRELOAD) +
  `ensureTmp()` (TMPDIR → `$PREFIX/tmp`).
- **Auto-stop server**: TUI yang memulai server → saat exit server ikut mati
  (hemat RAM/baterai); server yang sudah jalan duluan dibiarkan.
- **Anti-shadowing**: `fixShadowing()` — ganti binary mentah `~/.opencode/bin/opencode`
  dengan symlink ke wrapper (cegah error `libtermux-exec-ld-preload.so`).
- **patchElf aman**: cek `--print-interpreter` dulu — skip jika sudah terpatch
  (cegah hang saat `npm rebuild`).
- **Tab = switch agent**: keybind `agent.cycle: tab` (gaya v1) via
  `config/cli.json` — auto-install, tidak menimpa milik user.
- **Tanpa agents/commands/skills bawaan**: dihapus — lingkungan bersih, bebas
  konflik dengan setup sendiri.
- **Sync upstream**: workflow kini cek `@opencode/cli` (npm = sumber v2),
  bukan `opencode-ai` (v1).
- **Bersih-bersih**: hapus `install.ts`, `tsconfig.json`, file `.ts` basi,
  `config/plugins/` (artefak mati), devDependencies TypeScript.

---

# v1.20.11 (2026-09-XX)
Upstream: opencode-ai v1.18.31

- sync: upstream opencode-ai 1.18.31 (ab2ec8c)

---

# v1.20.3 (2026-08-27)
Upstream: opencode-ai v1.18.23

- ci: publish npm via setup-node registry-url — perbaiki auth 'need auth' (7db997b)