
# CTF Walkthrough – Box Office

**Category:** Steganography / File Analysis  
**Operating System:** Kali Linux  
**Challenge File:** `challenge-1794812965658.mp4`

## 1. Challenge Description

The challenge provides an MP4 video file along with the following mysterious message:

> A video I leave for the fools who ascend,  
> but films become fangs when the first bytes you bend.  
> Strike the head from the reel, sixty-four runes overwrite,  
> and the elf beneath wakes to greet you tonight.

The message contains several clues:

- **Video:** The challenge file is an MP4.
- **First bytes:** The beginning of the file may have been modified.
- **Sixty-four runes:** This refers to 64 bytes.
- **ELF:** A Linux executable file format.

The objective is to investigate the MP4 file and reconstruct the hidden ELF executable.

## 2. Set Up the Working Directory

First, open Kali Linux and navigate to the directory containing the challenge file.

```bash
cd ~/Downloads/box-office
```

List the files:

```bash
ls
```

The challenge file should be visible:

```text
challenge-1794812965658.mp4
```

**Screenshot 1 – Challenge file in the working directory**

![Screenshot 1](Screenshots/box-office1.png)

## 3. Examine the MP4 Metadata

Use ExifTool to inspect the metadata of the video.

```bash
exiftool challenge-1794812965658.mp4
```

The output identifies the file as an MP4 video.

Important information includes:

- File Type: MP4
- Video Resolution: 1920 × 1080
- Duration: 46 seconds
- Video Codec: AVC

This confirms that the provided file is a video.

**Screenshot 2 – ExifTool metadata**

![Screenshot 2](Screenshots/box-office2.png)

## 4. Inspect the File Contents

Next, inspect the beginning and end of the file using a hexadecimal viewer.

```bash
xxd challenge-1794812965658.mp4 | head
```

```bash
xxd challenge-1794812965658.mp4 | tail
```

Search for readable strings:

```bash
strings challenge-1794812965658.mp4
```

Among the readable strings, the challenge message and the following hexadecimal sequence appear:

```text
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
```

**Screenshot 3 – Hexadecimal inspection and hidden message**

![Screenshot 3](Screenshots/box-office3.png)

## 5. Identify the ELF Header

The hexadecimal sequence starts with:

```text
7f 45 4c 46
```

These are the ELF magic bytes.

They identify the data as an ELF (Executable and Linkable Format) file.

The hexadecimal sequence is 64 bytes long, matching the clue in the poem.

This suggests that the ELF header needs to be reconstructed separately from the extracted data.

## 6. Create a Backup of the Original Video

Before modifying or extracting anything, create a backup of the original video.

```bash
cp challenge-1794812965658.mp4 original.mp4
```

Verify the files:

```bash
ls -lh
```

You should now have:

```text
challenge-1794812965658.mp4
original.mp4
```

**Screenshot 4 – Original video and backup**

![Screenshot 4](Screenshots/box-office4.png)

## 7. Extract the Data After the First 64 Bytes

The poem suggests removing the first 64 bytes.

Run:

```bash
dd if=original.mp4 of=hidden.elf bs=1 skip=64 status=progress
```

Explanation:

- `if=original.mp4` – Input file.
- `of=hidden.elf` – Output file.
- `bs=1` – Read one byte at a time.
- `skip=64` – Skip the first 64 bytes.
- `status=progress` – Display extraction progress.

Check the extracted file:

```bash
file hidden.elf
```

In this investigation, the extracted data was not immediately recognized as an ELF executable.

This indicates that the ELF header must be reconstructed separately.

**Screenshot 5 – Extracting the data**

![Screenshot 5](Screenshots/box-office5.png)

## 8. Reconstruct the 64-Byte ELF Header

Convert the supplied hexadecimal sequence into binary data.

Run:

```bash
echo "7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000" | xxd -r -p > header.bin
```

This creates a binary file named `header.bin`.

Verify its size:

```bash
wc -c header.bin
```

Expected output:

```text
64 header.bin
```

This confirms that the reconstructed header is exactly 64 bytes.

**Screenshot 6 – Reconstructed ELF header**

![Screenshot 6](Screenshots/box-office6.png)

## 9. Combine the ELF Header and Extracted Data

Now combine the reconstructed header with the extracted data.

Run:

```bash
cat header.bin hidden.elf > recovered.elf
```

This creates a new file called `recovered.elf`.

Check the resulting file:

```bash
ls -lh recovered.elf
```

**Screenshot 7 – Combining the header and extracted data**

![Screenshot 7](Screenshots/box-office7.png)

## 10. Verify the Recovered ELF File

Use the `file` command:

```bash
file recovered.elf
```

The observed output was:

```text
ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, no section header
```

This confirms that the file is recognized as an ELF64 executable.

Now inspect its ELF header:

```bash
readelf -h recovered.elf
```

The output reports:

| Property | Value |
|---|---|
| Class | ELF64 |
| Data | Little endian |
| Type | EXEC |
| Machine | x86-64 |
| Entry Point | 0xd63e16 |
| Program Headers | 1 |
| Section Headers | 0 |

The executable has no section header table. This is unusual but does not automatically mean the file is invalid.

**Screenshot 8 – Recovered ELF verification**

![Screenshot 8](Screenshots/box-office8.png)

## 11. Further Analysis

Before running the recovered executable, inspect it safely.

Search for interesting strings:

```bash
strings -a recovered.elf | grep -iE 'flag|password|key|secret|congrat|http'
```

Inspect the first 128 bytes:

```bash
xxd -l 128 recovered.elf
```

Inspect the program headers:

```bash
readelf -l recovered.elf
```

**Important:** Do not execute an untrusted challenge binary directly on your main Kali system. Perform static analysis first and use an isolated environment if execution becomes necessary.

## 12. Current Challenge Progress

| Task | Status |
|---|---|
| MP4 metadata inspection | Completed |
| Hexadecimal inspection | Completed |
| ELF magic identification | Completed |
| 64-byte header reconstruction | Completed |
| Data extraction | Completed |
| ELF reconstruction | Completed |
| Basic ELF verification | Completed |
| Program-header validation | Pending |
| Static analysis | Pending |
| Flag discovery | Pending |

## 13. Conclusion

The challenge uses an MP4 video file to conceal data associated with a Linux ELF executable.

By examining the video metadata, inspecting its hexadecimal contents, identifying the ELF magic bytes, reconstructing the 64-byte ELF header, and combining it with the extracted data, a file recognized as a 64-bit Linux ELF executable was recovered.

Further validation and static analysis are required to confirm that the executable is complete and to discover the final CTF flag.
