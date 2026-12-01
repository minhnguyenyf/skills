---
name: netx
description: NetX secure crypto (rm_netx_secure_crypto) calling the SCE/RSIP adaptor layer. Use for undefined-reference or undeclared errors on HW_SCE_Ecc*ScalarMultiplicationSubAdaptor or DomainParam_Brainpool_* in rm_netx_secure_crypto, and for adding a per-engine adaptor stub.
---

# NetX secure crypto: adaptor layer

## Where the calls come from
- `ra/fsp/src/rm_netx_secure_crypto/*_alt_process.c` and `rm_netx_secure_crypto.c` call:
  - `HW_SCE_Ecc256ScalarMultiplicationSubAdaptor` (2 call sites)
  - `HW_SCE_Ecc384ScalarMultiplicationSubAdaptor` (1)
  - `HW_SCE_Ecc512ScalarMultiplicationSubAdaptor` (1)
  - `&DomainParam_Brainpool_512r1[0]` (ECDH, ECDSA, and the NetX driver)
- Every engine that builds NetX ECC must define all of these.

## Where they are defined
- Adaptor: `ra/fsp/src/r_sce/crypto_procedures/src/<engine>/plainkey/adaptors/r_sce_adapt.c`
- Declaration: `.../<engine>/plainkey/private/inc/hw_sce_ra_private.h`

## Per-engine status (512-bit ECC)
| Engine | Status |
|---|---|
| rsip_e50d, rsip_e51a | Real implementation |
| rsip_e11a, rsip_e31a, sce7, sce9 | Stub (`FSP_ERR_UNSUPPORTED`) added |
| sce5, sce5b | Stub added. Scalar `DomainParam` changed to array form |

## Stub pattern
- Same parameter list as the 384-bit adaptor.
- `FSP_PARAMETER_NOT_USED` on each argument, then `return FSP_ERR_UNSUPPORTED;`.
- The e11a `HW_SCE_Aes192EncryptDecryptInitSub` is the reference stub.
- Runtime effect: 512-bit ECDH returns `FSP_ERR_UNSUPPORTED` on stubbed engines.

## Dummy domain parameters
- Adaptor: `uint32_t const DomainParam_Brainpool_512r1[ECC_DUMMY_DOMAIN_PARAM_SIZE] = {0};`
- Header: `extern uint32_t const DomainParam_Brainpool_512r1[ECC_DUMMY_DOMAIN_PARAM_SIZE];`
- Size macro is `(1)`. sce5 and sce5b define it in their headers.
- Use the array form. `&X[0]` does not compile on a scalar, and a scalar definition conflicts with the array `extern`.

## Gotchas
- A header may already declare a function with the same signature (sce5b declares `Ecc256` at line 180). Don't add a second copy.
- Not verified by a build. Generated BSP headers are not in the repo.
- Related: `psa/mbedtls-v4-migration-notes/mbedtls-v3-notes.md` has the full adaptor coverage table for `rm_psa_crypto`.

## Branch FSPRA-5013_Support_ECC_bp512r1_PSA_NetX (status)
- Goal: Brainpool P-512 (bp512r1) ECDH and ECDSA in `rm_netx_secure_crypto`. Real support only on RSIP-E51A and RSIP-E50D. Other engines link the stubs above (adaptor method; NetX code has no engine guards).
- Software-only builds: the NetX library has no Brainpool curve (only the ID in `nx_crypto_const.h`). BP512 tests in `!test/rm_netx_secure_crypto_tests_tg3.c` run only when `(E51A || E50D) && NETX_SECURE_CRYPTO_NX_CRYPTO_METHODS_ECC_ALT == 1`.
- Macros (`inc/rm_netx_secure_crypto.h`): `P512_CURVE_SIZE_BYTES` = 64. `LARGEST_FORMATTED_ECC_PUBLIC_KEY_WORDS` = 37 on E51A/E50D, else 32. `LARGEST_CURVE_SIZE_BYTES` = P512 on E51A/E50D, else P384.
- `LARGEST_SUPPORTED_SIGNATURE_SIZE_WORDS` must be `LARGEST_CURVE_SIZE_BYTES >> 1`. With the P384 value, the wrapper buffer (`nx_crypto_ecdsa_alt.c:132`) is 96 B, a P-512 signature is 128 B, and E51A/E50D boards hang in the BP512 test.
- `ECC_WRAPPED_KEY_SIZE(bits)` maps curves under 256 bits to 256. On SCE7 it equals develop's sizes: P-256 64 B, P-384 80 B (wrapping word size 8).
- Wrapped P-512 key = 84 B on E51A/E50D (wrapping word size 5, `ECC_512_PRIVATE_KEY_HRK_LENGTH_BITS` = 672). `NX_CRYPTO_ECDH_MAX_KEY_SIZE` is 84 in `test_files/ra_cfg/fsp_cfg/rm_netx_secure_crypto_cfg.h` (library default 68).
- Public key format: E11A, E31A, E51A and E50D return a plain X||Y key. SCE7 and SCE9 return a formatted key.
- P-512 key generation (`rm_netx_secure_crypto.c`) calls `HW_SCE_GenerateEccP512RandomKeyIndexSubAdaptor`.
- Build break (2026-11-30): `rm_netx_secure_crypto.c:168` uses `sce_ecc512_public_key_index_t` on every engine. Submodule `b55d8c18` (the pointer peaks records) defines it only for rsip_e51a/e50d; `a7ad7284` ("Add new typedef") adds sce7 only. Compile fails on ra6m3_ek, ra6m4_ek, ra4c1_ek with `b55d8c18`; sce9, e11a, e31a, sce5, sce5b still lack it at `a7ad7284`.
- Stack (ra6m3_ek, `-fstack-usage`): largest NetX frame is `sce_nx_crypto_ecdsa_verify` at 496 B; main stack is 0x2000 in `projects/rm_netx_secure_crypto.xml`. The module uses no heap.
- Develop's verify `sign` buffer is `LARGEST_SUPPORTED_SIGNATURE_SIZE_WORDS` (24 words on SCE7), which is correct. A 12-word buffer existed only in branch commits before `8b1cbde25af`.
- Cause found (2026-12-01): `TC_API_NX_CRYPTO_ECDSA_KEYGEN_TEST` fails on ra6m3_ek (SCE7) at the P-256 verify (`nx_crypto_ecdsa_alt_process.c:430`, 131081). SCE7 wraps with 8 words, so a wrapped P-256 key is 64 B, the same as a plain P-512 key. The unguarded plain-key check `private_key_length == BITS_TO_BYTES(ECC_512_PRIVATE_KEY_LENGTH_BITS)` (line ~142) sends it down the plain path, so sign uses the wrong key. Fix: tie the 512 length terms (lines ~142, ~167) to `curve->nx_crypto_ec_id == NX_CRYPTO_EC_BRAINPOOLP512r1`. Other engines wrap with 5 words (P-256 wrapped = 52 B), no collision.
- Open: check the sce5 and sce5b builds before relying on their stubs.
