### Nikita (NErO)
`14 y.o.` | `Ring 0` | `Kernel Internals` | `Hardware Virtualization`

Low-level developer and reverse engineer. Mostly into OS internals, hypervisors, and reading stripped binaries directly from assembly without PDBs.
My primary focus is vulnerability research and reverse engineering of OS kernels and hypervisors, as well as developing hypervisors and devirtualizers

 Current Focus
**Hypervisor2:** Writing a Windows kernel-mode Intel VT-x hypervisor in C and x86-64 asm. Basic VMX setup, VMCS, VM-exit handlers, and EPT page swapping are working. Next up: fixing multi-core sync bugs, expanding VM-exit handling, and adding nested virtualization.
**Kernel exploitation & mitigations:** Pool layouts, BYOVD, DKOM, SMEP/SMAP, HVCI/VBS.


Stack
 **Languages:** C, C++, x86-64 asm, Python
 **Arch:** Intel VT-x/VMX, EPT, AMD-V, x86-64 paging
 **Tools:** Binary Ninj, Ghidra, WinDbg (KDNET)
 **OS:** Windows Kernel (IRP, Pools, MDL, Mm/PFN), Linux Kernel (modules, SLUB)


Projects & RE

**Windows Memory Manager RE (`ntoskrnl.exe`)**
Blind static analysis of `IoAllocateMdl`, `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MiFillSystemPtes`, and `MiFastLockLeafPageTable` without symbols. Documented the internals around PFN/System PTE management, cache attributes, and leaf page-table locks.



Next
1. Finish multi-core sync fixes, more VM-exit handlers, and nested virtualization in `Hypervisor2`.
2. Build a static devirtualizer capable of bypassing modern protections (WIP).
3. Get into writing kernel exploits.
4. Reverse engineer hypervisors blindly from raw assembly with zero docs/symbols.

**Telegram:** [@NeroMind](https://t.me/NeroMind)
