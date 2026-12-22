# Unwrap the Evidence THM — Digital Forensics

## Overview
In this exercise, I investigated a corrupted image file to identify and repair its file signature, examine its metadata, and discover whether it contained any hidden files.

## Tools Used

| Tool | Purpose |
|---|---|
| `file` | Identified the file type before and after repair. |
| `xxd` | Inspected the file's hexadecimal bytes. |
| `hexedit` | Repaired the damaged file signature. |
| `exiftool` | Extracted image metadata, including timestamp and GPS information. |
| `strings` | Searched for readable text inside the file. |
| `binwalk` | Checked for embedded files and archives. |
| `unzip` | Extracted the embedded archive for further examination. |

## Investigation Process

1. **File Identification:** Used `file` to check the original file type and identify the problem.
2. **Header Inspection:** Used `xxd` to examine the file's header and identify the incorrect signature.
3. **Signature Repair:** Used `hexedit` to correct the damaged bytes and restore the file signature.
4. **Verification:** Ran `file` again to confirm that the image was recognised correctly.
5. **Metadata Extraction:** Used `exiftool` to examine the photo's EXIF metadata and identify when it was taken and where it was captured. I also examined the GPS coordinates as part of the location evidence.
6. **String Analysis:** Used `strings` to search for readable text that could provide additional clues.
7. **Embedded File Detection:** Used `binwalk` to identify an archive embedded inside the image.
8. **Archive Extraction:** Used `unzip` to extract the archive for further examination.

## Evidence

### 1. File Identification Before and After Repair
<img width="242" height="114" alt="image" src="https://github.com/user-attachments/assets/3f00d318-a137-4167-866a-72fb7c176ad7" />
<img width="315" height="98" alt="image" src="https://github.com/user-attachments/assets/fa16e307-3a4a-48ec-9c57-f3148d165e80" />

### 2. Hexadecimal Header Inspection
<img width="1638" height="168" alt="image" src="https://github.com/user-attachments/assets/278c8dda-7438-4b95-8619-e4143f919b62" />

### 3. Image Metadata
<img width="916" height="73" alt="image" src="https://github.com/user-attachments/assets/0ade4840-96f7-4bcd-b7fb-50e34d9f99cd" />

### 4. Readable Text Discovery
<img width="370" height="45" alt="image" src="https://github.com/user-attachments/assets/77b9c12c-aa0c-4449-afc3-b95c4e81d220" />

### 5. Embedded Archive Detection
<img width="1620" height="458" alt="image" src="https://github.com/user-attachments/assets/9210ca10-2f8c-4e29-a19a-14b240e08878" />

## Key Takeaways

- File extensions can be misleading. File signatures help identify the actual file type.
- Hexadecimal tools can be used to inspect and repair damaged file headers.
- Image metadata can provide useful information about a file's origin.
- Files can contain hidden content that is not visible when opening them normally.
- Combining multiple forensic tools helps build a better understanding of the evidence.

## Skills Practised
Digital Forensics | File Signature Analysis | Hexadecimal Analysis | Metadata Extraction | File Carving | Linux Command Line
