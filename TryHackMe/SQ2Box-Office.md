# Box Office — TryHackMe CTF Walkthrough

![Initial ExifTool Metadata Analysis](Screenshots/box-office1.png)

| Challenge Metadata | Details |
| :--- | :--- |
| **Challenge Name** | Box Office |
| **Category** | File Forensics |
| **Difficulty** | Medium |
| **Points** | 30 |
| **Flag Format** | `ABC-DEFGH` (Three letters, a hyphen, five letters — not `THM{...}`) |

---

## Challenge Overview & Story

### ❄️ Word Travels Fast
By morning, the whole diner knew. Somebody had finally beaten the game, and the name on the relay was exactly the one Sheriff Hashley had always muttered about.

Then the TV over the counter cut out mid-forecast. Static, then a grin nobody in Cypher Creek needed introducing. The Bandit Yeti, broadcasting from the top of Mt. Ransommit, had a message for the five of you:

> “One careless click, and down you all fell,  
> Now stuck on my mountain, and freezing as well.  
> The trail to the top is a gate that I guard,  
> And the key that you crave, I have hidden it hard.  
> But I'm feeling quite festive, so here is your start:  
> This humble little message is hiding a part.  
> So look deep within, it's the game that we play.  
> I'll see you up top, or not, either way.”

Hashley had already pulled a copy off the diner's feed. She slid it across the counter.

> “He's never sent one of these before. Means you got under his fur.”

Whatever he's hiding, it's in that tape. Find it, and you're another 100m up the mountain.

### 🎯 Objective & Rules of Engagement
* **Objective:**
  * The Yeti swears his message holds the key to the climb. Find it.
  * Recover his code and submit it below to earn your provision.
* **Rules of Engagement:**
  * **Scope:** The Yeti's video message (`challenge-1794812965658.mp4`). There is no target machine. Grab the video from **Download Task Files**.
  * **Flag Format:** `ABC-DEFGH` (three letters, a hyphen, five letters), not `THM{...}`.
  * **AttackBox Note:** The AttackBox works too, if you'd rather use it. Getting the video onto it is up to you.
  * **Hint:** *"Press play first. He worked hard on it."*

---

## Step-by-Step Walkthrough

### Step 1: Initial File & Metadata Inspection
After downloading the task file (`challenge-1794812965658.mp4`), inspect its directory listing and examine its metadata using `exiftool` to verify its container format, duration, and properties.

```bash
ls
exiftool challenge-1794812965658.mp4
```

**Key Findings:**
* **ExifTool Version Number:** `13.55`
* **File Name:** `challenge-1794812965658.mp4`
* **File Size:** `9.9 MB`
* **File Permissions:** `-rwxrwrw-`
* **File Type / MIME Type:** `MP4` (`video/mp4`)
* **Major Brand:** `MP4 Base Media v1 [ISO 14496-12:2003]`
* **Minor Version:** `0.2.0`
* **Compatible Brands:** `isom, iso2, avc1, mp41`
* **Duration / Track Duration:** `0:00:46`
* **Resolution:** `1920x1080` (`avc1` compressor)

![Hex Dump and Strings Inspection](Screenshots/box-office2.png)

---

### Step 2: Hex Dump & String Analysis
Next, inspect the raw hexadecimal structure at the end and beginning of the file using `xxd`, and extract readable ASCII strings with `strings` to search for hidden payloads, appended data, or clues embedded inside the MP4 atoms.

```bash
xxd challenge-1794812965658.mp4 | tail
xxd challenge-1794812965658.mp4 | head
strings challenge-1794812965658.mp4
```

**Key Findings:**
* **Header Structure (`xxd | head`):** Shows a standard 32-byte `ftypisom` box (`0000 0020 6674 7970 6973 6f6d 0000 0200`) followed by compatible brands (`isomiso2avc1mp41`) and a `moov` / `mvhd` atom starting at offset `0x20`.
* **Tail Structure (`xxd | tail`):** Ends cleanly at offset `009659c0` with high-entropy binary data.

![Hidden Poem and ELF Header Hex String](Screenshots/box-office3.png)

Scrolling through the `strings` output reveals a hidden poem and a long hexadecimal string embedded right after a `?free` atom:

```text
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d96000000000000000000400038000100000000000000
```

**Decoding the Clue:**
1. **"Strike the head from the reel, sixty-four runes overwrite"**: The first **64 bytes** (`0x40` bytes) of the MP4 file were overwritten to disguise an executable binary as a valid MP4 video.
2. **"and the elf beneath wakes to greet you tonight"**: Stripping those first 64 bytes and prepending the provided 64-byte hex string (`7f454c46...`, which starts with the magic bytes `7f 45 4c 46` or `\x7fELF`) restores a hidden 64-bit Linux **ELF executable**.

![Backup and Stripping First 64 Bytes with dd](Screenshots/box-office4.png)


---

### Step 3: Stripping the First 64 Bytes
First, create a backup copy of the original video file (`original.mp4`), then use `dd` with `bs=1 skip=64` to strip the first 64 bytes from the file and write the remaining bytes to `hidden.elf`.

```bash
cp challenge-1794812965658.mp4 original.mp4
dd if=original.mp4 of=hidden.elf bs=1 skip=64 status=progress
file hidden.elf
```

**Key Findings:**
* **Bytes Copied:** `9853318 bytes (9.9 MB, 9.4 MiB) copied`
* **Initial `file` Identification:** `hidden.elf: Adobe Photoshop Color swatch, version 0, 46123 colors; 1st HSB space (1), w 0, x 0x100, y 0, z 0; 2nd RGB space (0), w 0, x 0, y 0x1, z 0` — it is currently misidentified because it is still missing its 64-byte ELF header.

![Converting Hex String to 64-Byte Binary Header](Screenshots/box-office5.png)

---

### Step 4: Rebuilding the 64-Byte ELF Header
Convert the 128-character hexadecimal string discovered in Step 2 into raw binary bytes using `xxd -r -p` and save it as `header.bin`. Verify the byte length using `wc -c`.

```bash
echo "7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d96000000000000000000400038000100000000000000" | xxd -r -p > header.bin
wc -c header.bin
```

**Key Findings:**
* **Byte Count (`wc -c header.bin`):** `64 header.bin` (confirms the exact 64-byte header size required by the ELF64 specification).

![Verifying Reconstructed ELF Header with readelf](Screenshots/box-office6.png)

---

### Step 5: Reconstructing and Verifying the ELF Executable
Concatenate `header.bin` and `hidden.elf` into a complete binary named `recovered.elf`, then verify the file type, ELF header fields, and file size with `file`, `readelf -h`, and `ls -lh`.

```bash
cat header.bin hidden.elf > recovered.elf
file recovered.elf
readelf -h recovered.elf
ls -lh original.mp4 recovered.elf
```

**Key Findings:**
* **`file` Output:** `recovered.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, no section header`
* **Magic:** `7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00`
* **Class / Data:** `ELF64` (`2's complement, little endian`)
* **OS/ABI:** `UNIX - System V`
* **Type:** `EXEC (Executable file)`
* **Machine:** `Advanced Micro Devices X86-64`
* **Entry Point Address:** `0xd63e16`
* **Start of Program Headers:** `9846238 (bytes into file)`
* **Size of This Header:** `64 (bytes)`
* **File Size Comparison (`ls -lh`):** Both `original.mp4` and `recovered.elf` are `9.4M`.

![Granting Execute Permissions and Launching the Game](Screenshots/box-office7.png)

---

### Step 6: Granting Execute Permissions & Launching the Binary
Attempt to run `./recovered.elf`, grant execute permissions using `chmod +x`, and execute the recovered binary in the terminal.

```bash
chmod +x recovered.elf
./recovered.elf
```

**Key Findings:**
* Running `./recovered.elf` initially returns `zsh: permission denied: ./recovered.elf` until execute permissions (`+x`) are applied.
* Once executed, the binary clears the terminal and launches an interactive ASCII puzzle game titled **RANSOMMIT**.

![Ransommit Terminal Puzzle Interface](Screenshots/box-office8.png)

---

### Step 7: Solving the Ransommit Terminal Puzzle & Retrieving the Flag
Inside the **RANSOMMIT** terminal game, follow the on-screen mechanics to reveal the hidden code:

```text
To get the flag, push crates [A] [B] [C] [D] onto letter tiles.
Their final positions must ascend from left to right.
For example, the flag could read: [A] C [B]   F [C] H [D] J

↑↓←→/wasd move | u/z undo | r reset | q quit

See you in the next challenge. Or not...
```

**Key Findings:**
* **Controls:** Use the **Arrow keys** or **`W A S D`** to move the `@` player icon and push the crates (`A`, `B`, `C`, `D`) onto the letter tiles (`u`/`z` to undo a move, `r` to reset the board, `q` to quit).
* **Winning Condition:** Arrange the four crates onto the letter tiles so that their positions ascend alphabetically from left to right, revealing the 8-character flag in the `ABC-DEFGH` format to submit on TryHackMe.

