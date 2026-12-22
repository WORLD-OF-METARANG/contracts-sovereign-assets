<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 706a72222520 -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / contracts-sovereign-assets" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets" />
  <meta itemprop="programmingLanguage" content="Solidity ^0.8.20 & ^0.8.27 (OpenZeppelin v5 ERC721, ERC721URIStorage, ERC721Pausable, ERC721Burnable, ERC721Royalty, Ownable) + 3 Foundry workspaces (`The Aryana Island`, `The Middle Tower`, `The Earth NFT`) + 5 Remix/standalone ERC-721 collections (`AriyanaF1`, `AriyanaF1U1`, `AriyanaTower`, `greateTunb`, `the Earth/TheEarth`)" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="en-US" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Official Languages (7/7):** [English](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/docs/i18n/README.ja.md)

> **Architectural Role (`blockchain-cryptography` · `REPO-034`):** Implementation of ERC-721 and ERC-1155 smart contracts for MetaRang's Digital Public Goods. Facilitates true cryptographic ownership of Virtual Land, 3D Assets, and Self-Sovereign Identity (SSI) Citizen IDs without ce...
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / contracts-sovereign-assets` (Sovereign Land, Island, Tower & Planetary ERC-721 NFT Contracts)

Sovereign virtual real-estate, island, tower, floor, and planetary ERC-721 NFT smart-contract monorepo for **World of MetaRang** (`REPO-034`), housing `8` distinct ERC-721 contracts (`1,471` non-vendor LOC) across `3` Foundry workspaces (`AryanaIsland`, `MiddleTower`, `TheEarth`) and `5` standalone hierarchical `ERC721Royalty` collections (`AriyanaTower`, `AriyanaF1`, `AriyanaF1U1`, `greateTunb`, `the Earth/TheEarth`). No ERC-1155 contract resides in this repository (`LevelAssets1155.sol` lives in `contracts-citizen-levels`). Four-layer forensics uncovered **1 CRITICAL & 2 HIGH defects**: `SEC-SOV-01` (**CRITICAL** — `AryanaIsland.rentIsland()` accepts `0 wei` with no occupancy check and has zero `withdraw()` function, enabling free lease hijacking and permanently locking ETH), `SEC-SOV-02` (**HIGH** — `MiddleTower.rentFloor()` allows `_days = 0`, traps excess ETH, omits `ReentrancyGuard`, routes rent to contract `owner()` instead of `ownerOf()`, and `mintFloor()` violates CEI), and `SEC-SOV-03` (**HIGH** — `immutable initialOwner` permanent metadata/6%-royalty lock-in across 5 `^0.8.27` contracts, duplicate `TheEarth`, Polygon Amoy `80002` drift vs Arbitrum One `42161`, and `0/8` ABI presence in `blockchain-abi`).

> **Security & Public Repository Notice:** Never commit private keys, mnemonic seed phrases, production RPC keys, `.env` secrets, or unencrypted credentials to public branches, issues, or Pull Requests. Report smart-contract, governance, or Web3 vulnerabilities confidentially per `SECURITY.md`.

---

## 1. Architectural Role & 4D Governance Taxonomy

Sovereign virtual real-estate, island, tower, floor, and planetary ERC-721 NFT smart-contract monorepo for **World of MetaRang** (`REPO-034`), housing `8` distinct ERC-721 contracts (`1,471` non-vendor LOC) across `3` Foundry workspaces (`AryanaIsland`, `MiddleTower`, `TheEarth`) and `5` standalone hierarchical `ERC721Royalty` collections (`AriyanaTower`, `AriyanaF1`, `AriyanaF1U1`, `greateTunb`, `the Earth/TheEarth`). No ERC-1155 contract resides in this repository (`LevelAssets1155.sol` lives in `contracts-citizen-levels`). Four-layer forensics uncovered **1 CRITICAL & 2 HIGH defects**: `SEC-SOV-01` (**CRITICAL** — `AryanaIsland.rentIsland()` accepts `0 wei` with no occupancy check and has zero `withdraw()` function, enabling free lease hijacking and permanently locking ETH), `SEC-SOV-02` (**HIGH** — `MiddleTower.rentFloor()` allows `_days = 0`, traps excess ETH, omits `ReentrancyGuard`, routes rent to contract `owner()` instead of `ownerOf()`, and `mintFloor()` violates CEI), and `SEC-SOV-03` (**HIGH** — `immutable initialOwner` permanent metadata/6%-royalty lock-in across 5 `^0.8.27` contracts, duplicate `TheEarth`, Polygon Amoy `80002` drift vs Arbitrum One `42161`, and `0/8` ABI presence in `blockchain-abi`).

| Governance Dimension | Verified Ground-Truth Value | Canonical Reference |
| :--- | :--- | :--- |
| **Repository ID & Package** | `REPO-034` · `WORLD-OF-METARANG/contracts-sovereign-assets` · `Metaverse-Rang-Sovereign-Assets-NFT` (`1.0.0 (Solidity ^0.8.20 / ^0.8.27 · 8 ERC-721 Land/Island/Tower Contracts · 3 Foundry Workspaces)`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `blockchain-cryptography` (Web3, Governance, Sovereign Assets & Arbitrum ABI) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | `OnChain-Web3-Arbitrum` (`arbitrum-one-smart-contract`) | `repo-topology/topology/repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-1-Mission-Critical` | `executive-specs/architecture/org-40-taxonomy.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`78%`** | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `409bdce0c0269b638b48a78f3b227bca1479dc94` | `git rev-parse origin/main` |
| **Codebase Footprint** | `1879` tracked files · `15` non-test modules (`1471` LOC) · `3` test files (`10` cases, `220` LOC) · `31` indexed symbols | Direct AST & Git scan of `origin/main` |
| **Web3 & ABI Audit Posture** | `REQUIRES_CRITICAL_RENTAL_AND_ARB_MIGRATION` · `0%` ABI parity · 8 ERC-721 Sovereign Real-Estate & Regional NFTs (`TheEarth` x2, `AryanaIsland`, `MiddleTower`, `AriyanaTower`, `AriyanaF1`, `AriyanaF1U1`, `greateTunb`); `0` ERC-1155 contracts (`LevelAssets1155.sol` resides in `contracts-citizen-levels`) | `audit-engine` Stage `stage8b-web3` |
| **License & Ownership** | `AGPL-3.0-only (root LICENSE; .sol headers declare MIT)` · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `blockchain-abi`, `contracts-citizen-levels`, `geo-maps`, `shared-contracts`, `shared-sdk`, `ci-actions` | Cross-repo dependency mesh |
| **Primary Domains & Bale Group** | `metarang.com`, `arbiscan.io (Arbitrum One 42161)` · `kv-seed:repo:contracts-sovereign-assets (team_chat_id:6398858040)` | `github-bale-router/kv-seed.json` |

---

## 2. Cross-Repository Architecture & Arbitrum One (`42161`) Topology

### 2.1 Cross-Repository Dependency & Blast-Radius Flowchart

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

### 2.2 On-Chain Execution, Governance & ABI Verification Sequence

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

## 3. Codebase Anatomy & Complete Exported Symbols Matrix

### 3.1 Verified Repository Directory Layout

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

### 3.2 Complete Exported Contracts, Functions & Symbols (AST Ground-Truth)

Full `31`-entry AST symbol snapshot archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/contracts-sovereign-assets.symbols.json`:

| Symbol / Contract / Artifact | Kind | Source File & Line |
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

## 4. Contracts, Governance Math & 3-Way ABI Parity Verification

### 4.1 Cross-Repository Contract, Math & ABI Parity Matrix

| Contract / Peer Surface | Interface / Specification | Audit Verification Status (`AUDIT-v2026.12.19-R3`) |
| :--- | :--- | :--- |
| `AryanaIsland.sol` (`The Aryana Island`) | ERC-721URIStorage + `Ownable` (`initializeIsland`, `registerTower`, `rentIsland`) | CRITICAL (`SEC-SOV-01`: `0 wei` hijack + permanent ETH lock) · `0` ABI in `blockchain-abi` |
| `MiddleTower.sol` (`The Middle Tower`) | ERC-721URIStorage + `Ownable` (`MAX_FLOORS = 7`, `mintFloor`, `rentFloor`, `withdraw`) | HIGH (`SEC-SOV-02`: `_days=0`, excess-ETH trap, CEI) · `10` Foundry tests · `0` ABI in `blockchain-abi` |
| `TheEarth.sol` (2 conflicting contracts) | `The Earth NFT/src/TheEarth.sol` (`^0.8.20`) vs `the Earth/The Earth.sol` (`^0.8.27`) | HIGH (`SEC-SOV-03`: duplicate contract name & conflicting interfaces) · `0` tests · `0` ABI |
| `AriyanaTower`, `AriyanaF1`, `AriyanaF1U1`, `greateTunb` | ERC-721 + Pausable + Burnable + URIStorage + Royalty (`600` bps = `6%`) | HIGH (`SEC-SOV-03`: `immutable initialOwner` URI/royalty lock-in) · `0` tests · `0` ABI |
| `LevelAssets1155.abi` (`blockchain-abi` & `shared-sdk`) | ERC-1155 `23` fns / `9` events / `15` errors | LOCATION NOTE: `LevelAssets1155.sol` lives in **`contracts-citizen-levels`** (100% match in `blockchain-abi`; omitted in `shared-sdk`), NOT in `contracts-sovereign-assets` |
| Target Network (`Arbitrum One 42161` vs `Polygon Amoy 80002`) | Foundry `broadcast/*/80002/` & `DeployMiddleTower.s.sol` | MISALIGNED (`SEC-SOV-03`: all deployments target Polygon Amoy `80002`, zero Arbitrum `42161` config) |

### 4.2 Canonical Integration, Verification & Guardrail Snippet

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

## 5. Exact Install, Sync, Build & Local Verification Commands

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

## 6. Environment, Network (`42161`) & Security Configuration Matrix

| Config Key / Parameter | Scope / Network Plane | Operational Role & Security Boundary |
| :--- | :--- | :--- |
| `PRIVATE_KEY` | `DeployAryana.s.sol:9`, `DeployEarth.s.sol:9`, `DeployMiddleTower.s.sol:14` | Foundry broadcast deployer key via `vm.envUint("PRIVATE_KEY")`; never commit raw keys or `.env` files. |
| `islandAddress` (hardcoded) | `DeployMiddleTower.s.sol:18` (`0x0476...C1ef`) | Hardcoded Polygon Amoy (`80002`) address; must be externalized per Arbitrum One (`42161`) / Sepolia (`421614`) env. |
| `foundry.toml` (3 copies) | `The Aryana Island/`, `The Middle Tower/`, `The Earth NFT/` | Separate Foundry sub-projects without a unified root workspace or Arbitrum `rpc_endpoints`. |
| `lib/openzeppelin-contracts` (vendored x2) | `The Aryana Island/lib/`, `The Middle Tower/lib/` | 1,802 committed vendor files triggering 10 open Dependabot PRs (`#44–#53`); replace with pinned git submodules. |

---

## 7. Zero-Override 4-Gate `ci-actions@v2` Governance & Active Audit Findings

### 7.1 Four Mandatory Zero-Override CI/CD Hard Gates

| Hard Gate | Reusable Workflow (`ci-actions@v2`) | Deterministic Enforcement Scope |
| :--- | :--- | :--- |
| Gate 1: `governance` | `reusable-pr-governance.yml@v2` | Validates Conventional Commit PR title, `Signed-off-by` DCO footer, `Citizen-ID` (`HM-\d{4,10}`), `Task-UID`, and `Closes WORLD-OF-METARANG/<repo>#<num>` linkage. |
| Gate 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` & `reusable-domain-pr-gates.yml@v2` | Executes stack detection, Foundry/Hardhat/Node/JSON/TOML validation, ABI schema checks, and strict LF line-ending verification. |
| Gate 3: `security-gate` | `reusable-security-gate.yml@v2` | Runs Gitleaks secret scanning, Semgrep SAST, Trivy dependency/CVE scanning, 40-char Action SHA pinning enforcement, and AI Red-Team audit under Zero-Override policy. |
| Gate 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | Audits line-by-line PR diff compliance against the linked `task-hub` mandatory specification and bilingual `docs/tasks/<TASK-UID>/README.md` handoff deliverable. |

### 7.2 Active Smart-Contract, `sharp-edges`, `insecure-defaults` & CI Watchlist (`AUDIT-v2026.12.19-R3`)

| Finding ID | Severity | File:Line Anchor & Commit Attribution | Verified Forensic Evidence & Impact |
| :--- | :---: | :--- | :--- |
| `SEC-SOV-01` | **CRITICAL** | `The Aryana Island/src/AryanaIsland.sol:62-65,100-106` (`b050226 | 2026-05-05 | alinasirlou2020 | Final fix: cleanup embedded git and restructure as monorepo`) | **Unauthenticated `0 wei` island lease hijacking & permanent ETH lock (zero `withdraw()`)** — `AryanaIsland.rentIsland(uint256 _days)` is `external payable` with zero payment verification (`msg.value` completely unchecked), zero occupancy check (`block.timestamp > islandRental.expiresAt` absent), zero upper bound on `_days`, and zero `withdraw()` function in the entire contract. Any anonymous caller can invoke `rentIsland(3650000)` with `0 wei` to overwrite an active tenant and lock the island indefinitely (or trigger arithmetic overflow DoS), while any ETH sent to `rentIsland()` is permanently irrecoverable. |
| `SEC-SOV-02` | **HIGH** | `The Middle Tower/src/MiddleTower.sol:36-41,60-74,90-99,111-117` (`b050226 | 2026-05-05 | alinasirlou2020; 21dcab8 | 2026-05-06 | Ali Nasirlou`) | **Zero-day rental overwrite, excess-ETH trap, missing `ReentrancyGuard`, CEI violation & misrouted rent in `MiddleTower`** — `MiddleTower.rentFloor(uint256 _tokenId, uint256 _days)` omits `require(_days > 0)` (permitting `0 wei` calls with `_days = 0` to hijack `currentTenant` and emit spurious `FloorRented` events), omits refunding excess `msg.value > rentalPrice * _days`, lacks `ReentrancyGuard`, and credits all rental revenue to contract `owner()` rather than `ownerOf(_tokenId)` after NFT transfer. `mintFloor()` invokes `_safeMint(msg.sender, tokenId)` before setting `floors[tokenId]` and incrementing `nextTokenId++` (CEI violation), and the constructor does not validate `_island != address(0)`. |
| `SEC-SOV-03` | **HIGH** | `Ariyana F1/AriyanaF1.sol:22-32,152-173; Ariyana F1-U1/Ariyana-floor1-u1.sol:22-32,64-85; Ariyana tower/AriyanaTower.sol:22-32,152-173; greate tunb/great Tunb.sol:22-32,152-173; the Earth/The Earth.sol:22-32,151-172` (`4dc2a3f | 2026-06-21 | abfzlw | first commit`) | **Immutable EOA metadata/royalty lock-in (`onlyInitialOwner`), single-step `Ownable`, duplicate `TheEarth` & Polygon `80002` / `0/8` ABI drift** — All 5 `^0.8.27` ERC-721 collections hardcode `immutable initialOwner` with `onlyInitialOwner` gating `updateTokenURI()` and lock `_setDefaultRoyalty(_initialOwner, 600)` (6%) in the constructor with no rotation setter—so even after transferring single-step `Ownable` ownership to a Gnosis Safe, the original deployer EOA retains permanent unilateral metadata overwrite power and royalty capture. `updateTokenURI()` omits token-existence checks (`_ownerOf(tokenId) != address(0)`); two conflicting `TheEarth` contracts coexist; Foundry deployments target Polygon Amoy (`80002`) instead of Arbitrum One (`42161`); and `0/8` sovereign-asset ABIs are published in `blockchain-abi` or `shared-sdk`. |
| `SEC-SOV-04` | **MEDIUM** | `README.md:1-30; The Aryana Island/lib/ & The Middle Tower/lib/; The Earth NFT/; .github/workflows/metarang-core.yml:34` (`f2ce89d | 2026-05-30 | Parsa.Rad; b050226 | 2026-05-05 | alinasirlou2020; 3f74c08 | 2026-05-15 | Ali Nasirlou; 409bdce | 2026-12-17 | hosseinqadiri`) | **Misplaced `README.md`, 1,802 vendored dependency files (10 Dependabot alerts), 7/8 untested contracts, CRLF & CI queue drift** — Root `README.md` erroneously documents `ThirteenLevelAccessKeyDeployable` (from `contracts-citizen-levels`). Two vendored copies of `lib/openzeppelin-contracts` + `lib/forge-std` (`1,802` tracked files) trigger 10 open Dependabot PRs (`#44–#53`), `The Middle Tower/assets/desktop.ini` is tracked, `7/8` contracts lack unit tests, `The Earth NFT/` retains `13` CRLF files + copied `DeployAryana.s.sol` receipts, and `.github/workflows/metarang-core.yml:34` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]`. |

---

## 8. `task-hub` Issue-First Workflow, XP Attribution & 5 Governance Vaults

Every smart-contract, governance worker, ABI, or documentation change across the 40-repository **World of MetaRang** ecosystem follows a strict single-point-of-entry lifecycle governed by `WORLD-OF-METARANG/task-hub`. Direct pushes to `main` are strictly forbidden. Contributors resolve an approved `Task-UID` under `task-hub`, attach the target repository sub-issue via GitHub's native Sub-Issues API before pushing any branch, sign every commit with DCO (`git commit -s`), document deliverables in bilingual `docs/tasks/<TASK-UID>/README.md`, and open a Pull Request using the 4-section bilingual XP Ledger template. Upon squash-merge, `task-hub` computes verified engineering XP, updates the contributor's verifiable international open-source resume under `GOV-PROTO-2026-001`, and broadcasts a signed 11-field receipt to the repository's Bale working group.

**Synchronized 5-Vault Governance Archive (`AUDIT-v2026.12.19-R3` · `40/40 COMPLETE` Coverage):**
- **Vault 1 (`audit-engine`):** `catalog/blockchain-cryptography/contracts-sovereign-assets/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/contracts-sovereign-assets.symbols.json` (`31` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/contracts-sovereign-assets.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/blockchain-cryptography/contracts-sovereign-assets-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/contracts-sovereign-assets.md` (`Schema.org/SoftwareSourceCode`)

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance, Cross-Repo Topology & Master Sheet Graph

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Canonical Role & Layer:** `contracts-sovereign-assets` · `blockchain` / `blockchain-cryptography` (`ci_profile: solidity-foundry`) — Arbitrum Solidity AryanaIsland & MiddleTower sovereign asset & rental contracts | قراردادهای دارایی حاکمیتی و اجاره جزیره آریانا و برج میانی
- **GOV-STAGE-11 Delivery Route:** Direct governance-gated `PR -> main` (`dokploy_stage_enabled: false`)
- **Governance Control Plane:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Living Constitution `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Upstream Providers:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Downstream Consumers (`LOCKSTEP` Peers):** None (independent leaf/control-plane node)
- **Cataloged Core Algorithms (`GOV-ALGO-10`):** [`ALG-TOK-05`](https://github.com/WORLD-OF-METARANG/contracts-sovereign-assets/blob/main/Ariyana%20tower/AriyanaTower.sol#L58-L93) (addCollection) · [Central Registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Live 10-Tab Master Google Sheet (Public Commenter Deep-Links):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
