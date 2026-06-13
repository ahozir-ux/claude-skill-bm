# Example: Address Normalisation & TTS Expansion

## Use Case
Expanding abbreviated Malaysian address strings to full form for display, TTS voice navigation, and data standardisation.

---

## Basic Expansion

**Input:**
> Normalise this address: No 12, Jln SS2/24, KG Baru, 47300 PJ

**Output:**
```
Normalised:  No 12, Jalan SS2/24, Kampung Baru, 47300 Petaling Jaya
TTS-ready:   No 12, Ja-lan SS2/24, Kam-pung Ba-ru, 47300 Pe-ta-ling Ja-ya
```

**Expansions applied:**
- `Jln` → `Jalan`
- `KG` → `Kampung` (address context confirmed — not kilogram)
- `PJ` → `Petaling Jaya`

---

## All-Caps Input

**Input:**
> Normalise: NO 5, JLN HANG TUAH, TMN MIDAH, 56000 KL

**Output:**
```
Normalised:  No 5, Jalan Hang Tuah, Taman Midah, 56000 Kuala Lumpur
TTS-ready:   No 5, Ja-lan Hang Tu-ah, Ta-man Mi-dah, 56000 Kua-la Lum-pur
```

**Expansions applied:**
- `JLN` → `Jalan`
- `TMN` → `Taman`
- `KL` → `Kuala Lumpur`
- All-caps → Title Case normalisation

---

## Ambiguous Abbreviation — KG

**Input:**
> Field contains: "Berat: 5 KG, Hantar ke: KG Sg Penchala, 60000 KL"

**Output:**
```
Berat: 5 kg  (weight — not expanded)
Hantar ke: Kampung Sungai Penchala, 60000 Kuala Lumpur  (address — expanded)
```

**Logic applied:**
- First `KG` preceded by numeric value → weight context → lowercase, not expanded
- Second `KG` followed by place name → address context → expanded to `Kampung`
- `Sg` → `Sungai` (address context confirmed)

---

## Ambiguous Abbreviation — SG

**Input:**
> Normalise: Jln SG Besi, 57100 KL

**Output:**
```
Normalised:  Jalan Sungai Besi, 57100 Kuala Lumpur
TTS-ready:   Ja-lan Su-ngai Be-si, 57100 Kua-la Lum-pur
```

**Note:** `SG` expanded to `Sungai` because it precedes a place name within Malaysia context. If context were ambiguous (cross-border), flag for manual review rather than assume.

---

## East Malaysia Address

**Input:**
> Normalise: Lot 7, Jln Tun Razak, KPG Gersik, 89057 Beaufort, Sabah

**Output:**
```
Normalised:  Lot 7, Jalan Tun Razak, Kampung Gersik, 89057 Beaufort, Sabah
TTS-ready:   Lot 7, Ja-lan Tun Ra-zak, Kam-pung Ger-sik, 89057 Beau-fort, Sa-bah
```

**Note:** `KPG` is a Sabah/Sarawak variant of `KG` for Kampung. East Malaysia variants are an active contribution area — see README.

---

## No Abbreviations (Pass-Through)

**Input:**
> Normalise: No 3, Jalan Ampang, 50450 Kuala Lumpur

**Output:**
```
Normalised:  No 3, Jalan Ampang, 50450 Kuala Lumpur  (no changes required)
TTS-ready:   No 3, Ja-lan Am-pang, 50450 Kua-la Lum-pur
```

**Note:** Even when no abbreviation expansion occurs, TTS syllable guidance is still applied.

---

## API Usage (Cloudflare Worker — coming in bm-address-normaliser)

```bash
curl -X POST https://bm-address.workers.dev/normalise \
  -H "Content-Type: application/json" \
  -d '{"address": "No 12, Jln SS2/24, KG Baru, 47300 PJ"}'
```

```json
{
  "original": "No 12, Jln SS2/24, KG Baru, 47300 PJ",
  "normalised": "No 12, Jalan SS2/24, Kampung Baru, 47300 Petaling Jaya",
  "tts_ready": "No 12, Ja-lan SS2/24, Kam-pung Ba-ru, 47300 Pe-ta-ling Ja-ya",
  "expansions_applied": ["Jln→Jalan", "KG→Kampung", "PJ→Petaling Jaya"],
  "ambiguous_flags": []
}
```
