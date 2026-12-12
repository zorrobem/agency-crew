# Instructions for Claude

## Time zone

Bem works in **Bangkok time (Asia/Bangkok, UTC+7)**. Use it for every schedule, reminder, cron job (`CRON_TZ=Asia/Bangkok`), report date and time shown to Bem. A time given without a zone means Bangkok time. When quoting UTC times from logs, CI or APIs, convert them and keep the UTC value in brackets, e.g. `09:00 ICT (02:00 UTC)`.
This is about scheduling and communication only: do not change how the code stores or processes timestamps (keep UTC or timezone-aware values where the project already uses them).
