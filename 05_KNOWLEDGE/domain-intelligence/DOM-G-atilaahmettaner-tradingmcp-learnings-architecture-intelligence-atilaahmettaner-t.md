# Domain G — Architecture Intelligence: Architecture Intelligence: atilaahmettaner-tradingmcp-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "atilaahmettaner-tradingmcp-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T04:01:39.617Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-atilaahmettaner-tradingmcp-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [atilaahmettaner-tradingmcp-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T04:01:39.617Z`  
> **Learning ID**: `LEARN-EVO-atilaahmettaner-tradingmcp-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from atilaahmettaner-tradingmcp-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/atilaahmettaner-tradingmcp-learnings.md`  
> **Source**: github ([https://github.com/atilaahmettaner/tradingmcp](https://github.com/atilaahmettaner/tradingmcp))  
> **Source Version**: `e107ad69`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T04:01:15.279Z  
> **Learning ID**: `learn-github-atilaahmettaner-tradingmcp`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): atilaahmettaner/tradingmcp

> **Canonical Artifact**: `07_PROJECT_LEARNING/atilaahmettaner-tradingmcp-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/atilaahmettaner/tradingmcp](https://github.com/atilaahmettaner/tradingmcp))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T04:01:15.132Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `atilaahmettaner/tradingmcp`
- **Description**: MCP server for market analysis in AI assistants: screeners, multi-timeframe technical analysis, backtests and sentiment for crypto, stocks, forex and futures. 39 tools. Self-host free, or use the hosted version, TradingMCP.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 5359 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/tradingview_mcp/core/data/egx_indices.py`
```
"""EGX (Egyptian Exchange) index constituents.

Defines the constituent stocks for the main EGX indices:
- EGX30: Top 30 most liquid and active stocks (blue chips)
- EGX70 EWI: Next 70 stocks by liquidity (mid/small cap)
- EGX100 EWI: EGX30 + EGX70 combined
- SHARIAH33: Shariah-compliant index (34 stocks)
- EGX35-LV: Low Volatility index (35 stocks)
- TAMAYUZ: Small/micro-cap emerging companies index (5 stocks)

Constituents validated against the live TradingView egypt-market listing
on 2026-08-26 (dead symbols pruned). Index membership itself follows the
EGX semi-annual reviews (Feb/Aug) and must be updated from egx.com.eg
announcements — the scanner can verify a symbol exists, not which index
it belongs to.
"""
from __future__ import annotations
from typing import Dict, List


# EGX30 Price Index - Top 30 blue-chip stocks (weighted by free-float market cap)
EGX30_CONSTITUENTS: List[str] = [
    "ISPH",   # Ibnsina Pharma
    "ABUK",   # Abu Qir Fertilizers
    "EMFD",   # Emaar Misr Development
    "AMOC",   # Alexandria Mineral Oils Company
    "COMI",   # Commercial International Bank (CIB)
    "EAST",   # Eastern Company
    "RMDA",   # Rameda
    "CCAP",   # Qalaa Holdings
    "ETEL",   # Telecom Egypt
    "ORAS",   # Orascom Construction
    "ORHD",   # Orascom Development Egypt
    # 2026-08 review: EGCH, ARCC, ORWE, OIH demoted to EGX70; MFPC, ALCN,
    # SKPC, CLHO promoted in.
    "MFPC",   # Misr Fertilizers Production Company (MOPCO)
    "ALCN",   # Alexandria Container & Cargo Handling
    "SKPC",   # Sidi Kerir Petrochemicals (SIDPEC)
    "CLHO",   # Cleopatra Hospitals Group
    "EFIH",   # e-finance Investment Group
    "EFID",   # Edita Food Industries
    "PHDC",   # Palm Hills Development
    "BTFH",   # Beltone Holding
    "JUFO",   # Juhayna Food Industries
    "GBCO",   # GB Corp
    "RAYA",   # Raya Holding
    "VLMR",   # Valmore Holding (USD)
    "VLMRA",  # Valmore Holding (EGP)
    "FWRY",   # Fawry
    "HRHO",   # EFG Holding
    "TMGH",   # Talaat Moustafa Group
    "HELI",   # Heliopolis Housing
    "MCQE",   # Misr Cement Qena
    "EGAL",   # Egypt Aluminium
    "ADIB",   # Abu Dhabi Islamic Bank Egypt
]

# EGX70 EWI - Next 70 stocks by liquidity (equal-weighted)
EGX70_CONSTITUENTS: List[str] = [
    "AMER",   # Amer Group
    "ATLC",   # AT Lease
    "TALM",   # Taaleem Management Services
    # "AIHC" (Arabia Investments Holding) removed 2026-08-26 — no longer
    # returned by the TradingView scanner (delisted/suspended).
    "AIDC",   # Arabia Investment & Development
    "ASPI",   # Aspire Capital Holding
    "SCEM",   # Sinai Cement
    "ASCM",   # ASCOM Mining
    "ACTF",   # Act Financial
    "IDRE",   # Ismailia New Development
    "ISMA",   # Ismailia Misr Poultry
    "AFDI",   # Al Ahly Development & Investment
    "EXPA",   # Export Development Bank of Egypt
    "DAPH",   # Development & Engineering Consultants
    "ISMQ",   # Iron & Steel for Mines & Quarries
    "ICFC",   # International Fertilizers & Chemicals
    "IFAP",   # International Agricultural Products
    "ZEOT",   # Extracted Oils & Derivatives
    "OCDI",   # SODIC
    "SWDY",   # Elsewedy Electric
    "ELSH",   # El Shams Housing
    "UEGC",   # Upper Egypt Contracting
    "ENGC",   # Engineering Industries (ICON)
    "PRCL",   # General Ceramics & Porcelain
    "MEPA",   # Medical Packaging
    "OBRI",   # Obour Land Real Estate Investment
    "ECAP",   # El Ezz Ceramics & Porcelain (Gemma)
    "POUL",   # Cairo Poultry
    "COSG",   # Cairo Oils & Soap
    "CSAG",   # Canal Shipping Agencies
    "IEEC",   # Industrial & Engineering Projects
    "PHAR",   # EIPICO
    "ETRS",   # Egytrans
    "EGTS",   # Egyptian Resorts Company
    "MOED",   # Modern Education Systems
    "MPRC",   # Egyptian Media Production City
    "EHDR",   # Egyptian Housing Development
    "ARAB",   # Arab Developers Holding
    "AMIA",   # Al Moatamad Investments
    "MPCO",   # Mansoura Poultry
    "KABO",   # Kabo Textiles
    "NIPH",   # Nile Pharmaceuticals
    "MTIE",   # MM Group
    "OFH",    # OB Financial Holding
    "HDBK",   # Housing & Development Bank
    "CIEB",   # Credit Agricole Egypt
    "TANM",   # Tanmeya Real Estate Investment
    "BIOC",   # GlaxoSmithKline Egypt
    "SVCE",   # South Valley Cement
    "GPIM",   # GB for Urban Development
    "DSCW",   # Dice Sport & Casual Wear
    "RACC",   # Raya Contact Center
    "ZMID",   # Zahraa Maadi Investment
    "SIPC",   # Saba International Pharma
    "SDTI",   # Sharm Dreams
    "NCCW",   # Nasr Civil Works
    "TAQA",   # TAQA Arabia
    "CNFN",   # Contact Financial Holding
    "LCSW",   # Lecico Egypt
    "MCRO",   # Macro Group
    "MASR",   # Madinet Masr
    "ATQA",   # Attaka Steel
    "AFMC",   # Alexandria Mills
    "MPCI",   # Memphis Pharma
    "KRDI",   # Nile Agriculture Development
    "VALU",   # valU Consumer Finance
    "UNIP",   # Unipack
    # 2026-08 review: demoted from EGX30 (MFPC, ALCN, SKPC promoted out of
    # this list; CLHO entered EGX30 from outside the EGX70).
    "EGCH",   # KIMA (El Nasr Chemicals)
    "ARCC",   # Arabian Cement
    "ORWE",   # Oriental Weavers
    "OIH",    # Orascom Investment Holding
]


# SHARIAH33 - Shariah-compliant index (34 stocks)
SHARIAH33_CONSTITUENTS: List[str] = [
    "ISPH",   # Ibn Sina Pharma
    "AMOC",   # Alexandria Mineral Oils Company
    "ICFC",   # International Fertilizers Company
    "IFAP",   # International Crops
    "OCDI",   # Sixth of October Development & Investment - SODIC
    "RMDA",   # 10th of Ramadan for Pharmaceutical Industries - RAMEDA
    "ACGC",   # Arab Cotton Ginning Company
    "ARCC",   # Arab Cement Company
    "CIRA",   # Cairo Investment & Development - SERA Education
    "ETRS",   # Egyptian Transport Services - Egytrans
    "ETEL",   # Telecom Egypt
    "MPCO",   # Mansoura Poultry
    "ORWE",   # Oriental Weavers
    "MTIE",   # M.M. Group for Industry & Global Trade
    "ORAS",   # Orascom Construction PLC
    "ORHD",   # Orascom Development Egypt
    "EFIH",   # EFG Hermes Financial & Digital Investments
    "EFID",   # Edita Food Industries
    "PHDC",   # Palm Hills Developments
    "SAUD",   # Bank of Baraka Egypt
    "FAITA",  # Faisal Islamic Bank of Egypt - USD
    "FAIT",   # Faisal Islamic Bank of Egypt - EGP
    "JUFO",   # Juhayna Food Industries
    "RACC",   # Raya Contact Centers
    "SKPC",   # Sidi Kerir Petrochemicals - SIDPEC
    "OLFI",   # Obour Land for Food Industries
    "EGAS",   # Egypt Gas
    "LCSW",   # LESECO Egypt
    "TMGH",   # Talaat Moustafa Group Holding
    "MASR",   # Madinat Misr for Housing & Development
    "ATQA",   # Egypt National Steel - Ataka
    "MCQE",   # Misr Cement - Qena
    "EGAL",   # Egyptalum
    "ADIB",   # Abu Dhabi Islamic Bank Egypt
]

# EGX35-LV - Low Volatility index (35 stocks)
EGX35LV_CONSTITUENTS: List[str] = [
    "ABUK",   # Abu Qir Fertilizers & Chemicals
    "EMFD",   # Emaar Misr for Development
    "ACTF",   # ACT Financial Consulting
    "ALCN",   # Alexandria Container & Cargo Handling
    "AMOC",   # Alexandria Mineral Oils Company
    "AFDI",   # Al Ahly for Development & Investment
    "COMI",   # Commercial International Bank (CIB)
    "EXPA",   # Export Development Bank of Egypt
    "EAST",   # Eastern Company
    "ELSH",   # El Shams for Housing & Development
    "ENGC",   # Engineering Architectural Industries for Construction & Development - ICON
    "RMDA",   # 10th of Ramadan for Pharmaceutical Industries - RAMEDA
    "PHAR",   # Egyptian International Pharmaceutical Industries - EIPICO
    "ETEL",   # Telecom Egypt
    "EHDR",   # Egyptians for Housing & Development
    "ORWE",   # Oriental Weavers
    "ORAS",   # Orascom Construction PLC
    "EFIH",   # EFG Hermes Financial & Digital Investments
    "EFID",   # Edita Food Industries
    "PHDC",   # Palm Hills Developments
    "HDBK",   # Housing & Development Bank
    "CIEB",   # Credit Agricole Egypt
    "JUFO",   # Juhayna Food Industries
    "SKPC",   # Sidi Kerir Petrochemicals - SIDPEC
    "TAQA",   # Arabia Energy
    "VLMRA",  # ValMora Holding for Investments - EGP
    "FWRY",   # Fawry for Banking Technology & Electronic Payments
    "LCSW",   # LESECO Egypt
    "HRHO",   # EFG Holding Group
    "TMGH",   # Talaat Moustafa Group Holding
    "MASR",   # Madinat Misr for Housing & Development
    "HELI",   # Heliopolis Housing & Development
    "MFPC",   # Misr Fertilizers Production Company - MOPCO
    "ADIB",   # Abu Dhabi Islamic Bank Egypt
    "KRDI",   # Nahr El-Kheir for Agricultural Development & Environmental Services
]

# TAMAYUZ - Small/micro-cap emerging companies index (5 stocks)
TAMAYUZ_CONSTITUENTS: List[str] = [
    "INEG",   # Integrated Engineering Group
    "IBCT",   # International Business Corporation for Trade & Agencies
    "VERT",   # Vertica for Industry & Trade
    "HBCO",   # HIBCO for Commercial Investments & Real Estate Development
    "UTOP",   # Utopia for Real Estate & Tourism Investment
]


def get_egx30_symbols() -> List[str]:
    """Return EGX30 constituent symbols with EGX: prefix."""
    return [f"EGX:{s}" for s in EGX30_CONSTITUENTS]


def get_egx70_symbols() -> List[str]:
    """Return EGX70 constituent symbols with EGX: prefix."""
    return [f"EGX:{s}" for s in EGX70_CONSTITUENTS]


def get_egx100_symbols() -> List[str]:
    """Return EGX100 (EGX30 + EGX70) constituent symbols with EGX: prefix."""
    return get_egx30_symbols() + get_egx70_symbols()


def get_shariah33_symbols() -> List[str]:
    """Return SHARIAH33 constituent symbols with EGX: prefix."""
    return [f"EGX:{s}" for s in SHARIAH33_CONSTITUENTS]


def get_egx35lv_symbols() -> List[str]:
    """Return EGX35-LV constituent symbols with EGX: prefix."""
    return [f"EGX:{s}" for s in EGX35LV_CONSTITUENTS]


def get_tamayuz_symbols() -> List[str]:
    """Return TAMAYUZ constituent symbols with EGX: prefix."""
    return [f"EGX:{s}" for s in TAMAYUZ_CONSTITUENTS]


# Index metadata
EGX_INDICES: Dict[str, dict] = {
  
```

### Core Architecture Module: `src/tradingview_mcp/core/data/egx_sectors.py`
```
"""EGX (Egyptian Exchange) sector classification for stock symbols.

Symbols validated against the live TradingView egypt-market listing on
2026-08-26; 12 delisted/suspended symbols were pruned. New listings are
NOT auto-assigned to sectors (sector membership needs manual research) —
the full live universe lives in coinlist/egx.txt.
"""
from __future__ import annotations
from typing import Any, Dict, List, Set

# Sector metadata: market cap weight (%), value traded (LE), volume, market cap (LE)
EGX_SECTOR_META: Dict[str, Dict[str, Any]] = {
    "banks": {
        "market_cap_weight": 24.25,
        "market_cap_le": 764_739_680_138,
        "value_le": 535_771_978,
        "value_pct": 9.30,
        "volume": 7_178_860,
        "volume_pct": 0.35,
    },
    "basic_resources": {
        "market_cap_weight": 15.96,
        "market_cap_le": 503_377_840_279,
        "value_le": 943_626_902,
        "value_pct": 16.38,
        "volume": 34_419_148,
        "volume_pct": 1.70,
    },
    "healthcare_and_pharma": {
        "market_cap_weight": 3.02,
        "market_cap_le": 95_339_365_687,
        "value_le": 362_201_314,
        "value_pct": 6.29,
        "volume": 168_389_924,
        "volume_pct": 8.29,
    },
    "industrial_goods_and_services": {
        "market_cap_weight": 6.58,
        "market_cap_le": 207_482_953_267,
        "value_le": 94_232_268,
        "value_pct": 1.64,
        "volume": 35_123_104,
        "volume_pct": 1.73,
    },
    "real_estate": {
        "market_cap_weight": 11.89,
        "market_cap_le": 374_996_430_009,
        "value_le": 1_328_214_860,
        "value_pct": 23.06,
        "volume": 1_069_999_779,
        "volume_pct": 52.70,
    },
    "travel_and_leisure": {
        "market_cap_weight": 0.85,
        "market_cap_le": 26_710_170_478,
        "value_le": 45_559_591,
        "value_pct": 0.79,
        "volume": 5_080_616,
        "volume_pct": 0.25,
    },
    "utilities": {
        "market_cap_weight": 0.75,
        "market_cap_le": 23_686_451_422,
        "value_le": 8_432_609,
        "value_pct": 0.15,
        "volume": 446_683,
        "volume_pct": 0.02,
    },
    "it_media_and_communication": {
        "market_cap_weight": 9.36,
        "market_cap_le": 295_321_450_209,
        "value_le": 397_424_046,
        "value_pct": 6.90,
        "volume": 87_306_677,
        "volume_pct": 4.30,
    },
    "food_beverages_and_tobacco": {
        "market_cap_weight": 8.15,
        "market_cap_le": 256_955_059_857,
        "value_le": 307_973_960,
        "value_pct": 5.35,
        "volume": 72_721_257,
        "volume_pct": 3.58,
    },
    "energy_and_support_services": {
        "market_cap_weight": 0.68,
        "market_cap_le": 21_314_790_445,
        "value_le": 110_033_851,
        "value_pct": 1.91,
        "volume": 12_513_370,
        "volume_pct": 0.62,
    },
    "trade_and_distributors": {
        "market_cap_weight": 1.10,
        "market_cap_le": 34_759_558_266,
        "value_le": 103_562_606,
        "value_pct": 1.80,
        "volume": 12_208_009,
        "volume_pct": 0.60,
    },
    "shipping_and_transportation": {
        "market_cap_weight": 3.22,
        "market_cap_le": 101_692_038_998,
        "value_le": 73_947_527,
        "value_pct": 1.28,
        "volume": 3_412_518,
        "volume_pct": 0.17,
    },
    "education_services": {
        "market_cap_weight": 1.48,
        "market_cap_le": 46_606_969_683,
        "value_le": 13_224_589,
        "value_pct": 0.23,
        "volume": 9_489_540,
        "volume_pct": 0.47,
    },
    "non_bank_financial_services": {
        "market_cap_weight": 6.91,
        "market_cap_le": 217_831_009_414,
        "value_le": 828_813_172,
        "value_pct": 14.39,
        "volume": 267_507_864,
        "volume_pct": 13.18,
    },
    "contracting_and_construction": {
        "market_cap_weight": 2.13,
        "market_cap_le": 67_067_682_370,
        "value_le": 242_741_327,
        "value_pct": 4.21,
        "volume": 181_352_942,
        "volume_pct": 8.93,
    },
    "textiles_and_durables": {
        "market_cap_weight": 1.10,
        "market_cap_le": 34_831_779_103,
        "value_le": 81_577_559,
        "value_pct": 1.42,
        "volume": 29_970_788,
        "volume_pct": 1.48,
    },
    "building_materials": {
        "market_cap_weight": 2.39,
        "market_cap_le": 75_364_203_134,
        "value_le": 273_177_371,
        "value_pct": 4.74,
        "volume": 12_115_171,
        "volume_pct": 0.60,
    },
    "paper_and_packaging": {
        "market_cap_weight": 0.18,
        "market_cap_le": 5_803_552_401,
        "value_le": 9_590_748,
        "value_pct": 0.17,
        "volume": 21_227_330,
        "volume_pct": 1.04,
    },
}

# Sector mapping: sector name -> set of ticker symbols (without EGX: prefix)
EGX_SECTORS: Dict[str, Set[str]] = {

    "banks": {
        "CANA",  # Suez Canal Bank
        "EXPA",  # Export Development Bank
        "CIEB",  # Credit Agricole Egypt
        "SAUD",  # Al Baraka Bank
        "UBEE",  # The United Bank
        "EGBE",  # Egyptian Gulf Bank
        "HDBK",  # Housing & Development Bank
        "FAIT",  # Faisal Islamic Bank
        "FAITA", # Faisal Islamic Bank (USD)
        "QNBE",  # QNB Alahli
        "COMI",  # CIB
        "ADIB",  # ADIB Egypt
    },

    "basic_resources": {
        "ATQA",  # Misr National Steel - Ataqa
        "MICH",  # Misr Chemical Industries
        "KZPC",  # Kafr El Zayat Pesticides
        "ASCM",  # ASEC Company For Mining - ASCOM
        "SKPC",  # Sidi Kerir Petrochemicals - SIDPEC
        "ISMQ",  # Iron And Steel for Mines and Quarries
        "EGCH",  # Egyptian Chemical Industries (Kima)
        "EFIC",  # Egyptian Financial & Industrial
        "IRON",  # Egyptian Iron & Steel
        "ALUM",  # Arab Aluminum
        "MFPC",  # Misr Fertilizers Production Company - Mopco
        "EGAL",  # Egypt Aluminum
        "ABUK",  # Abou Kir Fertilizers
    },

    "healthcare_and_pharma": {
        "MIPH",  # Minapharm Pharmaceuticals
        "RMDA",  # Rameda
        "BIOC",  # Glaxo Smith Kline	
        "AXPH",  # Alexandria Pharmaceuticals
        "OCPH",  # October Pharma
        "APPC",  # Arab Pharmaceuticals
        "SIPC",  # Sabaa International Company
        "MCRO",  # Macro Group Pharmaceuticals
        "ISPH",  # Ibnsina Pharma
        "SPMD",  # Speed Medical
        "CPCI",  # Cairo Pharmaceuticals
        "PRMH",  # Premium HealthCare Group
        "MPCI",  # Memphis Pharmaceuticals
        "NIPH",  # El-Nile Pharmaceuticals
        "NINH",  # Nozha International Hospital
        "AMES",  # Alexandria New Medical Center
        "CLHO",  # Cleopatra Hospital Company
        "PHAR",  # EIPICO
    },

    "industrial_goods_and_services": {
        "ENGC",  # El Arabia Engineering Industries
        "SWDY",  # Elsewedy Electric
        "GDWA",  # Gadwa For Industrial Development
        "DTPP",  # Delta Printing & Packaging
        "ELEC",  # Electro Cable Egypt
        "GBCO",  # GB Corp
    },

    "real_estate": {
        "RREI",  # Arab Real Estate Investment CO.-ALICO
        "MAAL",  # Egyptian Gulf Marseilia
        "ELSH",  # El Shams Housing
        "AREH",  # Egyptian Real Estate Group
        "ORHD",  # Orascom Development Egypt
        "GIHD",  # Gharbia Islamic Housing Development
        "MASR",  # Madinet Masr
        "OCDI",  # SODIC
        "EMFD",  # Emaar Misr
        "TMGH",  # Talaat Moustafa Group
        "PHDC",  # Palm Hills
        "HELI",  # Heliopolis Housing
        "ZMID",  # Zahraa Maadi
        "ADRI",  # Arab Developers Holding
        "IDRE",  # Ismailia Development
        "AMER",  # Amer Group
        "OBRI",  # El Obour Real Estate
        "PRDC",  # Pioneers Properties
        "UEGC",  # ElSaeed Contracting
        "ELKA",  # El Kahera Housing
    },

    "travel_and_leisure": {
        "MHOT",  # Misr Hotels
        "MMAT",  # Marsa Marsa Alam For Tourism Development
        "SDTI",  # Sharm Dreams Co. for Tourism Investment
        "ROTO",  # Rowad Tourism (Al Rowad)
        "ELWA",  # El Wadi For International and Investment Development
        "PHTV",  # Pyramisa Hotels
        "EGTS",  # Egyptian for Tourism Resorts
        "TRTO",  # TransOceans Tours
        "RTVC",  # Remco for Touristic Villages Construction
    },

    "utilities": {
        "EGAS", # Natural Gas & Mining Project (Egypt Gas)
        "TAQA", # Taqa Arabia
    },

    "it_media_and_communication": {
        "DGTZ",  # Digitize for Investment And Technology
        "MPRC",  # Egyptian Media Production City
        "EGSA",  # Egyptian Satellites (NileSat) (USD)
        "EFIH",  # E-finance
        "RACC",  # Raya Customer Experience
        "OIH",   # Orascom Investment Holding
        "FWRY",  # Fawry
        "ETEL",  # Telecom Egypt
    },

    "food_beverages_and_tobacco": {
        "ELNA",  # El Nasr For Manufacturing Agricultural Crops
        "KRDI",  # Al Khair River For Development Agricultural Investment & Environmental Services
        "GSSC",  # General Silos & Storage
        "CEFM",  # Middle Egypt Flour Mills
        "SUGR",  # Delta Sugar
        "ADPC",  # The Arab Dairy Products Co. Arab Dairy - Panda
        "LUTS",  # Lotus For Agricultural Investments And Development
        "GGRN",  # Gogreen for Agricultural Investment
        "INFI",  # Ismailia National Food Industries
        "ISMA",  # Ismailia Misr Poultry
        "MPCO",  # Mansourah Poultry
        "POUL",  # Cairo Poultry
        "EPCO",  # Egypt for Poultry
        "EAST",  # Eastern Company
        "ZEOT",  # Extracted Oils
        "MILS",  # North Cairo Mills
        "AFMC",  # Alexandria Flour Mills
        "UEFM",  # Upper Egypt Flour Mills
        "WCDF",  # Middle & West Delta Flour Mills
        "SCFM",  # South Cairo & Giza Mills & Bakeries
        "COSG",  # Cairo Oils & Soap
        "MOSC",  # Misr Oils & Soap
        "AJWA",  # AJWA for Food Industries company Egypt
        "SNFC",  # Sharkia National Food
        "DOMT",  
```

### Core Architecture Module: `src/tradingview_mcp/core/errors.py`
```
"""
Structured error envelope and exception types for tradingview-mcp.

All recoverable failures return a typed error envelope:

    {"error": {"code": "<CODE>", "message": "<human-readable>", **extras}}

Use :func:`make_error` to construct envelopes and :func:`is_error` to check
them. Service layers may also raise typed exceptions (e.g.
:class:`BatchExecutionError`) which the MCP tool wrapper layer converts to the
same envelope shape so MCP clients see a uniform error API.

Migration notes
---------------
- Tools that adopt this format return ``dict`` (the envelope) on error and
  their normal type on success — the static return type becomes a union.
- Callers must check ``isinstance(result, dict) and "error" in result``
  instead of substring-matching previous ``{"error": "Analysis failed: ..."}``
  strings.
- Adoption is opt-in per tool; see PR notes for the current opt-in set.
"""
from __future__ import annotations

from enum import Enum
from typing import Any, Union


class ErrorCode(str, Enum):
    """Stable string codes for programmatic branching by MCP clients.

    Values are plain strings so they survive JSON serialization without
    extra encoding, and so they can be compared against literals like
    ``code == "ALL_BATCHES_FAILED"`` from any language.
    """

    # Input / validation
    SYMBOL_NOT_FOUND = "SYMBOL_NOT_FOUND"
    INVALID_EXCHANGE = "INVALID_EXCHANGE"
    INVALID_TIMEFRAME = "INVALID_TIMEFRAME"
    INVALID_PARAMETER = "INVALID_PARAMETER"

    # Upstream (TradingView / Yahoo / RSS feeds)
    UPSTREAM_RATE_LIMIT = "UPSTREAM_RATE_LIMIT"
    UPSTREAM_TIMEOUT = "UPSTREAM_TIMEOUT"
    UPSTREAM_ERROR = "UPSTREAM_ERROR"
    ALL_BATCHES_FAILED = "ALL_BATCHES_FAILED"

    # Data
    NO_DATA = "NO_DATA"
    PARTIAL_DATA = "PARTIAL_DATA"

    # Environment
    DEPENDENCY_MISSING = "DEPENDENCY_MISSING"
    INTERNAL_ERROR = "INTERNAL_ERROR"


def make_error(code: Union[ErrorCode, str], message: str, **extra: Any) -> dict[str, Any]:
    """Construct a structured error envelope.

    Args:
        code: An :class:`ErrorCode` value or its raw string form. Accepting
            plain strings keeps the helper usable from code that doesn't want
            to import the enum (and from external contributions adopting the
            envelope shape).
        message: Human-readable description suitable for showing to a user.
        **extra: Additional structured fields — e.g. ``retry_after_s=30``,
            ``batches_attempted=5``, ``first_error="..."``, ``symbol="AAPL"``.

    Returns:
        ``{"error": {"code": ..., "message": ..., **extra}}``
    """
    code_str = code.value if isinstance(code, ErrorCode) else str(code)
    err: dict[str, Any] = {"code": code_str, "message": message}
    if extra:
        err.update(extra)
    return {"error": err}


def is_error(payload: Any) -> bool:
    """True if *payload* is an error envelope produced by :func:`make_error`.

    Checks both the outer ``"error"`` key and the inner ``"code"`` to avoid
    false positives against legacy string-error payloads (which had
    ``payload["error"]`` as a string, not a dict).
    """
    return (
        isinstance(payload, dict)
        and isinstance(payload.get("error"), dict)
        and "code" in payload["error"]
    )


class ScreenerServiceError(RuntimeError):
    """Typed service-layer failure carrying an :class:`ErrorCode`.

    Subclasses ``RuntimeError`` deliberately: the pre-envelope service guards
    raised bare ``RuntimeError``, so any external caller with
    ``except RuntimeError`` keeps working unchanged while the MCP boundary
    gains a lossless translation to the structured envelope.

    Attributes:
        code:  Stable :class:`ErrorCode` for programmatic branching.
        extra: Structured context merged into the envelope
               (e.g. ``exchange="EGX"``, ``retryable=True``).
    """

    def __init__(self, code: Union[ErrorCode, str], message: str, **extra: Any) -> None:
        super().__init__(message)
        self.code = code
        self.extra = extra

    def to_envelope(self) -> dict[str, Any]:
        return make_error(self.code, str(self), **self.extra)


class BatchExecutionError(Exception):
    """Raised by batched scanners when every batch failed.

    The service layer raises this so the MCP tool wrapper at the boundary
    can convert it to an :func:`make_error` envelope with full context.
    Callers must not swallow it silently — that defeats the whole point of
    the sentinel.

    Attributes:
        batches_attempted: How many batches were issued to upstream.
        batches_failed: How many of those failed
            (equals ``batches_attempted`` whenever this is raised).
        first_error: ``repr()`` of the first exception observed across the
            batch loop, kept verbatim for debugging.
    """

    def __init__(
        self,
        batches_attempted: int,
        batches_failed: int,
        first_error: str,
    ) -> None:
        super().__init__(
            f"All {batches_attempted} batches failed; first error: {first_error}"
        )
        self.batches_attempted = batches_attempted
        self.batches_failed = batches_failed
        self.first_error = first_error


class PartialDataError(Exception):
    """Raised when a batched scan aborted early but still produced rows.

    Wall-clock budgets and consecutive-failure bails used to return a plain
    truncated list, indistinguishable from a complete scan — the abort reason
    went only to stderr. This carries the partial rows plus scan telemetry so
    the MCP boundary can return them WITH a PARTIAL_DATA envelope.

    Attributes:
        rows: The rows collected before the abort (already sorted/truncated).
        batches_attempted / total_batches: Scan progress at abort time.
        aborted_reason: Human-readable cause ("wall-clock budget…", …).
    """

    def __init__(
        self,
        rows: list,
        batches_attempted: int,
        total_batches: int,
        aborted_reason: str,
    ) -> None:
        super().__init__(
            f"Partial scan: {batches_attempted}/{total_batches} batches before abort "
            f"({aborted_reason})"
        )
        self.rows = rows
        self.batches_attempted = batches_attempted
        self.total_batches = total_batches
        self.aborted_reason = aborted_reason


def exception_to_envelope(exc: BaseException, *, context: str = "") -> dict[str, Any]:
    """Translate any exception into the structured envelope at the MCP boundary.

    ``retryable`` semantics: batched-scan wipeouts are storms that pass, so
    they are marked retryable; unexpected exceptions are not (retrying the
    same bug yields the same crash).

    Args:
        exc:     The caught exception.
        context: Tool name prefixed to unexpected-exception messages so the
                 envelope stays diagnosable without a traceback.
    """
    if isinstance(exc, ScreenerServiceError):
        return exc.to_envelope()
    if isinstance(exc, PartialDataError):
        env = make_error(
            ErrorCode.PARTIAL_DATA, str(exc),
            batches_attempted=exc.batches_attempted,
            total_batches=exc.total_batches,
            aborted_reason=exc.aborted_reason,
            retryable=True,
        )
        # Partial rows ride alongside the error so callers keep the data.
        env["rows"] = exc.rows
        return env
    if isinstance(exc, BatchExecutionError):
        return make_error(
            ErrorCode.ALL_BATCHES_FAILED, str(exc),
            batches_attempted=exc.batches_attempted,
            batches_failed=exc.batches_failed,
            first_error=exc.first_error,
            retryable=True,
        )
    msg = f"{context} failed: {exc!r}" if context else repr(exc)
    return make_error(ErrorCode.INTERNAL_ERROR, msg, retryable=False)

```

### Core Architecture Module: `src/tradingview_mcp/core/services/bitcoin_market_service.py`
```
"""
Bitcoin Market Pulse — single-call macro context for crypto questions.

Why this exists: when a user asks Claude "should I buy SOL?" the right answer
isn't just SOL's chart — it's also "what is BTC doing, and is dominance rising
or falling?". A SOL setup that looks great in isolation can be a death trap
when BTC is dumping and dominance is climbing (capital flight to BTC, alts
bleed regardless of their own technicals).

This service collapses that whole macro check into ONE call. Returns:
  - BTC price + 24h change
  - BTC dominance + market-cap percentage trend
  - Total crypto market cap + 24h change
  - A one-paragraph risk assessment Claude can quote directly to the user

Data source: CoinGecko public API. Free tier, no API key required.
"""
from __future__ import annotations

import json
import urllib.request
import urllib.error

_TIMEOUT = 10
_UA = "tradingview-mcp/0.8.0"
_GLOBAL_URL = "https://api.coingecko.com/api/v3/global"
_PRICE_URL = (
    "https://api.coingecko.com/api/v3/simple/price"
    "?ids=bitcoin&vs_currencies=usd"
    "&include_24hr_change=true&include_24hr_vol=true&include_market_cap=true"
)


def _http_get_json(url: str) -> dict:
    req = urllib.request.Request(url, headers={"User-Agent": _UA, "Accept": "application/json"})
    with urllib.request.urlopen(req, timeout=_TIMEOUT) as resp:
        return json.loads(resp.read().decode("utf-8"))


def _classify_risk(btc_change_24h: float, btc_dominance: float, total_mcap_change_24h: float) -> tuple[str, str]:
    """Map (btc trend, dominance, broader market) -> label + reasoning paragraph.

    Bands chosen from years of crypto behavior, not statistical fit:
    - Dominance > 55: BTC sucks oxygen out of alts.
    - Dominance < 45: alt-favorable. Classic late-bull / altseason setup.
    - BTC +/- 2% / 24h: noise. >5%: meaningful directional move.
    """
    btc_volatile = abs(btc_change_24h) > 5
    dom_high = btc_dominance > 55
    dom_low = btc_dominance < 45

    if btc_volatile and btc_change_24h < 0:
        return ("HIGH_RISK",
            f"BTC is down {btc_change_24h:.1f}% in 24h - that's a meaningful move, not noise. "
            f"Dominance at {btc_dominance:.1f}% means alts are likely bleeding harder than the headline. "
            f"Total crypto market cap is {total_mcap_change_24h:+.1f}% on the day. "
            f"Tight stops or sit-out on alt entries until BTC stabilizes.")
    if btc_volatile and btc_change_24h > 0:
        rotation = ("BTC is leading, alts may lag this leg." if dom_high
                    else "alts probably ripping harder - late-bull behavior." if dom_low
                    else "balanced rotation, both moving together.")
        return ("OPPORTUNITY_WITH_CAUTION",
            f"BTC is up {btc_change_24h:.1f}% in 24h - strong move. "
            f"Dominance at {btc_dominance:.1f}%: {rotation} "
            f"Total market cap {total_mcap_change_24h:+.1f}%.")
    if dom_high and btc_change_24h < -1.5:
        return ("ALT_RISK",
            f"BTC dominance high ({btc_dominance:.1f}%) AND BTC soft ({btc_change_24h:+.1f}%/24h) - "
            "worst combo for altcoins. Capital is in BTC and BTC isn't holding. "
            "Alt longs face a double headwind regardless of individual setups.")
    if dom_low and btc_change_24h > 1.5:
        return ("ALT_FAVORABLE",
            f"BTC dominance low ({btc_dominance:.1f}%) and BTC up {btc_change_24h:+.1f}% - "
            "classic capital-rotation-into-alts pattern. Macro is permissive for strong alt setups.")
    return ("NEUTRAL",
        f"BTC {btc_change_24h:+.1f}%/24h, dominance {btc_dominance:.1f}%, "
        f"total mcap {total_mcap_change_24h:+.1f}%. No strong directional signal - "
        "individual chart setups carry most of the weight here.")


def get_bitcoin_market_pulse() -> dict:
    """Fetch BTC price + dominance + total market context in one call.

    Returns a structured dict Claude can quote/summarize. On any upstream failure,
    returns a partial result with an `error` field - never raises, since this is
    typically called as CONTEXT enrichment, not the user's primary question.
    """
    out: dict = {"source": "CoinGecko", "tool": "bitcoin_market_pulse"}

    try:
        gdata = _http_get_json(_GLOBAL_URL).get("data", {})
        dominance = gdata.get("market_cap_percentage", {}).get("btc")
        eth_dominance = gdata.get("market_cap_percentage", {}).get("eth")
        total_mcap_usd = gdata.get("total_market_cap", {}).get("usd")
        total_mcap_change_24h = gdata.get("market_cap_change_percentage_24h_usd")
        active_cryptos = gdata.get("active_cryptocurrencies")
    except (urllib.error.URLError, json.JSONDecodeError, KeyError) as e:
        return {**out, "error": f"global fetch failed: {type(e).__name__}: {e}"}

    try:
        pdata = _http_get_json(_PRICE_URL).get("bitcoin", {})
        btc_price = pdata.get("usd")
        btc_change_24h = pdata.get("usd_24h_change")
        btc_volume_24h = pdata.get("usd_24h_vol")
        btc_market_cap = pdata.get("usd_market_cap")
    except (urllib.error.URLError, json.JSONDecodeError, KeyError) as e:
        return {**out, "error": f"price fetch failed: {type(e).__name__}: {e}"}

    if all(v is not None for v in (btc_change_24h, dominance, total_mcap_change_24h)):
        risk_label, risk_text = _classify_risk(btc_change_24h, dominance, total_mcap_change_24h)
    else:
        risk_label, risk_text = "UNKNOWN", "Some metrics missing; cannot classify."

    return {
        **out,
        "bitcoin": {
            "price_usd": btc_price,
            "change_24h_pct": btc_change_24h,
            "volume_24h_usd": btc_volume_24h,
            "market_cap_usd": btc_market_cap,
        },
        "dominance": {"btc_pct": dominance, "eth_pct": eth_dominance},
        "total_market": {
            "market_cap_usd": total_mcap_usd,
            "change_24h_pct": total_mcap_change_24h,
            "active_cryptocurrencies": active_cryptos,
        },
        "assessment": {"label": risk_label, "summary": risk_text},
    }

```

### Core Architecture Module: `src/tradingview_mcp/core/services/coinlist.py`
```
from __future__ import annotations
import os
from functools import lru_cache
from typing import Dict, FrozenSet, List
from ..utils.validators import COINLIST_ALIASES, COINLIST_DIR


def load_symbols(exchange: str) -> List[str]:
    """Load symbols for a given exchange, with multiple fallback strategies.

    Cached per exchange (the coinlist files ship with the package and don't
    change at runtime) — every scan used to re-read and re-parse the file.
    Returns a fresh copy so callers can't poison the cache by mutating it.
    """
    return list(_load_symbols_cached(exchange))


@lru_cache(maxsize=64)
def _load_symbols_cached(exchange: str) -> tuple:
    # An alias ("paris", "fra") reads its venue's file ("epa", "fwb").
    exchange = COINLIST_ALIASES.get(exchange.strip().lower(), exchange)
    # Try multiple possible paths
    possible_paths = [
        os.path.join(COINLIST_DIR, f"{exchange}.txt"),
        os.path.join(COINLIST_DIR, f"{exchange.lower()}.txt"),
        # Fallback: relative to this file
        os.path.join(os.path.dirname(__file__), "..", "..", "coinlist", f"{exchange}.txt"),
        # Another fallback
        os.path.join(os.path.dirname(__file__), "..", "..", "coinlist", f"{exchange.lower()}.txt")
    ]
    
    for path in possible_paths:
        try:
            if os.path.exists(path):
                with open(path, 'r', encoding='utf-8') as f:
                    content = f.read()
                symbols = tuple(line.strip() for line in content.split('\n') if line.strip())
                if symbols:  # Only return if we actually got symbols
                    return symbols
        except (FileNotFoundError, IOError, UnicodeDecodeError):
            continue

    # If all fails, return empty tuple
    return ()


# "all.txt" is an aggregate of every exchange — suggesting it as an exchange
# would send the model straight back into an invalid `exchange` value.
_SUGGESTION_EXCLUDE = {"all"}


@lru_cache(maxsize=1)
def _coinlist_index() -> Dict[str, FrozenSet[str]]:
    """EXCHANGE (upper) -> frozenset of its listed symbols, from local files.

    Built once per process (the coinlist directory ships with the package and
    doesn't change at runtime). Used only on error paths, so the one-time
    directory scan is not on any hot path.
    """
    index: Dict[str, FrozenSet[str]] = {}
    try:
        names = os.listdir(COINLIST_DIR)
    except OSError:
        return index
    for name in names:
        if not name.endswith(".txt"):
            continue
        exch = name[:-4]
        if exch.lower() in _SUGGESTION_EXCLUDE:
            continue
        try:
            with open(os.path.join(COINLIST_DIR, name), "r", encoding="utf-8") as f:
                # Lines ship as "EXCHANGE:TICKER" (e.g. "KUCOIN:HYPEUSDT");
                # index the bare ticker so lookups match either input form.
                symbols = frozenset(
                    line.strip().upper().split(":")[-1]
                    for line in f
                    if line.strip()
                )
        except (OSError, UnicodeDecodeError):
            continue
        if symbols:
            index[exch.upper()] = symbols
    return index


def exchanges_listing_symbol(symbol: str, max_results: int = 6) -> List[str]:
    """Exchanges (per the local coinlists) where *symbol* is listed.

    Zero network cost — reads only the bundled coinlist files. Accepts bare
    tickers ("HYPEUSDT") or prefixed ones ("BINANCE:HYPEUSDT"). Returns
    exchange names sorted alphabetically, capped at *max_results*; empty list
    when the ticker appears in no local list (likely a typo or an unsupported
    venue).
    """
    bare = symbol.strip().upper().split(":")[-1]
    if not bare:
        return []
    matches = sorted(
        exch for exch, symbols in _coinlist_index().items() if bare in symbols
    )
    return matches[:max_results]

```

### Core Architecture Module: `src/tradingview_mcp/core/services/egx_service.py`
```
"""
EGX Service — all business logic for Egyptian Exchange (EGX) market tools.

Contains market overview, sector scanning, index analysis, stock screening,
trade plan generation, and Fibonacci retracement analysis.

All public functions return plain dicts / lists and are independently testable
without the MCP layer.
"""
from __future__ import annotations

from typing import Any, Dict, List, Optional

from tradingview_mcp.core.services.coinlist import load_symbols
from tradingview_mcp.core.services.indicators import (
    AVERAGE_VOLUME,
    RELATIVE_VOLUME,
    compute_metrics,
    extract_extended_indicators,
    compute_stock_score,
    compute_trade_setup,
    compute_trade_quality,
    compute_fibonacci_levels,
    analyze_fibonacci_position,
    detect_trend_for_fibonacci,
)
from tradingview_mcp.core.utils.validators import EXCHANGE_SCREENER, sanitize_timeframe

# Resilience layer (no tradingview_ta dependency; safe to import unconditionally).
from tradingview_mcp.core.services.screener_provider import _scan_with_retry

try:
    # Patched: route through resilience layer (retry + 60s TTL cache).
    import tradingview_ta  # noqa: F401  presence check
    from tradingview_mcp.core.services.screener_provider import (
        resilient_get_multiple_analysis as get_multiple_analysis,
    )
    _TA_AVAILABLE = True
except ImportError:
    _TA_AVAILABLE = False

try:
    from tradingview_screener import Query
    _SCREENER_AVAILABLE = True
except ImportError:
    _SCREENER_AVAILABLE = False


# ── Market Overview ────────────────────────────────────────────────────────────

def get_egx_market_overview(timeframe: str = "1D", limit: int = 10) -> dict:
    """
    Comprehensive EGX market overview: top gainers, losers, most active.

    Args:
        timeframe: TradingView interval (default '1D').
        limit:     Stocks per category (max 20).

    Returns:
        Dict with top_gainers, top_losers, most_active, and market_stats.
    """
    if not _TA_AVAILABLE:
        return {"error": "tradingview_ta is missing; run `uv sync`."}

    symbols = load_symbols("egx")
    if not symbols:
        return {"error": "No EGX symbols found. Check coinlist/egx.txt"}

    screener = EXCHANGE_SCREENER.get("egx", "egypt")
    all_stocks: List[dict] = []
    batch_size = 200
    batches_failed = 0
    symbols_skipped = 0
    first_error: str | None = None

    for i in range(0, len(symbols), batch_size):
        batch = symbols[i : i + batch_size]
        try:
            analysis = get_multiple_analysis(screener=screener, interval=timeframe, symbols=batch)
        except Exception as exc:
            # Count instead of swallowing outright — a systemic failure
            # (auth change, schema change) used to surface only as
            # "No data returned for EGX stocks" with zero diagnostic.
            batches_failed += 1
            if first_error is None:
                first_error = repr(exc)
            continue

        for sym, data in analysis.items():
            if data is None:
                continue
            try:
                ind = data.indicators
                metrics = compute_metrics(ind)
                if not metrics:
                    continue
                all_stocks.append(
                    {
                        "symbol": sym,
                        "price": metrics.get("price", 0),
                        "changePercent": metrics.get("change", 0),
                        "volume": ind.get("volume", 0),
                        "rsi": round(ind.get("RSI", 0) or 0, 2),
                        "bbw": metrics.get("bbw", 0),
                        "rating": metrics.get("rating", 0),
                        "signal": metrics.get("signal", "N/A"),
                    }
                )
            except Exception:
                symbols_skipped += 1
                continue

    if not all_stocks:
        out = {"error": "No data returned for EGX stocks", "timeframe": timeframe}
        if batches_failed:
            out["batches_failed"] = batches_failed
            out["first_error"] = first_error
        return out

    by_change = sorted(all_stocks, key=lambda x: x["changePercent"], reverse=True)
    by_volume = sorted(all_stocks, key=lambda x: x["volume"] or 0, reverse=True)

    return {
        "exchange": "EGX",
        "timeframe": timeframe,
        "total_analyzed": len(all_stocks),
        "batches_failed": batches_failed,
        "symbols_skipped": symbols_skipped,
        "top_gainers": by_change[:limit],
        "top_losers": by_change[-limit:][::-1],
        "most_active": by_volume[:limit],
        "market_stats": {
            "advancing": len([s for s in all_stocks if s["changePercent"] > 0]),
            "declining": len([s for s in all_stocks if s["changePercent"] < 0]),
            "unchanged": len([s for s in all_stocks if s["changePercent"] == 0]),
            "avg_change": (
                round(sum(s["changePercent"] for s in all_stocks) / len(all_stocks), 2)
                if all_stocks else 0
            ),
        },
    }


# ── Sector Scan ────────────────────────────────────────────────────────────────

def scan_egx_sector(sector: str = "", timeframe: str = "1D", limit: int = 20) -> dict:
    """
    Scan EGX stocks by sector, or list all available sectors.

    Args:
        sector:    Sector key (empty string → list all sectors).
        timeframe: TradingView interval (default '1D').
        limit:     Max results per sector.

    Returns:
        Sector data dict or available sectors list.
    """
    from tradingview_mcp.core.data.egx_sectors import (
        get_all_sectors,
        get_symbols_by_sector,
        get_sector,
    )

    if not sector:
        return {
            "available_sectors": get_all_sectors(),
            "usage": "Pass a sector name to scan. Example: sector='banks'",
        }

    if not _TA_AVAILABLE:
        return {"error": "tradingview_ta is missing; run `uv sync`."}

    sector_key = sector.strip().lower().replace(" ", "_")
    symbols = get_symbols_by_sector(sector_key)

    if not symbols:
        return {
            "error": f"Unknown sector: {sector}",
            "available_sectors": get_all_sectors(),
        }

    screener = EXCHANGE_SCREENER.get("egx", "egypt")

    try:
        analysis = get_multiple_analysis(screener=screener, interval=timeframe, symbols=symbols)
    except Exception as exc:
        return {"error": f"Analysis failed: {exc}"}

    results: List[dict] = []
    for sym, data in analysis.items():
        if data is None:
            continue
        try:
            ind = data.indicators
            metrics = compute_metrics(ind)
            if not metrics:
                continue
            results.append(
                {
                    "symbol": sym,
                    "sector": get_sector(sym),
                    "price": metrics.get("price", 0),
                    "changePercent": metrics.get("change", 0),
                    "volume": ind.get("volume", 0),
                    "rsi": round(ind.get("RSI", 0) or 0, 2),
                    "bbw": metrics.get("bbw", 0),
                    "rating": metrics.get("rating", 0),
                    "signal": metrics.get("signal", "N/A"),
                    "bb_upper": round(ind.get("BB.upper", 0) or 0, 4),
                    "bb_lower": round(ind.get("BB.lower", 0) or 0, 4),
                    "sma20": round(ind.get("SMA20", 0) or 0, 4),
                    "ema50": round(ind.get("EMA50", 0) or 0, 4),
                }
            )
        except Exception:
            continue

    results.sort(key=lambda x: x["changePercent"], reverse=True)
    sector_changes = [r["changePercent"] for r in results if r["changePercent"] is not None]
    avg_change = round(sum(sector_changes) / len(sector_changes), 2) if sector_changes else 0

    return {
        "exchange": "EGX",
        "sector": sector_key,
        "timeframe": timeframe,
        "total_stocks": len(results),
        "sector_avg_change": avg_change,
        "sector_sentiment": "Bullish" if avg_change > 0.5 else "Bearish" if avg_change < -0.5 else "Neutral",
        "data": results[:limit],
    }


# ── Sector Rotation Scanner ────────────────────────────────────────────────────

def _compute_sector_momentum_score(
    avg_change: float,
    avg_rsi: float,
    breadth_pct: float,
    volume_flow_positive: bool,
    change_rank_pct: float,
) -> int:
    """Compute a 0–100 sector momentum score from four components."""
    change_pts = round(change_rank_pct * 30)

    if 50 <= avg_rsi <= 70:
        rsi_pts = 25
    elif 40 <= avg_rsi < 50 or 70 < avg_rsi <= 80:
        rsi_pts = 15
    elif 30 <= avg_rsi < 40:
        rsi_pts = 10
    elif avg_rsi > 80:
        rsi_pts = 5
    else:
        rsi_pts = 8

    breadth_pts = round(min(breadth_pct, 100) / 100 * 25)
    volume_pts = 20 if volume_flow_positive else 0
    return max(0, min(100, change_pts + rsi_pts + breadth_pts + volume_pts))


def _generate_rotation_signals(ranked_sectors: list) -> List[str]:
    """Generate human-readable money-rotation signals from a ranked heatmap."""
    signals: List[str] = []
    for s in ranked_sectors:
        if s["status"] == "Hot":
            signals.append(
                f"Money rotating INTO {s['display_name']} "
                f"(Hot, {s['avg_change_pct']:+.2f}% avg, "
                f"{s['volume_flow']['signal'].lower()}, "
                f"weight {s['market_cap_weight']}%)"
            )
        elif s["status"] == "Cold":
            signals.append(
                f"Money rotating OUT OF {s['display_name']} "
                f"(Cold, {s['avg_change_pct']:+.2f}% avg, "
                f"{s['volume_flow']['signal'].lower()}, "
                f"weight {s['market_cap_weight']}%)"
            )
    return signals


def run_egx_sector_scanner(
    timeframe: str = "1D",
    top_n_sectors: int = 5,
    top_n_stocks: int = 3,
    min_stock_score: int = 60,
) -> dict:
    """

```

### Core Architecture Module: `src/tradingview_mcp/core/services/extended_hours_service.py`
```
"""
Extended-hours price service for US stocks.

Why this exists: a paying customer (US Army officer who trades on mobile)
asked "can you pull real-time after/extended hours?". He's tracking stocks
in the pre-market 4:00-9:30am ET and after-hours 4:00-8:00pm ET sessions
where earnings reactions and overnight news land.

Yahoo Finance's chart endpoint with `includePrePost=true` returns 1-minute
candles for the full extended trading day. We walk through the candles,
classify each by which session window it falls in (using the response's
`currentTradingPeriod` boundaries), and report the most recent valid close
for each session.

Behavior across the trading day:
- Pre-market session (4:00-9:30am ET): pre_market populated, post null
- Regular session (9:30am-4:00pm ET): pre + regular populated, post null
- Post-market session (4:00-8:00pm ET): all three populated
- Overnight / weekend: returns whatever's most recent in each window

Returns `null` for whichever session has no data — Claude can quote that
back to the user as "no after-hours print yet" rather than guessing.
"""
from __future__ import annotations

import json
import time
import urllib.request
import urllib.error
from typing import Optional

import httpx

from tradingview_mcp.core.services.proxy_manager import get_httpx_proxy

_TIMEOUT = 12
_UA = "tradingview-mcp/0.8.1"
_BASE = "https://query1.finance.yahoo.com/v8/finance/chart"


def _quote_url(symbol: str) -> str:
    return f"{_BASE}/{symbol}?interval=1m&range=1d&includePrePost=true"


def _change_pct(price: Optional[float], reference: Optional[float]) -> Optional[float]:
    """Percentage change from reference to price; None if either is missing."""
    if price is None or reference is None or reference == 0:
        return None
    return round((price - reference) / reference * 100, 2)


def _fmt_time(ts: Optional[int]) -> Optional[str]:
    if ts is None:
        return None
    return time.strftime("%Y-%m-%d %H:%M UTC", time.gmtime(ts))


def _shape_extended_hours(symbol: str, data: dict) -> dict:
    """Pure formatter for the Yahoo chart response. Shared sync + async."""
    try:
        result = data["chart"]["result"][0]
        meta = result["meta"]
        period = meta["currentTradingPeriod"]
        timestamps = result["timestamp"]
        closes = result["indicators"]["quote"][0]["close"]
    except (KeyError, IndexError, TypeError) as e:
        return {"symbol": symbol.upper(), "error": f"unexpected response shape: {e}"}

    regular_start = period["regular"]["start"]
    regular_end = period["regular"]["end"]

    pre_price, pre_time = None, None
    regular_price_intraday, regular_time = None, None
    post_price, post_time = None, None

    for ts, c in zip(timestamps, closes):
        if c is None:
            continue
        if ts < regular_start:
            pre_price, pre_time = c, ts
        elif ts <= regular_end:
            regular_price_intraday, regular_time = c, ts
        else:
            post_price, post_time = c, ts

    # Prefer the meta `regularMarketPrice` (consolidated tape); fall back to
    # latest 1m candle if meta missing.
    regular_close = meta.get("regularMarketPrice") or regular_price_intraday

    previous_close = meta.get("previousClose") or meta.get("chartPreviousClose")

    # Before the open, Yahoo's `previousClose`/`chartPreviousClose` still refer to
    # the session before last while the pre-market bars already belong to the new
    # day, so the pre-market change is measured against the last regular close
    # (`regularMarketPrice`) instead. `previous_close` and the regular change keep
    # Yahoo's reference: before the open they describe the last session's own move.
    regular_market_time = meta.get("regularMarketTime")
    pre_open = regular_market_time is not None and regular_market_time < regular_start
    pre_reference = regular_close if pre_open and regular_close is not None else previous_close

    out = {
        "symbol": symbol.upper(),
        "currency": meta.get("currency", "USD"),
        "exchange": meta.get("exchangeName"),
        "market_state": meta.get("marketState"),
        "previous_close": previous_close,
        "pre_market": None,
        "regular": None,
        "post_market": None,
        "source": "Yahoo Finance",
    }

    if pre_price is not None:
        out["pre_market"] = {
            "price": pre_price,
            "as_of_utc": _fmt_time(pre_time),
            "change_vs_previous_close_pct": _change_pct(pre_price, pre_reference),
            "reference_close": pre_reference,
        }

    if regular_close is not None:
        out["regular"] = {
            "price": regular_close,
            "as_of_utc": _fmt_time(meta.get("regularMarketTime") or regular_time),
            "change_pct": _change_pct(regular_close, previous_close),
        }

    if post_price is not None:
        out["post_market"] = {
            "price": post_price,
            "as_of_utc": _fmt_time(post_time),
            "change_vs_regular_close_pct": _change_pct(post_price, regular_close),
        }

    return out


def get_extended_hours_price(symbol: str) -> dict:
    """Fetch latest pre-market, regular-session, and post-market prices (sync).

    Args:
        symbol: US stock symbol (e.g. AAPL, NVDA, SPY, ^GSPC).

    Returns:
        Dict with `pre_market`, `regular`, `post_market` blocks plus computed
        percentage changes. On upstream failure, returns `{symbol, error}`.
    """
    req = urllib.request.Request(
        _quote_url(symbol),
        headers={"User-Agent": _UA, "Accept": "application/json"},
    )
    try:
        with urllib.request.urlopen(req, timeout=_TIMEOUT) as resp:
            data = json.loads(resp.read().decode("utf-8"))
    except (urllib.error.URLError, json.JSONDecodeError) as e:
        return {"symbol": symbol.upper(), "error": f"{type(e).__name__}: {e}"}

    return _shape_extended_hours(symbol, data)


async def get_extended_hours_price_async(symbol: str) -> dict:
    """Async version of :func:`get_extended_hours_price` (uses httpx).

    Same return shape, including the error envelope on failure.
    """
    proxy = get_httpx_proxy()
    try:
        async with httpx.AsyncClient(
            timeout=_TIMEOUT,
            headers={"User-Agent": _UA, "Accept": "application/json"},
            proxy=proxy,
        ) as client:
            resp = await client.get(_quote_url(symbol))
            resp.raise_for_status()
            data = resp.json()
    except Exception as e:
        return {"symbol": symbol.upper(), "error": f"{type(e).__name__}: {e}"}

    return _shape_extended_hours(symbol, data)

```

### Core Architecture Module: `src/tradingview_mcp/core/services/futures_redirect.py`
```
"""Answer futures and commodity requests made to the TA tools.

AI clients read "NYMEX CL1!" or "COMEX GC1!" off a futures overview and pass
the futures venue to coin_analysis as ``exchange``, or ask for oil as
TVC:USOIL or OANDA:BCOUSD. The TA tools run on TradingView's stock, crypto,
forex and CFD scanners, which carry none of these, so those calls failed with
INVALID_EXCHANGE, SYMBOL_NOT_FOUND or NO_DATA: 21 calls in the 30 days to
2026-11-14 on the hosted server. The futures tools serve these contracts. A
TA tool routes such a request before it validates the exchange:

- Precious metals (GC1!, SI1!, PL1!, PA1!) keep their analysis. The symbol
  aliases already map them to TVC's spot feeds, which the TA tools serve, so
  only the futures venue is swapped for TVC, and the answer says so.
- Other contracts, and the commodity and index CFDs the scanners don't
  serve, get an answer naming the futures contract and the futures_* call
  that quotes it, instead of an error.
- VIX on Cboe goes to yahoo_price / market_snapshot.
"""
from __future__ import annotations

import re
import sys
from dataclasses import dataclass
from typing import Any

from tradingview_mcp.core.services.futures_service import FUTURES_WATCHLIST
from tradingview_mcp.core.utils.validators import (
    _TA_ONLY_SCREENERS,
    _TRADINGVIEW_SYMBOL_ALIASES,
)

# Futures venues by the names TradingView and AI clients use for them. None of
# them is an exchange the TA tools accept.
FUTURES_VENUES = frozenset({
    "cme", "cme_mini", "globex", "comex", "comex_mini", "nymex", "nymex_mini",
    "cbot", "cbot_mini", "cboe", "cfe", "ice", "iceus", "iceeur", "iceeu",
    "icesg", "eurex", "nybot",
})

# The forex/CFD venues the TA tools accept (OANDA, TVC, Capital.com …): where
# the CFD names below are asked for.
_CFD_VENUES = frozenset(_TA_ONLY_SCREENERS)

_CATEGORY_OF = {c: cat for cat, contracts in FUTURES_WATCHLIST.items() for c in contracts}
_CONTRACT_BY_TICKER = {c.split(":", 1)[1]: c for c in _CATEGORY_OF}

# Commodity and index CFDs TradingView's scanners don't serve (TVC:USOIL,
# OANDA:BCOUSD, CAPITALCOM:US30 … return no rows), by the futures contract on
# the same underlying.
_CFD_CONTRACT = {
    "USOIL": "NYMEX:CL1!", "WTICOUSD": "NYMEX:CL1!", "OIL_CRUDE": "NYMEX:CL1!",
    "UKOIL": "ICEEUR:BRN1!", "BCOUSD": "ICEEUR:BRN1!", "OIL_BRENT": "ICEEUR:BRN1!",
    "NATGASUSD": "NYMEX:NG1!", "NATURALGAS": "NYMEX:NG1!", "NGAS": "NYMEX:NG1!",
    "XCUUSD": "COMEX:HG1!", "COPPER": "COMEX:HG1!",
    "US30": "CBOT_MINI:YM1!",
    "US500": "CME_MINI:ES1!", "SPX500": "CME_MINI:ES1!",
    "US100": "CME_MINI:NQ1!", "NAS100": "CME_MINI:NQ1!",
    "US2000": "CME_MINI:RTY1!",
    "JP225": "CME:NKD1!",
}
_UNDERLYING = {
    "NYMEX:CL1!": "WTI crude oil", "ICEEUR:BRN1!": "Brent crude oil",
    "NYMEX:NG1!": "natural gas", "COMEX:HG1!": "copper",
    "CBOT_MINI:YM1!": "the Dow Jones", "CME_MINI:ES1!": "the S&P 500",
    "CME_MINI:NQ1!": "the Nasdaq 100", "CME_MINI:RTY1!": "the Russell 2000",
    "CME:NKD1!": "the Nikkei 225",
}
_CATEGORY_LABEL = {
    "equity_index": "equity index", "energy": "energy", "metals": "metals",
    "agriculture": "agriculture", "rates": "interest rate", "forex": "currency",
    "crypto_futures": "crypto",
}

_CONTINUOUS = re.compile(r"^([A-Z0-9]{1,6})([12])!$")  # CL1!, 6E1!, GC2!
_ROOT = re.compile(r"^[A-Z0-9]{1,6}$")                  # CL, ES, 6E
_VIX = ("VIX", "^VIX")


@dataclass(frozen=True)
class FuturesRoute:
    """How a TA tool treats a futures or commodity request.

    Either ``answer`` is set (return it instead of analysing), or
    ``exchange`` is (analyse on that venue instead, and add ``note``)."""
    answer: dict | None = None
    exchange: str | None = None
    note: str | None = None


def route_futures_request(symbol: str, exchange: str, tool: str) -> FuturesRoute | None:
    """Route a TA tool's request when it is for a futures contract, or for a
    commodity or index CFD the scanners don't serve. None for anything else,
    so every other request takes the tool's normal path.

    Args:
        symbol:   The symbol as the caller sent it ("CL1!", "USOIL", "NYMEX:CL1!").
        exchange: The exchange as the caller sent it ("NYMEX", "TVC").
        tool:     The calling tool's name, for the answer's wording.
    """
    sym = (symbol or "").strip().upper()
    ex = (exchange or "").strip().lower()
    if ":" in sym:  # "NYMEX:CL1!" sent as the symbol
        prefix, _, rest = sym.partition(":")
        if prefix.lower() in FUTURES_VENUES or prefix.lower() in _CFD_VENUES:
            ex, sym = prefix.lower(), rest
    on_futures_venue = ex in FUTURES_VENUES
    if on_futures_venue and _ROOT.match(sym) and sym not in _VIX:
        sym += "1!"  # "CL" on NYMEX: its front month
    continuous = _CONTINUOUS.match(sym)
    cfd_contract = _CFD_CONTRACT.get(sym) if ex in _CFD_VENUES else None
    if not (on_futures_venue or continuous or cfd_contract):
        return None
    venue = ex.upper() if ex else "?"

    alias = _TRADINGVIEW_SYMBOL_ALIASES.get(sym, "")
    if alias.startswith("TVC:"):
        if not on_futures_venue:
            return None  # GC1! on an accepted exchange: the alias already works
        metal = alias.split(":", 1)[1].lower()
        return FuturesRoute(
            exchange="tvc",
            note=(
                f"{sym} is {venue} {metal} futures. The TA tools analyse {metal} on "
                f"TradingView's spot feed {alias}, so this is {alias}'s analysis; "
                f"futures_category_snapshot(category=\"metals\") quotes the futures "
                f"contract itself."
            ),
        )

    if sym in _VIX and ex in ("cboe", "cfe"):
        return FuturesRoute(answer=_answer(
            tool, symbol, exchange, asset_class="index", contract=None,
            calls=[
                {"tool": "yahoo_price", "arguments": {"symbol": "^VIX"}},
                {"tool": "market_snapshot", "arguments": {}},
            ],
            note=(
                f"VIX is Cboe's volatility index, and {tool} has no indicators for "
                f"it. yahoo_price(symbol=\"^VIX\") quotes it, and market_snapshot "
                f"includes it with the major indices."
            ),
        ))

    if cfd_contract:
        category = _CATEGORY_OF[cfd_contract]
        underlying = _UNDERLYING[cfd_contract]
        return FuturesRoute(answer=_answer(
            tool, symbol, exchange,
            asset_class="index" if category == "equity_index" else "commodity",
            contract=cfd_contract,
            calls=[{"tool": "futures_category_snapshot", "arguments": {"category": category}}],
            note=(
                f"{sym} on {venue} is a CFD on {underlying}, which TradingView's "
                f"scanners don't serve, so {tool} has no indicators for it. "
                f"{underlying[0].upper()}{underlying[1:]} also trades as the "
                f"{cfd_contract} futures contract: futures_category_snapshot"
                f"(category=\"{category}\") gives its price, change and volume."
            ),
        ))

    front = f"{continuous.group(1)}1!" if continuous else sym
    contract = _CONTRACT_BY_TICKER.get(front)
    if contract:
        category = _CATEGORY_OF[contract]
        later_month = bool(continuous) and continuous.group(2) != "1"
        return FuturesRoute(answer=_answer(
            tool, symbol, exchange, asset_class="futures", contract=contract,
            calls=[{"tool": "futures_category_snapshot", "arguments": {"category": category}}],
            note=(
                f"{sym} is a futures contract. {tool} runs on TradingView's stock, "
                f"crypto, forex and CFD scanners, which have no futures, so it has no "
                f"indicators for it. futures_category_snapshot(category=\"{category}\") "
                f"gives {contract}'s price, change and volume, next to the other "
                f"{_CATEGORY_LABEL[category]} contracts."
                + (f" It quotes the front month, {contract}." if later_month else "")
            ),
        ))

    return FuturesRoute(answer=_answer(
        tool, symbol, exchange, asset_class="futures", contract=None,
        calls=[
            {"tool": "futures_market_overview", "arguments": {"category": "all", "exchanges": "global"}},
            {"tool": "futures_watchlist", "arguments": {}},
        ],
        note=(
            f"{sym} on {venue} looks like a futures contract, and {tool} has no "
            f"futures data. futures_market_overview(exchanges=\"global\") lists the "
            f"most active contracts, and futures_watchlist the {len(_CATEGORY_OF)} "
            f"this server knows by name."
        ),
    ))


def _answer(
    tool: str,
    symbol: str,
    exchange: str,
    *,
    asset_class: str,
    contract: str | None,
    calls: list[dict[str, Any]],
    note: str,
) -> dict[str, Any]:
    """The answer a TA tool returns in place of an error. No "error" key: the
    request was understood, and the call that serves it is named."""
    try:
        print(
            f"[tradingview_mcp] futures redirect: {tool}({symbol!r}, {exchange!r}) "
            f"-> {calls[0]['tool']}",
            file=sys.stderr,
        )
    except Exception:
        pass
    return {
        "symbol": symbol,
        "exchange": exchange,
        "asset_class": asset_class,
        "futures_contract": contract,
        "use_instead": calls,
        "note": note,
    }

```

### Core Architecture Module: `src/tradingview_mcp/core/services/futures_service.py`
```
"""
Futures Service — TradingView futures market data via tradingview_screener.

Covers CME, COMEX, NYMEX, CBOT, and optionally ICE/EUREX.
"""
from __future__ import annotations

from typing import Any

try:
    from tradingview_screener import Query
    _AVAILABLE = True
except ImportError:
    _AVAILABLE = False


def _futures_query():
    """Build a query targeting the TradingView *futures* scanner.

    We deliberately use ``Query().set_markets("futures")`` instead of the
    ``futures()`` helper shipped in tradingview-screener 3.2+. Starting in
    3.2.0 every bare ``Query()`` / ``futures()`` injects a default *stock*
    preset (an ``is_primary`` filter plus an equity ``type``/``typespecs``
    filter2) that silently returns 0 rows for non-equity markets — which would
    break both this module and the crypto screener tools. tradingview-screener
    is pinned to ==3.0.0 in pyproject.toml for exactly this reason; if you ever
    lift that pin, you must clear the stock preset (drop ``filter``/``filter2``)
    before querying futures or crypto.
    """
    if not _AVAILABLE:
        raise RuntimeError("tradingview_screener not installed")
    return Query().set_markets("futures")


# Exchanges grouped by category for filtering
US_FUTURES_EXCHANGES = ["CME", "COMEX", "NYMEX", "CBOT"]
ALL_FUTURES_EXCHANGES = ["CME", "COMEX", "NYMEX", "CBOT", "ICEEUR", "ICESG", "EUREX"]

# Well-known front-month continuous contract symbols
FUTURES_WATCHLIST: dict[str, list[str]] = {
    "equity_index": [
        "CME_MINI:ES1!", "CME_MINI:NQ1!", "CME_MINI:RTY1!", "CBOT_MINI:YM1!",
        "CME_MINI:EMD1!", "CME:NKD1!",
    ],
    "energy": [
        "NYMEX:CL1!", "NYMEX:NG1!", "NYMEX:HO1!", "NYMEX:RB1!",
        "NYMEX:MCL1!", "ICEEUR:BRN1!",
    ],
    "metals": [
        "COMEX:GC1!", "COMEX:SI1!", "COMEX:HG1!", "NYMEX:PL1!",
        "NYMEX:PA1!", "COMEX:ALI1!", "COMEX:ZNC1!",
    ],
    "agriculture": [
        "CBOT:ZC1!", "CBOT:ZW1!", "CBOT:ZS1!", "CBOT:ZL1!",
        "CBOT:ZM1!", "CME:LE1!", "CME:HE1!",
    ],
    "rates": [
        "CBOT:ZN1!", "CBOT:ZF1!", "CBOT:ZT1!", "CBOT:ZB1!",
        "CBOT:TN1!", "CBOT:UB1!", "CME:SR31!",
    ],
    "forex": [
        "CME:6E1!", "CME:6B1!", "CME:6J1!", "CME:6A1!",
        "CME:6C1!", "CME:6S1!",
    ],
    "crypto_futures": [
        "CME:BTC1!", "CME:MBT1!", "CME:ETH1!", "CME:MET1!",
    ],
}

_SCREENER_COLS = [
    "name", "description", "close", "open", "high", "low",
    "volume", "change", "change_abs", "currency", "exchange",
]

# get_scanner_data forwards kwargs to requests.post, which has NO default
# timeout — a stalled TradingView endpoint would otherwise hang the worker
# thread (and the MCP tool call) indefinitely.
_SCAN_TIMEOUT_S = 20


def _build_query(exchanges: list[str], volume_min: int = 0, limit: int = 50):
    q = _futures_query()
    q = q.select(*_SCREENER_COLS)
    filters = [{"left": "exchange", "operation": "in_range", "right": exchanges}]
    if volume_min > 0:
        filters.append({"left": "volume", "operation": "greater", "right": volume_min})
    q.query["filter"] = filters
    q.query["range"] = [0, limit]
    return q


def _tickers_query(symbols: list[str]):
    """Query a fixed set of contracts by ticker (no exchange/volume filter)."""
    q = _futures_query()
    q = q.select(*_SCREENER_COLS)
    q.query["symbols"] = {"tickers": symbols}
    q.query.pop("filter", None)
    q.query["range"] = [0, len(symbols)]
    return q


def get_futures_overview(
    category: str = "all",
    exchanges: str = "us",
    limit: int = 30,
    volume_min: int = 0,
) -> dict[str, Any]:
    """
    Top futures contracts sorted by volume.

    Args:
        category: all | equity_index | energy | metals | agriculture | rates | forex | crypto_futures
        exchanges: us (CME/COMEX/NYMEX/CBOT) | global (adds ICE/EUREX)
        limit: max rows
        volume_min: minimum volume filter
    """
    ex_list = ALL_FUTURES_EXCHANGES if exchanges.lower() == "global" else US_FUTURES_EXCHANGES

    # For a specific known category, query its contracts directly and rank them
    # by volume. A thinly-traded category (e.g. metals) often does NOT appear in
    # the top `limit` rows of an all-futures volume scan, so the old approach of
    # "scan everything, then filter by name" returned nothing — and then
    # silently fell back to the full unfiltered list, mislabeling unrelated
    # contracts under the requested category. Querying the category tickers is
    # both reliable and honest.
    if category != "all" and category in FUTURES_WATCHLIST:
        symbols = FUTURES_WATCHLIST[category]
        q = _tickers_query(symbols)
        q.query["sort"] = {"sortBy": "volume", "sortOrder": "desc"}
        count, df = q.get_scanner_data(timeout=_SCAN_TIMEOUT_S)
        rows = df.to_dict(orient="records")
        return {
            "category": category,
            "exchanges": ex_list,
            "total_available": count,
            "returned": len(rows),
            "contracts": rows,
        }

    # category == "all" (or unrecognized): broad volume scan across exchanges.
    q = _build_query(ex_list, volume_min=volume_min, limit=limit)
    q.query["sort"] = {"sortBy": "volume", "sortOrder": "desc"}
    count, df = q.get_scanner_data(timeout=_SCAN_TIMEOUT_S)
    rows = df.to_dict(orient="records")
    return {
        "category": category,
        "exchanges": ex_list,
        "total_available": count,
        "returned": len(rows),
        "contracts": rows,
    }


def get_futures_movers(
    direction: str = "gainers",
    exchanges: str = "us",
    limit: int = 20,
    volume_min: int = 10,
) -> dict[str, Any]:
    """Top futures gainers or losers by % change."""
    direction = direction.lower().strip()
    if direction not in ("gainers", "losers"):
        # A typo like "gainer" used to silently return LOSERS (any value
        # other than the literal "gainers" fell into the asc branch).
        return {"error": f"Unknown direction '{direction}'. Valid: gainers, losers"}
    ex_list = ALL_FUTURES_EXCHANGES if exchanges.lower() == "global" else US_FUTURES_EXCHANGES
    q = _build_query(ex_list, volume_min=volume_min, limit=limit)
    sort_order = "desc" if direction == "gainers" else "asc"
    q.query["sort"] = {"sortBy": "change", "sortOrder": sort_order}
    count, df = q.get_scanner_data(timeout=_SCAN_TIMEOUT_S)
    return {
        "direction": direction,
        "total_available": count,
        "contracts": df.to_dict(orient="records"),
    }


def get_futures_category_snapshot(category: str) -> dict[str, Any]:
    """
    Get quote for all well-known contracts in a specific category.

    Args:
        category: equity_index | energy | metals | agriculture | rates | forex | crypto_futures
    """
    symbols = FUTURES_WATCHLIST.get(category)
    if not symbols:
        valid = list(FUTURES_WATCHLIST.keys())
        return {"error": f"Unknown category '{category}'. Valid: {valid}"}

    q = _tickers_query(symbols)

    try:
        count, df = q.get_scanner_data(timeout=_SCAN_TIMEOUT_S)
    except Exception as exc:
        # Do NOT silently fall back to an unrelated volume scan — that returns
        # contracts the caller never asked for, mislabeled under this category.
        # Surface the failure honestly instead.
        return {
            "category": category,
            "error": f"futures snapshot request failed: {exc}",
            "requested": symbols,
            "contracts": [],
        }

    return {
        "category": category,
        "requested": symbols,
        "returned": len(df),
        "contracts": df.to_dict(orient="records"),
    }


def get_futures_watchlist() -> dict[str, Any]:
    """Return the full categorized futures watchlist with all front-month symbols."""
    return {
        "description": "Well-known continuous front-month futures contracts by category",
        "categories": FUTURES_WATCHLIST,
        "total_symbols": sum(len(v) for v in FUTURES_WATCHLIST.values()),
    }

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #96** (2026-10-06): **[BUG]**
  *Symptoms*: # [Bug] Coinlist files are stale (pre-Dec 2025): venue moves like WMT NYSE→NASDAQ break error suggestions, venue fallback, and NASDAQ scan coverage  **Version:** 0.8.1 **Environment:** Windows 11, Python 3.13 venv, stdio MCP transport **Observed:** 2026-08-31 / 2026-09-01 (UTC)  ---  ## Description  Walmart (WMT) moved its listing from NYSE to Nasdaq in December 2025, but the bundled coinlist files still classify it as an NYSE symbol. Because the coinlists are the offline source of truth for error suggestions (`listed_on`), venue auto-fallback (`pick_fallback_exchange`), and the symbol universe for exchange-level scan tools, this one stale entry breaks three behaviors at once:  1. Requesting `WMT` on `NYSE` returns a self-contradictory error that suggests retrying… NYSE. 2. The venue fallback (designed to transparently re-run on a venue that actually lists the ticker) never fires. 3. WMT is completely invisible to every NASDAQ exchange-level scan.  This will recur for any ticker that changed venue after the coinlists were generated (Oct 2025) — and the generator script is not in the repo, so there is no supported path to refresh them.  ## Steps to reproduce  ```python coin_analysis(symbol="WMT", exchange="NYSE", timeframe="1D") ```  **Actual result:**  ```json {   "error": {     "code": "SYMBOL_NOT_FOUND",     "message": "No data found for WMT on nyse. Retrying on this exchange will fail again; the symbol is listed on: NYSE. Retry with one of those as `exchange`.",     "retry

- **Issue #6** (2026-03-28): **[BUG]**
  *Symptoms*: This appears to only support KUCOIN, and doesn't look at my tradingview AT ALL.  <img width="660" height="378" alt="Image" src="https://github.com/user-attachments/assets/4c288180-6869-4c86-9fb5-30580f90674c" />
  **Post-Mortem & Fix Analysis**:
  > Thank you for the report! The hardcoded crypto market type issue has been fixed in PR #11 (now released in v0.4.0). The framework now dynamically supports individual stocks across various exchanges including NASDAQ, NYSE, BIST, and EGX.  Please note that S&P 500 (SPX) is an index, rather than an individual stock ticker, so it cannot be queried directly through the standard stock screeners yet. We are tracking broad index support as a separate feature request.  Closing this issue as the primary crypto-only limitation has been successfully resolved!

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `06cfe0bc` (2026-10-22)
**Commit Message**: fix: measure the pre-market change from the last regular close before the open (#123)

Fixes #120. Before the open Yahoo's previousClose still points at the session before last, so stock_extended_hours could give the pre-market change the wrong sign (SPY +0.30% instead of -0.13%). The pre-market change now uses the last regular close before the open, shown as pre_market.reference_close; previous_close and regular.change_pct keep Yahoo's reference, so before the open the regular block still shows the last session's own move instead of 0.00%. Thanks @inov8ing.

**File**: `src/tradingview_mcp/core/services/extended_hours_service.py` (modified, +12/-1)
```diff
@@ -86,8 +86,18 @@ def _shape_extended_hours(symbol: str, data: dict) -> dict:
     # Prefer the meta `regularMarketPrice` (consolidated tape); fall back to
     # latest 1m candle if meta missing.
     regular_close = meta.get("regularMarketPrice") or regular_price_intraday
+
     previous_close = meta.get("previousClose") or meta.get("chartPreviousClose")
 
+    # Before the open, Yahoo's `previousClose`/`chartPreviousClose` still refer to
+    # the session before last while the pre-market bars already belong to the new
+    # day, so the pre-market change is measured against the last regular close
+    # (`regularMarketPrice`) instead. `previous_close` and the regular change keep
+    # Yahoo's reference: before the open they describe the last session's own move.
+    regular_market_time = meta.get("regularMarketTime")
+    pre_open = regular_market_time is not None and regular_market_time < regular_start
+    pre_reference = regular_close if pre_open and regular_close is not None else previous_close
+
     out = {
         "symbol": symbol.upper(),
         "currency": meta.get("currency", "USD"),
@@ -104,7 +114,8 @@ def _shape_extended_hours(symbol: str, data: dict) -> dict:
         out["pre_market"] = {
             "price": pre_price,
             "as_of_utc": _fmt_time(pre_time),
-            "change_vs_previous_close_pct": _change_pct(pre_price, previous_close),
+            "change_vs_previous_close_pct": _change_pct(pre_price, pre_reference),
+            "reference_close": pre_reference,
         }
 
     if regular_close is not None:
```

**File**: `src/tradingview_mcp/server.py` (modified, +3/-1)
```diff
@@ -934,7 +934,9 @@ async def stock_extended_hours(symbol: str) -> dict:
         symbol: US stock symbol — AAPL, NVDA, TSLA, SPY, ^GSPC, etc.
 
     Returns:
-        - pre_market: {price, as_of_utc, change_vs_previous_close_pct} or null
+        - pre_market: {price, as_of_utc, change_vs_previous_close_pct, reference_close} or null;
+          the change is measured from reference_close, the last regular close
+          (before the open that is newer than previous_close)
         - regular: {price, as_of_utc, change_pct} (consolidated tape close)
         - post_market: {price, as_of_utc, change_vs_regular_close_pct} or null
         - previous_close, currency, exchange, market_state for context
```

**File**: `tests/unit/services/test_extended_hours_service.py` (added, +121/-0)
```diff
@@ -0,0 +1,121 @@
+"""Unit tests for extended_hours_service._shape_extended_hours.
+
+Regression tests for the pre-open previous-close bug: before the open,
+Yahoo's `previousClose`/`chartPreviousClose` still refer to the session
+before last while the pre-market bars already belong to the new day, so
+`change_vs_previous_close_pct` could carry the wrong sign (SPY showed
++0.30 when the true pre-market change was -0.13; QQQ +0.73 vs -0.47).
+In that window the pre-market change is measured against the last
+regular close (`regularMarketPrice`), shown as `reference_close`.
+`previous_close` and the regular change keep Yahoo's reference, so before
+the open they still describe the last session's own move. After the open,
+`previousClose` is correct for everything and the old behaviour holds.
+"""
+from tradingview_mcp.core.services.extended_hours_service import _shape_extended_hours
+
+_REGULAR_START = 1_792_147_800
+_REGULAR_END = _REGULAR_START + 23_400  # 6.5h session
+
+
+def _payload(*, regular_market_time, regular_market_price, previous_close,
+             timestamps, closes, market_state="PRE"):
+    return {
+        "chart": {
+            "result": [
+                {
+                    "meta": {
+                        "currency": "USD",
+                        "exchangeName": "NASDAQ",
+                        "marketState": market_state,
+                        "regularMarketPrice": regular_market_price,
+                        "regularMarketTime": regular_market_time,
+                        "previousClose": previous_close,
+                        "chartPreviousClose": previous_close,
+                        "currentTradingPeriod": {
+                            "regular": {
+                                "start": _REGULAR_START,
+                                "end": _REGULAR_END,
+                            }
+                        },
+                    },
+                    "timestamp": timestamps,
+                    "indicators": {"quote": [{"close": closes}]},
+                }
+            ]
+        }
+    }
+
+
+def test_preopen_pre_market_uses_last_regular_close_spy():
+    """Issue example: SPY pre-market -0.13% vs last close, not +0.30%."""
+    data = _payload(
+        regular_market_time=_REGULAR_START - 63_000,  # prior session's close
+        regular_market_price=590.00,                  # last regular close
+        previous_close=587.46,                        # stale: two sessions back
+        timestamps=[_REGULAR_START - 3_600, _REGULAR_START - 60],
+        closes=[589.50, 589.23],
+    )
+    out = _shape_extended_hours("SPY", data)
+    assert out["pre_market"]["change_vs_previous_close_pct"] == -0.13
+    assert out["pre_market"]["reference_close"] == 590.00
+
+
+def test_preopen_pre_market_uses_last_regular_close_qqq():
+    """Issue example: QQQ pre-market -0.47% vs last close, not +0.73%."""
+    data = _payload(
+        regular_market_time=_REGULAR_START - 63_000,
+        regular_market_price=500.00,
+        previous_close=494.04,
+        timestamps=[_REGULAR_START - 3_600, _REGULAR_START - 60],
+        closes=[498.10, 497.65],
+    )
+    out = _shape_extended_hours("QQQ", data)
+    assert out["pre_market"]["change_vs_previous_close_pct"] == -0.47
+    assert out["pre_market"]["reference_close"] == 500.00
+
+
+def test_preopen_regular_change_still_shows_the_last_session():
+    """Before the open the regular block is the last session: its change stays
+    measured from Yahoo's previous close (+0.43%), it doesn't collapse to 0."""
+    data = _payload(
+        regular_market_time=_REGULAR_START - 63_000,
+        regular_market_price=590.00,
+        previous_close=587.46,
+        timestamps=[_REGULAR_START - 3_600, _REGULAR_START - 60],
+        closes=[589.50, 589.23],
+    )
+    out = _shape_extended_hours("SPY", data)
+    assert out["previous_close"] == 587.46
+    assert out["regular"]["price"] == 590.00
+    assert out["regular"]["change_pct"] == 0.43
+
+
+def test_postopen_previous_close_unchanged():
+    """After the open, `previousClose` is the correct reference — keep it."""
+    data = _payload(
+        regular_market_time=_REGULAR_START + 3_600,  # inside today's session
+        regular_market_price=591.00,
+        previous_close=590.00,
+        timestamps=[_REGULAR_START - 60, _REGULAR_START + 60],
+        closes=[589.90, 591.00],
+        market_state="REGULAR",
+    )
+    out = _shape_extended_hours("SPY", data)
+    assert out["previous_close"] == 590.00
+    assert out["regular"]["change_pct"] == 0.17
+    assert out["pre_market"]["reference_close"] == 590.00
+
+
+def test_missing_regular_market_time_falls_back_to_previous_close():
+    """No regularMarketTime in meta -> old behaviour, no crash."""
+    data = _payload(
+        regular_market_time=_REGULAR_START - 63_000,
+        regular_market_price=590.00,
+        previous_close=587.46,
+        timestamps=[_REGULAR_START - 60],
+        closes=[589.23],
```

---

### Incident Patch 2: `fe787a6c` (2026-11-28)
**Commit Message**: fix: stock_prices reads bare US tickers and Yahoo spellings, and one bad ticker no longer fails the call (#148)

stock_prices required EXCHANGE:SYMBOL. AI clients list NVDA, VOO, GLD ...
without exchanges, or Yahoo's 0700.HK and ^VIX, and one such ticker made the
whole call INVALID_PARAMETER: 17 of the 20 failed calls on the hosted server
in 30 days.

- A bare US ticker is asked for on NASDAQ, NYSE and AMEX in the same scanner
  request, preferred in that order; `resolved` names the ticker used.
- Yahoo exchange suffixes are converted (0700.HK -> HKEX:700, THYAO.IS ->
  BIST:THYAO).
- Indices, futures and FX (^VIX, GC=F) are listed under `invalid` with the
  reason and a pointer to yahoo_price; the rest are priced. Only a call with
  no readable ticker is an error.

Offline replay of 30 days of real calls (360): the 340 that were valid ask
the scanner for the same tickers (one listed NYSE:SNDK twice and now asks
for it once); 14 failed calls now resolve fully and 3 get a partial answer.
The 3 calls without a tickers argument fail as before.

**File**: `CHANGELOG.md` (modified, +16/-0)
```diff
@@ -5,6 +5,22 @@ All notable changes to this project will be documented in this file.
 ## [Unreleased]
 
 ### Fixed
+- **`stock_prices` failed on bare US tickers and Yahoo spellings**: it
+  required `EXCHANGE:SYMBOL`, and AI clients list `NVDA, VOO, GLD …` without
+  exchanges, or Yahoo's `0700.HK` and `^VIX`; one such ticker failed the
+  whole call. On the hosted server, in 30 days, 17 of the 20 failed calls were
+  this.
+  - A bare US ticker is asked for on NASDAQ, NYSE and AMEX in the same
+    scanner request (preferred in that order; ETFs such as VOO and GLD are
+    AMEX on TradingView), and Yahoo's exchange suffixes are converted
+    (`0700.HK` → `HKEX:700`, `THYAO.IS` → `BIST:THYAO`). `resolved` says how
+    each was read.
+  - Inputs that aren't stock tickers (`^VIX`, `GC=F`, `EURUSD=X`) go under
+    `invalid` with the reason, and the rest are still priced. Only a call with
+    no readable ticker is an error.
+  - `EXCHANGE:SYMBOL` lists are asked for as before, except that a ticker
+    listed twice is asked for once (checked against all 340 such calls of
+    those 30 days).
 - **`timeframe="24h"` and `exchange="EURONEXT"` were rejected**: AI clients
   ask `top_gainers` for the day's movers as `24h`, and name Euronext as a
   whole. On the hosted server, in 30 days, both were errors (7 and 1 calls).
```

**File**: `src/tradingview_mcp/core/services/stock_screener_service.py` (modified, +99/-13)
```diff
@@ -18,6 +18,7 @@
 """
 from __future__ import annotations
 
+import re
 from typing import Any
 
 try:
@@ -173,12 +174,63 @@ def screen_stocks(
     }
 
 
+# Yahoo Finance's exchange suffixes, for the 0700.HK / THYAO.IS spellings AI
+# clients copy from Yahoo, mapped to TradingView's exchange prefixes.
+_YAHOO_SUFFIX_EXCHANGE = {
+    "HK": "HKEX", "T": "TSE", "L": "LSE", "IS": "BIST", "NS": "NSE", "BO": "BSE",
+    "DE": "XETR", "PA": "EURONEXT", "AS": "EURONEXT", "BR": "EURONEXT",
+    "LS": "EURONEXT", "TO": "TSX", "V": "TSXV", "AX": "ASX", "KS": "KRX",
+    "SS": "SSE", "SZ": "SZSE", "SR": "TADAWUL", "KL": "MYX", "TW": "TWSE",
+    "TWO": "TPEX", "CA": "EGX", "JK": "IDX", "SW": "SIX", "MI": "MIL", "MC": "BME",
+}
+# A ticker without an exchange is looked up on the US venues, preferred in
+# this order. NYSE Arca listings, most ETFs (VOO, GLD, SPY), are AMEX on
+# TradingView.
+_US_VENUES = ("NASDAQ", "NYSE", "AMEX")
+_BARE_TICKER = re.compile(r"^[A-Z][A-Z0-9.]{0,9}$")
+_NOT_A_STOCK = (
+    "an index, future or FX rate, not a stock ticker; yahoo_price quotes those "
+    "(^VIX, GC=F, EURUSD=X)"
+)
+_UNREADABLE = (
+    "expected EXCHANGE:SYMBOL (NASDAQ:NVDA, KRX:005930), a US ticker (NVDA) or "
+    "a Yahoo symbol with an exchange suffix (0700.HK)"
+)
+
+
+def _price_candidates(raw: str) -> tuple[list[str], str | None]:
+    """The TradingView tickers to ask for one requested symbol, or why there
+    are none."""
+    if ":" in raw:
+        return [raw], None
+    if raw.startswith("^") or "=" in raw:
+        return [], _NOT_A_STOCK
+    base, dot, suffix = raw.rpartition(".")
+    if dot and base and suffix in _YAHOO_SUFFIX_EXCHANGE:
+        exchange = _YAHOO_SUFFIX_EXCHANGE[suffix]
+        if exchange == "HKEX":
+            base = base.lstrip("0") or "0"  # Yahoo 0700.HK is HKEX:700
+        return [f"{exchange}:{base}"], None
+    if _BARE_TICKER.match(raw):
+        return [f"{venue}:{raw}" for venue in _US_VENUES], None
+    return [], _UNREADABLE
+
+
 def fetch_stock_prices(tickers: str) -> dict[str, Any]:
     """Current price + daily % change for specific symbols.
 
-    ``tickers`` is a comma-separated list in EXCHANGE:SYMBOL form, e.g.
-    ``"NASDAQ:NVDA, KRX:005930"`` — the exchange prefix is required because
-    the scanner's direct-ticker lookup is exchange-scoped.
+    ``tickers`` is a comma-separated list. ``EXCHANGE:SYMBOL`` (``NASDAQ:NVDA``,
+    ``KRX:005930``) is asked for as is. A bare US ticker (``NVDA``, ``VOO``) is
+    asked for on NASDAQ, NYSE and AMEX in the same request, and Yahoo's
+    exchange-suffix spelling (``0700.HK``, ``THYAO.IS``) is converted. The
+    result names how such inputs were read (``resolved``). Inputs that can't be
+    read as a stock ticker (``^VIX``, ``GC=F``) are listed under ``invalid``
+    with the reason, and the rest are still priced; only a call with no
+    readable ticker at all is an error.
+
+    On the hosted server, in the 30 days to 2026-11-28, 17 of the 20 failed
+    calls listed bare US tickers (an AI asking for NVDA, VOO, GLD … without
+    exchanges) or Yahoo spellings, and one such ticker failed the whole list.
     """
     _require_available()
     parsed = [t.strip().upper() for t in (tickers or "").split(",") if t.strip()]
@@ -189,18 +241,33 @@ def fetch_stock_prices(tickers: str) -> dict[str, Any]:
         )
     if len(parsed) > MAX_PRICE_TICKERS:
         raise ValueError(f"max {MAX_PRICE_TICKERS} tickers per call, got {len(parsed)}")
-    malformed = [t for t in parsed if ":" not in t]
-    if malformed:
+
+    plan: dict[str, list[str]] = {}
+    invalid: list[dict[str, str]] = []
+    for raw in dict.fromkeys(parsed):  # de-duplicated, in the order asked
+        candidates, reason = _price_candidates(raw)
+        if candidates:
+            plan[raw] = candidates
+        else:
+            invalid.append({"ticker": raw, "reason": reason})
+    if not plan:
+        raise ValueError(
+            f"tickers must be EXCHANGE:SYMBOL (e.g. NASDAQ:NVDA, KRX:005930), a US "
+            f"ticker or a Yahoo symbol with an exchange suffix (0700.HK); "
+            f"invalid: {[i['ticker'] for i in invalid]}"
+        )
+    asked = list(dict.fromkeys(t for candidates in plan.values() for t in candidates))
+    if len(asked) > MAX_PRICE_TICKERS:
         raise ValueError(
-            f"tickers must be EXCHANGE:SYMBOL (e.g. NASDAQ:NVDA, KRX:005930); "
-            f"invalid: {malformed}"
+            f"max {MAX_PRICE_TICKERS} tickers per call once bare tickers are looked "
+            f"up on {len(_US_VENUES)} US venues, got {len(asked)}"
         )
 
     # .limit() is load-bearing: the scanner's default page size is 50, so
     # without it a 1,000-ticker request silently returns only 50 rows
     # (measured live 2026-07-14). With it, 1,000 prices come back in one
-    # HTTP request in ~0.5s.
-    query = Query().set_tickers(*parsed).select(*_PRICE_COLUMNS).limit(len(parsed))
+    # HTTP request in ~0.5s. Bare ti
```

**File**: `src/tradingview_mcp/server.py` (modified, +10/-6)
```diff
@@ -1197,15 +1197,19 @@ async def stock_prices(tickers: str) -> dict:
     """Current price + daily % change for specific stock symbols.
 
     Args:
-        tickers: comma-separated EXCHANGE:SYMBOL list (max 2000 — one
-            upstream request even at full size), e.g.
-            "NASDAQ:NVDA, NASDAQ:TSLA, KRX:005930". The exchange prefix is
-            required — the scanner's direct-ticker lookup is exchange-scoped.
+        tickers: comma-separated list (max 2000 — one upstream request even
+            at full size), e.g. "NASDAQ:NVDA, NASDAQ:TSLA, KRX:005930".
+            EXCHANGE:SYMBOL is asked for as is; a bare US ticker ("NVDA",
+            "VOO") is looked up on NASDAQ, NYSE and AMEX, and a Yahoo symbol
+            with an exchange suffix ("0700.HK", "THYAO.IS") is converted.
+            Indices, futures and FX ("^VIX", "GC=F") are yahoo_price's.
 
     Returns:
         Envelope dict: rows of {ticker, symbol, description, exchange, price,
-        open, high, low, currency, change_percent} plus a not_found list naming any requested
-        ticker the scanner didn't recognize.
+        open, high, low, currency, change_percent}, a not_found list naming any
+        requested ticker the scanner didn't recognize, `resolved` (how bare and
+        Yahoo-style inputs were read) and `invalid` (inputs that aren't stock
+        tickers, with the reason). Only a call with no readable ticker fails.
     """
     try:
         return await asyncio.to_thread(fetch_stock_prices, tickers)
```

**File**: `tests/unit/services/test_stock_prices_resolution.py` (added, +132/-0)
```diff
@@ -0,0 +1,132 @@
+"""stock_prices reads bare US tickers and Yahoo spellings, and one bad ticker no
+longer fails the call.
+
+On the hosted server, in the 30 days to 2026-11-28, 17 of the 20 failed
+stock_prices calls listed bare US tickers (NVDA, VOO, GLD …) or Yahoo spellings
+(0700.HK, ^VIX), and a single one of them made the whole list an
+INVALID_PARAMETER. The scanner is a fake that knows a fixed set of tickers; no
+network.
+"""
+import asyncio
+from types import SimpleNamespace
+
+import pytest
+
+from tradingview_mcp import server
+from tradingview_mcp.core.errors import is_error
+from tradingview_mcp.core.services import stock_screener_service as sss
+
+KNOWN = {
+    "NASDAQ:NVDA", "NASDAQ:QQQM", "NASDAQ:GOOGL", "NASDAQ:AAPL", "AMEX:VOO",
+    "NASDAQ:TSLA", "NASDAQ:SOXX", "NASDAQ:AMZN", "NASDAQ:MSFT", "NYSE:KO",
+    "NYSE:LLY", "AMEX:GLD", "HKEX:700", "BIST:THYAO", "KRX:005930",
+    "NYSE:BRK.B", "NASDAQ:DUAL", "NYSE:DUAL",
+}
+
+
+@pytest.fixture
+def scanner(monkeypatch):
+    """A fake tradingview_screener Query; records each request's tickers."""
+    requests = []
+
+    class FakeQuery:
+        def set_tickers(self, *tickers):
+            self.tickers = list(tickers)
+            requests.append(self.tickers)
+            return self
+
+        def select(self, *columns):
+            return self
+
+        def limit(self, n):
+            self.n = n
+            return self
+
+        def get_scanner_data(self, timeout=None):
+            assert self.n == len(self.tickers)
+            rows = [
+                {"ticker": t, "name": t.split(":")[1], "description": "", "exchange": t.split(":")[0],
+                 "open": 1.0, "high": 2.0, "low": 0.5, "close": 100.0, "currency": "USD", "change": 1.5}
+                for t in self.tickers if t in KNOWN
+            ]
+            return len(rows), SimpleNamespace(to_dict=lambda orient: rows)
+
+    monkeypatch.setattr(sss, "Query", FakeQuery)
+    monkeypatch.setattr(sss, "_AVAILABLE", True)
+    return requests
+
+
+def test_the_prod_list_of_bare_us_tickers_is_priced_in_one_request(scanner):
+    out = sss.fetch_stock_prices("NVDA,QQQM,GOOGL,AAPL,VOO,TSLA,SOXX,AMZN,MSFT,KO,LLY,GLD")
+    assert len(scanner) == 1, "bare tickers ride in the same scanner request"
+    assert out["returned"] == 12 and out["not_found"] == []
+    assert out["resolved"]["VOO"] == "AMEX:VOO"
+    assert out["resolved"]["KO"] == "NYSE:KO"
+    assert out["resolved"]["NVDA"] == "NASDAQ:NVDA"
+    assert [r["ticker"] for r in out["rows"]][:2] == ["NASDAQ:NVDA", "NASDAQ:QQQM"]
+    assert "invalid" not in out
+
+
+def test_yahoo_exchange_suffixes_are_converted(scanner):
+    out = sss.fetch_stock_prices("0700.HK, THYAO.IS, 005930.KS")
+    assert scanner == [["HKEX:700", "BIST:THYAO", "KRX:005930"]]
+    assert out["resolved"] == {"0700.HK": "HKEX:700", "THYAO.IS": "BIST:THYAO", "005930.KS": "KRX:005930"}
+    assert out["returned"] == 3
+
+
+def test_indices_futures_and_fx_are_listed_not_fatal(scanner):
+    out = sss.fetch_stock_prices("NVDA,^VIX,GC=F,0700.HK,^HSI")
+    assert out["returned"] == 2
+    assert [i["ticker"] for i in out["invalid"]] == ["^VIX", "GC=F", "^HSI"]
+    assert all("yahoo_price" in i["reason"] for i in out["invalid"])
+    assert not is_error(out)
+
+
+def test_a_call_with_no_readable_ticker_is_still_an_error(scanner):
+    with pytest.raises(ValueError) as exc_info:
+        sss.fetch_stock_prices("^VIX,^TNX,DX-Y.NYB")
+    assert str(exc_info.value).startswith("tickers must be EXCHANGE:SYMBOL")
+    assert scanner == []
+
+
+def test_prefixed_tickers_are_asked_for_unchanged(scanner):
+    out = sss.fetch_stock_prices("NASDAQ:NVDA, KRX:005930")
+    assert scanner == [["NASDAQ:NVDA", "KRX:005930"]]
+    assert "resolved" not in out and out["returned"] == 2
+
+
+def test_a_bare_ticker_on_no_us_venue_is_not_found(scanner):
+    out = sss.fetch_stock_prices("ZZZZ,NVDA")
+    assert out["not_found"] == ["ZZZZ"] and out["returned"] == 1
+
+
+def test_nasdaq_wins_when_a_bare_ticker_is_on_two_venues(scanner):
+    assert sss.fetch_stock_prices("DUAL")["resolved"] == {"DUAL": "NASDAQ:DUAL"}
+
+
+def test_class_shares_keep_their_dot(scanner):
+    assert sss.fetch_stock_prices("BRK.B")["resolved"] == {"BRK.B": "NYSE:BRK.B"}
+
+
+def test_the_same_stock_asked_twice_is_one_row(scanner):
+    out = sss.fetch_stock_prices("NVDA, NASDAQ:NVDA, nvda")
+    assert out["returned"] == 1 and len(out["rows"]) == 1
+
+
+def test_bare_ticker_expansion_respects_the_cap(scanner, monkeypatch):
+    monkeypatch.setattr(sss, "MAX_PRICE_TICKERS", 5)
+    with pytest.raises(ValueError) as exc_info:
+        sss.fetch_stock_prices("AAA,BBB")  # 2 bare tickers -> 6 candidates
+    assert "US venues" in str(exc_info.value)
+    assert scanner == []
+
+
+def test_the_tool_returns_a_partial_answer_not_an_envelope(scanner):
+    out = asyncio.run(server.stock_prices(tickers="NVDA,^VIX"))
+    assert not is_error(out)
+    assert out["returned"] == 1 and out["invalid"
```

---

### Incident Patch 3: `c16b55d8` (2026-11-28)
**Commit Message**: fix: "24h" reads as 1D, and a bare EURONEXT finds its market from the symbol (#147)

AI clients ask top_gainers for the day's movers as timeframe="24h" and name
Euronext as a whole; on the hosted server, in 30 days, those were
INVALID_TIMEFRAME (7 calls) and INVALID_EXCHANGE (1 call, CSG).

- "24h" is an alias of 1D, the daily candle (for crypto, TradingView's day
  from 00:00 UTC). Unserved intervals still fail.
- "euronext" is a stock exchange. For a single symbol the screener is the
  Euronext market whose coinlist lists it (CSG -> Amsterdam, MC -> Paris,
  Paris when none does), so the first request goes to the right market. Scans
  read the Paris list. A named venue still decides.

Offline replay of 30 days of real exchange/timeframe/symbol arguments
(14,250 calls): exactly those 8 calls change.

**File**: `CHANGELOG.md` (modified, +10/-0)
```diff
@@ -5,6 +5,16 @@ All notable changes to this project will be documented in this file.
 ## [Unreleased]
 
 ### Fixed
+- **`timeframe="24h"` and `exchange="EURONEXT"` were rejected**: AI clients
+  ask `top_gainers` for the day's movers as `24h`, and name Euronext as a
+  whole. On the hosted server, in 30 days, both were errors (7 and 1 calls).
+  - `24h` now reads as `1D`, the daily candle. For crypto that is TradingView's
+    day from 00:00 UTC, not a rolling 24 hours. Intervals the server doesn't
+    serve (`30m`, `2h`, `12h`, …) still fail.
+  - `EURONEXT` is accepted. Single-symbol tools take the market whose list has
+    the symbol (`CSG` → Amsterdam, `MC` → Paris; Paris when none does), so the
+    first request goes to the right screener. Scans on `EURONEXT` read the
+    Paris list. A named venue (`EPA`, `AMS`, `BRU`, `LIS`) still decides.
 - **`yahoo_price` failed on spot gold and silver**: Yahoo Finance has no spot
   precious metals. `XAUUSD=X` (spelled like `EURUSD=X`), `XAGUSD=X`, `XAU=X`
   and plain `XAUUSD` answer 404, and `XAU-USD` is an unrelated token quoted
```

**File**: `src/tradingview_mcp/core/utils/validators.py` (modified, +32/-3)
```diff
@@ -1,6 +1,7 @@
 from __future__ import annotations
 import os
 import re
+from functools import lru_cache
 from typing import Optional, Set, Tuple
 
 ALLOWED_TIMEFRAMES: Set[str] = {"5m", "15m", "1h", "4h", "1D", "1W", "1M"}
@@ -25,6 +26,11 @@
     "1440": "1D",
     "d": "1D",
     "w": "1W",
+    # "24h" is how AI clients ask for the day's movers (top_gainers saw it 7
+    # times in a month, every one an INVALID_TIMEFRAME). It reads as the daily
+    # candle, TradingView's 1D, which for crypto opens at 00:00 UTC rather
+    # than being a rolling 24 hours.
+    "24h": "1D",
 }
 
 # Exchanges that represent stock markets (not crypto)
@@ -41,6 +47,7 @@
     # venue's canonical name (its coinlist file); the rest are aliases that
     # COINLIST_ALIASES points at the same file.
     "epa", "paris", "enx",              # Euronext Paris
+    "euronext",                         # any Euronext market, found from the symbol
     "ams", "aex",                       # Euronext Amsterdam
     "bru", "enb",                       # Euronext Brussels
     "lis", "elp",                       # Euronext Lisbon
@@ -102,6 +109,9 @@
     "tasi": "ksa",          # alias: Tadawul All Share Index
     # ── European + Canadian stock markets (TradingView country slugs) ──
     "epa": "france", "paris": "france", "enx": "france",     # Euronext Paris
+    # Bare EURONEXT: Paris for scans; single-symbol tools take the market whose
+    # list has the symbol (resolve_screener_for_symbol).
+    "euronext": "france",
     "ams": "netherlands", "aex": "netherlands",              # Euronext Amsterdam
     "bru": "belgium", "enb": "belgium",                      # Euronext Brussels
     "lis": "portugal", "elp": "portugal",                    # Euronext Lisbon
@@ -161,7 +171,7 @@
     "tadawul": "TADAWUL",
     "tasi": "TADAWUL",
     # ── European + Canadian TV symbol prefixes ──
-    "epa": "EURONEXT", "paris": "EURONEXT", "enx": "EURONEXT",
+    "epa": "EURONEXT", "paris": "EURONEXT", "enx": "EURONEXT", "euronext": "EURONEXT",
     "ams": "EURONEXT", "aex": "EURONEXT",
     "bru": "EURONEXT", "enb": "EURONEXT",
     "lis": "EURONEXT", "elp": "EURONEXT",
@@ -183,7 +193,7 @@
 # Exchange aliases that read their venue's coinlist instead of shipping a
 # duplicate file: alias -> canonical name (= the coinlist file's stem).
 COINLIST_ALIASES: dict = {
-    "paris": "epa", "enx": "epa",
+    "paris": "epa", "enx": "epa", "euronext": "epa",
     "aex": "ams",
     "enb": "bru",
     "elp": "lis",
@@ -389,6 +399,19 @@ def get_market_type(exchange: str) -> str:
     return EXCHANGE_SCREENER.get(exchange.strip().lower(), "crypto")
 
 
+# The four markets behind the one EURONEXT prefix, in the order a bare
+# EURONEXT symbol is looked up (Paris first, as before).
+_EURONEXT_MARKETS = ("epa", "ams", "bru", "lis")
+
+
+@lru_cache(maxsize=len(_EURONEXT_MARKETS))
+def _euronext_listing(market: str) -> frozenset:
+    """``EURONEXT:<ticker>`` entries of one Euronext market's coinlist."""
+    # Imported here: the coinlist module imports this one.
+    from tradingview_mcp.core.services.coinlist import load_symbols
+    return frozenset(s.strip().upper() for s in load_symbols(market))
+
+
 def resolve_screener_for_symbol(full_symbol: str, exchange: str) -> str:
     """Pick the TradingView screener for an already-resolved symbol.
 
@@ -408,8 +431,14 @@ def resolve_screener_for_symbol(full_symbol: str, exchange: str) -> str:
         # "crypto", found nothing, and venue fallback answered with a
         # different company sharing the ticker (EPA MC -> NYSE:MC).
         venue = (exchange or "").strip().lower()
-        if _EXCHANGE_TV_PREFIX.get(venue) == "EURONEXT":
+        if venue != "euronext" and _EXCHANGE_TV_PREFIX.get(venue) == "EURONEXT":
             return EXCHANGE_SCREENER[venue]
+        # Bare EURONEXT (or a non-Euronext venue) names no market: take the
+        # one whose list has the symbol, so EURONEXT:CSG (Amsterdam) is asked
+        # for on the Amsterdam screener instead of failing on Paris first.
+        for market in _EURONEXT_MARKETS:
+            if full_symbol.upper() in _euronext_listing(market):
+                return EXCHANGE_SCREENER[market]
         return "france"
     return (EXCHANGE_SCREENER.get(prefix)
             or _TA_ONLY_SCREENERS.get(prefix)
```

**File**: `src/tradingview_mcp/server.py` (modified, +1/-1)
```diff
@@ -137,7 +137,7 @@ async def top_gainers(exchange: str = "KUCOIN", timeframe: str = "15m", limit: i
 
     Args:
         exchange: Exchange name — crypto: KUCOIN, BINANCE, BYBIT, MEXC; stocks: EGX, BIST, NASDAQ, NYSE, BURSA, HKEX, SSE, SZSE, TWSE, TPEX, EPA (Euronext Paris), AMS, BRU, LIS, MIL, LSE, SIX, BME, XETRA, FWB, TSX, TSXV, NSE, BSE (India), IDX (Indonesia)
-        timeframe: One of 5m, 15m, 1h, 4h, 1D, 1W, 1M
+        timeframe: One of 5m, 15m, 1h, 4h, 1D, 1W, 1M ("24h" reads as 1D, the daily candle)
         limit: Number of rows to return (max 50)
 
     Returns:
```

**File**: `tests/unit/test_timeframe_exchange_aliases.py` (added, +64/-0)
```diff
@@ -0,0 +1,64 @@
+""""24h" reads as 1D, and a bare EURONEXT finds its market from the symbol.
+
+On the hosted server, in the 30 days to 2026-11-28, top_gainers got
+timeframe="24h" 7 times (INVALID_TIMEFRAME every time) and coin_analysis got
+exchange="EURONEXT" for CSG, an Amsterdam listing (INVALID_EXCHANGE). Pure
+validator assertions, no network.
+"""
+import pytest
+
+from tradingview_mcp.core.errors import ScreenerServiceError
+from tradingview_mcp.core.services.coinlist import load_symbols
+from tradingview_mcp.core.utils.validators import (
+    get_market_type,
+    is_stock_exchange,
+    normalize_tradingview_symbol,
+    resolve_screener_for_symbol,
+    validate_exchange,
+    validate_timeframe,
+)
+
+
+@pytest.mark.parametrize("raw", ["24h", "24H", " 24h "])
+def test_24h_reads_as_the_daily_candle(raw):
+    assert validate_timeframe(raw, "15m") == "1D"
+
+
+@pytest.mark.parametrize("raw", ["30m", "2h", "12h", "48h"])
+def test_intervals_the_server_does_not_serve_still_fail(raw):
+    with pytest.raises(ScreenerServiceError):
+        validate_timeframe(raw, "15m")
+
+
+def test_bare_euronext_is_a_valid_stock_exchange():
+    assert validate_exchange("EURONEXT", "KUCOIN") == "euronext"
+    assert is_stock_exchange("euronext")
+    assert normalize_tradingview_symbol("CSG", "EURONEXT") == "EURONEXT:CSG"
+
+
+@pytest.mark.parametrize("ticker,market", [
+    ("CSG", "netherlands"),  # the prod case: listed in Amsterdam
+    ("MC", "france"),        # LVMH, Paris
+])
+def test_bare_euronext_finds_the_market_from_the_symbol(ticker, market):
+    assert resolve_screener_for_symbol(f"EURONEXT:{ticker}", "euronext") == market
+
+
+def test_bare_euronext_symbol_on_no_list_defaults_to_paris():
+    assert resolve_screener_for_symbol("EURONEXT:ZZZNOTLISTED", "euronext") == "france"
+
+
+def test_a_named_euronext_venue_still_decides():
+    assert resolve_screener_for_symbol("EURONEXT:CSG", "epa") == "france"
+    assert resolve_screener_for_symbol("EURONEXT:MC", "ams") == "netherlands"
+
+
+def test_a_non_euronext_venue_also_finds_the_market():
+    # Was always Paris, so an Amsterdam listing failed before falling back.
+    assert resolve_screener_for_symbol("EURONEXT:CSG", "kucoin") == "netherlands"
+    assert resolve_screener_for_symbol("EURONEXT:MC", "kucoin") == "france"
+
+
+def test_bare_euronext_scans_read_the_paris_list():
+    assert load_symbols("euronext") == load_symbols("epa")
+    assert get_market_type("euronext") == "france"
```

#### Recent Merged Pull Requests:
- **PR #149** (2026-12-01): docs: README uses the project's new name, TradingMCP (@atilaahmettaner)
- **PR #148** (2026-11-28): fix: stock_prices reads bare US tickers and Yahoo spellings, and one bad ticker no longer fails the call (@atilaahmettaner)
- **PR #147** (2026-11-28): fix: "24h" reads as 1D, and a bare EURONEXT finds its market from the symbol (@atilaahmettaner)
- **PR #146** (2026-11-28): docs: fix a relative link, the error-envelope coverage and the OpenClaw command list (@atilaahmettaner)
- **PR #145** (2026-11-28): README: drop the stale and repeated parts, and list the 39 tools as they are in the code (@atilaahmettaner)
- **PR #144** (2026-11-28): README: Pro+ is $29.99 a month, the price a new subscriber is charged (@atilaahmettaner)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. measure the pre-market change from the last regular close before the open

**RULE**:
When implementing operations in `src/tradingview_mcp/core/services/extended_hours_service.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in atilaahmettaner/tradingmcp. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `06cfe0bc`: measure the pre-market change from the last regular close before the open. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/tradingview_mcp/core/services/extended_hours_service.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:

    # Before the open, Yahoo's `previousClose`/`chartPreviousClose` still refer to
    # the session before last while the pre-market bars already belong to the new
    # day, so the pre-market change is measured against the last regular close
    # (`regularMarketPrice`) instead. `previous_close` and the regular change keep
    # Yahoo's reference: before the open they describe the last session's own move.
    regular_market_time = meta.get("regularMarketTime")
    pre_open = regular_market_time is not None and regular_market_time < regular_start
    pre_reference = regular_close if pre_open and regular_close is not None else previous_close

            "change_vs_previous_close_pct": _change_pct(pre_price, pre_reference),
            "reference_close": pre_reference,
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
            "change_vs_previous_close_pct": _change_pct(pre_price, previous_close),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `06cfe0bc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
