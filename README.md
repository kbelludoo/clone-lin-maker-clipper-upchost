# clone-lin-maker-clipper-upchost

Experimental **LIN** clone of MakerDAO / Sky `Clipper.upchost` — the
permissionless `chost = wmul(dust, chop)` cache write (anyone, **no**
`auth`, **no** `lock`, **no** `isStopped`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [sky-ecosystem/dss](https://github.com/sky-ecosystem/dss) `fa4f6630afb0624d04a003e920b0d71a00331d98`
  - `src/clip.sol` sha256 `1ea897fc0e8e0964a2e5098716d86fdcd93d11e0b2e4f65998eb1b7650d167de` blob `c43d8fff46a4ad225d1fa031b4b1de618345cba7`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_maker_clipper_upchost.lin`](src/lin_maker_clipper_upchost.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/maker_clipper_upchost_c11.c`](test/oracles/maker_clipper_upchost_c11.c)
- **Transpilable kernel:** [`test/oracles/maker_clipper_upchost_kernel.c`](test/oracles/maker_clipper_upchost_kernel.c)
- **Proofs (lin-open only):** `examples/maker_clipper_upchost/` and `make maker-clipper-upchost-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256 rad/wad/ray. Not a production clipper replacement.

Named goldens (`WAD=1000`, `RAY=10000`):

| id | call | value |
|---|---|---|
| anyone | no wards unlike yank | **1** |
| auth_ok | no auth unlike yank/kick/file | **0** |
| stopped_ok(0..3) | NO isStopped unlike kick/redo/take | **1** |
| is_stopped_gate | no breaker | **0** |
| lock_gate | no lock unlike yank | **0** |
| kicks_inc | NO ++kicks unlike kick | **0** |
| coin | no tip/chip unlike kick/redo | **0** |
| running_required | no usr!=0 unlike yank | **0** |
| flux / digs / yank_delete | no vat.flux / dog.digs / delete unlike yank | **0** |
| wmul(50000,1130) | dust*chop/WAD | **56500** |
| rem(1,1) | floor leftover | **1** |
| next_chost(50000,1130) | chost write | **56500** |
| mul(7e9,3e9) | overflow fail-close | **0** |

`dust` / `chop` are arguments (Solidity uses `vat.ilks`, `dog.chop`, `chost` storage).

## Reproduce proofs (in lin-open)

```
make maker-clipper-upchost-proof
```

## Not claimed

Uint256 rad/wad/ray / mainnet Clipper.upchost / OSM / Abacus / `vat.ilks` / `dog.chop` host parity.
LIN replacing Maker, Sky, clipper, or the EVM. TVL or dollar savings. zk soundness.
`Clipper.yank` auth cancel (`auth` + lock + flux-to-sender + digs-tab + delete).
`Clipper.kick` start (`++kicks` + auth + isStopped(1) + always-pay).
`Clipper.redo` reset (anyone + isStopped(2) + cannot-reset + chost skip — uses chost, does not write it).
`Clipper.take` buy math (uses chost as a partial-purchase floor, does not write it). Hidden `sales[]` maps.
