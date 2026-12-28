# C0_Homogeneous_Einstein
This is the lean code for my paper https://arxiv.org/abs/2609.11979

# Horizon Rigidity and Future Completeness in Homogeneous Einstein Spacetimes

**Author:** Bobby Eka Gunara, Institut Teknologi Bandung

This repository contains the Lean 4 formalization companion to the revised manuscript.

## Verification coverage

- 81 numbered mathematical results
- 328 mapped theorem expressions
- 5,921 distinct Lean source owners
- Lean 4.35.0-rc3
- Mathlib: 014e37aeb813aba1ac753e19bbd70f282c194106

## Reproduce the verification

Download all three ZIP archives and extract them into the same empty directory. Follow the enclosed README.md.

On a compatible Linux system, run:

    sha256sum --quiet -c SHA256SUMS
    python3 -B check_sources.py
    bash prepare.sh
    THREADS=4 EXTRA_JOBS=3 bash rebuild.sh

The first two commands check source and ledger integrity. The remaining commands reproduce the Lean build and kernel checks.

The manuscript itself is not included. Formal verification concerns the encoded statements at the reviewed mathematical scope.
