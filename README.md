# Americo Simoes — SimoesCTT

**Pure-Rust sovereign stack, measured not marketed.**

I build systems software in Rust from the firmware up: an operating system, a compiler with seven back ends, security auditing tools, a robotics platform, and the apps that run on top of them. Everything below is built, tested, and shipped — follow along as it grows daily.

## Benchmarks first

| Project | What it does | Measured / verified |
|---|---|---|
| [**UniC**](https://github.com/SimoesCTT/UniC) | Pure-Rust (std-only) compiler + the Uni language: generics, closures, enums with payloads, modules, embedded stdlib | **7 back ends** — VM, C, JavaScript, Python, Rust, WASM, x86-64 — **differential-tested** against each other so every target agrees |
| [**ferrilint**](https://github.com/SimoesCTT/ferrilint) | RPM / spec / CPIO / ELF security auditor for packaging and CI | **Parallel** ELF/RPM auditing (Rayon), TOML policy rules, JSON + SARIF reporting, meaningful CI exit codes |
| [**Constantine**](https://github.com/SimoesCTT/Constantine-Rust-Platform) | 20-crate, mostly `no_std` pure-Rust robotics platform | **189 tests** passing: LiDAR frames, voxel downsampling, 3D occupancy, dynamic-obstacle tracking, 6-DoF point-to-point **ICP**, 3D **A\***, fail-closed command routing |
| [**copperlist**](https://github.com/SimoesCTT/copperlist) | Fast display-list / rendering work in Rust | **2.6–5.6× measured** speedups |
| [**reach**](https://github.com/SimoesCTT/reach) | Low-latency reachability in Rust | **~43 ns cached** |
| [**AERA OS**](https://github.com/SimoesCTT/aera) | Bare-metal x86-64 operating system in Rust (`no_std`) — kernel, FAT32, process-owned file handles, capability rights | **Built daily**, one verified roadmap increment at a time, full kernel test suite green on every increment |
| [**Tesseract CTT**](https://github.com/SimoesCTT/Tesseract-CTT-Rust) | Evidence-driven, non-destructive SQL-injection verification scanner for explicitly authorized targets | **Lab-verified** candidate vs. safe endpoint, clean 0/1/2 exit codes |
| [**FerriFirm**](https://github.com/SimoesCTT/ferrifirm) | Bare-metal x86-64 firmware in Rust (`no_std`/`no_main`): SEC → PEI → DXE, E820/HOB handoff, custom ROM generation | QEMU-verified, tested DXE page allocator |

Firmware → kernel → compiler → security tools → robotics → apps. One language, one stack, no landlord.

## Get the software

- 🛒 **20 apps on itch.io** — Android + Linux: https://amexsimoesgmailcom.itch.io/
  - 🎉 **50% Launch Sale** (Dec 15–22): https://itch.io/s/235929/launch-sale
- 📦 **Signed RPM + DEB repository** (GPG-signed, dnf/zypper + apt): https://simoesctt.github.io/packages/
- 📱 **Android apps on RuStore**

## Books — OLYSSIPO

**Flagship: *She-Wolves & Infanticidal Whores*** — a provocative title, a serious subject, no easy answers. 180 pages of polemical non-fiction on infanticide (2025).
- Smashwords: https://www.smashwords.com/books/view/1837266
- Barnes & Noble (ebook $10 / paperback $60.99): https://www.barnesandnoble.com/w/she-wolves-infanticidal-whores-anf-simoes/1148081114

**Co-flagship: *The Phantom People: An Epilogue of Absence and Invention*** (Olympia Publishers) — https://olympiapublishers.com/book/the-phantom-people-an-epilogue-of-absence-and-invention

Also by Americo Simoes:
- *In the Shadow of the Kurgan* — [Smashwords](https://www.smashwords.com/books/view/1634765) · [$1 on itch.io](https://amexsimoesgmailcom.itch.io/in-the-shadow-of-the-kurgan-a-compendium-of-the-indigenous-people-of-europe)
- *The Time Weaver's Tapestry* + Vol. 2 — https://www.smashwords.com/books/view/1837534
- *The Splitting of the Moon*
- *The Cornfield*

📚 Full catalogue: https://www.smashwords.com/profile/view/A.N.F._Simoes

## Follow the build

New verified increments land daily across AERA OS and the portfolio. **⭐ Star the repos you care about and follow [@SimoesCTT](https://github.com/SimoesCTT)** to watch the stack close its gaps in public — issues, benchmarks, and test counts included.

## Licence

Projects here are published under a **Source-Available Licence 1.0**: individuals may use, modify, and redistribute them; Linux distributions need prior written permission to package or redistribute them or derivatives. Generated output from the tools is unrestricted. See each repository's `LICENSE` / `LICENSING.md` for the exact terms.
