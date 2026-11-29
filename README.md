# 🧰 Claude Skills

Skill library for the **peaks** repo (Renesas RA / FSP: PSA Crypto, mbedTLS, MCUboot, NetX, TinyCrypt, Ocrypto). Each skill is a folder with a `SKILL.md`.

## 🚀 Setup (once per machine)

1. Set your git identity, then clone into `~/.claude/skills` (Windows: `$env:USERPROFILE\.claude\skills`):
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your-github-email"
   git clone git@github.com:minhnguyenyf/skills.git ~/.claude/skills
   ```
   No SSH? Use `https://github.com/minhnguyenyf/skills.git`. On Windows, run the scripts in Git Bash.
2. Switch to your own branch. Only the owner pushes to `master`:
   ```bash
   git -C ~/.claude/skills switch <your-name>
   ```
3. Open Claude Code and paste this prompt. Change `~/workspace/peaks` if your repo is somewhere else:
   ```text
   Set up my Claude skills on this machine:
   1. Check that jq is installed. If it isn't, tell me how to install it and stop.
   2. Read every skill in ~/.claude/skills/common/ (auto-commit-skills, budget-optimization, code-review, important-rules, knowledge-capture, peaks-project-rules, test-case-rules) and follow their rules for this session.
   3. Run: bash ~/.claude/skills/common/auto-commit-skills/setup.sh
   4. Run: bash ~/.claude/skills/common/peaks-project-rules/install.sh ~/workspace/peaks
   5. Confirm that ~/.claude/settings.json has the auto-commit hooks and that ~/workspace/peaks has CLAUDE.local.md.
   6. Don't commit or push anything in ~/workspace/peaks.
   Tell me what you set up, which common rules you read, and anything that failed, and remind me to restart Claude Code.
   ```
   Restart Claude Code when it finishes.

## 💡 Prompting tips

Point Claude at the skill folder for your topic first. Skills inside `psa/`, `mcuboot/`, and `common/` don't load on their own.

Pattern: `Search ~/.claude/skills/<folder> for "<keyword>", then <task>.`

| Working on | Example prompt |
|---|---|
| PSA / mbedTLS | `Search ~/.claude/skills/psa for "PSA_WANT_ECC" and check whether rm_psa_crypto enables BP512.` |
| MCUboot | `Search ~/.claude/skills/mcuboot for "OSPI" and check the flash map for ra8m1_ek.` |
| NetX | `Search ~/.claude/skills/netx for "Ecc512" and check which engines have the adaptor stub.` |
| TinyCrypt | `Search ~/.claude/skills/tinycrypt for "RM_TINCYRYPT_PORT" and check the deprecated-name test.` |
| Ocrypto | `Search ~/.claude/skills/ocrypto for "locrypto" and fix the link error on ra2e1_ek.` |
| Rules | `Read ~/.claude/skills/common/important-rules before you start.` |

When you're done: `Save what you found to ~/.claude/skills/<folder>.`

## 📂 Skills

| Folder | What it covers |
|---|---|
| `psa/` | mbedTLS v3 → v4 migration, TF-PSA-Crypto, PSA drivers, test porting (`tf-psa-crypto-v4-analysis` is unverified notes) |
| `mcuboot/` | MCUboot port with external flash, RSIP protected mode |
| `netx/` | `rm_netx_secure_crypto`, SCE/RSIP adaptor stubs, bp512r1 status |
| `tinycrypt/` | `rm_tinycrypt_port` names, deprecated wrappers, TRNG |
| `ocrypto/` | Oberon Ocrypto and the `rm_ocrypto_port` build |
| `common/` | Rules (`important-rules`), auto-commit, test-case rules, knowledge capture, project rules installer, budget, review notes (`code-review/`) |

## ⚡ Auto-commit

- Skill edits are committed and pushed to your checked-out branch at the end of each turn.
- Project repos such as `peaks` are never auto-committed.
- Pull by hand before you start: `git -C ~/.claude/skills pull --ff-only`.
- If a push fails, the hook only writes it to the log. Check `tail ~/.claude/skill-autocommit.log` for `FAILED` lines.
- Details: [common/auto-commit-skills/SKILL.md](common/auto-commit-skills/SKILL.md).

## 🛡️ Rules

- `ra/arm/mbedtls-v4/` and `tf-psa-crypto/` are read-only. Fix problems in project config.
- Don't hand-edit files listed in `data/collected-files/ddsc-generated.yml`. Change the generator.
- Don't put personal names or work emails in skill files.
- Keep this README short.

## 📝 Adding a skill

Create `<folder>/<name>/SKILL.md`. Top-level folders load more reliably.
```markdown
---
name: <name>
description: One line saying when to use it. Be specific.
---
```
Put long material in sibling `.md` files, and add the skill to the table above.
