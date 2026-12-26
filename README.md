# PathComponentReceipt v1.0

[配布ZIPをダウンロード](./PathComponentReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline regression and minimum permitted repair of **lexical** GNU basename/dirname component extraction policies, with exact byte records and collision evidence.

## Problem

Removing a suffix can merge previously distinct input strings into the same output name. Switching from NUL to LF can erase record boundaries when an argument contains a newline. Two policies can even emit identical bytes while assigning those bytes to different input records. PathComponentReceipt checks these differences on small synthetic argument batches and finds the fewest permitted changes preserving explicitly selected observations.

For example, alpha/item.txt and beta/item have distinct basenames before .txt removal. Afterwards both produce item. The first example preserves the old distinct-input collision groups, so selecting no suffix restores the original behavior. Duplicate copies of an identical input are counted separately from collisions between different input byte strings.

## Run

Requires Python 3.10+ standard library, installed GNU basename and dirname (coreutils **9.7**), LC_ALL=C with ANSI_X3.4-1968. Verified with Python 3.12.16/Linux. No installation, API, account, network, or real-file input needed if the runtime is already installed. Use fresh output paths:

    python3 path_component.py plan examples/01-suffix-collision.json --out receipt.json --export replay
    python3 path_component.py check examples/01-suffix-collision.json receipt.json
    python3 replay/replay.py replay/recipe.json --out-dir native-output

Main.stdout contains the exact selected output; Main.nul contains the exact verified NUL-delimited companion. The latter can be parsed losslessly even if selected LF display is ambiguous. Exported replay.py verifies its own model against the installed commands without planner imports. The packaged walkthrough is precomputed:

    python3 path_component.py check examples/01-suffix-collision.json walkthrough/receipt.json
    python3 walkthrough/replay/replay.py walkthrough/replay/recipe.json --out-dir new-output

Planner/replay exits 0 for verified match/repair, 2 for invalid input/output path or receipt mismatch, 3 for a hold.

## Contract

Version-1 JSON contract: steps (1–48), fixtures (1–6), views (1–60). Each step specifies old policy and 1–5 distinct allowed choices; choices[0] is the original candidate. Exact policy keys:
- batch: A, B, C, S or O, a fixed synthetic batch.
- command: basename or dirname.
- suffix_hex: lowercase even-length hex, 0–64 bytes, no NUL. Empty means no suffix removal; must be empty for dirname. basename is invoked in multiple-argument mode; proper suffix removal occurs after trimming trailing slashes. A suffix equal to the entire basename is not removed.
- delimiter: lf or nul.
- locale: C.

Each fixture has batches with all five slots, each 1–16 argument byte strings, lowercase even-length hex, each 0–128 bytes, no NUL and total <=1024 bytes. Empty operand is valid. Arbitrary non-NUL bytes including embedded LF, CR, backslash, spaces, high bytes and leading dashes are allowed. Probes: up to 16 unique nonempty hex strings of 1–8 bytes, counting non-overlapping selected stdout occurrences.

Operands are passed as byte argv after a literal option terminator; suffix is a single option argument. No shell evaluation, path opening, filesystem lookup, traversal, canonicalization, existence check, symlink resolution, rename, deletion, or file creation based on any operand. These are only byte strings. Empty basename produces an empty component; dirname emits dot. All-slash normalization to slash is scoped to the tested platform, not universally POSIX-portable. Internal repeated slashes in dirname's retained prefix are kept. Dot and dot-dot are lexical, not resolved. NUL cannot appear inside Unix argv; NUL framing is output only.

Each view selects id, fixture, stage (0..len(steps)), metric, target. Stage 0 is empty; later stages independently use their own policy on the fixture, not a pipeline. Target old retains corresponding old observation; candidate retains original candidate observation; soft is tie-break only. At least one hard observation required. Count metric also selects declared probe. See 46 synthetic examples and the metric list in path_component.py.

## Evidence

- components: ordered output hex components, one per input occurrence. records: index, original input hex, component before suffix removal, result hex, zero-based half-open content and delimiter spans, trailing slash count, suffix-removed bytes, embedded LF count.
- record_count: logical output records including empty components; naive_record_count counts selected delimiter bytes. These differ when LF is embedded in LF-delimited components. separator_ambiguous identifies precisely that case. Record boundaries are validated using separately run NUL output, not guessed by splitting lines.
- distinct_component_count; collision_groups (repeated outputs with input occurrence indices and distinct input count); distinct_collision_groups (multiple different input bytes); duplicate_input_count (identical input occurrences beyond first). These are lexical projection collisions, not claims of same real files.
- suffix_removed_count/bytes: proper suffix removal only; trailing slashes are separate. Empty components remain real records.
- output_hex, valid_utf8, size, LF/NUL counts, diagnostic (exit code and hex stderr), parts (policy and NUL companion). Non-UTF8 bytes are preserved. Equal stdout may hide differing records; retain records or components if ownership matters.

The solver enumerates changed sites in ascending count, completes the entire minimum depth, minimizes changed listed views from original candidate, then uses lexicographic choice index. Repeated successful policies may cache only within a fixture trace. Cap at most 10,000 candidate evaluations; holds if infeasible, cap prevents proof, runtime unsupported, limit exceeded, or any actual/model mismatch. Receipt binds canonical contract SHA256 and old/candidate/selected traces; check recomputes it. Finite fixture evidence, not a signature, universal path proof or production file safety tool. 6 MB receipt limit; outputs must be fresh.

## Tests and distinction

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py

See VALIDATION.md and verification/*.json. Independent oracle scans absolute indices from the end rather than production rstrip/rpartition, independently computes collision membership and enumerates complete candidate vectors. Matrix actually invokes GNU commands, verifying raw output, NUL records, ranges and ownership. Release invokes CLI and standalone replay, rejects bad input/tampered receipts and holds on unexpected results.

GNU basename and dirname are the authoritative single/batch transforms; this utility adds a multi-fixture regression contract, framing/collision evidence, minimum allowed correction and checked replay receipt. Pathspec/MakePathScope/FindTraversal concern selection/resolution/traversal; CmpWindowReceipt compares binary windows. This project concerns lexical projection only. Market novelty and other platforms are not asserted.

Primary documentation: GNU Coreutils [basename invocation](https://www.gnu.org/software/coreutils/manual/html_node/basename-invocation.html), [dirname invocation](https://www.gnu.org/software/coreutils/manual/html_node/dirname-invocation.html). Empty, all-slash, proper suffix and NUL behavior measured with coreutils 9.7.

MIT; all inherited contributor notices retained. GNU commands are external installed executables, not bundled.
