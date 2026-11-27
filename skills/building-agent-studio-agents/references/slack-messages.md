# Slack messages that render

## What Slack shows

Most agent answers are posted as Slack `rich_text`, which renders exactly three formats:

| Write | Renders as |
|---|---|
| `**bold**` (two asterisks) | bold |
| `` `code` `` | code |
| `[label](https://…)` | link |

Everything else shows as literal characters: `*single asterisks*`, `_underscores_`, `# headings`, `:emoji_codes:`. Use a bold status word instead of an emoji: emoji may not render reliably.

## Template shape

```
<status word> | <subject> | <the deciding number, with its normal> | <next step>
```

- **Status word first.** A finding is bold: `**Changed**`, `**Broken**`, `**Unknown**`, `**Possible attack**`. A quiet line is plain: `No change`, `Nothing to report`, `Superseded`.
- **At most one bold span per line:** the status word and the one number that decided it. A healthy line has no bold.
- **`code` only for what a person copies:** image tags, alert names, metric names, routes, paths. Not numbers, not service names in prose.
- **Links, never bare ids:** `[<short sha>](https://github.com/<org>/<repo>/commit/<sha>)`, `[#<n>](…/pull/<n>)`, `[<path>:<line>](…/blob/main/<path>#L<line>)`, `[INV-<n>](<the investigation's URL>)`. Build a link only from such a pattern or from a URL a tool returned in this run; with neither, write the plain id.
- **Length:** 1 line when healthy, at most 4 lines for a finding. The working (queries, every number read, why each rule did not fire) goes in a "details" reply only.
- **Plain words:** never the runbook's variable names or step numbers. Say "failed logins", "normal for this hour", "alert threshold".
- Every number has a unit and its comparison: "p95 480 ms, normal 410 ms".

## Example

A finding:

```
**Changed** | `v2.14.0` on production: payments-api degraded
- payments-api p95 **480 ms**, before 240 ms, normal 410 ms | not touched by this deploy
Next: keep watching
```

A quiet line:

```
Nothing to report | failed logins 14 in the hour to 10:00 UTC, normal 5 to 20, alert at 300
```
