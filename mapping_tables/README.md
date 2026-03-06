# GTDB-NCBI Mapping Tables

**730,351 genomes mapped between GTDB R226 and NCBI GenBank**

These tables provide bidirectional mapping between GTDB taxonomy and NCBI metadata for 99.7% of GTDB genomes.

---

## 📊 Available Mapping Tables

### 1. **gtdb_to_ncbi_simple_map.csv** (135 MB) - **RECOMMENDED**

**Best for:** Most common use cases - looking up taxonomy or basic metadata

**Columns:**
- `accession` - Assembly accession (GCA_XXXXXX.X or GCF_XXXXXX.X)
- `match_type` - How it was matched (GCA or GCF)
- `gtdb_domain` - GTDB domain (Archaea/Bacteria)
- `ncbi_domain` - NCBI domain
- `gtdb_phylum` - GTDB phylum classification
- `gtdb_class` - GTDB class classification
- `gtdb_order` - GTDB order classification
- `gtdb_family` - GTDB family classification
- `gtdb_genus` - GTDB genus classification
- `gtdb_species` - GTDB species classification
- `ncbi_organism_name` - NCBI organism name
- `ncbi_taxid` - NCBI taxonomy ID
- `ncbi_species_taxid` - NCBI species-level taxonomy ID
- `assembly_level` - Assembly quality (Complete Genome, Chromosome, Scaffold, Contig)
- `genome_size` - Genome size in base pairs
- `gc_percent` - GC content percentage

**Example use cases:**
```python
import pandas as pd

# Load the simple map
df = pd.read_csv('gtdb_to_ncbi_simple_map.csv')

# Look up GTDB taxonomy for an NCBI accession
genome = df[df['accession'] == 'GCA_000005845.2']
print(genome[['gtdb_phylum', 'gtdb_genus', 'gtdb_species']])

# Find all genomes in a specific GTDB phylum
pseudomonadota = df[df['gtdb_phylum'] == 'Pseudomonadota']
print(f"Found {len(pseudomonadota):,} Pseudomonadota genomes")

# Get NCBI taxids for a GTDB genus
ecoli = df[df['gtdb_genus'] == 'Escherichia']
print(ecoli[['accession', 'ncbi_taxid', 'ncbi_organism_name']])
```

---

### 2. **gtdb_to_ncbi_taxonomy_map.csv** (109 MB)

**Best for:** Taxonomy comparison and nomenclature analysis

**Columns:**
- `accession` - Assembly accession
- `ncbi_organism_name` - NCBI organism name
- `ncbi_taxid` - NCBI taxonomy ID
- `match_type` - How it was matched (GCA or GCF)
- `gtdb_domain` through `gtdb_species` - Full GTDB taxonomic lineage

**Example use cases:**
```python
# Compare GTDB vs NCBI naming
df = pd.read_csv('gtdb_to_ncbi_taxonomy_map.csv')

# Find genomes where GTDB species differs from NCBI organism name
different = df[df['gtdb_species'] != df['ncbi_organism_name']]
print(f"{len(different):,} genomes have different species names")

# Analyze phylum-level diversity
phylum_counts = df['gtdb_phylum'].value_counts()
print(phylum_counts.head(10))
```

---

### 3. **gtdb_to_ncbi_full_map.csv** (483 MB)

**Best for:** Complete metadata access (assembly info, annotations, etc.)

**Columns:** All 49 columns from both GTDB and NCBI, including:
- Full GTDB taxonomy string
- NCBI assembly metadata (bioproject, biosample, WGS master, etc.)
- Assembly quality metrics (RefSeq category, assembly level, etc.)
- Genome statistics (size, GC%, replicon count, etc.)
- Annotation information (provider, date, gene counts, etc.)
- FTP paths, PubMed IDs, and more

**Example use cases:**
```python
# Get complete metadata for downstream analysis
df = pd.read_csv('gtdb_to_ncbi_full_map.csv')

# Find complete genomes only
complete = df[df['assembly_level'] == 'Complete Genome']
print(f"Found {len(complete):,} complete genomes")

# Get FTP download paths for a specific genus
salmonella = df[df['genus'] == 'Salmonella']
print(salmonella[['accession', 'ftp_path']])

# Filter by genome quality
high_quality = df[
    (df['assembly_level'].isin(['Complete Genome', 'Chromosome'])) &
    (df['genome_size'] > 1000000)
]
```

---

## 📈 Mapping Statistics

**Total mapped genomes:** 730,351 (99.7% of GTDB R226)

**By domain:**
- Archaea: 17,221 genomes
- Bacteria: 713,130 genomes

**Match type breakdown:**
- GCF (RefSeq): 376,044 (51.5%)
- GCA (GenBank): 354,307 (48.5%)

**Assembly quality:**
- Contig: 427,585 (58.5%)
- Scaffold: 247,546 (33.9%)
- Complete Genome: 48,490 (6.6%)
- Chromosome: 6,730 (0.9%)

**Top 10 phyla by genome count:**
1. Pseudomonadota: 266,237
2. Bacillota: 205,524
3. Bacteroidota: 88,978
4. Actinomycetota: 59,316
5. Campylobacterota: 12,657
6. Patescibacteriota: 10,828
7. Verrucomicrobiota: 8,309
8. Cyanobacteriota: 7,028
9. Chloroflexota: 6,844
10. Acidobacteriota: 5,430

---

## 🔍 Common Use Cases

### Use Case 1: Convert NCBI accession to GTDB taxonomy
```python
import pandas as pd
df = pd.read_csv('gtdb_to_ncbi_simple_map.csv')

accession = 'GCA_000005845.2'
result = df[df['accession'] == accession]
print(f"GTDB taxonomy: {result['gtdb_species'].values[0]}")
```

### Use Case 2: Get all genomes in a GTDB lineage
```python
# All genomes in family Enterobacteriaceae
family_genomes = df[df['gtdb_family'] == 'Enterobacteriaceae']
print(f"Found {len(family_genomes):,} genomes")
```

### Use Case 3: Map GTDB species to NCBI taxids
```python
# Get unique NCBI taxids for a GTDB species
species = df[df['gtdb_species'] == 'Escherichia coli']
unique_taxids = species['ncbi_taxid'].unique()
print(f"NCBI taxids: {unique_taxids}")
```

### Use Case 4: Find high-quality genomes for a phylum
```python
df_full = pd.read_csv('gtdb_to_ncbi_full_map.csv')

# Complete genomes in Actinomycetota
actino_complete = df_full[
    (df_full['phylum'] == 'Actinomycetota') &
    (df_full['assembly_level'] == 'Complete Genome')
]
print(f"Found {len(actino_complete):,} complete Actinomycetota genomes")
```

---

## ⚠️ Important Notes

1. **Unmapped genomes:** 2,124 GTDB genomes (0.3%) are not in these tables because they don't exist in the current NCBI GenBank assembly summary (likely suppressed or removed)

2. **Match types:**
   - `GCA`: Matched via NCBI's `assembly_accession` column (GenBank)
   - `GCF`: Matched via NCBI's `gbrs_paired_asm` column (RefSeq)

3. **GTDB taxonomy:** Uses GTDB R226 (April 2025) nomenclature, which may differ from NCBI taxonomy

4. **NCBI metadata:** From NCBI GenBank assembly summary (downloaded March 2026)

---

## 🔄 Regenerating the Maps

To regenerate these mapping tables with updated data:

```bash
cd 00_gaps_taxonomic/parse_repaa_table/database_merger/accession_only_merger
python create_gtdb_ncbi_map.py
```

This will recreate all three mapping tables in the `mapping_tables/` directory.

---

**Generated:** 2026-03-04  
**GTDB Version:** R226 (April 2025)  
**Total Genomes Mapped:** 730,351

