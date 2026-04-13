# metaSPAdes Deployment & Run Guide
### Reproducing Nurk et al. 2017 on Apple M1 macOS

---

## Overview

This guide documents the complete process of setting up a **fully self-contained local environment** for running metaSPAdes on macOS (Apple M1/arm64), including all known issues and fixes encountered during deployment. metaSPAdes is not a standalone repository — it is a mode (`--meta`) within the [SPAdes assembler](https://github.com/ablab/spades).

**Paper:** Nurk S, Meleshko D, Korobeynikov A, Pevzner PA. 2017. metaSPAdes: a new versatile metagenomic assembler. *Genome Research* 27(5):824–834. doi:10.1101/gr.213959.116

**Target dataset:** SYNTH (SRR606249) — 64-species synthetic mock community, 109M paired-end Illumina reads (100bp), used as the primary benchmark in the paper.

---

## System Requirements

| Component | Requirement |
|-----------|-------------|
| OS | macOS (tested on macOS 15.x, Apple M1) |
| Python | **3.8 or higher** (⚠️ SPAdes 4.x will refuse to run on 3.7) |
| RAM | ≥ 16 GB recommended; 32 GB for full datasets |
| Disk | ≥ 60 GB free (data + tmp + output) |
| CPU | 4+ cores recommended |

---

## Directory Structure

All tools, environments, data, and outputs live **inside one project folder**. Nothing is installed system-wide.

```
metaspades_repro/
├── activate_env.sh                        # Source this every session
├── env/                                   # Python 3.11 venv
├── tools/
│   ├── SPAdes-4.0.0-Darwin/               # SPAdes binary (x86, Rosetta2)
│   └── sratoolkit.3.3.0-mac-arm64/        # SRA Toolkit (native arm64)
├── data/
│   ├── full/                              # SRR606249 full dataset
│   └── ERR15289675/                       # Nanopore dataset (if applicable)
└── output/
    ├── full_run/                          # SRR606249 assembly results
    └── ERR15289675_run/                   # Nanopore assembly results
```

---

## Step 1: Create Project Folder

```bash
mkdir -p ~/metaspades_repro
cd ~/metaspades_repro
mkdir -p data/full data/ERR15289675 output tools
```

> ⚠️ **Important:** Note your actual full path. In this guide it is:
> `/Users/baoailisi/bioinfo/project/metaspades_repro`
> Replace this with your own path everywhere below.

---

## Step 2: Create Python Virtual Environment

### 2a. Check available Python versions

SPAdes 4.x requires Python **≥ 3.8**. macOS often ships with Python 3.7 which will cause this error:
```
== Error == Python version 3.7.5 is not supported! Minimal supported version is 3.8
```

Check what is available:
```bash
ls /usr/local/bin/python* 2>/dev/null
ls /opt/homebrew/bin/python* 2>/dev/null
```

Use Python 3.11 (or 3.12 if available):
```bash
which python3.11     # should return /usr/local/bin/python3.11
```

### 2b. Create the venv using Python 3.11

```bash
/usr/local/bin/python3.11 -m venv /Users/baoailisi/bioinfo/project/metaspades_repro/env
```

### 2c. Verify

```bash
source /Users/baoailisi/bioinfo/project/metaspades_repro/env/bin/activate
python --version   # Must show Python 3.11.x
```

---

## Step 3: Install SPAdes

### Download the precompiled binary

SPAdes 4.x provides precompiled binaries — **do not compile from source on M1** unless necessary.

> ⚠️ As of SPAdes 4.0.0, only the `Darwin` (x86_64) binary is available on GitHub releases. It runs via **Rosetta 2** on M1 and works correctly, just slightly slower than a native arm64 build.

```bash
cd /Users/baoailisi/bioinfo/project/metaspades_repro/tools

curl -L https://github.com/ablab/spades/releases/download/v4.0.0/SPAdes-4.0.0-Darwin.tar.gz \
  -o spades.tar.gz

tar -xzf spades.tar.gz
rm spades.tar.gz
```

Verify:
```bash
ls tools/
# Should show: SPAdes-4.0.0-Darwin/
```

---

## Step 4: Install SRA Toolkit

Use the **native arm64** build of SRA Toolkit for best performance.

```bash
cd /Users/baoailisi/bioinfo/project/metaspades_repro/tools

curl -L https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-mac-arm64.tar.gz \
  -o sratoolkit.tar.gz

tar -xzf sratoolkit.tar.gz
rm sratoolkit.tar.gz

ls
# Should show: sratoolkit.3.3.0-mac-arm64/
```

---

## Step 5: Create the Activation Script

This script sets all PATH variables. **Source it at the start of every session.**

> ⚠️ Use your **exact absolute path** — `~` expansion does not work reliably inside `export PATH` in all shells.

```bash
cat > /Users/baoailisi/bioinfo/project/metaspades_repro/activate_env.sh << 'EOF'
#!/bin/bash
PROJ="/Users/baoailisi/bioinfo/project/metaspades_repro"

# Activate Python venv
source "$PROJ/env/bin/activate"

# Add SPAdes and SRA Toolkit to PATH
export PATH="$PROJ/tools/SPAdes-4.0.0-Darwin/bin:$PATH"
export PATH="$PROJ/tools/sratoolkit.3.3.0-mac-arm64/bin:$PATH"

echo "✅ Environment activated"
echo "   Python    : $(which python)"
echo "   SPAdes    : $(which spades.py)"
echo "   fastq-dump: $(which fastq-dump)"
EOF

chmod +x /Users/baoailisi/bioinfo/project/metaspades_repro/activate_env.sh
```

Activate and verify:
```bash
source /Users/baoailisi/bioinfo/project/metaspades_repro/activate_env.sh

spades.py --version
# Should print: SPAdes v4.0.0
```

---

## Step 6: Download Data — SYNTH Dataset (SRR606249)

### About the dataset

- **Accession:** SRX200676 (experiment) / SRR606249 (run)
- **Source:** Shakya et al. 2013, *Environmental Microbiology*
- **Content:** Genomic DNA mixture of 64 bacterial and archaeal species
- **Size:** ~4.1 GB per paired-end file (~8.2 GB total compressed)
- **Reads:** 109,629,496 total (54,814,748 pairs × 2), 100 bp paired-end Illumina HiSeq

### Download using prefetch (supports resume)

```bash
cd /Users/baoailisi/bioinfo/project/metaspades_repro

prefetch SRR606249 \
  --output-directory data/full \
  --progress
```

> ✅ `prefetch` supports **resume after interruption**. If the download is cut off, simply re-run the same command and it will continue from where it stopped.
>
> ⚠️ `fastq-dump` used directly for downloading does **not** support resume. If you use it directly and the connection drops, the partial file must be deleted and the download restarted from scratch.

### Convert .sra to fastq

```bash
fastq-dump --split-files --gzip \
  data/full/SRR606249/SRR606249.sra \
  -O data/full/
```

> ⚠️ `--split-files` is required for paired-end data. Without it, both reads will be merged into a single interleaved file, which SPAdes will not handle correctly.

### Verify

```bash
ls -lh data/full/
# Expect: SRR606249_1.fastq.gz (~4.1 GB) and SRR606249_2.fastq.gz (~4.1 GB)

# Count reads (Mac uses gzcat, not zcat)
echo "R1:" && gzcat data/full/SRR606249_1.fastq.gz | wc -l | awk '{print $1/4}'
echo "R2:" && gzcat data/full/SRR606249_2.fastq.gz | wc -l | awk '{print $1/4}'
# Both should return: 54814748
```

> ⚠️ **macOS gotcha:** `zcat` on macOS does not support `.gz` files directly and will error with:
> `zcat: can't stat: file.fastq.gz (file.fastq.gz.Z): No such file or directory`
> Always use `gzcat` instead on macOS.

---

## Step 7: Run metaSPAdes — Full Dataset

### Prevent sleep (critical for long runs)

macOS will suspend processes when the lid is closed or the system sleeps. Run this first:

```bash
caffeinate -i &
# This keeps the system awake. Kill it later with: kill %1
```

### Run metaSPAdes

```bash
spades.py --meta \
  -1 data/full/SRR606249_1.fastq.gz \
  -2 data/full/SRR606249_2.fastq.gz \
  -o output/full_run \
  -t 4 \
  -m 32
```

| Parameter | Value | Notes |
|-----------|-------|-------|
| `--meta` | — | Enables metaSPAdes mode |
| `-1` / `-2` | R1 / R2 | Paired-end reads |
| `-t` | 4 | Threads (adjust to your CPU count) |
| `-m` | 32 | Memory limit in GB |
| `-o` | output/full_run | Output directory |

> ⚠️ **Expected warning (harmless):**
> `Failed to limit memory to 32 Gb, setrlimit(2) call failed, errno = 22`
> macOS does not support `setrlimit` for memory capping. This warning can be safely ignored — the assembly will proceed normally.

### Expected runtime

| Stage | Approximate Duration |
|-------|---------------------|
| Read error correction (BayesHammer) | 8–24 hours |
| Assembly K=21 | 1–2 hours |
| Assembly K=33 | 2–4 hours |
| Assembly K=55 | 4–8 hours |
| **Total** | **~2–3 days on M1 with 4 threads** |

> ⚠️ The **error correction stage** (`Filtering singleton k-mers`) is the most memory-intensive step. With 109M reads and ~895M distinct k-mers, it can appear to stall for **several hours** while processing in memory. This is normal — confirm the process is alive with:
> ```bash
> ps aux | grep spades-hammer | grep -v grep
> ```
> As long as CPU usage is >0%, it is still running.

### Monitor progress

```bash
# Watch the log in real time
tail -f output/full_run/spades.log

# Check process is alive
ps aux | grep spades | grep -v grep

# Monitor disk usage of output
du -sh output/full_run/
```

### Skip error correction (faster, optional)

If you want to skip BayesHammer for speed (acceptable for benchmarking purposes):
```bash
spades.py --meta \
  --only-assembler \
  -1 data/full/SRR606249_1.fastq.gz \
  -2 data/full/SRR606249_2.fastq.gz \
  -o output/full_run_noec \
  -t 4 \
  -m 32
```

---

## Step 8: Check Results

### Success message

The pipeline prints this when complete:
```
======= SPAdes pipeline finished WITH WARNINGS!
 * Assembled contigs are in .../contigs.fasta
 * Assembled scaffolds are in .../scaffolds.fasta
Thank you for using metaSPAdes!
```

### Output files

| File | Description |
|------|-------------|
| `scaffolds.fasta` | Final assembly (primary result) |
| `contigs.fasta` | Contigs before scaffolding |
| `assembly_graph.fastg` | Assembly graph (viewable in Bandage) |
| `assembly_graph_with_scaffolds.gfa` | GFA format graph |
| `spades.log` | Full run log |

### Quick statistics

```bash
# Count scaffolds
grep -c ">" output/full_run/scaffolds.fasta

# View longest scaffolds (format: NODE_N_length_X_cov_Y)
grep ">" output/full_run/scaffolds.fasta | head -20

# File sizes
ls -lh output/full_run/scaffolds.fasta output/full_run/contigs.fasta
```

### Expected results vs. paper (SYNTH dataset)

| Metric | Our Result | Paper (Table 1) |
|--------|-----------|-----------------|
| Total assembly size | **~197 MB** | **197 Mb** ✅ |
| Longest scaffold | ~1.6 Mb | — |
| Coverage range | 10–67× | — |

---

## Step 9: Visualize Assembly Graph (Bandage)

1. Download **Bandage** from https://rrwick.github.io/Bandage/
2. If macOS blocks the app: right-click → Open, or run:
   ```bash
   xattr -cr ~/Downloads/Bandage.app && open ~/Downloads/Bandage.app
   ```
3. In Bandage: **File → Load Graph** → select `output/full_run/assembly_graph_with_scaffolds.gfa`
4. Click **Draw Graph** in the left panel

> ⚠️ The graph will appear **blank** until you click **Draw Graph**. This is not a bug.

---

## Step 10: Running on a Nanopore Dataset (ERR15289675)

### Dataset info

| Field | Value |
|-------|-------|
| Accession | ERR15289675 |
| Read count | 6,029,090 |
| Total bases | ~50 Gb |
| Read length | ~8,300 bp average |
| Technology | Oxford Nanopore (long reads) |
| Compressed size | ~9.1 GB |

### Download

```bash
mkdir -p data/ERR15289675

prefetch ERR15289675 \
  --output-directory data/ERR15289675 \
  --progress
```

### Convert (single-end — no --split-files for Nanopore)

```bash
fastq-dump --gzip \
  data/ERR15289675/ERR15289675/ERR15289675.sra \
  -O data/ERR15289675/
```

> ⚠️ Do **not** use `--split-files` for Nanopore data. It is single-end (one read per molecule), not paired-end.

### Run metaSPAdes with Nanopore mode

```bash
spades.py --meta \
  --nanopore data/ERR15289675/ERR15289675.fastq.gz \
  -o output/ERR15289675_run \
  -t 4 \
  -m 32
```

> Use `--nanopore` instead of `-1`/`-2`. Do not mix paired-end and Nanopore flags.

---

## Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Python version 3.7.5 is not supported` | venv built with system Python 3.7 | Rebuild venv with `/usr/local/bin/python3.11 -m venv env` |
| `command not found: spades.py` | PATH not set | Run `source activate_env.sh` |
| `command not found: fastq-dump` | SRA Toolkit not in PATH | Run `source activate_env.sh`; check sratoolkit folder name matches script |
| `zcat: can't stat: file.gz.Z` | macOS `zcat` doesn't support `.gz` | Use `gzcat` instead of `zcat` on macOS |
| Memory warning about `setrlimit` | macOS doesn't support this syscall | Safe to ignore, does not affect results |
| Assembly appears stalled at `Filtering singleton k-mers` | Normal — processing ~895M k-mers in memory | Wait; confirm with `ps aux | grep spades-hammer` |
| Bandage shows blank screen | Graph not rendered yet | Click **Draw Graph** button in left panel |
| `prefetch` download interrupted | Network drop | Re-run same `prefetch` command — it resumes automatically |

---

## Reactivating the Environment (Every New Session)

```bash
source /Users/baoailisi/bioinfo/project/metaspades_repro/activate_env.sh
```

This is the **only command** needed to restore the full environment at the start of each terminal session.

---

## References

- Nurk S et al. (2017) metaSPAdes. *Genome Research* 27:824–834
- Shakya M et al. (2013) Comparative metagenomic characterization. *Environmental Microbiology* 15:1882–1899
- SPAdes GitHub: https://github.com/ablab/spades
- Bandage: https://rrwick.github.io/Bandage/
- SRA Toolkit: https://github.com/ncbi/sra-tools
