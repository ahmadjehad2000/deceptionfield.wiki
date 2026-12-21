# Reports and Usage

This page covers the two things you hand to a client or to billing: the monthly PDF report per client, and the usage export per client and month.

## Monthly reports

The manager makes one PDF report per client and month, under the organization's own name, colour and logo. The workers render last month's report for every client at the start of each month, and any finished month on request. Months are UTC.

### What a report contains

| Section | Content |
|---|---|
| Header | Organization name, client name, month, time generated |
| Incidents | Total, by severity, by resolution, still open; a table of up to ten, highest severity first, then oldest. Counts incidents the manager created in the month |
| Activity | Hits on the client's decoys in the month, a chart of hits per day, and the ten busiest sources with their country, network and whether a blocklist lists them. Reports made before 0.2.4 have no such section |
| Time to acknowledge | Median, 90th percentile, and how many incidents were measured. With none acknowledged it reads "not enough data" |
| Coverage as of the render date | The coverage score and each surface's state, at the moment of rendering, not at the end of the month |
| Fleet as of the render date | Sensors and decoys counted by state, at the moment of rendering |
| Usage | Events, peak sensors, peak decoys, peak canary tokens: the month's row of the usage export. Marked provisional when the month is not complete; "No usage was measured" when the month has no row |
| Recommendations | Sentences from a fixed table |

### Recommendations

A sentence is listed when its condition holds. No text is written freely.

| Key | Listed when |
|---|---|
| `unprotected-surface` | A surface is `unprotected` |
| `silent-sensors` | At least one sensor is `silent` |
| `decoys-need-attention` | At least one decoy is `drifted`, `absent` or `failed` |
| `unacknowledged-incidents` | Any incident of the client, from any month, is `open` and was created more than 24 hours before the render |
| `slow-acknowledge` | The median time to acknowledge is over 4 hours |
| `no-notice-destination` | No organization or client destination appears in the client's delivery health, so nobody receives its incident notices |
| `quiet-month` | No incident was created in the month. The sentence suggests a trip test |

With none listed the section reads "Nothing to recommend this month."

### Report states

| State | Console | Meaning |
|---|---|---|
| `queued` | Queued | Waiting for a worker |
| `rendering` | Rendering | A worker has claimed it |
| `ready` | Ready | The PDF exists and can be downloaded |
| `failed` | Failed | It could not be made. The reason is `Render failed` or `Month not finished`; the cause of a failed render is in the worker's log, never in the report |

| From | Move | To |
|---|---|---|
| `queued` | The worker starts it | `rendering` |
| `rendering` | The render succeeds | `ready` |
| `rendering` | The render fails | `failed` |
| `rendering` | No result after 5 minutes (the worker died) | `queued` |
| `failed` | Someone retries | `queued` |
| `ready` | Someone regenerates | `queued` |

No other move exists.

### Using reports in the console

The Reports section of the client page lists the client's reports, newest month first: month, state, who requested it (Scheduled for the worker's own) and when it was rendered. While a report is queued or rendering, the list refreshes every 5 seconds.

| Control | Shown on | Who |
|---|---|---|
| **Download** | A ready report | Everyone who can see the client, the portal included |
| **Request report** (a choice of the last 12 finished months) | The section | An organization administrator or the client's admin |
| **Retry** | A failed report | The same |
| **Regenerate** | A ready report | The same |

- Regenerate removes the current PDF at once; there is nothing to download until the new one is ready.
- Refused: a month that has not ended, and a month that ended before the client was added.
- Requests and regenerations are audited as `report.request` and `report.regenerate`. Scheduled reports are not audited.

### Scheduling

Every minute the worker:

1. Queues last month's report for every client that is not archived and existed before that month ended, if the client has none for it yet.
2. Puts back in the queue any report left `rendering` for more than 5 minutes.
3. Renders up to three queued reports, oldest first.

So at most three reports are rendered per minute, and an installation with many clients takes some minutes on the 1st.

### Branding (white label)

| Setting | Effect on the report |
|---|---|
| Display name | The header text and the PDF's author. Without one, the organization's name is used and the footer names Deceptionfield. With one, the product's name does not appear anywhere |
| Primary colour | The header band and the section headings. Only `#rrggbb` is used; otherwise a dark grey |
| Logo | A PNG, drawn left of the name. A logo that cannot be decoded is left out |

Set branding in the setup wizard or with `PATCH /api/v1/org`; see [Organization, Clients and Sites](Organization-Clients-and-Sites).

**Fonts.** By default the report uses the built-in Helvetica, which draws Latin-1 text. For other scripts, an MSSP admin uploads a TrueType font in **Settings, Reports** (or the host sets `report_font` in `manager.toml`). Any character the active font cannot draw is replaced with `?`.

### Email

Scheduled reports can be emailed to the client as a PDF.

1. An MSSP admin names an enabled organization email destination in **Settings, Reports, Email reports through**.
2. A client admin or an MSSP admin lists up to ten addresses under **Reports, Email** on the client page (audited as `client.report_recipients.set`).

Each scheduled report then goes to those addresses through that destination's server within a minute of being rendered: a short note with the PDF's SHA-256, and the PDF attached as `CLIENT-YYYY-MM.pdf`. Each report is sent once; the list shows when, or why a send failed (for example `SMTP recipients refused`). A failed send is not retried: the report stays downloadable. Reports someone requested or regenerated are not emailed, and a scheduled report not sent within 7 days of rendering is not sent at all.

### Reports with an AI narrative

When the organization has an AI provider and the client has opted in, a report may open with one paragraph written from the report's figures (counts only; no name is sent). The PDF prints it under `Summary` and says an AI model wrote it. Such a report is rendered by the `ai-worker`; if none runs, the worker renders it without the paragraph after 10 minutes. A report never fails on it. See [AI Summaries](AI-Summaries).

### From the host

```sh
deceptionfield report --client acme --month 2026-11 [--out report.pdf]
```

This renders a finished month at once and writes the PDF, without an AI narrative. It stores nothing: no report appears in the console and no existing report changes. See [Command-Line Reference](Command-Line-Reference).

### How a report counts

- **Incidents.** A report counts the incidents stored when it is rendered. Keep retention at a month or longer so that a monthly report covers the whole month.
- **Coverage and fleet** describe the moment of rendering. A regenerated report shows today's.
- **Delivery.** The PDF is downloaded from the console, and scheduled reports can be emailed (below).
- **Scope.** One report per client per month. Reports per site are on the [Roadmap](Roadmap).

## Usage metering

The manager records what each client used on each day and exports it per month, as JSON or CSV. The export is meant for billing: it holds counts only, no prices and no invoices.

### What is measured

One row per client and UTC day:

| Count | What it is |
|---|---|
| `events` | Observations of the client's sites that the manager accepted during the day, by when the manager stored them |
| `sensors` | The client's sensors, not retired, whose last report fell in the day |
| `decoys` | The listeners and decoy files in those sensors' last reports |
| `tokens` | Canary tokens that were enabled at some time in the day |

The worker measures once a minute. A count is only ever raised while its day is open, so `sensors`, `decoys` and `tokens` are peaks for the day, and retention removing observations does not lower `events`.

A day closes five minutes after midnight UTC and is never changed afterwards. Retention does not touch these rows.

### The monthly export

| Column | Meaning |
|---|---|
| `client` | The client's slug |
| `client_name` | The client's name |
| `month` | `YYYY-MM` |
| `events` | The sum of the month's days |
| `peak_sensors` | The highest day of the month |
| `peak_decoys` | The highest day of the month |
| `peak_tokens` | The highest day of the month |
| `complete` | `true` when every day of the month has a closed row. The row can then no longer change |
| `ai_calls` | Calls made to an AI provider for the client in the month; 0 without AI |
| `ai_tokens` | Their tokens, in and out; 0 without AI |

Rows are ordered by month, then client. A range covers at most 36 months.

### Where to get it

| Where | How |
|---|---|
| Console | Usage in the header (`/app/usage`): a table for a range of months chosen from the last 24, opening on the last three finished months. Download CSV fetches the same range. A month that is not yet complete is marked Provisional |
| API | `GET /api/v1/usage?from=YYYY-MM&to=YYYY-MM` (JSON) and `GET /api/v1/usage.csv`; both take an optional `client` |
| Host | `deceptionfield usage export --from 2026-11 --to 2026-12 [--client acme] [--out usage.csv]`. It writes every client's rows, archived clients included |

**Who can read it.** An organization administrator or analyst gets every client. A client admin gets their own clients. A client viewer (the portal) gets 403.

**Spreadsheet safety.** In the CSV, a text cell that starts with `=`, `+`, `-`, `@`, a tab or a carriage return is prefixed with `'`, so a spreadsheet treats it as text, never as a formula. Strip the prefix if you load the file into another program.

### How metering counts

- **Metering starts the first minute the worker runs.** Usage is counted from then on.
- **A client's first month stays incomplete**, because the days before the worker first saw it have no row.
- **Days the worker missed** are created and closed late from what is still stored. At most 62 days are filled back.
- **`worker --once` meters once.** It runs the per-minute work a single time after its deliveries, scheduled reports included, so a cron job of it keeps metering current.
- An archived client gets no new days. The host command exports its existing rows; the API and the console list only clients that are not archived.

## See also

- [Monitoring and Client Portal](Monitoring-and-Client-Portal)
- [AI Summaries](AI-Summaries)
- [Command-Line Reference](Command-Line-Reference)
- Repository docs: [reports.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/reports.md), [usage-metering.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/usage-metering.md)
