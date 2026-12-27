# Routine log

Append only. A run first writes one line, `<date> <time> started: daily` (or `weekly`), so a run that broke off can be seen. Then one entry per run: date, start and end time, the preflight result in one line, the state of every item (`done` / `nothing` / `not read`), the sync results, counts, errors. A past entry is never edited.
