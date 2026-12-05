# sf-log-collector: audits

Backfilled on 2026-12-04 from ToolReviews\NOTES.md and the tool's notes; each review ran on the date in its heading.

## Full-source review of 2.1.0 (2026-12-03)

- Two reviews of the whole source at the released tag: `/code-review high` and `/security-review`. Our review notes call this Round 4. It was the first full-source review of this tool.
- The code review reported 3 important findings and 4 nits. The security review reported 0 findings.
- A triage pass proved each finding and found nothing that blocked, so no new release was made.
- The 6 leftovers are a partial copy zipped without `-Redact`, odd-length UTF-16 logs under `-Redact`, a negative `-SaveCount`, a crash-log warning that names the wrong folder, the newest save copied twice, and `events.txt` missing from the manifest. They are recorded in our review notes (Round 4, 2026-12-03) and are open next steps for the tool.

## Release review of 2.1.0 (2026-11-24)

- `/code-review` ran in two rounds on the 2.1.0 change. Round 1 fixes: an unredacted copy that can't be removed now stops the run, and the Latin-1 pass also finds UTF-8 names with letters outside English. Round 2 fixes: with `-Redact` a copy that fails partway is removed (or the run stops), a temp file that can't be removed no longer drops the good copy and is kept out of the zip, and the manifest's plugin and DLL names follow the rules. The test count went from 195 to 197 to 200.
- The notes do not record the review level for 2.1.0 (the project's rule is medium), the number of findings per round, or a separate `/security-review` for 2.1.0. They only say that the earlier release, 2.0.1, had a clean security review.
