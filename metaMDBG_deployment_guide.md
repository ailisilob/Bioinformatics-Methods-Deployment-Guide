# Comprehensive Guide: metaMDBG Assembly on Google Colab (v1.3.1+)

This documentation covers the end-to-end workflow for assembling long-read metagenomic data using `metaMDBG` in a Google Colab environment, leveraging Google Drive for persistent storage.

---

## 1. Environment & Architecture Logic
* **Google Drive (`/content/drive/`):** Permanent storage. Stores the pre-compiled `metaMDBG` binary and final results.
* **Colab Local Disk (`/content/`):** Temporary high-speed storage. Used for downloading raw reads (`.fastq.gz`) and running the assembly. **Data here is lost when the session ends.**

---

## 2. Setup & Deployment

### 2.1 Mount Google Drive
```python
from google.colab import drive
drive.mount('/content/drive')
```

### 2.2 Install metaMDBG & Dependencies
Since Colab's environment is reset every session, run this to deploy the tools:
```bash
# 1. Copy pre-compiled binary from Drive to system path
!cp /content/drive/MyDrive/metaMDBG_complete/metaMDBG/build/bin/metaMDBG /usr/local/bin/metaMDBG
!chmod +x /usr/local/bin/metaMDBG

# 2. Install minimap2 (Required for the Polishing phase)
!curl -L [https://github.com/lh3/minimap2/releases/download/v2.28/minimap2-2.28_x64-linux.tar.bz2](https://github.com/lh3/minimap2/releases/download/v2.28/minimap2-2.28_x64-linux.tar.bz2) | tar -jxvf -
!cp ./minimap2-2.28_x64-linux/minimap2 /usr/local/bin/

# 3. Verify installation
!metaMDBG --version
!minimap2 --version
```

---

## 3. Data Acquisition
Download the raw reads to the local disk. For the Zymo Mock Community (10 species):
```bash
!mkdir -p /content/local_data
!wget -c -O /content/local_data/ERR3152364.fastq.gz ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR315/004/ERR3152364/ERR3152364.fastq.gz

# Check if file exists and size is correct (~14GB compressed)
!ls -lh /content/local_data/
```

---

## 4. Running the Assembly (Critical Syntax)
**Important:** version 1.3.1 requires the `asm` subcommand and specific flags.
```bash
# For Oxford Nanopore (ONT) reads
!metaMDBG asm \
    --out-dir /content/assembly_result_ERR3152364 \
    --in-ont /content/local_data/ERR3152364.fastq.gz \
    --threads 4
```

---

## 5. Stability & Monitoring

### 5.1 Anti-Disconnect Script
Paste this into your browser's Console (`F12` or `Ctrl+Shift+I`) to prevent the session from timing out:
```javascript
function ClickConnect(){
  console.log("Keeping session alive...");
  document.querySelector("colab-connect-button").click()
}
setInterval(ClickConnect, 60000)
```

### 5.2 Checking Progress
If the UI lags, check the raw log file:
```bash
!tail -n 50 /content/assembly_result_ERR3152364/metaMDBG.log
```

---

## 6. Post-Assembly & Backup
Immediately back up results to Drive once the task finishes.
```bash
# 1. Compress the result folder
!zip -r /content/assembly_result_ERR3152364_backup.zip /content/assembly_result_ERR3152364

# 2. Copy to Google Drive
!cp /content/assembly_result_ERR3152364_backup.zip /content/drive/MyDrive/
```

---

## 7. Data Analysis

### 7.1 Decompressing for Analysis
```bash
!unzip -q /content/drive/MyDrive/assembly_result_ERR3152364_backup.zip -d /content/
```

### 7.2 Checking Coverage Depth
Extract estimated coverage directly from the FASTA headers:
```bash
!zgrep ">" /content/assembly_result_ERR3152364/contigs.fasta.gz | awk -F'cov:' '{print $1, "Coverage:", $2}'
```

---

## 8. Troubleshooting Summary

| Symptom | Cause | Resolution |
| :--- | :--- | :--- |
| `metaMDBG: command not found` | PATH issues or not copied. | Re-run the `cp` and `chmod` commands in Section 2.2. |
| Shows "Help Menu" only | Missing `asm` or wrong flags. | Use: `metaMDBG asm --out-dir ... --in-ont ...` |
| `No such file or directory` | Session reset. | Re-create directories and re-download data (Section 3). |
| "Connecting..." (Red Circle) | High RAM or Network drop. | Wait for reconnect. Check log via `!tail` to confirm process is still running. |
| `wget` stuck at 100% | I/O Buffer sync. | Wait 2 mins. Run `!ls -lh` to verify file size. If size is correct, interrupt the cell and proceed. |