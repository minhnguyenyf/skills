# Review: FSPRA-5013 (bp512r1 for RSIP-E51A/E50D) vs develop

**Status:** Draft, not committed. Written for the branch author.
**Base:** `develop`, merge base. Branch is 64 commits ahead and 0 behind.
**Scope:** 32 files. `r_sce` headers were read. `primitive`, `r_sce_protected`, and `r_rsip_protected` were not read. Only file names and stats were checked for those paths.

## Verdict
**Not ready to merge.** The committed submodule pointer doesn't build on SCE7, SCE9, or E31A boards, and the fixes are not yet committed or re-tested on hardware.

## Findings
| # | Severity | Finding | Location | Status |
|---|---|---|---|---|
| 1 | Blocking | The branch commits submodule pointer `b55d8c18`. With it, `rm_netx_secure_crypto.c` fails to build on `ra6m3_ek`, `ra6m4_ek`, and `ra4c1_ek` (`sce_ecc512_public_key_index_t` unknown). | `rm_netx_secure_crypto.c:168` | Open |
| 2 | High | The P-512 typedef and define for SCE5B, SCE9, E11A, and E31A exist only in the submodule working tree. Nothing is committed or pushed. Rule: open an MR for related submodules and list it on the main MR. | `crypto_procedures/src/{sce5b,sce9,rsip_e11a,rsip_e31a}/plainkey/public/inc/r_sce_if.h` (typedef at lines 622, 672, 648, 681) | Open |
| 3 | High | The `ra6m3_ek` keygen failure is not confirmed fixed. The cause was unguarded 512-bit length checks. The guard edit is in the working tree. `ra8m1_ek` compiles, but `ra6m3_ek` has not been rebuilt or rerun on hardware. | `nx_crypto_ecdsa_alt_process.c:142-143`, `:166-169` | Open |
| 4 | High | No hardware run since the last header and ECDSA changes. The last full `typical_debug` pass was before them. | Hardware | Open |
| 5 | Medium | `test-case-rules` says anchors are `um_` plus the lowercase requirement ID. The anchors added are not lowercase. | `!dsn/rm_netx_secure_crypto_usage_notes.md:100`, `:103` | Open |
| 6 | Medium | Usage notes only add the two anchors. The feature table and the BP512 support text are not updated (rule: add new features to the feature table). | `!dsn/rm_netx_secure_crypto_usage_notes.md:150` (feature table) | Open |
| 7 | Medium | Unrelated changes are in the branch: `pack_mcuboot.xml`, `Tools.yml`, `FSPRA-6388.yml`, the `ra/mcu-tools/MCUboot` pointer, the Azure NetX module description, `nx_user.h`, and `repo_checkout.sh`. Move them to their own MR (rule 5, revert non-essential changes). | Repo root | Open |
| 8 | Medium | Changing `crypto_procedures` headers for SCE5B, SCE9, E11A, and E31A requires testing all related modules. Only `rm_netx_secure_crypto.c` was built. | Modules that include `r_sce_if.h` | Open |
| 9 | Low | BP512 branches are not E51A/E50D-guarded. Under rule 21, adaptor stubs now exist on every engine, so this is acceptable. Confirm that this is the intended pattern. | `nx_crypto_ecdh_alt_process.c:118`, `:284`; `nx_crypto_ecdsa_alt_process.c:70`, `:119`, `:225`, `:310`, `:361`, `:443` | Confirm |
| 10 | Low | The new example has no copyright header (rule 24). The sibling PSA example has none either. Decide whether the rule applies. | `!example/rm_netx_secure_crypto_example.c:1` | Confirm |
| 11 | Low | 64 commits include reverts, "Retry the test", "Continue to fix", and the typo "Disble". Squash before the MR (rules 5 and 14). Merging `develop` into the branch is correct (rule 17). | Branch history | Open |

## Fixes

1. **Submodule pointer (#1):** Commit the submodule change in `crypto_procedures` and update the peaks pointer, so that `rm_netx_secure_crypto.c:168` compiles.
2. **Uncommitted submodule headers (#2):** Commit the four `r_sce_if.h` changes in the submodule and push them. Then list that submodule MR on the main MR.
3. **Unguarded 512-bit checks (#3):** The change is already in the working tree at `nx_crypto_ecdsa_alt_process.c:142-143` and `:166-169`. It ties the checks to the curve ID:
   ```c
   ((NX_CRYPTO_EC_BRAINPOOLP512r1 == curve->nx_crypto_ec_id) &&
    (private_key_length == RM_NETX_SECURE_CRYPTO_BITS_TO_BYTES(ECC_512_PRIVATE_KEY_LENGTH_BITS))))
   ```
   Rebuild `ra6m3_ek` and run `TC_API_NX_CRYPTO_ECDSA_KEYGEN_TEST`.
4. **Hardware run (#4):** Run `typical_debug` and `sw_debug` on `ra8m1_ek`, `ra8m2_ek`, `ra8e1_fpb`, and `ra6m3_ek`.
5. **Anchor case (#5):** Change lines 100 and 103 to:
   ```
   @anchor um_crypto_ecc_ecdsa_bp512r1
   @anchor um_crypto_ecc_ecdh_bp512r1
   ```
6. **Feature table (#6):** Add a row at line 150 for BP512 on RSIP-E51A and RSIP-E50D, covering ECDSA sign and verify, and ECDH.
7. **Unrelated files (#7):** Move `pack_mcuboot.xml`, `Tools.yml`, `FSPRA-6388.yml`, the `ra/mcu-tools/MCUboot` pointer, the Azure NetX module description, `nx_user.h`, and `repo_checkout.sh` to their own branch from `develop`, and remove them from this one.
8. **Related modules (#8):** Build every module that includes the changed `r_sce_if.h`, not only `rm_netx_secure_crypto`.
9. **Guards (#9):** Confirm that the BP512 branches at the lines listed in the table follow rule 21. If not, add an E51A/E50D guard.
10. **Example header (#10):** Add the copyright header to line 1 of `rm_netx_secure_crypto_example.c`, or confirm that the rule doesn't apply.
11. **Commits (#11):** Squash the 64 commits before the MR, for example `git reset --soft develop` and one commit.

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
