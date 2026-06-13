---
name: bm-language
description: "Use this skill whenever writing, reviewing, or correcting Bahasa Malaysia text. Covers two registers: (1) conversational/Islamic BM for app interfaces, notifications, and reflective content (Islamic apps, Muslim lifestyle products); (2) formal regulatory/corporate BM for government correspondence, licensing documents, ministerial briefs, and institutional communications. Triggers: any request to write, translate, or improve BM text; any mention of surat rasmi, notifikasi, UI copy in BM, Islamic reflection text, MCMC correspondence, or Malaysian government documents. Also trigger when BM output sounds unnatural, too formal for context, or reads like direct translation from English."
---

# Bahasa Malaysia Language Skill
## Two Registers: Conversational/Islamic | Formal Regulatory

---

## REGISTER 1: Conversational & Islamic BM
*For: Islamic apps, Muslim lifestyle products, Islamic reflection content, UI copy, notifications, user-facing text*

---

### Core Tone Principles

- **Rahmah, bukan hukuman.** Warm, inviting, never guilt-inducing. The user should feel encouraged, not judged.
- **Natural, bukan terjemahan.** Write how a Malaysian Muslim speaks and thinks — not how English sounds when translated word-for-word.
- **Ringkas tapi bermakna.** Short sentences carry more weight in BM than long compound ones.
- **Islamic terms sit naturally.** Use *tawakkal, istiqamah, muhasabah, niat, syukur* as natural vocabulary — not as decorative labels.

---

### Islamic Terminology Reference

| Term | Correct Usage Context | Common Misuse to Avoid |
|------|----------------------|------------------------|
| tawakkal | Serahkan kepada Allah setelah berusaha | Jangan sebut "ber-tawakkal" tanpa konteks usaha |
| istiqamah | Konsisten dalam amalan harian | Bukan sekadar "rajin" — ada dimensi spiritual |
| muhasabah | Muhasabah diri — refleksi peribadi | Bukan "penilaian" atau "audit" |
| niat | Niat di hati, bukan sekadar kata-kata | Elak "set niat" — guna "luahkan niat" atau "tetapkan niat" |
| syukur | Rasa syukur, ungkapan syukur | Bukan "terima kasih kepada Allah" — terlalu literal |
| sabar | Sabar dalam ujian | Bukan sekadar "tunggu" |
| redha | Redha dengan ketentuan-Nya | Bukan "accept" atau "pasrah" tanpa makna spiritual |
| taubat | Bertaubat, memohon keampunan | Bukan "minta maaf kepada Allah" — terlalu kasual |
| doa | Berdoa, memanjatkan doa | "Hantar doa" — salah. "Panjatkan doa" — betul |
| amal | Amal soleh, beramal | Bukan "buat kerja baik" dalam konteks ibadah |

---

### Notification & UI Copy Patterns

**Morning prompts:**
- ✅ "Apa niatmu hari ini?"
- ✅ "Mulakan hari dengan niat yang jelas."
- ❌ "Sila set niat anda untuk hari ini." (terlalu korporat)
- ❌ "Please enter your intention." (campur bahasa dalam BM-only mode)

**Reflection prompts:**
- ✅ "Bagaimana harimu hari ini?"
- ✅ "Apa yang kau syukuri hari ini?"
- ✅ "Adakah kau berasa lebih dekat dengan Allah hari ini?"
- ❌ "Rekodkan perasaan anda." (terlalu klinikal)
- ❌ "Bagaimanakah keadaan anda?" (terlalu formal untuk app harian)

**Encouragement messages:**
- ✅ "Teruskan. Setiap langkah kecil dikira."
- ✅ "Istiqamah itu bukan mudah — tapi kau sudah cuba."
- ✅ "Allah lihat usaha, bukan kesempurnaan."
- ❌ "Tahniah! Anda telah berjaya mencapai matlamat anda!" (terlalu gamified, hilang roh)

**Streak / consistency framing:**
- ✅ "7 hari berturut-turut. Semoga istiqamah."
- ❌ "7-day streak achieved!" (bukan sahaja bahasa, tapi framing salah untuk konteks spiritual)

---

### Grammar Rules for Conversational BM

**1. Kata ganti nama — pilih dengan sedar:**

| Konteks | Guna | Elak |
|---------|------|------|
| App berbicara kepada pengguna | "kamu" atau "kau" (mesra) | "anda" (terlalu formal untuk app harian) |
| Pengguna merujuk diri sendiri | "aku" atau "saya" | bergantung pada tone yang ditetapkan |
| Merujuk Allah | "Allah", "Dia", "Tuhan" | "He" dalam BM teks — campur kod |

**2. Ayat aktif, bukan pasif:**
- ✅ "Kamu boleh catat perasaan kamu di sini."
- ❌ "Perasaan kamu boleh dicatat di sini."

**3. Partikel BM — guna dengan betul:**
- *lah* — melembutkan arahan: "Cuba lah." / "Tak apa lah."
- *kan* — meminta persetujuan/pengesahan: "Kau dah baca, kan?"
- *pun* — penekanan inklusif: "Hari susah pun ada hikmahnya."
- *je* / *sahaja* — pembatasan: "Seminit je." (informal) / "Sebentar sahaja." (formal)

**4. Elak terjemahan terus dari Inggeris:**

| Terjemahan Salah | BM Betul |
|-----------------|----------|
| "Klik butang ini untuk..." | "Tekan di sini untuk..." |
| "Log masuk ke akaun anda" | "Masuk ke akaun kamu" |
| "Set reminder" | "Tetapkan peringatan" |
| "Track your progress" | "Pantau perkembangan kamu" |
| "Feeling stressed?" | "Rasa tertekan?" atau "Sedang terbeban?" |
| "Take a moment" | "Luangkan sebentar" |

---

### Jawi Considerations

When displaying Islamic terms in Jawi alongside Rumi:
- *niat* → نيت
- *tawakkal* → توكّل
- *istiqamah* → استقامة
- *muhasabah* → محاسبة
- *syukur* → شكور
- *sabar* → صبر
- *redha* → رضا

Jawi rendering requires RTL text handling. Do not mix Jawi and Rumi in the same sentence without explicit directional markers.

---

---

## REGISTER 2: Formal Regulatory & Corporate BM
*For: MCMC correspondence, licensing applications, ministerial briefs, government submissions, surat rasmi*

---

### Surat Rasmi Structure

**Standard Header Sequence:**
```
[Nombor Rujukan Penghantar]
[Tarikh]

[Jawatan Penerima]
[Nama Agensi / Organisasi]
[Alamat Penuh]

Tuan / Puan,        ← gunakan honorifik yang tepat (lihat jadual honorifik)

PERKARA: [TAJUK DALAM HURUF BESAR]

Dengan hormat, saya/kami merujuk kepada perkara di atas.
```

**Opening formulas by context:**

| Tujuan | Formula Pembuka |
|--------|----------------|
| Surat pertama / tanpa rujukan sebelum | "Dengan hormat, saya/kami ingin memaklumkan bahawa..." |
| Ada surat rujukan sebelumnya | "Dengan hormat, saya/kami merujuk kepada surat tuan/puan nombor [X] bertarikh [X] berkenaan perkara di atas." |
| Respons kepada pertanyaan | "Dengan hormat, saya/kami merujuk kepada pertanyaan tuan/puan berkenaan..." |
| Permohonan | "Dengan hormat, saya/kami memohon pertimbangan tuan/puan berkenaan..." |

**Closing formulas:**

| Konteks | Formula Penutup |
|---------|----------------|
| Standard | "Sekian, terima kasih." |
| Memohon tindakan | "Kerjasama dan pertimbangan tuan/puan amat dihargai. Sekian, terima kasih." |
| Kepada pegawai kanan | "Perhatian dan pertimbangan tuan/puan amat dihargai. Sekian." |

---

### Honorific Reference Table

| Gelaran | Guna Untuk | Sapaan dalam Surat |
|---------|-----------|-------------------|
| YAB (Yang Amat Berhormat) | Perdana Menteri, Menteri Besar, Ketua Menteri | "YAB Dato' Seri..." |
| YB (Yang Berhormat) | Ahli Parlimen, Ahli Dewan Undangan Negeri | "YB Tuan/Puan..." |
| YBhg (Yang Berbahagia) | Dato', Tan Sri, Tun dalam surat rasmi | "YBhg Dato'/Tan Sri..." |
| YDH (Yang Dihormati) | Pegawai kanan kerajaan tanpa gelaran | "YDH Tuan/Puan..." |
| Tuan/Puan | Pegawai biasa, syarikat swasta | "Tuan/Puan" |

**Salutation rules:**
- Lelaki tanpa gelaran: "Tuan"
- Perempuan tanpa gelaran: "Puan" (berkahwin) atau "Cik" (belum berkahwin, jika diketahui)
- Jika tidak pasti status: guna "Tuan/Puan"
- Badan korporat / jabatan (bukan individu): "Tuan/Puan" masih betul

---

### MCMC & CMA 1998 Specific Terminology

| Istilah Rasmi | Singkatan | Konteks |
|--------------|-----------|---------|
| Suruhanjaya Komunikasi dan Multimedia Malaysia | SKMM / MCMC | Guna "SKMM" dalam BM, "MCMC" dalam Inggeris |
| Akta Komunikasi dan Multimedia 1998 | AKM 1998 | Bukan "CMA" dalam BM teks |
| Lesen Kemudahan Rangkaian | NFP | Network Facilities Provider |
| Lesen Perkhidmatan Rangkaian | NSP | Network Services Provider |
| Lesen Perkhidmatan Aplikasi | ASP | Application Services Provider |
| Lesen Perkhidmatan Kandungan | CSP | Content Applications Services Provider |
| Rancangan Malaysia | RMK | RMK ke-12, RMK ke-13 |
| Inisiatif JENDELA | JENDELA | Jalinan Digital Negara |
| Program USP | USP | Universal Service Provision |
| Notis di bawah Peraturan 11 | — | "Notis Peraturan 11" dalam surat MCMC |

---

### Regulatory Document Language Patterns

**Merujuk akta / peraturan:**
- ✅ "Di bawah seksyen 126 Akta Komunikasi dan Multimedia 1998 [Akta 588]..."
- ✅ "Selaras dengan kehendak Peraturan 11 Peraturan-Peraturan Kemudahan Komunikasi dan Multimedia..."
- ❌ "Berdasarkan CMA 1998..." (dalam BM teks)

**Menyatakan keperluan / syarat:**
- ✅ "Pihak syarikat dikehendaki untuk..."
- ✅ "Adalah menjadi keperluan bahawa..."
- ✅ "Selaras dengan syarat lesen, pihak tuan/puan perlu..."
- ❌ "Anda perlu..." (terlalu tidak formal)
- ❌ "Sila pastikan..." (boleh guna dalam memo dalaman sahaja)

**Menyatakan cadangan / sokongan:**
- ✅ "Pihak kami menyokong cadangan ini dan berpandangan bahawa..."
- ✅ "Adalah dicadangkan supaya..."
- ✅ "Kami mengemukakan cadangan ini untuk pertimbangan pihak tuan/puan."

**Menyatakan keberatan / bantahan dengan diplomatik:**
- ✅ "Pihak kami ingin mengambil maklum bahawa terdapat beberapa isu teknikal yang memerlukan penjelasan lanjut."
- ✅ "Walau bagaimanapun, pihak kami berpandangan bahawa..."
- ❌ "Kami tidak bersetuju dengan..." (terlalu langsung untuk surat rasmi)

---

### Common Formal BM Errors

| Salah | Betul | Catatan |
|-------|-------|---------|
| "Merujuk kepada surat di atas" (pembuka terus) | "Dengan hormat, kami merujuk kepada..." | Surat rasmi mesti ada "Dengan hormat" |
| "Please be informed that..." dalam BM surat | "Adalah dimaklumkan bahawa..." | Jangan campur bahasa dalam surat rasmi |
| "Kami harap kerjasama anda" | "Kerjasama tuan/puan amat dihargai" | "Anda" terlalu kasual untuk surat rasmi |
| "Terima kasih kerana sudi membantu" | "Bantuan dan kerjasama tuan/puan amat dihargai" | Lebih formal, lebih tepat |
| "Sila hubungi kami jika ada soalan" | "Sekiranya terdapat sebarang pertanyaan, sila hubungi kami di talian..." | Lebih lengkap dan profesional |
| "Attached please find..." | "Bersama-sama ini dilampirkan..." | Terjemahan langsung tidak tepat |
| "We refer to above matter" | "Kami merujuk kepada perkara di atas" | Perlu subjek dalam ayat |

---

### Ministerial Brief / Kertas Kabinet Register

Higher formality than surat rasmi. Key differences:

- **Objektif** stated upfront: "Kertas ini bertujuan untuk..."
- **Latar belakang** section uses nominalisasi heavily: "Pembangunan infrastruktur..." bukan "Infrastruktur yang dibangunkan..."
- **Cadangan** section uses passive voice deliberately: "Adalah dicadangkan supaya Jemaah Menteri bersetuju..."
- **Implikasi** section must cover: kewangan, perundangan, dan sosial
- Avoid first person "saya/kami" in the body — write institutionally

---

## ADDRESS NORMALISATION REFERENCE
*Supporting the BM address library/API build*

### Standard Abbreviation Expansions

| Singkatan | Bentuk Penuh | Catatan |
|-----------|-------------|---------|
| Jln / JLN | Jalan | Sebutan: "Ja-lan" |
| Kg / KG | Kampung | Bukan "kg" (kilogram) — kes sensitif |
| Tmn / TMN | Taman | |
| Bdr / BDR | Bandar | |
| Lrg / LRG | Lorong | |
| Pkt / PKT | Pekan | |
| Bkt / BKT | Bukit | Ambiguous: BK boleh Bukit atau Batu |
| Bt / BT | Batu | |
| Prk / PRK | Perak (negeri) | Jangan expand dalam nama jalan |
| Plg | Pulau | Contoh: Plg Pinang → Pulau Pinang |
| Sek | Seksyen | |
| Blk | Blok | |
| Tkt | Tingkat | Dalam alamat bangunan |
| Apt | Apartmen | |
| Kond | Kondominium | |
| Sri / Seri | Seri | Jangan expand — nama kawasan |
| Ulu | Ulu | Jangan expand — nama kawasan |
| Hulu | Hulu | Jangan expand — nama kawasan |

### Ambiguous Cases Requiring Context

| Singkatan | Kemungkinan 1 | Kemungkinan 2 | Cara Selesai |
|-----------|--------------|--------------|--------------|
| BK | Bukit | Batu | Semak nama kawasan seterusnya |
| KG | Kampung | Kilogram | Semak konteks (alamat vs berat) |
| SG | Sungai | Singapore | Semak negeri/konteks |
| PJ | Petaling Jaya | — | Expand kepada nama penuh jika TTS |
| KL | Kuala Lumpur | — | Expand untuk TTS |
| JB | Johor Bahru | — | Expand untuk TTS |
| KB | Kota Bharu | — | Expand untuk TTS |

### Pronunciation Guide for TTS

| Nama | Sebutan Betul | Sebutan Salah (TTS Default) |
|------|--------------|---------------------------|
| Jalan | Ja-lan | Jay-lan |
| Kampung | Kam-pung | Camp-oong |
| Taman | Ta-man | Tay-man |
| Bukit | Bu-kit | Boo-kit |
| Sungai | Su-ngai | Sung-guy |
| Lorong | Lo-rong | Law-rong |
| Lebuh | Le-buh | Lee-boo |
| Lebuhraya | Le-buh-ra-ya | Lee-boo-ray-ya |
| Pusat | Pu-sat | Poo-sat |
| Bandar | Ban-dar | Ban-dare |

---

## USAGE TRIGGERS

Use this skill when:
- Writing any BM text for Islamic apps (notifications, prompts, UI copy, reflection content)
- Drafting surat rasmi to MCMC, ministries, or government agencies
- Reviewing BM text that sounds like direct English translation
- Writing regulatory submissions, ROI letters, or licensing correspondence in BM
- Expanding or normalising Malaysian address strings
- Checking correct honorific usage for government correspondence
- Writing Islamic reflection content that needs to feel natural in BM

Do NOT use for:
- Indonesian Bahasa (different register, different conventions)
- Academic BM (different citation and structure conventions)
- Creative fiction in BM (different skill)
