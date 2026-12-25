# AwkComparisonReceipt

[配布ZIPをダウンロード](./AwkComparisonReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Audit a migration of numeric-looking IDs and quantities in AWK extraction rules.**

An inventory workflow checks field 1 against the literal string "003". When the
reference is moved into another TSV field, the comparison can change: "3" in
an input field can now compare equal to "003" in another input field. AWK
distinguishes numeric-looking input fields from source string literals. But
forcing a shared operand to text could break a numeric quantity comparison.

AwkComparisonReceipt compares two finite declarative comparison policies on the
same explicit TSV table. Assign selected row/rule decisions to the old policy
and keep every other decision from the candidate. The planner searches only
authorized operand coercion modes, minimizes changed operands, and returns a
hold if the mixed matrix cannot be preserved. It emits an actual standalone
AWK program and a reversible policy receipt. It does not accept or execute
arbitrary AWK programs, rewrite the data, or modify the original policies.

Free, offline, standard-library Python. MIT licensed.

## Existing behavior and practical difference

AWK already supports coercing values to strings by concatenating with an empty
string, and to numbers by adding zero. The GNU manual explains the numeric,
string and numeric-string attribute matrix; mawk's manual describes the same
distinction for input fields and mixed comparisons. Mawk itself evaluates
individual expressions or programs. It does not accept two declarative
comparison policies plus per-cell preservation and operand-edit authorization,
search for the minimum set of changed operands, and produce a reversible
byte-span receipt and executable comparison matrix. This tool builds that
bounded migration-review workflow around existing AWK behavior.

Primary references:

- [mawk manual, sections 2 and 4](https://invisible-island.net/mawk/manpage/mawk.html)
  on data types, conversion, comparison, fields and built-in variables.
- [GNU Awk manual, Variable Typing and Comparison Expressions](https://www.gnu.org/software/gawk/manual/html_node/Variable-Typing.html)
  on attribute propagation and the mixed comparison matrix.
- [GNU Awk manual, conversion between strings and numbers](https://www.gnu.org/software/gawk/manual/html_node/Strings-And-Numbers.html)
  on numeric-prefix conversion and CONVFMT.

The executable profile is **mawk 1.3.4 (20250131)** in C locale with binary64,
ASCII data, selected numeric limits, CONVFMT/OFMT %.6g and rectangular
tab-separated records. GNU documentation helps explain the general semantics;
GNU Awk itself was not installed or executed. No upstream implementation code
is bundled.

## Quick start

From the extracted folder, Python 3.10+ is intended; Linux Python 3.12.16 and
3.13.5 were tested. No additional Python package or network access is needed.
The planner does not run AWK. To consume the generated script, use the tested
mawk version, C locale and the exact prevalidated table in the plan.

    python awk_comparison_receipt.py inspect examples/01-leading-zero-id/old.policy
    python awk_comparison_receipt.py plan examples/01-leading-zero-id/old.policy examples/01-leading-zero-id/candidate.policy examples/01-leading-zero-id/records.tsv examples/01-leading-zero-id/contract.json review-out
    LC_ALL=C mawk -f review-out/repaired.awk examples/01-leading-zero-id/records.tsv
    python awk_comparison_receipt.py undo review-out/repaired.policy review-out/receipt.json restored.policy

The first row in example 01 is a SKU of 3, a reference of 003, and quantity of 3.
Old SKU equality is 0 (literal 003 is a string), candidate equality is 1
(two numeric-looking fields). The least authorized change sets operand id to
text, returning SKU equality to 0 while quantity >= 3 stays true. Output
matrix.tsv uses one row per input row and rule: row number, rule ID, 0 or 1,
separated by tabs. There is no header.

The inspect command reports policy SHA-256, operands, rule IDs and their order.
For standalone comparison-script generation, use:

    python awk_comparison_receipt.py render examples/01-leading-zero-id/candidate.policy candidate.awk

Render only validates the policy, not any data a future consumer will pass to
the script. Use the exact table already validated by a plan. The generated
script checks the field count but does not implement every input guard; using
arbitrary additional data in that script is outside the proven profile.
Never pass private or secret data to examples or verification.

Output directory and individual output files must not exist. Exit 0 = ready
(report.json, repaired.policy, repaired.awk, matrix.tsv, receipt.json); exit 3 =
hold (report only); exit 2 = refused invalid/unsupported input, digest mismatch,
existing output or other input/output errors. Undo recreates the original
**candidate** file, not the old historical policy.

## Policy and contract

A policy is strict ASCII with LF termination. First line AWK-COMPARE/1, then
columns TAB 2–12, followed by operand rows and rule rows. Blank lines and
full-line # comments are preserved. Example policy (actual separators are tabs):

    AWK-COMPARE/1
    columns	3
    operand	id	field	1	auto
    operand	ref	text	003	auto
    operand	qty	field	3	auto
    operand	cut	number	3	auto
    rule	sku	id	==	ref
    rule	quantity	qty	>=	cut

Operand columns: operand, ID, source kind, source argument, mode.
- field: a one-based TSV field index.
- text: literal ASCII text, even when it looks numerical; may be empty.
- number: complete signed decimal/exponent literal.

Mode is auto (retain original attribute), text (concatenate empty string),
or number (add zero). Rule columns: rule, rule ID, left operand ID, one of
==, !=, <, <=, >, >=, right operand ID. IDs begin with an ASCII letter
followed by ASCII letters/digits/_/-; max 32. Operand and rule IDs are unique
within their respective collections. Every operand must be used. No arbitrary
AWK code, statements, regexes, variables, shell calls, custom formats, or
expression nesting are accepted. Old and candidate policies need identical
field counts and the same ordered rule IDs; their operand sources/modes and
comparison operators may differ. Only candidate modes of authorized operands
may be edited in the repaired policy; other bytes stay put.

Table: 1–128 LF-terminated records, exactly the declared field count, literal
tabs as separators, printable ASCII field bytes including spaces, empty
fields, quotes and backslash. No CSV quoting or escaping interpretation, no
headers or missing-field synthesis. Each field/literal max96 characters.
The supported decimal prefix syntax admits signs, decimal points and exponents;
non-numeric text remains text. Under numeric coercion a valid decimal prefix
is read or zero if absent. Refuse hex, Inf and NaN prefixes (regardless of
case/sign), values above magnitude 1e8, nonzero prefixes below magnitude
1e-8 (including underflow). This limit applies even if a later rule would only
compare as text. Integer numeric string conversion within bounded magnitude
uses decimal integer text; nonintegral numbers use %.6g. Input fields
classified as numeric strings keep their original text until an explicit
numeric conversion. Pure strings cause a lexical ASCII comparison; otherwise
both operands compare numerically. The explanatory number in a string trace is
its potential numeric-prefix conversion, not its attribute.

Contract JSON has exactly six fields:

- profile: "mawk-1.3.4-20250131-c-ascii-binary64-comparison"
- old_sha256, candidate_sha256, table_sha256: exact raw byte SHA-256 values
  (from inspect for policies; any local checksum tool for table).
- selected: nonempty array of [one-based row number, rule ID] pairs,
  without duplicates. Those decisions must equal old output.
- editable: array of unique candidate operand IDs eligible for mode changes
  (up to six). Every nonselected matrix decision must equal candidate output.

Inspect an actual example contract rather than manually copying hashes for a
different policy. Limits: 64 KiB policy; 256 KiB table/contract/receipt;
24 operands, 16 rules, max128 rows, 6 editable operands, at most 729 variants.
Malformed/duplicate fields and out-of-profile values refuse instead of
fallback.

## Selection and proof

For each candidate mode vector the planner evaluates every declared row/rule
combination; selected decisions target the old policy, nonselected decisions
target the candidate. Select a satisfying vector with the fewest changed
operand declarations; ties use lexicographic order of sorted (operand ID,
new mode) pairs. An operand is shared by all rules referencing it. Example
03 holds because restoring the SKU decision by editing only the shared field
would alter a protected quantity decision. Example 04 authorizes a second
operand, providing an alternative. A per-row cast is not permitted.

Report fields include old/candidate/result operand attributes, source text as
used for comparison, potential numeric form and comparison method, decisions,
targets and exact mode edits. The proof is decision equality, not identical
numeric or textual representations. The policy mode spans alone are replaced;
other original candidate bytes (including comments and formatting) are
unchanged. Receipt includes hashes of candidate, result and contract plus
the old/new mode for each changed operand. Undo checks result identity,
replaces modes and verifies candidate hash. Hashes are integrity checks, not
signatures or proof of authority.

## Synthetic examples and independent verification

30 packaged synthetic examples, indexed in examples/INDEX.json, 20 ready and
10 hold. Each contains old/candidate policy, table, contract, old/candidate AWK
program and native matrix, actual planner report, plus repaired program, matrix
and restored candidate for ready cases. Examples include row-level collateral
veto, shared operands, leading zeros, explicit prefix conversion, empty values,
signed zero, whitespace, integer format, rounding, exponent and quote escaping.

Run the included checks with mawk 1.3.4 20250131 on PATH:

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/external_cli.py

The independent native oracle constructs direct AWK expressions separately
from the application, evaluates all mode combinations in native mawk, and
independently searches subsets of changed operands by cardinality. It compares
the entire observed decision matrix and verifies actual generated AWK programs
as a separate path. Native program text is constructed only from self-authored
synthetic fixtures. No user AWK hooks/scripts, no repository, no installed
business data is executed.

Verified results (verification/):

- 190 contracts, 3,028 independent candidate states, 2,653 row/rule decisions,
  53,799 native oracle decisions; 96 ready and 94 held, 8 collateral vetoes;
  77 exact no-ops, 42 changed selected decisions restored, 574 nonselected
  decisions protected, 96 exact byte inverses, 96 actual generated programs.
- Additional scalar cross-product: 328,050 decisions across lexical/numeric
  comparisons, six operators, nine two-sided mode combinations, field and
  literal sources; 432 actual generated programs matched.
- 171 actual application CLI invocations, including 36 policy, 18 table,
  27 contract, 11 receipt refusals, 3 exclusive-output checks, 17 each
  inspect, render, inverse.
- 30 actual CLI plans, 20 ready, 10 held; 80 native generated-script
  executions, 585 decisions checked, 20 actual CLI inverses.
- Reports and full synthetic examples reproduced on Python 3.12.16 and
  3.13.5 with the same native mawk version.

To regenerate examples, run tests/fixtures.py in a clean copy without an existing
examples folder. It invokes the actual CLI and native mawk.

## Limits and unverified claims

This is a finite decision-matrix review, not a general AWK interpreter,
transpiler, static analyzer or full data migration proof. It covers no arbitrary
AWK functions/arrays, assignment side effects, dynamic fields, locale-aware
collation, custom separators/formats, CSV parser, Unicode or unbounded numeric
ranges. Other mawk versions, gawk, other platforms/locales, max-size performance
and actual business ROI/user demand are unverified. Results apply only to the
exact digest-bound policies, table and selected comparison matrix.
