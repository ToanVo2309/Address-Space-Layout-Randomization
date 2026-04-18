# Address Space Layout Randomization (ASLR) Lab

Educational Linux project: **buffer overflow**, **ASLR**, staged exploits (shellcode → leak bypass → ROP), and small **Python analyses** (entropy, PIE comparison).

> **OS Security course style** — intentionally vulnerable binaries. Use only in isolated VMs (Kali/Ubuntu/WSL2), never on production systems.

---

## Repository layout

```
├── demo_aslr/           # Vulnerable C program + Makefile (execstack / NX / PIE targets)
├── exploits/            # Phase 1–4 Python exploits + shared exploit_config.py
├── analysis/            # entropy_measurement, compare_pie, mitigation_matrix, …
├── tools/               # offset probes, GDB helpers, report_pack.sh
├── run_all_kali.sh      # Full demo runner (interactive pauses)
├── run_all_kali_quick.sh# Faster batch run (SKIP_PAUSE=1)
├── aslr_demo.c          # Mirror of demo source (root Makefile builds here)
├── Makefile
└── environment_versions.txt.example
```

---

## Requirements

- **Linux** x86_64 (VM / dual boot / WSL2 with Linux toolchain).
- `gcc`, `make`, `python3`. Optional: `matplotlib` for plots, `stdbuf` (coreutils) for stable pipe I/O.

---

## Build

```bash
cd demo_aslr
make              # aslr_demo (no PIE, executable stack — phases 1–3)
make pie          # PIE binary (PIE vs non-PIE experiments)
make nx           # NX on — for phase 4 ROP
```

---

## Exploit phases (short)

| Phase | Goal | Typical commands |
|------:|------|------------------|
| **1** | Stable exploit with **ASLR off** | `sudo sysctl -w kernel.randomize_va_space=0` then `python3 ../exploits/exploit_phase1_aslr_off.py` |
| **2** | Show **failure** with wrong address when **ASLR on** | Capture buffer address with ASLR=0, switch to ASLR=2, run `python3 ../exploits/exploit_phase2_aslr_on_fail.py --fixed-addr 0x... --runs 50` |
| **3** | **Leak** buffer address, exploit with ASLR=2 | `python3 ../exploits/exploit_phase3_bypass_leak.py` |
| **4** | **ROP** / ret2libc-style path with NX binary | `make nx` then `python3 ../exploits/exploit_phase4_rop.py` |

Offsets and shellcode live in `exploits/exploit_config.py`. If you change `aslr_demo.c` or compiler flags, re-measure with `python3 tools/offset_probe_standalone.py` and update `OFFSET_RET`.

---

## Analysis scripts

```bash
cd analysis   # or run from repo root with paths adjusted
python3 entropy_measurement.py --runs 500 --ci 500
python3 exploit_success_probability.py
python3 compare_pie.py --runs 5
python3 mitigation_matrix.py
```

---

## One-shot demo

```bash
chmod +x run_all_kali.sh
./run_all_kali.sh          # press Enter between stages
SKIP_PAUSE=1 ./run_all_kali_quick.sh | tee run_all_quick.log
```

---

## Ethics

This code exists **only for authorized security education**. Do not use against systems you do not own and do not have explicit permission to test.

---

## Author

Maintained for coursework and public learning — see commit history for contributions.
