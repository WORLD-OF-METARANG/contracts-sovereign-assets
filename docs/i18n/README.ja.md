<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 706a72222520 -->
<div dir="ltr" lang="ja-JP" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / contracts-sovereign-assets" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets" />
  <meta itemprop="programmingLanguage" content="Solidity ^0.8.20 & ^0.8.27 (OpenZeppelin v5 ERC721, ERC721URIStorage, ERC721Pausable, ERC721Burnable, ERC721Royalty, Ownable) + 3 Foundry workspaces (`The Aryana Island`, `The Middle Tower`, `The Earth NFT`) + 5 Remix/standalone ERC-721 collections (`AriyanaF1`, `AriyanaF1U1`, `AriyanaTower`, `greateTunb`, `the Earth/TheEarth`)" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ja-JP" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**公式言語 (7/7):** [English](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.ja.md)
> **ガバナンス役割 (`blockchain-cryptography` · `REPO-034`):** **メタラング・メタバース (MetaRang)** (`REPO-034`) の主権バーチャル不動産・島嶼・タワー・フロア・惑星 ERC-721 NFT スマートコントラクト群。`3` つの Foundry ワークスペース（`AryanaIsland`、`MiddleTower`、`TheEarth`）と `5` つの独立 `ERC721Royalty` コレクション（`AriyanaTower`、`AriyanaF1`、`AriyanaF1U1`、`greateTunb`、`the Earth/TheEarth`）に計 `8` 本の ERC-721 契約（外部ライブラリ除く `1,471` LOC；ERC-1155 は含まず `LevelAssets1155.sol` は `contracts-citizen-levels` に所在）を収容します。4層監査で **CRITICAL 1件・HIGH 2件** を検出しました：`SEC-SOV-01`（**CRITICAL** — `AryanaIsland.rentIsland()` に支払額・占有チェックおよび `withdraw()` がなく `0 wei` でリース乗っ取り可能かつETH永久ロック）、`SEC-SOV-02`（**HIGH** — `MiddleTower.rentFloor()` の `_days = 0` 許容・過剰支払ロック・`ReentrancyGuard` 欠如・`mintFloor()` CEI違反）、`SEC-SOV-03`（**HIGH** — 5契約の `immutable initialOwner` メタデータ／6%ロイヤリティ固定、`TheEarth` 重複、Arbitrum One `42161` ではなく Polygon Amoy `80002` 向け設定、`blockchain-abi` 登録 `0/8`）。
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / contracts-sovereign-assets`（主権土地・島嶼・タワー・惑星 ERC-721 NFT スマートコントラクト群）

**メタラング・メタバース (MetaRang)** (`REPO-034`) の主権バーチャル不動産・島嶼・タワー・フロア・惑星 ERC-721 NFT スマートコントラクト群。`3` つの Foundry ワークスペース（`AryanaIsland`、`MiddleTower`、`TheEarth`）と `5` つの独立 `ERC721Royalty` コレクション（`AriyanaTower`、`AriyanaF1`、`AriyanaF1U1`、`greateTunb`、`the Earth/TheEarth`）に計 `8` 本の ERC-721 契約（外部ライブラリ除く `1,471` LOC；ERC-1155 は含まず `LevelAssets1155.sol` は `contracts-citizen-levels` に所在）を収容します。4層監査で **CRITICAL 1件・HIGH 2件** を検出しました：`SEC-SOV-01`（**CRITICAL** — `AryanaIsland.rentIsland()` に支払額・占有チェックおよび `withdraw()` がなく `0 wei` でリース乗っ取り可能かつETH永久ロック）、`SEC-SOV-02`（**HIGH** — `MiddleTower.rentFloor()` の `_days = 0` 許容・過剰支払ロック・`ReentrancyGuard` 欠如・`mintFloor()` CEI違反）、`SEC-SOV-03`（**HIGH** — 5契約の `immutable initialOwner` メタデータ／6%ロイヤリティ固定、`TheEarth` 重複、Arbitrum One `42161` ではなく Polygon Amoy `80002` 向け設定、`blockchain-abi` 登録 `0/8`）。

> **セキュリティおよび公開リポジトリに関する注意:** 秘密鍵、ニーモニックシードフレーズ、本番RPCキー、`.env`シークレット、未暗号化の認証情報を公開ブランチ・Issue・Pull Requestへ絶対にコミットしないでください。スマートコントラクト・DAO・Web3の脆弱性は必ず`SECURITY.md`に従い非公開で報告してください。

---

## 1. アーキテクチャ役割と4次元ガバナンス分類 (4D Taxonomy)

**メタラング・メタバース (MetaRang)** (`REPO-034`) の主権バーチャル不動産・島嶼・タワー・フロア・惑星 ERC-721 NFT スマートコントラクト群。`3` つの Foundry ワークスペース（`AryanaIsland`、`MiddleTower`、`TheEarth`）と `5` つの独立 `ERC721Royalty` コレクション（`AriyanaTower`、`AriyanaF1`、`AriyanaF1U1`、`greateTunb`、`the Earth/TheEarth`）に計 `8` 本の ERC-721 契約（外部ライブラリ除く `1,471` LOC；ERC-1155 は含まず `LevelAssets1155.sol` は `contracts-citizen-levels` に所在）を収容します。4層監査で **CRITICAL 1件・HIGH 2件** を検出しました：`SEC-SOV-01`（**CRITICAL** — `AryanaIsland.rentIsland()` に支払額・占有チェックおよび `withdraw()` がなく `0 wei` でリース乗っ取り可能かつETH永久ロック）、`SEC-SOV-02`（**HIGH** — `MiddleTower.rentFloor()` の `_days = 0` 許容・過剰支払ロック・`ReentrancyGuard` 欠如・`mintFloor()` CEI違反）、`SEC-SOV-03`（**HIGH** — 5契約の `immutable initialOwner` メタデータ／6%ロイヤリティ固定、`TheEarth` 重複、Arbitrum One `42161` ではなく Polygon Amoy `80002` 向け設定、`blockchain-abi` 登録 `0/8`）。

| ガバナンス次元 | ソースコード検証済みの実測値 | 公式リファレンス |
| :--- | :--- | :--- |
| **リポジトリIDとパッケージ** | `REPO-034` · `WORLD-OF-METARANG/contracts-sovereign-assets` · `Metaverse-Rang-Sovereign-Assets-NFT` (`1.0.0 (Solidity ^0.8.20 / ^0.8.27 · 8 ERC-721 Land/Island/Tower Contracts · 3 Foundry Workspaces)`) | `audit-engine/catalog/index-40-repos.json` |
| **次元1 — 科学ブランチ** | `blockchain-cryptography` (Web3, Governance, Sovereign Assets & Arbitrum ABI) | `audit-engine/catalog/index-40-repos.json` |
| **次元2 — 実行プレーン** | `OnChain-Web3-Arbitrum` (`arbitrum-one-smart-contract`) | `repo-topology/topology/repos.json` |
| **次元3 — 重要度ティア** | `Tier-1-Mission-Critical` | `executive-specs/architecture/org-40-taxonomy.json` |
| **次元4 — 監査バージョンと準備度** | `AUDIT-v2026.12.19-R3` · **`78%`** | `audit-engine` Forensic Vault |
| **ベースラインコミットSHA (`origin/main`)** | `409bdce0c0269b638b48a78f3b227bca1479dc94` | `git rev-parse origin/main` |
| **コードベース規模** | `1879` tracked files · `15` non-test modules (`1471` LOC) · `3` test files (`10` cases, `220` LOC) · `31` indexed symbols | Direct AST & Git scan of `origin/main` |
| **Web3およびABI監査姿勢** | `REQUIRES_CRITICAL_RENTAL_AND_ARB_MIGRATION` · `0%` ABI parity · 8 ERC-721 Sovereign Real-Estate & Regional NFTs (`TheEarth` x2, `AryanaIsland`, `MiddleTower`, `AriyanaTower`, `AriyanaF1`, `AriyanaF1U1`, `greateTunb`); `0` ERC-1155 contracts (`LevelAssets1155.sol` resides in `contracts-citizen-levels`) | `audit-engine` Stage `stage8b-web3` |
| **ライセンスと所有権** | `AGPL-3.0-only (root LICENSE; .sol headers declare MIT)` · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **アトミックロック・ピア** | `blockchain-abi`, `contracts-citizen-levels`, `geo-maps`, `shared-contracts`, `shared-sdk`, `ci-actions` | Cross-repo dependency mesh |
| **主要ドメインとBaleグループ** | `metarang.com`, `arbiscan.io (Arbitrum One 42161)` · `kv-seed:repo:contracts-sovereign-assets (team_chat_id:6398858040)` | `github-bale-router/kv-seed.json` |

---

## 2. リポジトリ横断アーキテクチャと Arbitrum One (`42161`) トポロジ

### 2.1 クロスリポジトリ依存関係および影響範囲フローチャート

```mermaid
flowchart LR
    EARTH["TheEarth (2 Conflicting Contracts: Foundry ^0.8.20 vs Royalty ^0.8.27)"] -->|"Parent Regional NFT"| ISLAND["AryanaIsland.sol [SEC-SOV-01 CRITICAL: 0-wei rent + no withdraw()]"]
    ISLAND -->|"registerTower()"| MID["MiddleTower.sol (7 Floors · 10 Foundry Tests · SEC-SOV-02)"]
    ISLAND -->|"Subcategory Tree"| ARY["AriyanaTower -> AriyanaF1 -> AriyanaF1U1 (6% Immutable Royalty · SEC-SOV-03)"]
    EARTH -->|"Regional Island"| TUNB["greateTunb (ERC721Royalty · 6% Immutable Royalty · SEC-SOV-03)"]
    POLY["Polygon Amoy 80002 Broadcast Receipts"] -.->|"Network Drift vs Arbitrum One 42161"| ISLAND
    ABI["blockchain-abi (0/8 Sovereign ABIs; LevelAssets1155 in citizen-levels)"] -.->|"0% ABI Parity"| MID
    GIS["geo-maps (Earh/AryanaIsland GeoJSON)"] -.->|"Unlinked Spatial Parcels"| ISLAND
```

### 2.2 オンチェーン実行・ガバナンス・ABI検証シーケンス

```mermaid
sequenceDiagram
    participant Owner as Contract Owner (Single-Step Ownable)
    participant Earth as TheEarth / AryanaIsland
    participant Tower as MiddleTower (7 Floors)
    participant Tenant as Tenant Wallet
    Owner->>Earth: initializeIsland(owner, ipfsCID) & registerTower(middleTower, "Middle")
    Owner->>Tower: mintFloor(uri, "Office", 0.1 ether) [CEI violation: _safeMint before state]
    Tenant->>Tower: rentFloor{value: 0.2 ether}(tokenId=1, days=2) [SEC-SOV-02: no _days>0 or refund]
    Tenant->>Earth: rentIsland{value: 0}(days=3650000) [SEC-SOV-01 CRITICAL: overwrites tenant for 0 wei]
    Owner->>Tower: withdraw() [MiddleTower OK; AryanaIsland has NO withdraw()]
```

---

## 3. コードベース構造と完全エクスポートシンボルマトリクス (AST)

### 3.1 検証済みリポジトリディレクトリ構成

```text
contracts-sovereign-assets/
├── .github/
│   ├── CODEOWNERS                            # Canonical @hosseinqadiri ownership
│   └── workflows/metarang-core.yml           # ci-actions@v2 caller (ai-spec-gate.needs drift -> SEC-SOV-04)
├── The Aryana Island/
│   ├── src/AryanaIsland.sol                  # Island ERC-721 + leasing (127 LOC, CRITICAL SEC-SOV-01)
│   ├── script/DeployAryana.s.sol             # Polygon Amoy (80002) Foundry deploy script
│   ├── broadcast/*/80002/                    # Committed Amoy testnet broadcast receipts
│   └── lib/{forge-std,openzeppelin-contracts}# Vendored libs (Dependabot alerts -> SEC-SOV-04)
├── The Middle Tower/
│   ├── src/MiddleTower.sol                   # 7-floor rentable tower ERC-721 (118 LOC, HIGH SEC-SOV-02)
│   ├── test/MiddleTower.t.sol                # Only test suite in repo (10 Foundry tests, 144 LOC)
│   ├── script/DeployMiddleTower.s.sol        # Hardcoded Amoy islandAddress 0x0476...C1ef
│   └── lib/{forge-std,openzeppelin-contracts}# Duplicate vendored libs (Dependabot alerts -> SEC-SOV-04)
├── The Earth NFT/
│   ├── src/TheEarth.sol                      # Foundry regional ERC-721 (44 LOC, CRLF, duplicate)
│   └── script/DeployEarth.s.sol              # Minimal Foundry deploy script (16 LOC, CRLF)
├── Ariyana tower/AriyanaTower.sol            # Hierarchical ERC721Royalty ^0.8.27 (206 LOC, SEC-SOV-03)
├── Ariyana F1/AriyanaF1.sol                  # Floor-1 ERC721Royalty ^0.8.27 (206 LOC, SEC-SOV-03)
├── Ariyana F1-U1/Ariyana-floor1-u1.sol       # Unit-1 ERC721Royalty ^0.8.27 (118 LOC, SEC-SOV-03)
├── greate tunb/great Tunb.sol                # Island ERC721Royalty ^0.8.27 (206 LOC, SEC-SOV-03)
├── the Earth/The Earth.sol                   # Duplicate TheEarth ERC721Royalty ^0.8.27 (205 LOC, SEC-SOV-03)
├── GEMINI.md                                 # Canonical AI context synchronized with repo-topology
├── LICENSE                                   # GNU AGPL-3.0-only
└── README.md                                 # 7-language synchronized documentation (replaces misplaced README)
```

### 3.2 コントラクト・関数・エクスポートシンボル一覧

全 `31` 件のASTシンボルスナップショットは `WORLD-OF-METARANG/code-graph/snapshots/repos/contracts-sovereign-assets.symbols.json` にアーカイブされています:

| シンボル / コントラクト / 成果物 | 種別 | ソースファイルと行番号 |
| :--- | :--- | :--- |
| `AryanaIsland` | `contract` | `The Aryana Island/src/AryanaIsland.sol:12` |
| `AryanaIsland.initializeIsland` | `function` | `The Aryana Island/src/AryanaIsland.sol:62` |
| `AryanaIsland.connectToEarth` | `function` | `The Aryana Island/src/AryanaIsland.sol:71` |
| `AryanaIsland.registerTower` | `function` | `The Aryana Island/src/AryanaIsland.sol:81` |
| `AryanaIsland.rentIsland` | `function` | `The Aryana Island/src/AryanaIsland.sol:100` |
| `AryanaIsland.getTowerStatusForTenant` | `function` | `The Aryana Island/src/AryanaIsland.sol:112` |
| `AryanaIsland.getTotalTowers` | `function` | `The Aryana Island/src/AryanaIsland.sol:120` |
| `AryanaIsland.isIslandRented` | `function` | `The Aryana Island/src/AryanaIsland.sol:124` |
| `MiddleTower` | `contract` | `The Middle Tower/src/MiddleTower.sol:12` |
| `MiddleTower.setContractURI` | `function` | `The Middle Tower/src/MiddleTower.sol:46` |
| `MiddleTower.contractURI` | `function` | `The Middle Tower/src/MiddleTower.sol:50` |
| `MiddleTower.mintFloor` | `function` | `The Middle Tower/src/MiddleTower.sol:60` |
| `MiddleTower.updateRentalPrice` | `function` | `The Middle Tower/src/MiddleTower.sol:79` |
| `MiddleTower.rentFloor` | `function` | `The Middle Tower/src/MiddleTower.sol:90` |
| `MiddleTower.isAvailable` | `function` | `The Middle Tower/src/MiddleTower.sol:104` |
| `MiddleTower.withdraw` | `function` | `The Middle Tower/src/MiddleTower.sol:111` |
| `TheEarth (Foundry)` | `contract` | `The Earth NFT/src/TheEarth.sol:12` |
| `TheEarth.mintRegion` | `function` | `The Earth NFT/src/TheEarth.sol:26` |
| `TheEarth.getRegionDetails` | `function` | `The Earth NFT/src/TheEarth.sol:41` |
| `AriyanaTower` | `contract` | `Ariyana tower/AriyanaTower.sol:11` |
| `AriyanaF1` | `contract` | `Ariyana F1/AriyanaF1.sol:11` |
| `AriyanaF1.addCollection` | `function` | `Ariyana F1/AriyanaF1.sol:58` |
| `AriyanaF1.safeMint` | `function` | `Ariyana F1/AriyanaF1.sol:126` |
| `AriyanaF1.updateTokenURI` | `function` | `Ariyana F1/AriyanaF1.sol:161` |
| `AriyanaF1U1` | `contract` | `Ariyana F1-U1/Ariyana-floor1-u1.sol:11` |
| `greateTunb` | `contract` | `greate tunb/great Tunb.sol:11` |
| `TheEarth (Royalty)` | `contract` | `the Earth/The Earth.sol:11` |
| `MiddleTowerTest` | `test_contract` | `The Middle Tower/test/MiddleTower.t.sol:7` |
| `DeployAryana` | `script_contract` | `The Aryana Island/script/DeployAryana.s.sol:7` |
| `DeployEarth` | `script_contract` | `The Earth NFT/script/DeployEarth.s.sol:7` |
| `DeployMiddleTower` | `script_contract` | `The Middle Tower/script/DeployMiddleTower.s.sol:11` |

---

## 4. コントラクト・ガバナンス数理と3者間ABI整合性検証

### 4.1 クロスリポジトリ・コントラクト／数理／ABI整合性マトリクス

| コントラクト / ピア対象 | インターフェース / 仕様 | 監査検証ステータス (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `AryanaIsland.sol` (`The Aryana Island`) | ERC-721URIStorage + `Ownable` (`initializeIsland`, `registerTower`, `rentIsland`) | CRITICAL (`SEC-SOV-01`: `0 wei` hijack + permanent ETH lock) · `0` ABI in `blockchain-abi` |
| `MiddleTower.sol` (`The Middle Tower`) | ERC-721URIStorage + `Ownable` (`MAX_FLOORS = 7`, `mintFloor`, `rentFloor`, `withdraw`) | HIGH (`SEC-SOV-02`: `_days=0`, excess-ETH trap, CEI) · `10` Foundry tests · `0` ABI in `blockchain-abi` |
| `TheEarth.sol` (2 conflicting contracts) | `The Earth NFT/src/TheEarth.sol` (`^0.8.20`) vs `the Earth/The Earth.sol` (`^0.8.27`) | HIGH (`SEC-SOV-03`: duplicate contract name & conflicting interfaces) · `0` tests · `0` ABI |
| `AriyanaTower`, `AriyanaF1`, `AriyanaF1U1`, `greateTunb` | ERC-721 + Pausable + Burnable + URIStorage + Royalty (`600` bps = `6%`) | HIGH (`SEC-SOV-03`: `immutable initialOwner` URI/royalty lock-in) · `0` tests · `0` ABI |
| `LevelAssets1155.abi` (`blockchain-abi` & `shared-sdk`) | ERC-1155 `23` fns / `9` events / `15` errors | LOCATION NOTE: `LevelAssets1155.sol` lives in **`contracts-citizen-levels`** (100% match in `blockchain-abi`; omitted in `shared-sdk`), NOT in `contracts-sovereign-assets` |
| Target Network (`Arbitrum One 42161` vs `Polygon Amoy 80002`) | Foundry `broadcast/*/80002/` & `DeployMiddleTower.s.sol` | MISALIGNED (`SEC-SOV-03`: all deployments target Polygon Amoy `80002`, zero Arbitrum `42161` config) |

### 4.2 標準統合・検証およびガードレールコード例

```solidity
// Required P0 Sovereign Rental & Royalty Hardening (MR-SOV-01-RENTAL-ROYALTY-HARDEN):
function rentIsland(uint256 _days) external payable nonReentrant {
    if (_days == 0 || _days > MAX_RENTAL_DAYS) revert InvalidRentalDuration();
    if (block.timestamp <= islandRental.expiresAt) revert IslandCurrentlyOccupied();
    uint256 cost = dailyRentalPrice * _days;
    if (msg.value != cost) revert ExactPaymentRequired(cost, msg.value);
    islandRental = RentalInfo({ tenant: msg.sender, expiresAt: block.timestamp + (_days * 1 days) });
    pendingWithdrawals[ownerOf(ISLAND_TOKEN_ID)] += msg.value;
    emit IslandRented(msg.sender, islandRental.expiresAt);
}
```

---

## 5. インストール・同期・ビルド・ローカル検証コマンド

```bash
# 1. Validate on-chain IPFS metadata JSON fixtures
python3 -m json.tool 'The Aryana Island/aryana_island.json' > /dev/null && python3 -m json.tool 'The Earth NFT/earth.json' > /dev/null
python3 -m json.tool 'The Middle Tower/metadata/MiddleTower.json' > /dev/null && python3 -m json.tool 'Ariyana F1/AriyanaF1.json' > /dev/null

# 2. Run MiddleTower Foundry tests (when Foundry forge is installed)
forge test --root 'The Middle Tower' -vvv

# 3. Count non-vendor Solidity contracts vs vendored lib/ footprint (SEC-SOV-04)
git ls-files '*.sol' | grep -v '/lib/' | wc -l
```

---

## 6. 環境・ネットワーク (`42161`) およびセキュリティ設定マトリクス

| 設定キー / パラメータ | スコープ / ネットワーク層 | 運用役割とセキュリティ境界 |
| :--- | :--- | :--- |
| `PRIVATE_KEY` | `DeployAryana.s.sol:9`, `DeployEarth.s.sol:9`, `DeployMiddleTower.s.sol:14` | Foundry broadcast deployer key via `vm.envUint("PRIVATE_KEY")`; never commit raw keys or `.env` files. |
| `islandAddress` (hardcoded) | `DeployMiddleTower.s.sol:18` (`0x0476...C1ef`) | Hardcoded Polygon Amoy (`80002`) address; must be externalized per Arbitrum One (`42161`) / Sepolia (`421614`) env. |
| `foundry.toml` (3 copies) | `The Aryana Island/`, `The Middle Tower/`, `The Earth NFT/` | Separate Foundry sub-projects without a unified root workspace or Arbitrum `rpc_endpoints`. |
| `lib/openzeppelin-contracts` (vendored x2) | `The Aryana Island/lib/`, `The Middle Tower/lib/` | 1,802 committed vendor files triggering 10 open Dependabot PRs (`#44–#53`); replace with pinned git submodules. |

---

## 7. ゼロオーバーライド4ゲート `ci-actions@v2` ガバナンスと監査指摘事項

### 7.1 必須4つのゼロオーバーライドCI/CDハードゲート

| ハードゲート | 再利用ワークフロー (`ci-actions@v2`) | 決定論的強制検証範囲 |
| :--- | :--- | :--- |
| ゲート1: `governance` | `reusable-pr-governance.yml@v2` | Conventional Commit形式のPRタイトル、`Signed-off-by` DCO署名、`Citizen-ID` (`HM-\d{4,10}`)、`Task-UID`、`Closes WORLD-OF-METARANG/<repo>#<num>` 連携を検証します。 |
| ゲート2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` および `reusable-domain-pr-gates.yml@v2` | スタック自動検出、Foundry/Hardhat/Node/JSON/TOML検証、ABIスキーマ確認、厳格なLF改行コード検証を実行します。 |
| ゲート3: `security-gate` | `reusable-security-gate.yml@v2` | ゼロオーバーライド方針下でGitleaksシークレット検出、Semgrep SAST、Trivy脆弱性スキャン、40文字Action SHA固定、AIレッドチーム監査を実行します。 |
| ゲート4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | 関連する`task-hub`必須仕様およびバイリンガル引継ぎ文書`docs/tasks/<TASK-UID>/README.md`に対するPR差分の行単位準拠を監査します。 |

### 7.2 スマートコントラクト・`sharp-edges`・`insecure-defaults`・CI監視リスト (`AUDIT-v2026.12.19-R3`)

| 指摘ID | 深刻度 | ファイル:行アンカーとコミット帰属 | 検証済みフォレンジック根拠と影響 |
| :--- | :---: | :--- | :--- |
| `SEC-SOV-01` | **CRITICAL** | `The Aryana Island/src/AryanaIsland.sol:62-65,100-106` (`b050226 | 2026-05-05 | alinasirlou2020 | Final fix: cleanup embedded git and restructure as monorepo`) | **Unauthenticated `0 wei` island lease hijacking & permanent ETH lock (zero `withdraw()`)** — `AryanaIsland.rentIsland(uint256 _days)` is `external payable` with zero payment verification (`msg.value` completely unchecked), zero occupancy check (`block.timestamp > islandRental.expiresAt` absent), zero upper bound on `_days`, and zero `withdraw()` function in the entire contract. Any anonymous caller can invoke `rentIsland(3650000)` with `0 wei` to overwrite an active tenant and lock the island indefinitely (or trigger arithmetic overflow DoS), while any ETH sent to `rentIsland()` is permanently irrecoverable. |
| `SEC-SOV-02` | **HIGH** | `The Middle Tower/src/MiddleTower.sol:36-41,60-74,90-99,111-117` (`b050226 | 2026-05-05 | alinasirlou2020; 21dcab8 | 2026-05-06 | Ali Nasirlou`) | **Zero-day rental overwrite, excess-ETH trap, missing `ReentrancyGuard`, CEI violation & misrouted rent in `MiddleTower`** — `MiddleTower.rentFloor(uint256 _tokenId, uint256 _days)` omits `require(_days > 0)` (permitting `0 wei` calls with `_days = 0` to hijack `currentTenant` and emit spurious `FloorRented` events), omits refunding excess `msg.value > rentalPrice * _days`, lacks `ReentrancyGuard`, and credits all rental revenue to contract `owner()` rather than `ownerOf(_tokenId)` after NFT transfer. `mintFloor()` invokes `_safeMint(msg.sender, tokenId)` before setting `floors[tokenId]` and incrementing `nextTokenId++` (CEI violation), and the constructor does not validate `_island != address(0)`. |
| `SEC-SOV-03` | **HIGH** | `Ariyana F1/AriyanaF1.sol:22-32,152-173; Ariyana F1-U1/Ariyana-floor1-u1.sol:22-32,64-85; Ariyana tower/AriyanaTower.sol:22-32,152-173; greate tunb/great Tunb.sol:22-32,152-173; the Earth/The Earth.sol:22-32,151-172` (`4dc2a3f | 2026-06-21 | abfzlw | first commit`) | **Immutable EOA metadata/royalty lock-in (`onlyInitialOwner`), single-step `Ownable`, duplicate `TheEarth` & Polygon `80002` / `0/8` ABI drift** — All 5 `^0.8.27` ERC-721 collections hardcode `immutable initialOwner` with `onlyInitialOwner` gating `updateTokenURI()` and lock `_setDefaultRoyalty(_initialOwner, 600)` (6%) in the constructor with no rotation setter—so even after transferring single-step `Ownable` ownership to a Gnosis Safe, the original deployer EOA retains permanent unilateral metadata overwrite power and royalty capture. `updateTokenURI()` omits token-existence checks (`_ownerOf(tokenId) != address(0)`); two conflicting `TheEarth` contracts coexist; Foundry deployments target Polygon Amoy (`80002`) instead of Arbitrum One (`42161`); and `0/8` sovereign-asset ABIs are published in `blockchain-abi` or `shared-sdk`. |
| `SEC-SOV-04` | **MEDIUM** | `README.md:1-30; The Aryana Island/lib/ & The Middle Tower/lib/; The Earth NFT/; .github/workflows/metarang-core.yml:34` (`f2ce89d | 2026-05-30 | Parsa.Rad; b050226 | 2026-05-05 | alinasirlou2020; 3f74c08 | 2026-05-15 | Ali Nasirlou; 409bdce | 2026-12-17 | hosseinqadiri`) | **Misplaced `README.md`, 1,802 vendored dependency files (10 Dependabot alerts), 7/8 untested contracts, CRLF & CI queue drift** — Root `README.md` erroneously documents `ThirteenLevelAccessKeyDeployable` (from `contracts-citizen-levels`). Two vendored copies of `lib/openzeppelin-contracts` + `lib/forge-std` (`1,802` tracked files) trigger 10 open Dependabot PRs (`#44–#53`), `The Middle Tower/assets/desktop.ini` is tracked, `7/8` contracts lack unit tests, `The Earth NFT/` retains `13` CRLF files + copied `DeployAryana.s.sol` receipts, and `.github/workflows/metarang-core.yml:34` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## 8. `task-hub` Issueファースト運用・XP帰属および5大ガバナンス金庫

40リポジトリからなる **メタラング・メタバース (MetaRang)** エコシステムにおけるすべてのスマートコントラクト・ガバナンスワーカー・ABI・ドキュメント変更は、`WORLD-OF-METARANG/task-hub` が統括する単一窓口ライフサイクルに従います。`main` への直接プッシュは禁止です。コントリビューターはブランチをプッシュする前にネイティブ Sub-Issues API でサブIssueを紐付け、全コミットに DCO (`git commit -s`) を付与し、`docs/tasks/<TASK-UID>/README.md` に成果を記録して4セクションXP台帳テンプレートでPRを作成します。マージ後、`task-hub` は `GOV-PROTO-2026-001` に基づき検証済みエンジニアリングXPを算出し、Baleワーキンググループへ署名付きレシートを配信します。

**同期済み5大ガバナンス金庫アーカイブ (`AUDIT-v2026.12.19-R3` · `40/40 COMPLETE` 完全網羅):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/contracts-sovereign-assets/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/contracts-sovereign-assets.symbols.json` (`31` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/contracts-sovereign-assets.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/contracts-sovereign-assets-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/contracts-sovereign-assets.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## ライブ・ガバナンス、リポジトリ間トポロジー＆マスターシート・グラフ

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **標準ロールとアーキテクチャ層:** `contracts-sovereign-assets` · `blockchain` / `blockchain-cryptography` (`ci_profile: solidity-foundry`) — Arbitrum Solidity AryanaIsland & MiddleTower sovereign asset & rental contracts | قراردادهای دارایی حاکمیتی و اجاره جزیره آریانا و برج میانی
- **GOV-STAGE-11 デリバリー経路:** 標準ガバナンス保護 `PR -> main` (`dokploy_stage_enabled: false`)
- **ガバナンス制御プレーン:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [リビング憲法 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上流プロバイダー:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下流コンシューマー（`LOCKSTEP` ピア）:** なし（独立ノード）
- **登録済みコアアルゴリズム（`GOV-ALGO-10`）:** [`ALG-TOK-05`](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/Ariyana%20tower/AriyanaTower.sol#L58-L93) (addCollection) · [中央レジストリ](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **ライブ 10 タブ Master Google Sheet（公開コメント権限ディープリンク）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
