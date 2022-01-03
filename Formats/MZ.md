# Mark Zbikowski Format

## Header

| Offset | Description | Name | Name | Name | Name |
| -- | --| -- | -- | -- | -- |
| Version | - | MS-DOS 1.25 | MS-DOS 2.0 | MS-DOS 2.0 | Windows 1.0 |
| File | - | COMMAND.ASM | DOSSYM.ASM / DOSSYM_v211.ASM | EXEC.ASM | WinNT.h |
| Struct | - | `RUNVAR` | `EXE_file` | `exec_internal_buffer` | `IMAGE_DOS_HEADER` |
| 0x00 | Magic (`MZ` or `ZM`) | *Nameless* | `exe_signature` | `exec_signature` | `e_magic` |
| 0x02 | Count of Bytes of Last Page | *Nameless* | `exe_len_mod_512` | `exec_len_mod_512` | `e_cblp` |
| 0x04 | Count of Pages | `PAGES` | `exe_pages` | `exec_pages` | `e_cp` |
| 0x06 | Count of Relocations | `RELCNT` | `exe_rle_count` | `exec_rle_count` | `e_crlc` |
| 0x08 | Count of Paragraphs of Header | `HEADSIZ` | `exe_par_dir` | `exec_par_dir` | `e_cparhdr` |
| 0x0A | Minimum Allocation | *Nameless* | `exe_min_BSS` | `exec_min_BSS` | `e_minalloc` |
| 0x0C | Maximum Allocation | `LOADLOW` | `exe_max_BSS` | `exec_max_BSS` | `e_maxalloc` |
| 0x0E | SS Register | `INITSS` | `exe_SS` | `exec_SS` | `e_ss` |
| 0x10 | SP Register | `INITSP` | `exe_SP` | `exec_SP` | `e_sp` |
| 0x12 | Checksum | *Nameless* | `exe_chksum` | `exec_chksum` | `e_csum` |
| 0x14 | IP Register | `INITIP` | `exe_IP` | `exec_IP` | `e_ip` |
| 0x16 | CS Register | `INITCS` | `exe_CS` | `exec_CS` | `e_cs` |
| 0x18 | LFA of Relocation Table | `RELTAB` | `exe_rle_table` | `exec_rle_table` | `e_lfarlc` |
| 0x1A | Overlay Number | - | `exe_iov` | `exec_iov` | `e_ovno` |
| 0x1C | Reserved (Symbol Table) | - | `exe_sym_tab` + 4 bytes | `exec_dma` + | `e_res` |
| 0x24 | OEM Identifier | - | - | - | `e_oemid` |
| 0x26 | OEM Information | - | - | - | `e_oeminfo` |
| 0x28 | Reserved 2 | - | - | - | `e_res2` |
| 0x3C | LFA of New | - | - | - | `e_lfanew` |

Note: `ZM` is the old magic. Using `MZ` is recommended.