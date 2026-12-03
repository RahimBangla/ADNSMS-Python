# ADN SMS Sender (browser app)

Single self-contained file, `ADN-SMS-Sender.html`. Open it in Chrome or Edge (double-click, or host it on your own server). Nothing is installed and nothing is uploaded anywhere except the SMS requests the person sends to their own ADNsms API address.

Footer credit: "Developed by Abdur Rahim (https://rahimbangla.github.io)".

## What it does
- **Upload** CSV, TSV, TXT, XLSX, XLSM, XLSB, XLS, ODS (several files at once, drag and drop, or paste). Several files can be merged by column name.
- **Dynamic columns**: every column of the file becomes a variable. The message uses `{{Column Name}}` (case-insensitive, Bangla column names work). The number column is detected automatically and can be changed.
- **Number cleanup** to 11-digit local form `01XXXXXXXXX`: removes +88 / 88 / 880 / 00, adds a missing leading 0 to 10-digit numbers, reads Bangla digits, flags duplicates.
- **Bangladesh mobile number check**: a number is valid only as `01` + a digit from 3 to 9 + 8 more digits. The operator is read from the prefix and shown in its own column, with filter chips and counts: GP (013, 017), Banglalink (014, 019), Robi (016, 018), Teletalk (015). 010 and 012 are not used by any mobile operator and 011 belonged to Citycell, which has closed, so these three are marked invalid with the reason. Invalid rows are skipped, never sent. If BTRC ever allocates 010 or 012, the prefix list in the code needs updating.
- **SMS count with dynamic values**: counted per row after the values are filled in (TEXT 160/153, UNICODE 70/67, extension characters count 2, Bangla switches to UNICODE automatically). Totals and a histogram are shown. ADN's own count is final.
- **Limits** from the ADN doc: 900 characters (750 for Banglalink 014/019), 500 for UNICODE. Rows over the limit are skipped, not cut.
- **Send methods**: personalised campaign (MULTIBODY_CAMPAIGN, up to 500 per request), bulk same-text campaign (GENERAL_CAMPAIGN, up to 1000, isPromotional only for TEXT), single SMS and OTP (one by one in a loop). Test SMS to one number, balance check, campaign and SMS status checks, Excel report.
- **Storage**: uploaded rows, message text, send status and the SMS log are cached in IndexedDB (survive reload). API address, key and secret and the send options are stored in localStorage.

## Different messages from XLSX columns
- **One message per value of a column**: choose a column (for example Plan, Status, Branch). Each value gets its own message text. Rows whose value has no message of its own use the default message. The per-value messages are saved with the session and used when sending.
- **Formatting options inside a variable**: `{{Column|option}}` or `{{Column|option:argument}}`, several can be chained. Available: `upper`, `lower`, `title`, `first` (first word), `left:N`, `right:N`, `number[:N]` (thousand separators), `lakh[:N]` (lakh/crore grouping), `round[:N]`, `date:FORMAT` (tokens DD, MM, YYYY, YY, MMM, MMMM, for example `{{Due Date|date:DD MMM YYYY}}`), `default:TEXT` (used when the cell is empty), `bn` (Bangla digits), `en` (English digits).
- **Built-in variables**: `{{_number}}` (cleaned number), `{{_operator}}`, `{{_row}}` (row number in the file), `{{_today}}`.

## SMS log and retry
- **Every SMS result is stored permanently** in the browser (IndexedDB, up to 100,000 entries): number, operator, message text, SMS count, result (Success / Failed / Not confirmed), ADN error code and reason, how it was sent, try number, time.
- **Tabs** All / Success / Failed / Not confirmed with live counts, search (number, message text, reason or an exact ADN code such as 5001), period filter (today, 7 days, 30 days, all), paging, Excel export. On a phone the table switches to cards.
- **Failed and Not confirmed lists show only what is still open.** An entry leaves the list when a later try for the same row is accepted, or when the person presses Dismiss.
- **Retry failed**: "Retry N failed" sends only the rows ADN refused. Rows refused with 2001 (invalid number) or 2002 (invalid message length) would be refused again, so they are left out unless "Send those anyway" is ticked. Each failed entry also has its own Retry button.
- **Resend not confirmed**: an SMS with no clear answer from ADN may already have been delivered, so it is never retried automatically. "Resend N not confirmed" needs a tick in a confirmation box, and each entry has a Check button that asks ADN for the status of that SMS first.
- A retry still works after "Clear data" or a reload, because the message is rebuilt from the log entry when the row is gone. Clear data keeps the message, API settings and SMS log.

## Single SMS and OTP as a loop
Single SMS and OTP always went out as one request per number. The loop is now explicit and controllable:
- A live line shows "SMS X of N to number" while it runs, with a Stop button.
- **Pause between requests** (default 300 ms).
- **If ADN refuses an SMS**: skip it and go on (default) or stop the loop.
- **Extra tries for a refused SMS**: 0 to 3 (default none), after a 2 second wait, only for temporary errors. 2001 and 2002 are never retried.
- Every SMS is written to the SMS log as soon as ADN answers, so closing the tab loses nothing already sent.
- The loop always stops on an error that would repeat for every SMS: wrong API key or secret (3001), client, mask or API disabled, blocked IP, account not configured, not enough balance (4001 to 4006), or a request ADN rejects as a whole (2003 invalid parameter, 2004 too many recipients, 2005 invalid message type). It also stops on any lost or unreadable reply, because that SMS may already have gone out.

## Things to know
- The **API address is not preset**. The person types the API domain from their ADN account or API guide in "API settings", then uses "Test connection" (it only checks the balance, sends no SMS).
- The page calls ADN straight from the browser, so the ADN server must allow browser requests (CORS). Requests are simple form posts (no preflight). If CORS is blocked, "Test connection" fails with a clear message; the fix is a small proxy on the person's own server and putting its address in API settings.
- **The operator is only an indication.** Since mobile number portability (October 2018) a customer can change operator and keep the number, so the prefix no longer guarantees the operator. The operator column is for orientation and filtering; ADN decides the actual routing. Prefix 016 is shown as Robi (Airtel merged into Robi in 2016).
- A reply that never arrives (network drop, timeout, unreadable reply) is shown as **Not confirmed**, never as failed or not sent, because the SMS may already have gone out. The run stops, nothing is retried automatically, and resending needs a tick in a confirmation box. Rows that were mid-send when the tab closed come back as Not confirmed.
- Keep the tab open while sending. A long run only continues while the page is open and the computer is awake.
- The API secret is kept as plain text in this browser's localStorage. Not for shared computers.
- Browser storage on `file://` is reliable in Chrome and Edge; Safari may refuse IndexedDB there (the page shows a notice and still works). Hosting it on the person's own https site is more reliable.
- The Excel exports (report and SMS log) keep leading zeros in numbers by writing every cell as text, except the count and code columns, which are numbers.

## How it was tested
Driven in headless Chrome against a fake ADN server (never the live API): all file formats, number cleanup and operator cases, SMS count boundaries, every send method and request shape, ADN error codes (fatal stop vs continue), invalid numbers returned by ADN, dropped connections, CORS-blocked replies, pause/stop, reload mid-send, IndexedDB restore and upgrade from the first database version, per-value messages and message options, SMS log (counts, search, period, export, reload, clear), every retry path (all failed, single entry, dismiss, not-confirmed with confirmation, 2001/2002 guard, retry after Clear data), the single/OTP loop (live line, wait, skip/stop, extra tries, lost reply and fatal code stop), 60,000-row files, layouts at desktop and phone width and in dark mode. About 350 checks pass. At 60,000 rows a full send took about 22 s against the fake server and the SMS log exported to Excel in about 5 s. It has **not** been run against the real ADN API.

Bugs found and fixed while testing: the review window printed raw text instead of the summary; a message edited a moment before pressing Send could go out with the older text; a retry from the log was blocked after Clear data; a 60,000-row log export was 42 MB until compression was switched on (now about 12 MB).

## Build notes
Plain HTML, CSS and JavaScript (no framework) plus SheetJS xlsx 0.18.5 (core build) inlined for Excel files. The app code sits in the last `<script>` block of the HTML and is readable. Database name `adn-sms-sender`, version 2 (stores: rows, meta, logs, smslog). localStorage keys: `adnsms.config.v1` (API settings), `adnsms.prefs.v1` (send options).
