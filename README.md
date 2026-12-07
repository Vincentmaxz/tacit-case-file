# Tacit Case File

Entry for POIDH bounty #1578: Build the Definitive One-Page Tacit Explainer.

- Live page: https://vincentmaxz.github.io/tacit-case-file/
- Bounty: https://poidh.xyz/base/bounty/1578
- Source: `tacit-case-file.html` (also served as `index.html`)

The page puts Tacit on trial: the charge, a plain-language opening statement, the architecture on the first screen, the prosecution's evidence (a full 6-leg round trip with explorer links), four sworn witnesses, a cross-examination with pinned sources, a multisig vote simulator, a failure simulator, an envelope autopsy, an opcode decoder, and an auto-verified judge's scorecard.

It prioritizes primary sources from `src-company/tacit` (SPEC.md, `docs/DEPLOYMENTS.md`, whitepaper, pinned to commit `f8af997f26c5`) and shows checkable mainnet evidence: the 6-leg round trip, five verifying keys in full, a working live on-chain check (parallel RPC race with verified baseline values), and the multisig 2-of-5 vs 2-of-4 discrepancy flag.
