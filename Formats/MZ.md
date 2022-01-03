# Mark Zbikowski Format

## Header

| Offset | Name | Name | Name | Name |
| -- | -- | -- | -- | -- |
| Version | MS-DOS 1.25 | MS-DOS 2.0 | MS-DOS 2.0 | |
| File | COMMAND.ASM | DOSSYM.ASM / DOSSYM_v211.ASM | EXEC.ASM | |
| Struct | `RUNVAR` | `EXE_file` | `exec_internal_buffer` | `IMAGE_DOS_HEADER` |
| 0x00 | | `exe_signature` | `exec_signature` | `e_magic` |
| 0x02 | | `exe_len_mod_512` | `exec_len_mod_512` | `e_cblp` |
| 0x04 | `PAGES` | `exe_pages` | `exec_pages` | `e_cp` |
| 0x06 | `RELCNT` | `exe_rle_count` | `exec_rle_count` | `e_crlc` |
| 0x08 | `HEADSIZ` | `exe_par_dir` | `exec_par_dir` | `e_cparhdr` |
| 0x0A | | | `exe_min_BSS` | `exec_min_BSS` | `e_minalloc` |
| 0x0C | `LOADLOW` | `exe_max_BSS` | `exec_max_BSS` | `e_maxalloc` |
| 0x0E | `INITSS` | `exe_SS` | `exec_SS` | `e_ss` |
| 0x10 | `INITSP` | `exe_SP` | `exec_SP` | `e_sp` |
| 0x12 | | `exe_chksum` | `exec_chksum` | `e_csum` |
| 0x14 | `INITIP` | `exe_IP` | `exec_IP` | `e_ip` |
| 0x16 | `INITCS` | `exe_CS` | `exec_CS` | `e_cs` |
| 0x18 | `RELTAB` | `exe_rle_table` | `exec_rle_table` | `e_lfarlc` |
| 0x1A | | `exe_iov` | `exec_iov` | `e_ovno` |
| 0x1C | | `exe_sym_tab` | `exec_dma` | ... |