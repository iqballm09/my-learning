# Roadmap Belajar Fundamental Software Engineering (Era AI)
*Disusun dari perspektif senior software engineer (>10 tahun) untuk junior/self-taught developer*

> **Asumsi profil target:** developer pemula (fresh graduate atau self-taught 0-1 tahun), belum menentukan spesialisasi final, ingin fondasi kuat sebelum mendalami stack tertentu. Jika kamu sudah punya fokus spesifik (backend/frontend/mobile) atau timeline berbeda, sesuaikan estimasi waktu di bagian Fase 2 ke atas.

---

## Cara Pakai Roadmap Ini

Roadmap ini disusun berdasarkan **prasyarat**, bukan sekadar daftar topik keren. Artinya: jangan loncat ke Fase 3 kalau Fase 1 belum solid — ini kesalahan #1 yang saya lihat di hampir semua junior yang saya mentoring. Mereka buru-buru belajar framework (React, Next.js, NestJS) tanpa paham *kenapa* framework itu didesain seperti itu, lalu stuck begitu ada bug yang tidak ada di tutorial.

⚠️ **Jebakan umum junior yang perlu diwaspadai:**
- Skip struktur data & algoritma karena "toh ada library" — giliran interview atau optimasi performa, tidak tahu harus mulai dari mana
- Belajar 5 framework tapi tidak paham HTTP, database indexing, atau cara kerja OS di baliknya
- Terlalu bergantung pada AI coding assistant tanpa bisa memverifikasi apakah kode yang dihasilkan benar
- Menghindari membaca dokumentasi resmi karena "ribet", padahal itu skill paling penting jangka panjang

---

## FASE 1 — Computer Science Fundamentals
*Prasyarat untuk semua fase berikutnya. Jangan skip meski terasa "tidak langsung dipakai kerja".*

### 1.1 Logika Pemrograman & Struktur Data Dasar
- [ ] Variabel, tipe data, control flow (if/else, loop)
- [ ] Array, linked list, stack, queue, hash map, tree, graph — konsep dan use case masing-masing
- **Kenapa penting:** ini bahasa dasar untuk berpikir tentang masalah komputasi apa pun, terlepas dari bahasa pemrograman
- **Level target:** bisa implementasi dari nol tanpa library, paham trade-off antar struktur data
- **Estimasi waktu:** 4-6 minggu
- **Sumber belajar:**
  - [CS50 (Harvard, gratis)](https://cs50.harvard.edu/x/) — fondasi CS paling solid dan gratis
  - [freeCodeCamp - Data Structures](https://www.freecodecamp.org/) — praktik langsung dengan JavaScript

### 1.2 Algoritma & Kompleksitas (Big O)
- [ ] Sorting & searching algorithms
- [ ] Analisis kompleksitas waktu/ruang (Big O notation)
- [ ] Rekursi, dynamic programming (level dasar)
- **Kenapa penting:** dasar untuk menulis kode yang scalable, dan masih jadi standar screening interview di banyak perusahaan
- **Level target:** bisa menjelaskan Big O dari kode yang ditulis sendiri, bisa memilih algoritma yang tepat untuk kasus sederhana
- **Estimasi waktu:** 4 minggu (paralel dengan 1.1)
- **Sumber belajar:**
  - [NeetCode (gratis + berbayar)](https://neetcode.io/) — kurikulum terstruktur untuk algoritma
  - Buku: *Grokking Algorithms* oleh Aditya Bhargava — cocok untuk pemula, penjelasan visual (berbayar, tapi worth it)

### 1.3 Cara Kerja Komputer (Dasar)
- [ ] Memory (stack vs heap), CPU, cara kode dieksekusi
- [ ] Konsep OS dasar: process, thread, concurrency
- **Kenapa penting:** membantu debugging masalah performa dan memahami kenapa bug tertentu terjadi (memory leak, race condition)
- **Level target:** paham konsep, tidak perlu bisa membangun OS
- **Estimasi waktu:** 2 minggu
- **Sumber belajar:**
  - [CS50 juga mencakup ini](https://cs50.harvard.edu/x/)
  - [Teach Yourself CS](https://teachyourselfcs.com/) — kurasi resource CS gratis yang sangat bagus

---

## FASE 2 — Programming Fundamentals & Bahasa Pemrograman
*Pilih 1 bahasa utama dulu, kuasai sampai dalam, baru belajar bahasa lain.*

### 2.1 Bahasa Pemrograman Utama (pilih sesuai minat: JavaScript/TypeScript, Python, Go, Java)
- [ ] Sintaks dasar sampai advanced (closures, async, error handling)
- [ ] Paradigma: OOP dan functional programming — bukan cuma sintaks, tapi kapan pakai yang mana
- **Kenapa penting:** bahasa adalah tools, tapi kedalaman di satu bahasa membentuk mental model yang transferable ke bahasa lain
- **Level target:** bisa membaca dan menulis kode idiomatic, paham error handling dengan benar
- **Estimasi waktu:** 6-8 minggu
- **Sumber belajar:**
  - [The Odin Project (gratis, full-stack path)](https://www.theodinproject.com/)
  - Dokumentasi resmi bahasa yang dipilih (contoh: [MDN untuk JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript))

### 2.2 Version Control (Git)
- [ ] Branching, merging, rebasing, resolving conflict
- [ ] Git workflow (feature branch, PR review)
- **Kenapa penting:** wajib mutlak untuk kerja tim, ini bukan "nice to have"
- **Level target:** nyaman pakai command line git, tidak takut merge conflict
- **Estimasi waktu:** 1-2 minggu
- **Sumber belajar:**
  - [Learn Git Branching (interaktif, gratis)](https://learngitbranching.js.org/)
  - [Pro Git Book (gratis)](https://git-scm.com/book/en/v2)

### 2.3 Clean Code & Software Design Principles
- [ ] Naming, function size, SOLID principles
- [ ] Design patterns dasar (Factory, Singleton, Strategy — secukupnya, jangan over-engineer)
- **Kenapa penting:** kode yang jalan itu mudah, kode yang bisa dibaca dan dimaintain orang lain (termasuk diri sendiri 6 bulan kemudian) itu skill sesungguhnya
- **Level target:** bisa refactor kode berantakan jadi rapi, paham kapan pattern dibutuhkan vs kapan berlebihan
- **Estimasi waktu:** 3 minggu
- **Sumber belajar:**
  - Buku: *Clean Code* oleh Robert C. Martin (berbayar, tapi jadi standar industri)
  - [Refactoring Guru (gratis untuk basic)](https://refactoring.guru/)

---

## FASE 3 — System & Networking Fundamentals

### 3.1 HTTP, Web, dan API
- [ ] HTTP methods, status codes, headers, cookies/sessions
- [ ] REST API design, dasar GraphQL
- **Kenapa penting:** hampir semua aplikasi modern komunikasi lewat HTTP — ini bukan "framework knowledge", ini fondasi web
- **Level target:** bisa desain REST API yang sesuai konvensi, paham autentikasi dasar (JWT, session)
- **Estimasi waktu:** 3 minggu
- **Sumber belajar:**
  - [MDN - HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP)
  - [roadmap.sh - Backend Roadmap](https://roadmap.sh/backend) — peta visual lengkap

### 3.2 Database (SQL & NoSQL)
- [ ] Relational database: normalisasi, indexing, query optimization
- [ ] NoSQL: kapan pakai dan trade-off-nya vs SQL
- **Kenapa penting:** data adalah jantung sebagian besar aplikasi; salah desain schema di awal akan menyulitkan seumur hidup proyek
- **Level target:** bisa desain schema normal, paham cara kerja index dan kapan query jadi lambat
- **Estimasi waktu:** 4 minggu
- **Sumber belajar:**
  - [SQLBolt (interaktif, gratis)](https://sqlbolt.com/)
  - [Use The Index, Luke! (gratis)](https://use-the-index-luke.com/)

### 3.3 System Design Dasar
- [ ] Load balancing, caching, horizontal vs vertical scaling
- [ ] Konsep microservices vs monolith (level pengantar)
- **Kenapa penting:** meski masih junior, paham gambaran besar arsitektur membantu keputusan kecil sehari-hari
- **Level target:** paham konsep, bisa mengikuti diskusi arsitektur tim, belum harus jadi expert
- **Estimasi waktu:** 3 minggu
- **Sumber belajar:**
  - [System Design Primer (GitHub, gratis)](https://github.com/donnemartin/system-design-primer)
  - [ByteByteGo YouTube (gratis)](https://www.youtube.com/@ByteByteGo)

---

## FASE 4 — Software Engineering Practices

### 4.1 Testing
- [ ] Unit test, integration test, dasar E2E test
- [ ] Test-driven development (konsep, tidak wajib dipraktikkan ketat)
- **Kenapa penting:** kode tanpa test itu kode yang tidak berani diubah — ini menghambat kecepatan tim jangka panjang
- **Level target:** bisa menulis unit test yang meaningful (bukan sekadar coverage tinggi)
- **Estimasi waktu:** 2-3 minggu
- **Sumber belajar:**
  - Dokumentasi resmi testing framework sesuai bahasa (contoh: [Jest Docs](https://jestjs.io/))

### 4.2 CI/CD Dasar
- [ ] Konsep pipeline, automated testing & deployment
- **Kenapa penting:** paham alur dari commit sampai production membuat kamu tidak "buta" terhadap proses tim
- **Level target:** paham konsep, bisa baca/modifikasi pipeline sederhana (contoh: GitHub Actions)
- **Estimasi waktu:** 1-2 minggu
- **Sumber belajar:**
  - [GitHub Actions Docs (gratis)](https://docs.github.com/en/actions)

### 4.3 Software Development Lifecycle & Kolaborasi
- [ ] Agile/Scrum dasar, code review etiquette, dokumentasi teknis
- **Kenapa penting:** engineering itu kerja tim; komunikasi teknis sama pentingnya dengan kemampuan coding
- **Level target:** bisa memberi & menerima code review dengan konstruktif
- **Estimasi waktu:** 1 minggu (lebih ke pembiasaan daripada belajar teori)
- **Sumber belajar:**
  - [Google's Code Review Guidelines (gratis)](https://google.github.io/eng-practices/review/)

---

## FASE 5 — AI-Augmented Engineering Skills
*Ini bagian yang membedakan roadmap 2026 dari roadmap 5 tahun lalu.*

### 5.1 Bagian Fundamental yang TETAP Wajib Dikuasai Manual
Meski ada AI coding assistant, hal-hal berikut **tidak boleh** didelegasikan penuh ke AI:
- **Struktur data & algoritma (Fase 1):** AI bisa menulis kode sorting, tapi kamu harus tahu *kenapa* itu benar dan kapan itu tidak optimal — AI tidak selalu memilih solusi paling efisien
- **Debugging manual:** AI sering "percaya diri" memberikan fix yang salah; kalau kamu tidak paham fundamental, kamu tidak bisa memverifikasi apakah fix itu benar atau justru menutupi bug lain
- **System design & database schema:** keputusan arsitektur punya konsekuensi jangka panjang yang AI tidak punya konteks bisnis untuk menilai
- **Security judgment:** AI bisa menulis kode yang "jalan" tapi rawan security hole (SQL injection, exposed secrets) kalau tidak diarahkan dengan benar

### 5.2 Skill Baru yang Dibutuhkan di Era AI
- [ ] **Code review terhadap output AI** — kemampuan membaca kode yang dihasilkan AI secara kritis, bukan copy-paste langsung
- [ ] **Prompt engineering untuk coding** — cara memberi konteks yang tepat ke AI assistant agar output relevan dengan codebase (contoh: AGENTS.md, DOMAIN.md sebagai context)
- [ ] **Debugging AI-generated code** — AI sering menghasilkan kode yang terlihat benar tapi punya edge case yang terlewat
- [ ] **Tahu kapan TIDAK pakai AI** — untuk keputusan arsitektur kritis atau kode yang menyentuh data sensitif, verifikasi manual tetap wajib
- **Kenapa penting:** AI coding assistant sudah jadi bagian standar workflow engineering; yang membedakan engineer baik dan buruk sekarang bukan "bisa pakai AI atau tidak", tapi seberapa kritis mereka memverifikasi hasilnya
- **Estimasi waktu:** ongoing, dipraktikkan paralel dengan semua fase di atas
- **Sumber belajar:**
  - [Anthropic - Prompt Engineering Guide (gratis)](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
  - Praktik langsung: gunakan AI assistant untuk tugas nyata, lalu biasakan selalu bertanya "kenapa solusi ini benar?" sebelum menerima output-nya

---

## Tabel Ringkasan Roadmap

| Fase | Topik Utama | Estimasi Waktu | Sumber Utama |
|---|---|---|---|
| 1 | Computer Science Fundamentals (struktur data, algoritma, cara kerja komputer) | ~10-12 minggu | CS50, NeetCode, Teach Yourself CS |
| 2 | Programming Fundamentals (bahasa utama, Git, clean code) | ~10-11 minggu | The Odin Project, Learn Git Branching, Clean Code |
| 3 | System & Networking (HTTP/API, database, system design dasar) | ~10 minggu | MDN, SQLBolt, System Design Primer |
| 4 | Software Engineering Practices (testing, CI/CD, kolaborasi) | ~4-6 minggu | Jest Docs, GitHub Actions Docs, Google Eng Practices |
| 5 | AI-Augmented Engineering Skills | Ongoing (paralel semua fase) | Anthropic Prompt Engineering Guide, praktik langsung |

**Total estimasi Fase 1-4 (sekuensial):** ~34-39 minggu (~8-9 bulan) dengan intensitas belajar konsisten 10-15 jam/minggu. Fase 5 dipraktikkan bersamaan sejak awal, bukan menunggu fase lain selesai.

---

## Catatan Penutup dari "Mentor"

Roadmap ini panjang, dan itu memang tujuannya — fundamental software engineering memang tidak instan. Tapi jangan terjebak paralysis karena merasa harus 100% menguasai satu fase sebelum lanjut. Aturan praktis yang saya pakai ke junior yang saya mentoring: **paham 70% cukup untuk lanjut, sisanya akan mengendap sambil praktik di fase berikutnya.**

Yang paling sering saya lihat gagal bukan yang lambat belajar fundamental, tapi yang skip fundamental demi buru-buru "bisa bikin aplikasi". Aplikasi yang dibuat tanpa fondasi biasanya jalan di awal, lalu runtuh saat kompleksitas naik — dan saat itu terjadi, tidak ada AI assistant yang bisa menyelamatkan kalau kamu sendiri tidak paham apa yang salah.
