# SM7325 device storage map

Read-only UFS survey from the SM7325 device reported a valid GPT on the 256 GB UFS unit. The phone already has a dedicated `darwin` partition at the end of storage:

| Partition | LBA range | Approximate size |
| --- | ---: | ---: |
| `userdata` | 2,967,552–56,614,399 | 204 GiB |
| `darwin` | 56,614,400–61,857,786 | 20 GiB |

The current iOS 27 system APFS image is about 4.37 GB, so the existing `darwin` partition can hold the system and persistent Darwin data. A 64 GiB `darwin` partition would start near LBA 45,080,571 and take about 44 GiB from the end of `userdata`. Rewriting only the GPT would truncate Android data; that is not a safe resize. A larger allocation needs an offline filesystem shrink and backup before the partition table changes.

No GPT or phone partition has been written during this work.

## The data volume inside `darwin`

With `var_apfs=1` the kernel keeps `/private/var` as an APFS container of its own inside `darwin`, the way an iPhone
keeps its Data volume: from 4 KiB block 3,145,728 of the partition (12 GiB in) to its end, about 8 GiB. The kernel's own
UFS driver writes there and nowhere else (a write window on logical unit 0, checked for every request); the blocks
before it hold the system image and the two `var_store` slots. `init` formats the volume on first use
(`var_apfs=format` formats it again) and moves a saved `var_store` slot into it once. Changes are committed one second
after the first of them, as `apfs.kext` does for removable media, so a file written a minute before a panic is still
there at the next boot.

