# audits

Public security disclosures and audit reports by [`schutzevm`](https://github.com/schutzevm). Browse and filter the full archive at [schutzevm.xyz](https://schutzevm.xyz).

## Disclosures

| Target | Stack | Finding | Severity | Advisory | Fix | Writeup |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `succinctlabs/sp1` | Rust / zkVM (x86-64 JIT) | Stale compile-time register cache causes `jalr` miscompilation across control-flow edges in x86-64 native executor | Medium | Direct (email) | [`#3056`](https://github.com/succinctlabs/sp1/pull/3056) | [report](./disclosures/sp1/pr-3056.md) |
| `paycrest/contracts` | EVM / Solidity | Permissionless `settleIn()` can pre-occupy deterministic `createOrder()` IDs (per-address DoS) | High | [GHSA-vxc4-x835-m4h5](https://github.com/paycrest/contracts/security/advisories/GHSA-vxc4-x835-m4h5) | [`e75a8e6`](https://github.com/paycrest/contracts/commit/e75a8e67926069ca3d51bc295c74f27f627946d2) | [report](./disclosures/paycrest/GHSA-vxc4-x835-m4h5.md) |
