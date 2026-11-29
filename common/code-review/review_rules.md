# Review rules (peaks MR checklist)

Source: review_rule.xlsm (sheets: Review_checklist, Review_Security_Tips, Security development). Numbers in brackets are MR numbers where the rule came from.

## General checklist
1. Install pre-commit before committing.
2. Device files under the auto-generated tree are not edited by hand. Change the generator or template.
3. A new bsp_feature.h macro is enabled by setting its value from 0 to 1 for that device.
4. Register names follow the base product name before a new name is created.
5. MCU-specific options go into enumerations in the MCU XML files.
6. Use `if` (value check) instead of `#if` in `*.c`. Keep `#if` for compile-time selection.
7. Variables are lowercase letters, digits and underscores.
8. Remove redundant registers.
9. Board-specific headers do not go in all##.xml. Put them in `ra/fsp/src/r_sce/!dsn/module.xml`.
10. A new `#define` added to bsp_feature.h of one board is added to every board (value 0 where unavailable). Test files too.
11. Use comparisons (`#if MACRO == 1`), not `#if defined(...)`.
12. Read and write each register once per function. Build the value in a temporary and apply it at once.
13. Do not write a ctrl structure directly.
14. Mark an MR as draft until it is ready for external review. Keep it draft during internal review.
15. Any non-bug ticket needs an approved PRD before review.
16. Set the MR ready only after an internal review by another developer, with the pipeline passing and the MR matching the PRD.
17. Update a branch with `git merge develop`, not `git rebase develop`.
18. Use spaces, not tabs.
19. Keep file mode 100644 (not 100755) unless the file must be executable.
20. New HW IP in a new BSP: update `bsp_module_stop.h` (MSTP register and bit macros).
21. New HW IP in a new BSP: check port-pin configuration and clock calculation.

## Security tips (code)
1. Merge the target branch into the current branch early.
2. Open MRs for related submodules (crypto, mbedtls) and list them on the main MR.
3. Check the pack version for release in the pack definition files.
4. Code size: use `#if` for compile-time choices rather than runtime `if`.
5. Revert changes that are not essential.
6. Review and update usage notes. Add new features to the feature table.
7. Pipeline: add build or XML tests for every needed device when nothing is compiler- or board-specific.
8. After changing crypto_procedures or the mbedtls submodule, test all related modules.
9. Give every MR a description. For RAP tickets, reproduce the evidence after the fix.

## Security tips (MDF / module description)
1. Run a pack test: build with the new properties (e2 studio project or new XML test). Attach evidence to the MR.
2. Unsupported hardware features are disabled in the MDF.
3. Add a new module enum to `Renesas##BSP##ra****##fsp####x.xx.xx.xml` for every device that supports the module.
4. Enable features with a macro in the MDF file, not in a header. RSA properties stay disabled by default.
5. Add an XML test for each new constraint.
6. Required text is consistent across all SCE and RSIP engines.
7. Changes must be backward compatible. Anything else needs approval first.

## Security tips (source modification)
1. Pre-commit auto-update: if it rewrites large parts of `*_alt.c` files, commit with `--no-verify` and say why.
2. New SCE support: exclude the right source files from related modules and pipeline-test every excluded file.
3. Every excluded test case has a documented reason.
4. No hyphens in file or folder names (`rsip_e11a`, not `rsip-e11a`).
5. Primitive folders (`r_sce/crypto_procedures/src/*/plainkey/primitive`): no new functions, do not modify. Ask the primitive owner first.
6. Unexposed features (not in the MDF): add a shim in the adaptor folder.
7. Function prototypes in primitive folders match across SCEs. If not, list the differences and tell the owner.
8. Prefer local variables and structs over globals.
9. A new feature needs an example. Update the PSA and NetX examples when their features change.
10. TinyCrypt names use the `tc_` prefix.
11. New crypto APIs follow the shared hardware API that all engines implement.
12. Store data in arrays, not pointers.
13. Document every argument of a new API in its header.
14. Do not declare TinyCrypt APIs in rm_tinycrypt_port. Declare them in the adaptor.
15. Check input data types of new APIs.
16. No magic numbers. Use named constants.
17. Avoid unnecessary intermediate buffers for register writes. Copy memory to registers directly where possible.
18. AES must handle buffers that are not 32-bit aligned.
19. Add new functions to existing headers where possible, not new headers.
20. PSA (`rm_psa_crypto`): do not change mbedtls files to fix warnings. Fix only `*_alt_process` files and the code we added in `_alt.c` files.
21. Use the adaptor method instead of a `#if` branch for a specific engine.
22. Fix issues in `rm_psa_crypto` before touching mbedtls files. Change mbedtls only as a last resort.
23. Check code comments match after any feature change.
24. A new code file needs the current copyright header.

## Source test modification
1. Tests are generic, not tied to one code path.
2. A test returns IGNORE, FAIL or SUCCESS through its assertions. All tests still run.
3. New workflows get new test cases. Do not just change existing tests.
4. New features or devices: decide whether new tests are needed.
5. Disable a test inside its own body, not in the runner file.
6. Exclude a test for a missing hardware feature only after checking the software library supports it.
7. Cite the source of test data (NIST, IETF or similar) in a comment.

## Known engine status (security development)
- RA2A2: completed.
- RA4L1: under SP1 review.
- RA8x2: in progress. Target: about 10% repeated findings and 50% of the RA2A2 and RA4L1 finding counts.
- RA8P1: not started. Target: no repeated findings, and 25% of the RA2A2 and RA4L1 counts (or 50% of RA8x2).
- Gatekeeper: take ownership of security module development by the end of 2024.

## Other
- Check security review comments carefully before replying. Some reviewer comments are wrong.
- If an MCU is not released, confirm the restricted keywords keep its name out of release packs. If not, update `data/releases/all.yml`.
