# Lang198x — org container

Read [PRINCIPLES.md](PRINCIPLES.md) first; MANIFESTO.md explains why and
PRACTICE.md explains the shared method. The
198x family's decision *Lang198x owns language analysis and language services* (private; not part of this repository)
binds sibling boundaries.

Lang198x owns language frontends, source analysis, release/extension profiles
and language services including LSP tools. The curriculum is a first consumer,
not the limit on correctness.

- `.github/`: org profile, foundation documents and this canonical context.
- `lang198x/`: cross-language coordination/research hub; retained foundation records.
- `amos/`: AMOS frontend, current corpus and reusable highlighting packages.
- `syntax/`: `lang198x-syntax`, the shared lossless tree every front end builds on.
- `z80-asm/`: `lang198x-z80-asm`, the Z80 assembler family: one parser, a profile per dialect, starting with PasmoNext 0.1.3.
- `ca65/`: `lang198x-ca65`, the ca65 assembler family: one parser for the cc65 suite's macro assembler, with its CPU modes as an axis of one profile, starting with ca65 V2.19.
- `blitz/`: `lang198x-blitz`, the Blitz Basic family: one parser, a profile per dialect, starting with AmiBlitz 3.15.0.
- `acme/`: `lang198x-acme`, the ACME assembler family: one parser, with its processors as an axis of the profile, starting with ACME 0.97.

Keep implementation files small; AMOS uses one supported instruction per Rust
module. Each language owns its grammar, AST and meaning; front ends share only
the building blocks in `syntax/`, under the
[shared syntax layer decision](https://github.com/lang198x/lang198x/blob/main/decisions/shared-syntax-layer.md).
Dialects that share a parser form a family with one repository.

Child folders are independent Git repos. Commit in the owning repo. Org-container
AGENTS.md points here; CLAUDE.md points to AGENTS.md. Cross-project decisions
belong in the 198x family's private coordination repository, project-only choices in the flagship's decisions folder.

AMOS comes first, with versions and extensions explicit; Blitz has started, under its
[design](https://github.com/lang198x/lang198x/blob/main/docs/plans/blitz-front-end.md). No universal grammar,
interpreter or compiler is commissioned. Assembly front ends are moving here
from Asm198x, one dialect at a time. Agree a bounded design
before adding new parser behaviour;
ask before dependencies or breaking APIs.

Keep source analysis, static checks and original execution distinct. Reuse
original-runtime evidence only for its exact source/profile/configuration.
Use public sources; never commit ROMs, runtime disks, tokenised programs, private
media locators or emulator snapshots. Published crate names carry `lang198x-`.

Format codecs remain with Format198x, media builds with Build198x, and canonical
assembly semantics with Asm198x. Review existing analysis for migration before
duplicating it; preserve callers and reference tests. Studio198x consumes
language services and remains deferred under its own decision.
