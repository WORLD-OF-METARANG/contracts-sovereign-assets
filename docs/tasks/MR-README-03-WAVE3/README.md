# MR-README-03-WAVE3 — Full-Depth 8-Section, 7-Language Documentation & Web3 Forensic Sync (`WORLD-OF-METARANG/contracts-sovereign-assets`)

## English Architecture & Handoff Summary

- **Task-UID:** `MR-README-03-WAVE3`
- **Citizen-ID:** `HM-2000001` (`@hosseinqadiri`)
- **Parent Hub Issue:** `WORLD-OF-METARANG/task-hub#106`
- **Linked Sub-Issue:** `WORLD-OF-METARANG/contracts-sovereign-assets#57`
- **Audit Baseline:** `AUDIT-v2026.12.19-R3` · **Stage:** `stage8b-web3` (`40/40 COMPLETE`) · **Baseline SHA:** `409bdce0c0269b638b48a78f3b227bca1479dc94`

### Verified Deliverables (Zero Production Contract / Worker / CI Mutations)
1. **Canonical 7-Language `README.md` Bundle:** Authored complete un-summarized 8-section documentation in `README.md` (`en-US`) and `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` (`dir="rtl"` for `fa-IR` & `ar-SA`, `dir="ltr"` for others) with `Schema.org/SoftwareSourceCode` microdata, 3 live `audit-engine` SVG badges, Mermaid architecture/sequence diagrams, AST symbol tables, and 3-way Arbitrum One (`42161`) ABI/governance reconciliation matrices.
2. **Canonical `GEMINI.md` Agent Guide:** Synchronized verbatim with `WORLD-OF-METARANG/repo-topology/topology/agents-guides/contracts-sovereign-assets.GEMINI.md`.
3. **Commit-Attributed 4-Layer Web3 Forensics (`sharp-edges` + `insecure-defaults` + `differential-review`):**
- `SEC-SOV-01` (**CRITICAL**): Unauthenticated `0 wei` island lease hijacking & permanent ETH lock (zero `withdraw()`) (`The Aryana Island/src/AryanaIsland.sol:62-65,100-106`)
- `SEC-SOV-02` (**HIGH**): Zero-day rental overwrite, excess-ETH trap, missing `ReentrancyGuard`, CEI violation & misrouted rent in `MiddleTower` (`The Middle Tower/src/MiddleTower.sol:36-41,60-74,90-99,111-117`)
- `SEC-SOV-03` (**HIGH**): Immutable EOA metadata/royalty lock-in (`onlyInitialOwner`), single-step `Ownable`, duplicate `TheEarth` & Polygon `80002` / `0/8` ABI drift (`Ariyana F1/AriyanaF1.sol:22-32,152-173; Ariyana F1-U1/Ariyana-floor1-u1.sol:22-32,64-85; Ariyana tower/AriyanaTower.sol:22-32,152-173; greate tunb/great Tunb.sol:22-32,152-173; the Earth/The Earth.sol:22-32,151-172`)
- `SEC-SOV-04` (**MEDIUM**): Misplaced `README.md`, 1,802 vendored dependency files (10 Dependabot alerts), 7/8 untested contracts, CRLF & CI queue drift (`README.md:1-30; The Aryana Island/lib/ & The Middle Tower/lib/; The Earth NFT/; .github/workflows/metarang-core.yml:34`)
4. **Synchronized 5-Vault Archive (`40/40 COMPLETE`):** Cross-linked to `audit-engine#10`, `code-graph#8`, `repo-topology#7`, `executive-specs#4` & `#6`, and `metarang-media#109`.

### Local Verification Commands
```bash
python3 -m json.tool 'The Aryana Island/aryana_island.json' > /dev/null && python3 -m json.tool 'The Earth NFT/earth.json' > /dev/null
python3 -m json.tool 'The Middle Tower/metadata/MiddleTower.json' > /dev/null && python3 -m json.tool 'Ariyana F1/AriyanaF1.json' > /dev/null
```

---

<div dir="rtl" lang="fa-IR">

## خلاصه معماری و تحویل تسک (فارسی)

- **شناسه تسک (`Task-UID`):** `MR-README-03-WAVE3`
- **شناسه شهروندی (`Citizen-ID`):** `HM-2000001` (`@hosseinqadiri`)
- **ایشوی والد:** `WORLD-OF-METARANG/task-hub#106`
- **زیر‌ایشوی مخزن:** `WORLD-OF-METARANG/contracts-sovereign-assets#57`
- **کامیت پایه:** `409bdce0c0269b638b48a78f3b227bca1479dc94` (`AUDIT-v2026.12.19-R3` · مرحله نهایی `stage8b-web3` — تکمیل `40/40`)

### اقلام تحویلی راستی‌آزمایی‌شده (بدون تغییر در کد قراردادهای تولیدی)
1. بازنویسی کامل و بدون خلاصه‌سازی ۸ بخش استاندارد در `README.md` و ۶ فایل `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` با هدر `Schema.org/SoftwareSourceCode`، جهت `dir="rtl"` برای فارسی و عربی و ۳ نشان زنده SVG.
2. همگام‌سازی کامل `GEMINI.md` با خزانه `repo-topology` و ثبت دقیق یافته‌های ممیزی قراردادهای هوشمند، ریاضیات حاکمیتی و تطبیق سه‌جانبه ABI شبکه Arbitrum One (`42161`).
3. حفظ کامل کدهای تولیدی بدون تغییر و تایید `0 CRLF` روی تمامی فایل‌های مستندات جدید.

</div>
