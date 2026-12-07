# Evidence Search Using File Metadata (DFI102 Lab 02)

A hands-on digital forensics lab that uses the Linux `find` command to locate files on a USB disk image by **name, permissions, size and timestamps**, then examines how file timestamps behave and why they should never be trusted on their own.

**Course:** DFI102, Introduction to Computer and Digital Forensics (ICDFA)
**Author:** Thobile Ngcobo ([@ThobileSudo](https://github.com/ThobileSudo))
**Platform:** Kali Linux on WSL (bash, GNU `find`, coreutils)

---

## What this lab covers

| Task | Goal | Key commands |
|------|------|--------------|
| 1 | Obtain the image, verify it, attach it read-only and view its structure | `wget`, `md5sum`, `sha256sum`, `file`, `losetup`, `mount`, `find` |
| 2 | Search by name | `find -iname`, `find -type f -name`, wildcards |
| 3 | Search by metadata and verify with `stat` | `-perm`, `-size`, `-mmin`, `-mtime`, `stat` |
| 4 | Observe how `atime`, `mtime`, `ctime` and Birth change | `echo`, `chmod`, `cat`, `stat` |
| 5 | Explain why timestamp results need corroboration | shell history, `/var/log/auth.log`, `ctime` |

## Forensic approach

- The image was **checksummed** (MD5 matched the instructor's value, SHA-256 also recorded).
- It was attached with `losetup --read-only` and mounted with `-o ro`, confirmed with `findmnt`.
- Every search records the command, what it looks for, the result, and its limits.
- Empty results are kept and explained rather than discarded.
- Timestamp experiments ran on a separate, disposable file, never on the evidence image.

## Setup and commands

```bash
# 1. Obtain and verify the image (the image itself is NOT stored in this repo)
mkdir -p ~/DFI102-Lab02_Thobile_Ngcobo/searchLab && cd ~/DFI102-Lab02_Thobile_Ngcobo/searchLab
wget -q "https://www.dropbox.com/s/a0lhsmzeh68wk1i/NTFS.001"
md5sum NTFS.001          # expected: fa7eecd50a691ab3245653ae91b762b2
sha256sum NTFS.001
file NTFS.001            # MBR, partition 1, start sector 128, 509952 sectors

# 2. Attach read-only and mount the NTFS partition read-only
sudo apt install -y ntfs-3g
sudo losetup --partscan --find --show --read-only NTFS.001     # e.g. /dev/loop0
sudo mkdir -p /mnt/usb_image
sudo mount -t ntfs-3g -o ro /dev/loop0p1 /mnt/usb_image
findmnt /mnt/usb_image                                          # OPTIONS must include ro

# 3. Search (run from the mount point)
cd /mnt/usb_image
find . -print
find . -iname "hash.TXT" -print
find . -type f -name "*.txt" -print
find . -type f -name "*123*" -print
find ./forTeaching -type f -perm 777 -print
find ./forTeaching -type f ! -perm 777 -print
find . -type f -size +1M -print
find . -type f -size +20c -size -200c -print
find . -type f -mmin -60 -print
find . -type f -mtime +365 -print
stat forTeaching/hash.txt

# 4. Clean up
cd ~ && sudo umount /mnt/usb_image && sudo losetup -d /dev/loop0
```

Adjust the loop device name (`/dev/loop0`) to whatever `losetup` prints on your machine.

## Key findings

- **Name search:** `-iname` finds `hash.txt` regardless of case. `-name "*.txt"` is case-sensitive and does not return `crack_word_lab.TXT`.
- **Permissions:** all 11 regular files in `forTeaching` are mode `0777`; searching for files that are *not* 777 returns nothing.
- **Size:** two files exceed 1 MiB (`nps-2008-jean_outlook.pst`, `how_to_crack_pwd_123.pdf`); nothing exceeds 10 MiB.
- **Timestamps:** no file was modified in the last hour, and all 14 files are older than a year. `stat` confirms each match.
- **Timestamp behaviour (ext4, `relatime`):**

  | Action | atime | mtime | ctime | Birth |
  |--------|:-----:|:-----:|:-----:|:-----:|
  | Create | set | set | set | set |
  | Append content | same | **changes** | **changes** | same |
  | `chmod 664` | same | same | **changes** | same |
  | Read (`cat`) | **changes** | same | same | same |

- **Lesson:** `ctime` is the time of the last metadata change, not creation. Timestamps can be forged (`date --set`, `touch -t`, `touch -r`), so results should be corroborated with independent sources such as `/var/log/auth.log` and shell history.

## Notes on the environment

- Opening a shell inside a folder *before* mounting a file system over it leaves that shell pointing at the empty folder underneath, so `find .` shows nothing. Run `cd ~` then `cd /mnt/usb_image` after mounting.
- `NTFS.001.incomplete` is a leftover partial download and was not used.
- The `Birth` field shows `-` on the NTFS mount because the mount does not report a creation time through `stat`.

## Repository contents

```
.
├── README.md
├── .gitignore
└── screenshots/    # terminal evidence for each task
```

The disk image (`NTFS.001`, about 250 MiB) is deliberately excluded via `.gitignore`. Download it from the lab link above.

## Safety

The timestamp-manipulation techniques (`date --set`, `touch -t`, `touch -r`) are shown for education and detection only. Run them on disposable practice files, never on evidence or a production system.

## Disclaimer

Academic coursework. Commands are for an authorised lab environment.
