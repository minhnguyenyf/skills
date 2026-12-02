# Review: FSPRA-5013 (bp512r1 for RSIP-E51A/E50D) vs develop

**Status:** Draft, not committed. Written for the branch author.
**Base:** `develop`, merge base. Branch is 64 commits ahead and 0 behind.
**Scope:** 32 files. `r_sce` headers were read. `primitive`, `r_sce_protected`, and `r_rsip_protected` were not read. Only file names and stats were checked for those paths.

## Verdict
**Not ready to merge.** The committed submodule pointer doesn't build on SCE7, SCE9, or E31A boards, and the fixes are not yet committed or re-tested on hardware.

## Findings
| # | Severity | Finding | Status |
|---|---|---|---|
| 1 | Blocking | The branch commits submodule pointer `b55d8c18`. With it, `rm_netx_secure_crypto.c` fails to build on `ra6m3_ek`, `ra6m4_ek`, and `ra4c1_ek` (`sce_ecc512_public_key_index_t` unknown). | Open |
| 2 | High | The P-512 typedef and define for SCE5B, SCE9, E11A, and E31A exist only in the submodule working tree. Nothing is committed or pushed. Rule: open an MR for related submodules and list it on the main MR. | Open |
| 3 | High | The `ra6m3_ek` keygen failure is not confirmed fixed. The cause was unguarded 512-bit length checks in `nx_crypto_ecdsa_alt_process.c`. The guard edit is in the working tree. `ra8m1_ek` compiles, but `ra6m3_ek` has not been rebuilt or rerun on hardware. | Open |
| 4 | High | No hardware run since the last header and ECDSA changes. The last full `typical_debug` pass was before them. | Open |
| 5 | Medium | `test-case-rules` says anchors are `um_` plus the lowercase requirement ID. The anchors added are `um_crypto_ECC_ECDSA_BP512R1` and `um_crypto_ECC_ECDH_BP512R1`. Use lowercase. | Open |
| 6 | Medium | Usage notes only add the two anchors. The feature table and the BP512 support text are not updated (rule: add new features to the feature table). | Open |
| 7 | Medium | Unrelated changes are in the branch: `pack_mcuboot.xml`, `Tools.yml`, `FSPRA-6388.yml`, the `ra/mcu-tools/MCUboot` pointer, the Azure NetX module description, `nx_user.h`, and `repo_checkout.sh`. Move them to their own MR (rule 5, revert non-essential changes). | Open |
| 8 | Medium | Changing `crypto_procedures` headers for SCE5B, SCE9, E11A, and E31A requires testing all related modules. Only `rm_netx_secure_crypto.c` was built. | Open |
| 9 | Low | BP512 branches in `nx_crypto_ecdh_alt_process.c` (lines 118 and 284) and in the ECDSA sign and verify switches have no E51A/E50D guard. Under rule 21, adaptor stubs now exist on every engine, so this is acceptable. Confirm that this is the intended pattern. | Confirm |
| 10 | Low | The new example `rm_netx_secure_crypto_example.c` has no copyright header (rule 24). The sibling PSA example has none either. Decide whether the rule applies. | Confirm |
| 11 | Low | 64 commits include reverts, "Retry the test", "Continue to fix", and the typo "Disble". Squash before the MR (rules 5 and 14). Merging `develop` into the branch is correct (rule 17). | Open |

## Checks that look correct
- The test body is guarded by E51A/E50D and `NX_CRYPTO_METHODS_ECC_ALT == 1`. The runner entry is unconditional, which follows the rule to disable inside the test body.
- Software-only builds skip BP512, which matches the library, since it has no Brainpool support.
- P-512 stubs exist for all eight engines (SCE5, SCE5B, SCE7, SCE9, E11A, E31A, E50D, E51A).
- No `primitive` file changed in the submodule against develop.
- No file mode changes. No tabs in added lines.
- The release note is `FSPRA-5013.yml`, type 2, for `all`, and names E51A and E50D.
- The sign-path length checks are tied to the BP512 curve ID, which fixes the SCE7 P-256 collision. The `ra8m1_ek` compile passes.

## Not verified
- Hardware results for the current edits, on any board.
- `ra6m3_ek` and `ra6m4_ek` builds with the corrected pointer.
- Other modules that include the changed `r_sce_if.h` headers.
- Behaviour of the E50D key-mode path (not in this branch).
