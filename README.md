# TokenizerDelimiterReceipt

[配布ZIPをダウンロード](./TokenizerDelimiterReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline compatibility and minimum-edit receipt tool for bounded synthetic Java StringTokenizer histories. A delimiter change can invalidate earlier lookahead, a failed nextToken can advance across a trailing delimiter run, and switching delimiters may affect every later token. Legacy cursor-sensitive readers often cannot be reviewed by comparing one token alone. This tool checks returned tokens, delimiter state and observable future continuation against native execution.

## Start

Linux, Python 3.12 standard library, OpenJDK **21.0.13.1**. The fixed Java probe runs in source-file mode. No external dependencies, real document ingestion, network, arbitrary Java/regex execution, reflection or accounts. Untested JVM/platform returns HOLD.

    python3 -B tokenizer_delimiter.py plan examples/01-skip-versus-return-delims.json --out receipt.json --export replay
    python3 -B tokenizer_delimiter.py check examples/01-skip-versus-return-delims.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir replay-check

Use new paths only. Successful plans export exact fixed Java source, standalone replay driver, recipe, trace, observations and canonical final-state bytes/evidence. Check recomputes equality, not a signature. Exit 0 match/repair (replay: all modeled observations match), 2 invalid input/output/receipt, 3 HOLD. Expected API exceptions are observable outcomes and can continue; require hard status/result at steps whose success matters.

## Bounded input

62 complete examples. Version 1: 1–12 steps (each old policy plus 1–5 allowed choices; first is candidate baseline), 1–4 fixtures, 1–60 hard/soft observation views (at least one old/candidate hard constraint). A fixture is {"input_hex":"002c0061002c0062","delimiter_hex":"002c","return_delims":false}. Strings are lowercase UTF-16BE code-unit hex, each 4 digits (not encoded UTF-8). Source ≤32 units, delimiter ≤12 units or JSON null, return_delims boolean. Valid surrogate pairs and isolated surrogate units are preserved; no Unicode normalization. Source itself is non-null; null delimiter is supported. Empty string is "" (different from null).
- Policy {"op":"switch_next","delimiter_hex":"003b"} calls nextToken(String) with the new delimiter. Nullable delimiter is intentional.
- next / next_element call nextToken() / nextElement(); has / has_element call hasMoreTokens() / hasMoreElements(); count calls countTokens().
- new_skip uses two-argument constructor; new_return uses three-argument constructor with returnDelims=true. Both re-create tokenizer on same source with explicit delimiter. new_default invokes one-argument constructor (space, HT, LF, CR, FF; skip delimiters); reset_seed re-creates from initial fixture; noop leaves it unchanged.
- Only switch_next/new_skip/new_return accept non-null delimiter_hex. All other policies require null placeholder. Unknown ops rejected.

## What the receipt observes

The primary Java tokenizer performs each selected operation and records the actual typed result/exception. Java exposes no cursor or delimiter getter. The driver records the declared delimiter configuration and uses five fresh real-tokenizer **prefix replay shadows per stage** to infer exact source suffix/UTF-16 cursor via nextToken("") (on a shadow only), obtain countTokens, hasMoreTokens, hasMoreElements and drain remaining tokens through nextToken until terminal exception. This avoids modifying the primary tokenizer's lookahead/cache, inferring internal private fields or using reflection. The suffix is checked against the input and position. The declared delimiter is not represented as a native getter. Count/has/continuation are comparison observations and can differ for null delimiter at EOF. The drain shows current-delimiter future tokens, not future arbitrary delimiter changes.

Derived from native-validated state: consumed span/hex, token span, skipped delimiters, returned delimiter flag and terminal exception consuming a trailing delimiter run. Offsets are UTF-16 units, supplementary delimiter tokens can occupy two units. Isolated surrogate delimiter tokens remain distinct from valid supplementary pairs. Queries have no consumption; reset/new constructors can reset cursor but are not counted as reads.

Production scans UTF-16 units with code-point-aware boundaries; independent oracle decodes with surrogatepass and groups Unicode code points. Every allowed vector is exercised in independent optimizer tests; actual JVM comparisons are required for evaluated profiles. Planner minimizes changed candidate sites, then changed listed observations (including soft), then lexicographic candidate indices. Full same-depth proof required; 10,000 candidate cap. Unsupported runtime/native discrepancy/limit/infeasible → HOLD without selected export. No automatic arbitrary code editing.

## Primary source and limits

[Java SE 21 StringTokenizer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/StringTokenizer.html): delimiter sets at construction, persistence of nextToken(String), returnDelims behavior with code-point tokens, null-delimiter constructor behavior, Enumeration equivalents, countTokens non-consumption and default whitespace. Spec calls StringTokenizer a legacy class and recommends String.split or regex for new uses. This project is a **compatibility diagnostic** for bounded histories, not a recommendation to adopt it. Exact null-at-end count=0 vs has/next exception, delimiter persistence after failure, trailing skip advance on failed next, cache effects and surrogate behavior are pinned-native observations verified against the model, not promises of identical internals across versions. Does not model null source creation, arbitrary text or encodings, regular expressions, CSV quoting, language grammar, user code, concurrent mutation, or general replacement correctness.

Different from ScannerCursorReceipt (regex/type-aware scanner), StringMarginReceipt (indent/whitespace transforms) and WordShapeReceipt (word counts): the focal problem is legacy delimiter persistence, cursor and continuation comparison. No universal novelty or market-demand claim.

## Reproduce

    python3 -B tests/oracle.py
    mkdir verification-local
    for s in 0 1 2 3; do python3 -B tests/matrix.py --shard "$s" > verification-local/matrix-"$s".json; done
    python3 -B tests/matrix_merge.py verification-local
    python3 -B tests/release.py

Compare outputs with verification/*.json and VALIDATION.md. MIT, inherited framework notices retained.
