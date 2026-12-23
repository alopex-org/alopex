# Instructions for coding agents

This file is for AI coding agents working in this repository.
[CONTRIBUTING.md](CONTRIBUTING.md) applies to you as well: branches, commits, review and how to write the docs.

If an `AGENTS.local.md` file exists next to this one, read it too.
Files named `*.local.md` are git-ignored and hold notes for one contributor's setup.
Never copy anything from them into a commit, pull request or issue.

## The project in brief

Alopex, the hardware project in this repository (`alopex`), works toward a cyber-deck: a portable computer of its own.
The cyber-deck was confirmed at the founding meeting on 2026-11-24; its aims, with the decisions taken since:
- primary purpose: a user-serviceable, portable cyber-deck, which its owner can open, repair and change;
- LoRa (a built-in mesh radio, decided 2026-11-21; it comes with Meshtastic, and its user can install MeshCore instead, decision D4) and Wi-Fi;
- no mobile networks (decision D2, decided 2026-12-23);
- hardware kill switches (which parts they turn off is open, task T1);
- pocket-sized if possible;
- a Linux distribution for now (which one is FoxieOS's decision D10).

Everything else about it is undecided: its main board, screen and controls, power, case and other radios.
Don't write any of these as decided, or assume one from earlier documents or drafts; list options instead.
The project started out researching a phone for an Android-based operating system, and that research stays as background.
The project builds a prototype first, then a product it sells (roadmap decision D5, decided 2026-11-24); how and when the product comes, and with whom, are open, so don't write them as decided.
Prototypes stay with the maintainers (decision D3, decided 2026-12-23).
It is separate from the FoxieOS operating system and doesn't follow its plan.
The student organization is also called Alopex, so write "the Alopex student organization" when you mean it.
It is in the research phase: no hardware is designed, bought or ordered, and the repository holds documents only.

- What the research found, with sources: [docs/FEASIBILITY.md](docs/FEASIBILITY.md)
- The boards most in view for the cyber-deck's main board, none chosen: [docs/SHORTLIST.md](docs/SHORTLIST.md)
- Development boards for the bench work, focused on RISC-V: [docs/BOARDS.md](docs/BOARDS.md)
- How a device would come about, and why: [docs/DESIGN.md](docs/DESIGN.md)
- The cyber-deck, the ones that already exist, and what is undecided: [docs/CYBERDECK.md](docs/CYBERDECK.md)
- An earlier proposal, a Raspberry Pi handheld, now one option: [docs/HANDHELD.md](docs/HANDHELD.md)
- What to do next: [docs/ROADMAP.md](docs/ROADMAP.md)
- How it relates to FoxieOS, which depends on it (not the reverse): [docs/DESIGN.md](docs/DESIGN.md#related-repositories)

Every step in these docs is a plain shell or file step, so any agent can follow it.
Don't add a step that only one agent's own tools can perform.

## Commands

- Build: none yet.
  The bench tasks T2 and T3 add the commands for starting an operating system on a board.
- Checks: the pre-commit hooks in `.pre-commit-config.yaml` (gitleaks, blocks on key files and `*.local.md` notes, and a DCO sign-off on the commit message) run on every commit once `pre-commit install` has been run in the clone ([CONTRIBUTING.md](CONTRIBUTING.md#keys-secrets-and-personal-details)).
  On pull requests, the DCO workflow checks the sign-off again.
  If pre-commit isn't installed or set up in the clone, tell a maintainer rather than committing without the hooks.

## Hard rules

1. **Keys are off-limits.**
   Never generate, read, print, copy, hash, upload or move secure-boot or verified-boot keys.
   Write the procedure; the maintainers handle the keys.
   Bench work uses dev keys that never sign anything published.
2. **No action on hardware without a go-ahead for that action.**
   This covers blowing secure-boot fuses, `fastboot flash`, unlocking and locking a bootloader, erasing or flashing `avb_custom_key`, and wiping a board or device.
   Blown fuses can't be restored, and relocking a device that isn't proven relockable can brick it.
3. **Nothing outward-facing without a maintainer.**
   That includes contacting a company, asking for a quote, signing up for a vendor portal, accepting terms, buying hardware, pushing to any remote and posting anything.
   You may draft messages for a maintainer to send.
4. **Run long jobs in the background.**
   A build of an operating system for a board can take hours.
   Log its output to `logs/<date>-<job>.log`, don't wait on it in the foreground, and report what ran and its exit status.
5. **Check ⚠ claims before building on them**, then update the doc where you found the claim and the check in [docs/ROADMAP.md](docs/ROADMAP.md#checks).
6. **Report honestly.**
   List the sources you checked, the claims you couldn't confirm, the commands you ran with their results, and anything you skipped.
7. **Keep private and confidential details out of the repository.**
   Describe machines by their role, never by name, address, hardware inventory or local path.
   Leave out terms a company gave in confidence and the contact details of people at companies ([CONTRIBUTING.md](CONTRIBUTING.md#keys-secrets-and-personal-details)).

## Stop and ask when…

- a roadmap decision (D1–D6) is needed and not yet recorded;
- a finding would change the recommendation in [docs/FEASIBILITY.md](docs/FEASIBILITY.md#summary);
- a step would spend money, contact a company, accept terms or create an account;
- a step would fuse, flash, unlock, lock or wipe a board or device;
- a ⚠ step behaves differently from the docs (report what happened, and don't improvise on device-level steps);
- a change here needs a matching change in another repository, such as `foxieos`: propose one pull request in each, linking the other.
  FoxieOS depends on this project, not the reverse, so don't change anything here only to suit FoxieOS.

## Sign-off

Commit with `git commit -s` only when the person directing you asked for the commit: the sign-off is theirs, in their name ([CONTRIBUTING.md](CONTRIBUTING.md#sign-off)).
Never add a `Signed-off-by:` line for yourself or for anyone who didn't ask for the commit.
Add your own `Co-Authored-By:` trailer naming yourself as well.

## Review

- You may review a change to the research or the docs when a member asks you to, as a second reader for them.
  The person who asked answers for the review, and only a maintainer other than the author approves the pull request; you never approve on your own behalf.
- The areas in [CONTRIBUTING.md](CONTRIBUTING.md#review) that a person must read (the recommendation, the roadmap, the design, and procedures for fusing, flashing, unlocking, relocking or handling keys) need a person's review.
  Say so in the pull request when your change touches one.

## Roadmap tasks

- Each task in [docs/ROADMAP.md](docs/ROADMAP.md) ends with **Finished when** and **Share**.
  Treat **Finished when** as the acceptance test, and put what **Share** asks for in the pull request, with the sources you checked and the commands you ran (hard rule 6).
- **Hands-on** steps on a board, module or device need a go-ahead for each fuse, flash, unlock, lock or wipe (hard rule 2).
- **Maintainer only** steps (contacting companies, agreements, purchases, money and keys) are never yours to perform (hard rules 1 and 3).
  You may draft the documents and messages for them, but never send or sign them.

## Writing docs

The docs are written for members who aren't technical; follow [CONTRIBUTING.md](CONTRIBUTING.md#writing-docs), and in particular:

- Lead each page and section with what it means for the project, in plain words, before the technical detail.
- Explain a technical term the first time a page uses it, or link to [docs/GLOSSARY.md](docs/GLOSSARY.md), and add new terms there.
  GitHub and process terms go in the [organization's glossary](https://github.com/alopex-org/.github/blob/main/GLOSSARY.md).
- Give a roadmap code its name the first time a section uses it: "decision D5 (prototype or product)".
- Keep instructions addressed to coding agents in this file.
  The people docs mention agents only to say that the person who directs an agent is responsible for its work.
- When you rename a heading, search all three repositories in the organization (`foxieos`, `alopex` and `.github`) and the issue forms for links to its old anchor, and update them.

## Don't

- Commit `keys/`, `*.pk8`, `*.pem`, `*.key`, `avb*.bin`, `out/` or `logs/`; `.gitignore` already excludes them.
- Skip the pre-commit hooks with `git commit --no-verify` or `SKIP=`.
  Report a finding you think is a false positive instead.
- Present an estimate as a quote, or a secondary report as confirmed.
- Put an operating system's source tree, build output or a vendor document under a confidentiality agreement inside this repository.
