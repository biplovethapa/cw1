

# CW1 Heap Exploitation Project

## Technical Analysis and Binary Exploitation of a Heap-Based Vulnerability

This repository contains the exploit-development scripts produced for the
ST6048CEM Exploit Development Coursework 1.

The project analyses a heap-based memory corruption vulnerability in the
provided `cw1` Linux ELF binary and demonstrates how the vulnerability can be
used to achieve controlled code execution in an authorised laboratory
environment.

---

---

## Project Overview

The target application is an interactive 64-bit Linux program that allows
users to create, view, edit, copy, and delete text drafts.

The analysis identified unsafe memory handling during the draft-copying
process. A user-controlled copy length can result in memory corruption and
allow the contents of one heap chunk to overwrite neighbouring heap metadata.

The exploit development process includes:

- Static analysis of the target binary
- Dynamic analysis using GDB and pwndbg
- Identification of the heap corruption condition
- Heap layout manipulation
- Unsorted-bin information disclosure
- Heap and libc address calculation
- Tcache poisoning
- Control-flow redirection
- Return-oriented programming
- Local and Docker-based validation

---

## Security Protections

The target binary was compiled with the following protections:

| Protection | Status |
|---|---|
| Architecture | AMD64 |
| RELRO | Full RELRO |
| Stack Canary | Enabled |
| NX | Enabled |
| PIE | Enabled |
| Debug Symbols | Present |

The exploit therefore does not rely on directly executing shellcode from the
heap or overwriting the Global Offset Table.

---

