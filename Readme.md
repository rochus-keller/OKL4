# OKL4 Microkernel - Historical Source Archive

## What is OKL4?

OKL4 is a high-performance L4 microkernel designed for embedded systems, mobile devices, and safety-critical applications. It represents one of the most successful commercial deployments of microkernel technology, with **billions of devices shipped** worldwide, including:

- **Qualcomm wireless modem processors** (deployed in smartphones globally since 2006)
- **Apple iPhone/iPad Secure Enclave** (all devices from iPhone 5s onwards use an L4-based kernel derived from this lineage)
- Various automotive, industrial, and defense systems


## Historical Lineage

OKL4 has a distinguished academic and commercial heritage:

```
Original L4 (Jochen Liedtke, 1993-1997)
    ↓
L4Ka::Pistachio (University of Karlsruhe, 2002-2004)
    ↓
NICTA::Pistachio-embedded / L4-embedded (NICTA, 2005)
    ↓
OKL4 (Open Kernel Labs, 2006-2008) ← This repository
    ↓
OKL4 3.0+ (Proprietary, 2008+)
    ↓
General Dynamics acquisition (2012)
```

### Key People and Organizations

**Academic Origins:**

- **Jochen Liedtke** (GMD, TU Dresden) - Creator of the original L4 microkernel
- **University of Karlsruhe (KIT)** - Developed L4Ka::Pistachio (Volkmar Uhlig, Uwe Dannowski, Espen Skoglund, Joshua LeVasseur)

**NICTA/UNSW Team (Australia):**

- **Prof. Gernot Heiser** - Leader of L4 research at NICTA/UNSW
- **Ben Leslie** - Lead developer, co-founder of Open Kernel Labs
- **Carl van Schaik** - Chief architect, OKL4 kernel design
- **Kevin Elphinstone** - Research lead

**Open Kernel Labs (2006-2012):**

- Founded as NICTA spinout to commercialize L4-embedded
- Developed OKL4 2.x series (open-source)
- Transitioned to proprietary licensing with OKL4 3.0+
- Acquired by **General Dynamics C4 Systems** in 2012


## This is OKL4 version 2.1.1-fix7 

**OKL4 2.1.1-fix7** (released June 5, 2008) represents the **last freely available open-source version** of the OKL4 microkernel before Open Kernel Labs moved to proprietary licensing.

It can still be downloaded from the [archived Open Kernel Labs site](https://web.archive.org/web/20090607085134/http://wiki.ok-labs.com/downloads/release-2.1.1-fix.7/okl4_2.1.1-fix.7.tar.gz) (accessed on 2025-10-20 15:23:27).

There is also an [archived website with more links to other versions and documentation](https://web.archive.org/web/20090607085134/http://wiki.ok-labs.com/PreviousReleases).

The Iguana reference manual 2.1 is unfortunately not archived. An older version of the manual with presentations [can be found here](https://web.archive.org/web/20060908223634/http://www.ertos.nicta.com.au/software/kenge/iguana-project/latest/)

There is also a [deepwiki code documentation](https://deepwiki.com/rochus-keller/OKL4) of the present repository.

I (Rochus) originally discovered this version [on Sourceforge](https://sourceforge.net/p/emboslab/okl4-2.1.1-emboslab/ci/master/tree/), where also other related source trees and binary
images can be found. I have verified that this source tree is identical to the one referenced above from archive.org
[up to a single file](https://github.com/rochus-keller/OKL4/commit/477e51d42adeabd5c885a848e567f59d192fbaf4). 

See the README_orig file for more information.

### Timeline of Open Source Availability

| Version | Release Date | Status | License |
| :-- | :-- | :-- | :-- |
| **OKL4 2.1** | April 2008 | Open source | BSD-style |
| **OKL4 2.1.1-fix7** | June 2008 | **Last open** | BSD-style |
| **OKL4 3.0** | October 2008 | Transitional | Mixed |
| **OKL4 4.0+** | 2010+ | **Proprietary** | Commercial only |

### Historical Significance

1. **Preservation**: After version 2.1.1, source code became increasingly difficult to obtain as Open Kernel Labs focused on commercial customers.
2. **Research Value**: OKL4 2.1.1 represents the culmination of L4 microkernel research optimized for embedded systems, with lessons learned from billions of device deployments.
3. **Educational Importance**: As one of the last production-quality L4 implementations available under a permissive open-source license, it serves as an invaluable reference for:
    - Microkernel design principles
    - High-performance IPC implementation (~155 cycles on ARM)
    - Real-time operating system construction
    - Security through capability-based access control
4. **Technical Maturity**: Version 2.1.1 includes significant production hardening based on Qualcomm's real-world deployment feedback, making it more robust than earlier academic prototypes.

## License

OKL4 2.1.1 is released under a **BSD-style license**, making it suitable for:

- Academic research and education
- Commercial product development
- Derivative works and modifications

See `LICENSE` file in the source tree for complete terms.

