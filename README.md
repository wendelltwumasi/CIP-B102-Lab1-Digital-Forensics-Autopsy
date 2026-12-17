# CIP-B102 Practical Lab 01 — Digital Forensics Examination (`Ch01InChap01.dd`)

**Case Name:** `CIP-B102-Lab1-Wendell-Twumasi`  
**Case Number:** `CIP-B102-Lab1-001`  
**Examiner:** Wendell Twumasi (Trainee Digital Forensic Examiner — Student ID: `C11/26/ACIS/17355`)  
**Examination Date:** December 14, 2026  
**Primary Evidence:** `Ch01InChap01.dd` (Authorized Training Disk Image, `1,474,560` bytes)  
**Primary Forensic Tool:** Autopsy `4.23.1` (Single-User Case Configuration)  
**Module:** ICDFA Digital Forensics Practical Assessment — `CIP-B102`

---

## 1. Executive Summary

This lab covers a structured digital forensics examination of the authorized training disk image `Ch01InChap01.dd` (`1.44 MB` floppy-style image) in **Autopsy 4.23.1**. Prior to ingest, baseline cryptographic hashes (`SHA-256` and `MD5`) were calculated for the source disk image and Windows read-only protection (`IsReadOnly = True`) was enforced to preserve evidentiary integrity.

File-system enumeration and automated ingest modules identified five Microsoft Office artifacts under **File Views > File Types > Documents > Office**, including two unallocated/deleted Word documents (`Billing Letter.doc` and `Regrets.doc`). Both files were tagged under the custom category **`Recovered Office Documents`** with examiner notes, extracted to an isolated `outputs` directory, and hashed with `SHA-256`. A case-wide keyword search for **`Randall`** returned five hits across unallocated space, a PhotoRec-carved document, an unallocated Word document, a Microsoft Access database (`Client Info.mdb`), and an Excel spreadsheet (`Income.xls`). An Autopsy HTML case report was also generated upon completion.

---

## 2. Evidence Integrity & Hashes

All workspace artifacts, case files, extracted items, and reports were maintained separately from the source image (`C:\Users\JUMBO\Forensics\CIP-B102-Lab1\evidence\Ch01InChap01.dd`), with read-only protection applied before analysis.

| Artifact | File Path | Algorithm | Verified Hash | Status / Protection |
| :--- | :--- | :--- | :--- | :--- |
| Source Image | `C:\Users\JUMBO\Forensics\CIP-B102-Lab1\evidence\Ch01InChap01.dd` | SHA-256 | `3CE8053E4F3D9C8AB98B3AADB2480685EFB8E4980D34297883BD5A09B1A7B122` | `IsReadOnly = True` |
| Source Image | `C:\Users\JUMBO\Forensics\CIP-B102-Lab1\evidence\Ch01InChap01.dd` | MD5 | `A117773BCF1FC88EC0AB8E0A349FBBCB` | `IsReadOnly = True` |
| Exported File 1 | `C:\Users\JUMBO\Forensics\CIP-B102-Lab1\outputs\Billing Letter.doc` | SHA-256 | `7EEFEB4187BB551F366DA33BCAB5B7224F905BB98F37797C28F183F72AEC2E99` | Extracted & Hashed |
| Exported File 2 | `C:\Users\JUMBO\Forensics\CIP-B102-Lab1\outputs\Regrets.doc` | SHA-256 | `109048540A0A1A452F9346522A325219B471EAE41B85A6298890E94AE750B965` | Extracted & Hashed |

---

## 3. Chain-of-Custody Log

| Date / Time Window | Action / Event | Handler & Tool | Verification & Notes |
| :--- | :--- | :--- | :--- |
| Dec 14, 2026 (Initial) | Workspace initialization & Chain-of-Custody setup | Wendell Twumasi (Windows PowerShell) | Created isolated `evidence`, `outputs`, `reports`, and `screenshots` folders under `CIP-B102-Lab1`. |
| Dec 14, 2026 (Pre-Ingest) | Baseline hashing & read-only lock | Wendell Twumasi (`Get-FileHash` / `Set-ItemProperty`) | Recorded `SHA-256` and `MD5` hashes for `Ch01InChap01.dd`; set `IsReadOnly = True`. |
| Dec 14, 2026 (`14:33`) | Autopsy case creation & evidence ingest | Wendell Twumasi (Autopsy `4.23.1`) | Initialized Single-User case `CIP-B102-Lab1-Wendell-Twumasi` and ingested `Ch01InChap01.dd` (`16` ingest messages). |
| Dec 14, 2026 (`14:49`–`15:06`) | Metadata inspection, tagging, & file export | Wendell Twumasi (Autopsy `4.23.1`) | Reviewed Office artifacts; tagged and exported `Regrets.doc` and `Billing Letter.doc` to `outputs`. |
| Dec 14, 2026 (`15:19`) | Exported artifact SHA-256 hashing | Wendell Twumasi (Windows PowerShell) | Generated `SHA-256` hashes for both exported files and saved output to `reports\exported_files_sha256.txt`. |
| Dec 14, 2026 (Post-Hash) | Keyword search & HTML report generation | Wendell Twumasi (Autopsy `4.23.1`) | Executed keyword search for `'Randall'` (`5` hits) and generated final HTML case report. |

---

## 4. Methodology & Ingest Observations

- **Workspace & Case Setup:** Configured Single-User case `CIP-B102-Lab1-Wendell-Twumasi` (`C:\Users\JUMBO\Forensics\AutopsyCases\CIP-B102-Lab1-Wendell-Twumasi`) with `Ch01InChap01.dd` loaded as a Disk Image using auto-detected sector geometry and `GMT` time zone alignment.
- **Ingest Execution (`16` Messages, Zero Fatal Errors):**
  - *Data Source Integrity & Recent Activity:* Computed internal image hashes for `Ch01InChap01.dd` and completed Recent Activity without errors.
  - *Content & Carving Modules:* File Type Identification, Keyword Search, Extension Mismatch Detector, and PhotoRec Carver ran successfully and populated results.
  - *Hash Lookup & Mobile Parsers:* No external known/notable hash set was configured; Android Analyzer (`aLeapp`) and iOS Analyzer (`iLeapp`) were skipped automatically as expected for a non-mobile disk image; GPX Parser found `0` files.

---

## 5. Key Forensic Findings

### 5.1 Office Documents & File Metadata (`5` Artifacts)

| File Name | Internal Path / Source | Allocation / Type | Size | Modified Timestamp (GMT) |
| :--- | :--- | :--- | :--- | :--- |
| `Billing Letter.doc` | `/img_Ch01InChap01.dd/Billing Letter.doc` | Unallocated (Deleted Word Doc) | `~24 KB` | `2005-12-09 06:50:28 GMT` |
| `Regrets.doc` | `/img_Ch01InChap01.dd/Regrets.doc` | Unallocated (`application/msword`) | `23,552 B` | `2005-12-09 06:50:52 GMT` |
| `f0000000_13_October_2003.doc` | `/img_Ch01InChap01.dd/$CarvedFiles/1/...` | PhotoRec Carved Word Doc | Carved | `0000-00-00 00:00:00` |
| `f0000049_02_November_2003.doc` | `/img_Ch01InChap01.dd/$CarvedFiles/1/...` | PhotoRec Carved Word Doc | Carved | `0000-00-00 00:00:00` |
| `Income.xls` | `/img_Ch01InChap01.dd/Income.xls` | Allocated Excel Spreadsheet | Active | `2005-12-09 06:52:18 GMT` |

### 5.2 Tagging, Extraction & Content Preview
- Both `Billing Letter.doc` and `Regrets.doc` were tagged under **`Recovered Office Documents`** with examiner notes recording internal paths, byte sizes, unallocated status, and `2005-12-09` GMT modification timestamps.
- Extracted copies in `outputs\` were inspected in preview, confirming correspondence dated **`02 November 2005`** addressed to **`Randall Watson`**.

### 5.3 Keyword Search Results (`Randall` — `5` Hits)

| Matched Artifact | Location in Image | Contextual Hit Preview |
| :--- | :--- | :--- |
| `Unalloc_4_121344_1474560` | `/img_Ch01InChap01.dd/$Unalloc/Unalloc_4_121344_1...` | `...02 November 2005 Randall> Watson89 Darnell St...` |
| `Client Info.mdb` | `/img_Ch01InChap01.dd/Client Info.mdb` | `Address City State Zip 1 <<Randall>>>` |
| `f0000049_02_November_2003.doc` | `/img_Ch01InChap01.dd/$CarvedFiles/1/f0000049_02_...` | `...02 November 2005 Randall>> Watson89 Darnell Str...` |
| `Income.xls` | `/img_Ch01InChap01.dd/Income.xls` | `150.00 $720.00 Randall>>> Watson $ 575...` |
| `Regrets.doc` | `/img_Ch01InChap01.dd/Regrets.doc` | `...02 November 2005 Randall> Watson89 Darnell Str...` |

---

## 6. Limitations & Forensic Considerations

- **No External Reference Hash Sets:** NSRL/notable hash sets were not attached during ingest, so known-file filtering was not applied; the compact `1.44 MB` image size allowed complete manual inspection across categories.
- **Carved vs. Unallocated Overlap:** Signature-carved items under `$CarvedFiles` (such as `f0000049_02_November_2003.doc`) originate from unallocated clusters and overlap with the unallocated entry `Regrets.doc`; both were cross-checked rather than treated as separate user creations.
- **Non-Mobile Scope:** Mobile parsers (`aLeapp`, `iLeapp`) did not apply to this floppy-style disk image.

---

## 7. Deliverables Checklist

- [x] Forensic workspace & Chain-of-Custody log (`C:\Users\JUMBO\Forensics\CIP-B102-Lab1\`)
- [x] Source image `SHA-256` & `MD5` hashes + `IsReadOnly = True` protection
- [x] Autopsy single-user case ingest (`CIP-B102-Lab1-Wendell-Twumasi`)
- [x] Tagged & extracted Office files (`outputs\Billing Letter.doc`, `outputs\Regrets.doc`)
- [x] Exported files `SHA-256` record (`reports\exported_files_sha256.txt`)
- [x] `'Randall'` keyword search (`5` hits) & Autopsy HTML case report generated
