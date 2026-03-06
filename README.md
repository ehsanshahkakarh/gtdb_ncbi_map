# GTDB-NCBI Genome Mapper

**High-precision, reproducible genome-level mapping between GTDB and NCBI databases**

This pipeline validates that **99.7% of GTDB genomes exist in NCBI** by matching assembly accessions.

---

## 🎯 Purpose

Map GTDB taxonomy to NCBI metadata at the **genome level** using assembly accessions (GCA/GCF numbers), not taxonomic names.

**Key Question Answered:** "Are GTDB genomes in NCBI?"  
**Answer:** YES - 99.7% matched (730,351 / 732,475)

---

## 🚀 Quick Start

### 1. Setup Environment

```bash
# Run the setup script to create conda environments
./setup.sh

# Or manually create environments
conda env create -f environment.yml
conda env create -f ncbi_datasets_env.yml
```

### 2. Configure Input Paths

Edit `config.yaml` to point to your input files:

```yaml
input:
  gtdb:
    archaea: "../gtdb_parse/metadata/ar53_taxonomy.tsv"
    bacteria: "../gtdb_parse/metadata/bac120_taxonomy.tsv"
  ncbi:
    assembly_summary: "../old_pipeline/ncbi_parse_old/metadata/00assembly_summary_genbank.txt"
```

### 3. Run the Pipeline

```bash
# Activate environment
conda activate gtdb_ncbi_mapper

# Step 1: Run the merger
python merge_gtdb_ncbi_accessions.py

# Step 2: Generate mapping tables
python create_gtdb_ncbi_map.py

# Step 3 (Optional): Check unmapped status
python check_unmapped_status.py archaea
python check_unmapped_status.py bacteria
```

### 4. Use the Mapping Tables

```python
import pandas as pd

# Load the simple map (RECOMMENDED)
df = pd.read_csv('mapping_tables/gtdb_to_ncbi_simple_map.csv')

# Look up GTDB taxonomy for any NCBI accession
genome = df[df['accession'] == 'GCA_000005845.2']
print(genome[['gtdb_phylum', 'gtdb_genus', 'gtdb_species']])

# Find all genomes in a GTDB phylum
pseudomonadota = df[df['gtdb_phylum'] == 'Pseudomonadota']
print(f"Found {len(pseudomonadota):,} genomes")
```

---

## 📁 Directory Structure

```
gtdb_ncbi_mapper/
├── config.yaml                        # ⚙️ Configuration file (EDIT THIS)
├── config_loader.py                   # Configuration loader utility
│
├── merge_gtdb_ncbi_accessions.py      # Main merger script
├── create_gtdb_ncbi_map.py            # Mapping table generator
├── check_unmapped_status.py           # NCBI status checker
│
├── setup.sh                           # Environment setup script
├── environment.yml                    # Main conda environment
├── ncbi_datasets_env.yml              # NCBI datasets environment
├── requirements.txt                   # Python dependencies
│
├── README.md                          # This file
├── COMPARISON_ANALYSIS.md             # vs Triple Anchor comparison
│
├── mapping_tables/                    # ⭐ Clean mapping tables (USE THESE)
│   ├── README.md                      # Usage guide
│   ├── gtdb_to_ncbi_simple_map.csv    # 135 MB - RECOMMENDED
│   ├── gtdb_to_ncbi_taxonomy_map.csv  # 109 MB
│   └── gtdb_to_ncbi_full_map.csv      # 483 MB
│
├── outputs/                           # Raw merger outputs
│   ├── archaea_mapped.csv             # 17,221 genomes
│   ├── bacteria_mapped.csv            # 713,130 genomes
│   ├── archaea_unmapped.csv           # 24 genomes
│   ├── bacteria_unmapped.csv          # 2,100 genomes
│   └── ncbi_unmapped.csv              # 2.5M assemblies
│
├── logs/                              # Execution logs
└── archive/                           # Intermediate files
```

---

## ⚙️ Configuration

All paths and settings are configured in `config.yaml`:

- **Input Paths:** GTDB taxonomy files, NCBI assembly summary
- **Output Directories:** outputs/, mapping_tables/, logs/, archive/
- **Processing Options:** Prefix removal, NCBI columns, taxonomy levels
- **NCBI Datasets API:** Environment name, timeout, retries

See `config.yaml` for full details.

---

## 📊 Results Summary

### Match Rates (GTDB R226 → NCBI GenBank)

| Domain | Total GTDB | Matched | Match Rate | Unmapped |
|--------|-----------|---------|------------|----------|
| **Archaea** | 17,245 | 17,221 | **99.9%** | 24 (0.1%) |
| **Bacteria** | 715,230 | 713,130 | **99.7%** | 2,100 (0.3%) |
| **TOTAL** | 732,475 | 730,351 | **99.7%** | 2,124 (0.3%) |

### Match Type Breakdown

- **GCF matches** (RefSeq): 376,044 (51.5%)
- **GCA matches** (GenBank): 354,307 (48.5%)

---

## 🔧 Pipeline Scripts

### 1. `merge_gtdb_ncbi_accessions.py` - Main Merger

Merges GTDB taxonomy with NCBI metadata using accession matching.

**Usage:** `python merge_gtdb_ncbi_accessions.py [--config CONFIG_PATH]`

### 2. `create_gtdb_ncbi_map.py` - Mapping Table Generator

Creates clean, user-friendly mapping tables from raw outputs.

**Usage:** `python create_gtdb_ncbi_map.py [--config CONFIG_PATH]`

### 3. `check_unmapped_status.py` - Status Checker

Checks NCBI status of unmapped genomes using the `datasets` API.

**Usage:** `python check_unmapped_status.py [archaea|bacteria]`

---

## 📦 Dependencies

### Main Environment (`gtdb_ncbi_mapper`)
- Python ≥ 3.9
- pandas ≥ 2.0.0
- numpy ≥ 1.24.0
- pyyaml ≥ 6.0
- tqdm ≥ 4.65.0

### NCBI Datasets Environment (`ncbi_datasets`)
- ncbi-datasets-cli

Install with: `./setup.sh`

---

## 🔬 How It Works

### Matching Strategy

1. **Clean GTDB accessions:** Strip configured prefixes (RS_, GB_)
2. **Dual-column matching:** Check both NCBI columns (assembly_accession + gbrs_paired_asm)
3. **Merge:** Join GTDB taxonomy with NCBI metadata

### Why Dual-Column Matching?

GTDB often uses RefSeq (GCF) accessions, while NCBI GenBank summary uses GenBank (GCA) as primary. The paired column bridges this gap.

---

## 📈 Key Findings

1. **99.7% of GTDB genomes exist in NCBI** - confirms GTDB curates existing NCBI assemblies
2. **0.3% unmapped** - likely suppressed/removed from NCBI after GTDB snapshot
3. **51.5% matched via GCF** - shows importance of dual-column matching

---

## 🔄 Reproducibility

This pipeline is fully reproducible:

✅ **Configuration-driven** - All paths in `config.yaml`  
✅ **Environment files** - Exact package versions specified  
✅ **No hardcoded paths** - Works on any system  
✅ **Documented** - Clear README and inline comments  

To reproduce on a new system:
1. Clone/copy this directory
2. Edit `config.yaml` with your paths
3. Run `./setup.sh`
4. Run the pipeline scripts

---

**Created:** 2026-03-04  
**Version:** 1.0.0  
**Genomes Mapped:** 730,351 (99.7% of GTDB R226)
