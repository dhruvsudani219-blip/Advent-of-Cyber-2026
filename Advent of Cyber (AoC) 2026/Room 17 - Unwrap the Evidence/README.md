# Advent of Cyber 2026 – Day 17: Unwrap the Evidence

**Platform:** TryHackMe  
**Room Creator:** Haxxy  
**Category:** Digital Forensics / File Analysis / Steganography  
**Difficulty:** Intermediate

---

## 1. Room Overview

In this room, I explored the fundamentals of digital forensics by investigating a damaged evidence file named `grid_dump`.

The scenario involved recovering useful evidence that could help investigate the blackout in Wareville.

The investigation focused on identifying the actual file format, repairing its damaged file signature, examining image metadata, and extracting a hidden file embedded inside the image.

This room demonstrated how digital evidence can contain useful information beyond what is immediately visible.

## 2. Learning Objectives

- Understand the fundamentals of digital forensics.
- Identify file formats using file signatures and magic bytes.
- Inspect and repair damaged file headers.
- Examine image metadata using ExifTool.
- Extract hidden files from images.
- Use forensic tools to investigate suspicious files.
- Understand the importance of preserving and verifying digital evidence.

## 3. Key Concepts Learned

### 3.1 Digital Forensics

Digital forensics is the process of collecting, examining, and analyzing digital data to discover evidence related to an incident.

Investigators may examine:

- Files and their contents.
- File metadata.
- Hidden information.
- File structures and signatures.
- Timestamps and location information.

The main objective is to recover and analyze evidence while maintaining its integrity.

### 3.2 File Signatures and Magic Bytes

A file extension does not always represent the actual format of a file.

For example, changing a file's extension from `.txt` to `.jpg` does not convert it into an image.

File formats often contain specific byte patterns at the beginning of a file. These patterns are called **magic bytes** or file signatures.

Example:

| File Format | Magic Bytes |
|---|---|
| JPEG | `FF D8 FF` |

If these bytes are damaged, the operating system or software may fail to recognize the file correctly.

### 3.3 Hexadecimal Analysis

Hexadecimal analysis involves examining the raw bytes of a file.

Two useful commands are:

```bash
file grid_dump
```

Identifies the file type based on its contents.

```bash
xxd grid_dump
```

Displays the hexadecimal representation of the file along with readable text where possible.

The `hexedit` utility can be used to modify specific bytes in a file.

### 3.4 EXIF Metadata

EXIF (Exchangeable Image File Format) metadata stores information associated with digital images.

It may contain:

- Original capture date and time.
- Camera information.
- GPS coordinates.
- Image dimensions.
- Other technical details.

Investigators can use this information to establish possible timeline and location clues.

**Important:** Metadata should be treated as evidence that requires verification. It can be modified or manipulated, so it should not automatically be considered trustworthy.

### 3.5 Hidden Data and File Extraction

Files can contain more than their visible content.

An image may contain additional data, readable text, or even another complete file embedded within it.

Several tools help investigate such files:

- **strings:** Extracts readable text from binary files.
- **binwalk:** Identifies embedded file signatures and data within files.
- **unzip:** Extracts files from ZIP archives.
- **cat:** Displays the contents of text files.

This process helps investigators discover information that may not be visible when opening the original file normally.

## 4. Practical Investigation

The investigation involved examining the evidence file `grid_dump`, available on the Desktop of the room's lab machine.

### Step 1: Identify the File Type

Use the `file` command to determine the file's recognized format.

```bash
file grid_dump
```

### Step 2: Inspect the File's Hexadecimal Data

Use `xxd` to examine the file's raw bytes.

```bash
xxd grid_dump
```

Look for readable clues and recognizable file signatures near the beginning of the file.

### Step 3: Repair the Damaged File Signature

Use `hexedit` to inspect and modify the leading bytes when the file signature is damaged.

```bash
hexedit grid_dump
```

After making the required correction, save the changes and verify the file type again:

```bash
file grid_dump
```

**Investigation note:** Always understand the expected file signature before modifying bytes. Preserve the original evidence when performing forensic work.

### Step 4: Examine Image Metadata

Use ExifTool to inspect the image's metadata.

```bash
exiftool grid_dump
```

To examine specific date and GPS fields:

```bash
exiftool -DateTimeOriginal -GPSLatitude -GPSLongitude grid_dump
```

GPS coordinates may need to be converted into decimal format for mapping.

Remember:
- Western longitudes are negative.
- Southern latitudes are negative.

### Step 5: Search for Readable Clues

Use `strings` to extract readable text from the evidence file.

```bash
strings grid_dump
```

Look for:
- Embedded filenames.
- Password hints.
- Readable messages.
- Other useful investigation clues.

### Step 6: Identify Embedded Files

Use Binwalk to search for additional file signatures and embedded data.

```bash
binwalk grid_dump
```

This helps identify whether another file or archive is present inside the image.

### Step 7: Extract the Hidden Archive

If an embedded ZIP archive is identified, use the appropriate extraction process.

For an encrypted ZIP archive, the `-P` option can supply the password:

```bash
unzip -P 'PASSWORD' archive.zip
```

The password should come from the evidence discovered during the investigation.

A warning about extra bytes during extraction may occur when an archive is embedded after the original image data. Investigate the output and verify the extracted files rather than assuming extraction failed.

### Step 8: Read the Recovered Evidence

After extracting the hidden note, use:

```bash
cat recovered_note.txt
```

The recovered content can provide additional information for the investigation.

## 5. Tools and Commands Reference

| Tool / Command | Purpose |
|---|---|
| `file` | Identifies a file's format |
| `xxd` | Displays hexadecimal file contents |
| `hexedit` | Examines and edits raw file bytes |
| `exiftool` | Extracts file and image metadata |
| `strings` | Finds readable text inside binary files |
| `binwalk` | Identifies embedded files and signatures |
| `unzip` | Extracts ZIP archives |
| `cat` | Displays text file contents |

## 6. Key Takeaways

- File extensions do not guarantee the actual file format.
- Magic bytes help identify the real structure of a file.
- Hexadecimal analysis is useful when investigating damaged files.
- EXIF metadata can provide timeline and geographical clues.
- Metadata must be corroborated because it can be manipulated.
- `strings` and `binwalk` help identify information hidden inside files.
- Embedded archives can be recovered and examined using extraction tools.
- Preserving original evidence and verifying every finding are important forensic practices.

## 7. Conclusion

In this room, I learned how to investigate a damaged image file using fundamental digital forensics techniques.

I practised identifying file signatures, examining hexadecimal data, repairing a damaged file header, extracting EXIF metadata, and searching for hidden files embedded within an image.

This exercise improved my understanding of file analysis, metadata investigation, and evidence recovery.

---

**Author:** Dhruv Sudani  
**Learning Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Day 17 – Unwrap the Evidence