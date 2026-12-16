# secret-redactor — build note

Goal: fastest exact log redactor (keys, then emails, then cards) for
u-bryanphan-fastest-log-secret-redactor-mask-pii-keys-6f4a7b4f
($2, free, closes 2026-12-20 06:00Z, resubmits 5/day).

Plan: three regex replaces in the brief's order, but on latin1-decoded
text — patterns are ASCII-only and UTF-8 continuation bytes are >= 0x80,
so matches and \b/\d semantics are identical while UTF-8 decode/encode
of the whole log is skipped. Presence gates skip a pass whose trigger
character never occurs.

Done: main.ts written + revised in-session; all 4 public examples
byte-identical (ex1, ex2 edges, ex3 blank lines, p1 practice 1.8 MB);
practice median 214 ms vs 240 ms UTF-8 reference (7 interleaved runs).

Next: submit next run after usage-row export; if a faster variant
appears (e.g. Buffer-level scan), resubmit within the 5/day allowance.
Local check: copy an example .in into a scratch input dir, run a
path-swapped copy of main.ts, cmp against examples/reference/*.out.
