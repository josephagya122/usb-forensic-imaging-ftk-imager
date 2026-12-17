# USB Forensic Image Acquisition & Verification (`usb_image.001`)

**Examiner:** Joseph Agyapong  
**Date:** December 17, 2026  
**Host Environment:** Windows Endpoint (Administrator PowerShell, File Explorer, Exterro FTK Imager)  
**Primary Tool:** Exterro FTK Imager v8.3.1.6  

---

## 1. Objective & Scope

This repository documents a practical digital forensics lab involving bit-for-bit acquisition of a physical USB storage device into a raw (`dd`) forensic image (`usb_image.001`), integrity and hash verification, and read-only evidence inspection to confirm the presence and contents of a source verification artifact (`Joseph_Agyapong.txt`).

---

## 2. Target Media & Lab Environment

* **Host Platform:** Windows endpoint (used with Administrator PowerShell and File Explorer)
* **Forensic Tooling:** Exterro FTK Imager v8.3.1.6
* **Target Device:** `Verbatim STORE N GO` (Disk `1`, device path `\\.\PHYSICALDRIVE1`)
* **Capacity & Partition Scheme:** `3,880,845,312` bytes (~3.88 GB decimal / ~3.61 GiB), `MBR` partition style, `7,579,776` total sectors, `FAT32` file system
* **Source Artifact:** `Joseph_Agyapong.txt` (`202` bytes; Created: `12/17/2026 9:50:12 AM`, Modified: `12/17/2026 9:47:48 AM`)
* **Output Image:** `usb_image.001` (Raw `dd` format, unfragmented: `0 MB` fragment size, `0` compression), saved at `C:\Users\JOE\Desktop\usb_image.001` alongside companion log/report file `usb_image.001.txt` (`3 KB`)

---

## 3. Methodology & Execution Workflow

### Step 1: Source Preparation
* Placed `Joseph_Agyapong.txt` on the target USB drive (`Verbatim STORE N GO`) to serve as a known verification file inside the acquired image.

### Step 2: Disk Identification
* Enumerated disks in Administrator PowerShell to verify device number, friendly name, byte capacity, and partition style:
  ```powershell
  Get-Disk | Format-Table -AutoSize Number,FriendlyName,Size,PartitionStyle
