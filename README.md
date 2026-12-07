# Detecting-steganography-with-tools-like-StegExpose-analyzing-file-signatures
## NAME: INDHU V
## REG NO:212225040132

## AIM:
To detect hidden data using steganography detection tools like StegExpose and analyze file signatures for authenticity and manipulation.
## Requirements:
- **Operating System:** Linux / Windows
- **Tools:**
    - StegExpose (Java-based tool)
    - Hex Editor (e.g., xxd, HxD)
    - File command (Linux) or TrID (Windows)
- **Sample files:**
    - Suspected stego files (.jpg, .png, .wav)
    - Clean reference files
## ARCHITECTURE DIAGRAM:
```mermaid
flowchart TD
    A[Input File: JPG/PNG/WAV] --> B[File Signature Analysis]
    B --> C{Signature Match?}
    C -- Yes --> D[Pass to StegExpose]
    C -- No --> E[File Tampered / Mismatch]
    D --> F[StegExpose Detection: Suspicious or Clean]
    F --> G[Report Findings]
```

## DESIGN STEPS:
### Step 1:
Install StegExpose or use the JAR version to detect steganography in image files.

### Step 2:
Run StegExpose on a directory of suspected image files using the command:

### Step 3:
Analyze file signatures using tools like file, binwalk, or xxd to check for inconsistencies or embedded content.

## PROGRAM:
**Check file type**
```bash
file suspect.jpg
```
or view magic bytes:
```
xxd suspect.jpg | head
```
**Run StegExpose**
```bash
java -jar StegExpose.jar suspect.jpg
```
## OUTPUT:
List of Images with Steganography Detection Scores and File Signature Details

<img width="920" height="261" alt="image" src="https://github.com/user-attachments/assets/dae1358b-5b31-4500-b5b4-dd7a25447db4" />


<img width="946" height="244" alt="image" src="https://github.com/user-attachments/assets/9cdfab49-5bb4-4b59-8215-a40cbbc3697e" />


<img width="1039" height="816" alt="image" src="https://github.com/user-attachments/assets/bb1fcf24-4829-41a3-b573-4de01d4c98a7" />


## RESULT:
Hidden data was successfully detected and file signatures were analyzed for irregularities.
