# ADN relay in your .NET backend: plan and prompts

For the SMS Sender page at https://sms.rahimbangla.com. The page keeps the same UI and the same features. Only one thing changes there: the API address in "API settings".

## 1. The problem and the decision

- Your browser console shows "No 'Access-Control-Allow-Origin' header" for `POST https://portal.adnsms.com/api/v1/secure/check-balance`, with status 200. ADN answers, but it does not send the CORS header, so Chrome hides the reply from any web page. Nothing inside the page can fix this.
- ADN accepts calls only from your whitelisted network. A cloud proxy (Cloudflare Workers, Vercel, and similar) has a different IP address, so ADN would refuse it.
- Your myhatbazar .NET backend already sends SMS through ADN from the whitelisted server. So the fix is a small relay inside that backend: the page calls the relay, the relay calls ADN from the whitelisted IP and adds the CORS header.

```
Browser: https://sms.rahimbangla.com   (sender page, unchanged)
   |  POST https://<API_HOST>/sms-relay/<ACCESS_KEY>/api/v1/secure/<endpoint>     (same form body as today)
   v
myhatbazar .NET backend: new relay endpoints
   |  checks: switch on, origin, access key, endpoint name, size, rate
   |  POST https://portal.adnsms.com/api/v1/secure/<endpoint>                     (from the whitelisted server IP)
   v
ADN  ->  the reply goes back unchanged, plus the CORS header for the page
```

What does not change: the page (UI, columns, counting, retry, SMS log, loops), your OTP and order SMS code, the ADN account. The ADN key and secret are still typed in the page and kept in that browser only; the relay passes them on and does not store them.

## 2. Decide these first

| Value | Example | Where it is used |
|---|---|---|
| `<API_HOST>` | the https domain of your .NET API | the address you type into the page |
| Page origin | `https://sms.rahimbangla.com` (scheme + host, no slash at the end) | allowed origin in the relay |
| ADN base address | `https://portal.adnsms.com` | upstream address in the relay (reuse what your SMS code already uses) |
| `<ACCESS_KEY>` | 32 random bytes, URL-safe | last part of the address; the page has no login, so this key is the lock |
| Where it lives | inside the main backend (simplest) | a separate small app on the same server is also fine if you want isolation |

Generate the access key (Linux, macOS, Git Bash):

```
openssl rand -base64 32 | tr '+/' '-_' | tr -d '='
```

PowerShell 7:

```
[Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(32)).TrimEnd('=').Replace('+','-').Replace('/','_')
```

Treat it like a password. Do not put it in git, in `appsettings.json`, or in chat.

## 3. Steps

Run prompts 1 to 4 in your backend repo, in the same Claude Code session, and read the diff after each one. For prompt 2 use plan mode first and approve the plan.

### Step 1. Prompt 1: look first, change nothing

```text
You are working in our .NET 10 backend repo (the myhatbazar.com platform). Do NOT change any file in this step. Read the code and give me a short report. Cite file paths and class names.

Context: we will add a small "ADN SMS relay" to this backend. A static web page at https://sms.rahimbangla.com will call ADN's SMS API through our server. ADN only accepts calls from our whitelisted server IP, and ADN does not send CORS headers, so the browser cannot call ADN directly.

Find and report:
1. How ADN SMS is integrated today: classes and services, the HttpClient registration (named or typed client, base address, handlers, timeouts, proxy settings, and ANY resilience, retry or Polly policy), the configuration keys, and where the ADN secrets come from (appsettings, environment variables, user-secrets, a secret store).
2. Which outbound network path the ADN calls use (direct, proxy, VPN or NAT gateway), so the relay uses the same path and the same whitelisted IP.
3. The startup pipeline: middleware order, CORS setup (policies, defaults), authentication and authorization (is there a global fallback policy that would block an anonymous endpoint?), rate limiting, forwarded headers behind the reverse proxy, request logging (Serilog or HttpLogging: does it log request paths or bodies?), exception handling, health checks.
4. The endpoint style (minimal APIs or controllers), folder and feature structure, naming, options pattern, validation, and how tests are organised (frameworks, WebApplicationFactory use, how external HTTP calls are faked).
5. How the app is deployed (Docker, systemd, IIS, nginx or Caddy in front) and any limits there: maximum body size, timeouts.
6. Anything that already logs or stores the ADN api key or secret, and anything that would make an anonymous POST endpoint risky here.

End with a file-by-file plan for the relay (new files, changed files, config keys, tests) that follows the conventions you found. Keep it under one page.
```

### Step 2. Prompt 2: build the relay and its tests

```text
Build the "ADN SMS relay" in this backend, following the conventions you found in step 1. Do not change the existing ADN SMS code (OTP, order notifications). Never call the real ADN API: not from tests, not from this session. Do not write any secret into a file.

PURPOSE
A static page at https://sms.rahimbangla.com posts form requests to ADN's API through our server. The relay forwards them from our whitelisted IP and adds CORS headers. It must be small, strict, and boring.

ROUTE
POST /sms-relay/{accessKey}/api/v1/secure/{endpoint}
{endpoint} must be exactly one of: check-balance, campaign-status, sms-status, send-sms. Nothing else is forwarded.

CONFIGURATION (options class AdnRelayOptions, section "AdnRelay", validated at startup; if Enabled is true and the values are invalid the app must fail to start with a clear message)
- Enabled (default false). When false, every relay route returns 404.
- UpstreamBaseUrl (https only; default = the base address our existing ADN integration uses).
- AllowedOrigins (string array, example https://sms.rahimbangla.com). Exact, case-sensitive match. At least one.
- AccessKeys (string array, at least one, each at least 32 characters). Two keys may be set so a key can be rotated without downtime. These come from environment variables or a secret store, never from a committed file.
- MaxBodyBytes (default 5242880). A personalised campaign has up to 500 messages; worst case about 2.5 MB after URL-encoding Bangla text.
- SendTimeoutSeconds (default 125, used for send-sms) and OtherTimeoutSeconds (default 35).
- RateLimitPerMinute (default 600) and MaxConcurrent (default 8).

CHECKS, in this order. Nothing reaches ADN until all pass.
1. Enabled is false: 404.
2. Method is not POST and not a CORS preflight OPTIONS: 405 with an Allow header.
3. Origin header missing or not in AllowedOrigins: 403 with JSON {"proxy_error":"..."} and NO CORS headers. Note: ASP.NET Core CORS middleware does not block disallowed origins by itself, it only decides which headers to add. So this check must be real code in the endpoint or an endpoint filter.
4. accessKey does not match any entry of AccessKeys: 404 with the same body as an unknown path. Use a constant-time comparison.
5. endpoint not in the allow-list, or any extra path segment: 404 {"proxy_error":"Not found. Check the address and access key in API settings."}
6. Content-Type is not application/x-www-form-urlencoded (ignore a charset suffix): 415.
7. Body larger than MaxBodyBytes: 413. Check Content-Length first and also bound the actual read (chunked requests have no Content-Length). Kestrel's own default limit is much higher, so enforce ours.
8. Rate or concurrency limit exceeded: 429 with Retry-After. Use the built-in rate limiter on the relay routes only. Partition by the real client IP (check how forwarded headers are configured behind our reverse proxy, otherwise all clients look like one IP).
All responses produced after check 3 passes (including 404, 413, 415, 429, 502, 504) carry CORS headers: Access-Control-Allow-Origin set to the request's origin, and Vary: Origin.

FORWARDING
- Build the upstream URL only from UpstreamBaseUrl + "/api/v1/secure/" + the allow-listed endpoint name. Never from request input. No query string.
- Copy the request body as RAW BYTES. Do NOT parse the form (no Request.Form, no [FromForm]): bodies carry 1,000+ fields (close to ASP.NET's default form field limit of 1,024) and Bangla UTF-8 text that must arrive byte for byte.
- Send Content-Type exactly as received and Accept: application/json. Do not forward any other request header (no Cookie, Authorization, Origin, X-Forwarded-For).
- Use a dedicated named HttpClient on the same network path as the existing ADN calls. NO retry, NO resilience handler, NO Polly: a retried POST sends the SMS twice and costs money. Do not follow redirects (a 3xx from ADN becomes 502). Timeout per endpoint as configured.
- Do not cancel the upstream call when the browser disconnects: ADN may already have accepted the SMS. Let it finish and log the outcome.
- Return the upstream status code, upstream Content-Type and body bytes unchanged. Add Cache-Control: no-store and X-Content-Type-Options: nosniff. Never copy other upstream headers (especially Set-Cookie).
- Connection, DNS or TLS failure: 502 {"proxy_error":"Could not reach ADN"}. Timeout: 504 {"proxy_error":"ADN did not answer in time"}. Both with CORS headers.

AUTHORIZATION
The page has no login, so the relay is anonymous on purpose. Mark it AllowAnonymous and make sure a global fallback authorization policy does not block it. The protection is: switch, origin check, access key, size limit, rate limit.

LOGGING
One structured line per request: endpoint name, upstream status (or failure kind), duration in ms, request size in bytes, origin, client IP. NEVER log: the access key, the request body, api_key, api_secret, the upstream response body, or the raw request path (the path contains the access key). If the app uses request logging middleware (Serilog request logging, HttpLogging, OpenTelemetry HTTP instrumentation), make sure the relay path is excluded or redacted there too. Do not store ADN requests or replies in the database or on disk.

CORS
Create a dedicated named policy for the relay routes only (origins = AllowedOrigins, methods POST and OPTIONS, headers Accept and Content-Type, no credentials, preflight max age one day). Do not change the global or default CORS policy of the app.

TESTS (integration tests with WebApplicationFactory and a fake upstream handler that records calls and returns scripted replies)
1. Happy path for each of the four endpoints: upstream URL, method POST, body bytes identical (include a body with Bangla text and one with 1,200 fields), Content-Type forwarded, status/body/Content-Type returned unchanged, Access-Control-Allow-Origin equals the origin, Cache-Control no-store.
2. Enabled=false: 404, upstream not called.
3. Origin missing, disallowed, and look-alike (https://sms.rahimbangla.com.evil.example): 403, no CORS header, upstream not called.
4. Wrong access key, empty key, key of a different length: 404 with the same body as an unknown path, upstream not called. Both keys of a two-key setup work.
5. Unknown endpoint, extra segment: 404. GET, PUT, DELETE: 405. OPTIONS from the allowed origin: preflight headers; from another origin: none.
6. Wrong Content-Type: 415. Body over the limit: 413, both with Content-Length and chunked.
7. Upstream replies 400 or 500 with JSON or HTML: passed through unchanged and the upstream is called exactly once.
8. Upstream timeout: 504 with CORS headers, called once. Upstream connection error: 502, called once. Upstream 302: 502, not followed.
9. Request Cookie, Authorization and X-Forwarded-For are not forwarded; upstream Set-Cookie is not returned.
10. Rate limit: 429 with Retry-After and CORS headers.
11. Logs: capture logs during a happy-path request that contains a recognisable api_secret; assert that neither the secret, the access key nor the body appears anywhere, and that one line with endpoint and status exists.
12. Startup validation: Enabled=true with no keys, a short key, no origins, or a non-https upstream fails to start.
13. 20 parallel requests are each forwarded once.
14. Existing endpoints do not get CORS headers for https://sms.rahimbangla.com (the global CORS behaviour is unchanged). All existing tests still pass.

Deliver the code and tests, run the full test suite and a Release build, and summarise the files you changed. Do not commit.
```

### Step 3. Prompt 3: configuration, deployment and notes

```text
Add the configuration, deployment settings and documentation for the ADN relay you just built. Do not change the relay code unless you find a bug (tell me if you do).

1. appsettings.json: add an "AdnRelay" section with Enabled=false, UpstreamBaseUrl, AllowedOrigins ["https://sms.rahimbangla.com"], MaxBodyBytes, SendTimeoutSeconds, OtherTimeoutSeconds, RateLimitPerMinute, MaxConcurrent. Do NOT add AccessKeys to any committed file.
2. Add the matching environment variable names (double underscore form: AdnRelay__Enabled, AdnRelay__AllowedOrigins__0, AdnRelay__AccessKeys__0, AdnRelay__AccessKeys__1) to our deployment files in the style we already use (docker-compose, Helm, systemd unit, CI variables). Values stay empty or placeholders.
3. Reverse proxy: if the repo holds nginx, Caddy or IIS settings, adjust them for the relay path: request bodies up to 6 MB, read timeout at least 130 seconds, keep passing the client IP, and do not write the request path of the relay to the access log (the path contains the access key).
4. Write docs/adn-relay.md: what it is, the address format (https://<API_HOST>/sms-relay/<ACCESS_KEY>), the config keys, how to generate and rotate an access key (add a second key, move the page over, remove the old one), a curl test that sends the Origin header, what each status code means, how to switch it off (AdnRelay__Enabled=false and restart), where the logs are and what they contain.
5. Add a short note to the docs that this endpoint lets anyone who has the access key and our allowed origin send SMS from our whitelisted IP if they also have ADN credentials, so the key must be kept secret and rotated if it leaks.
```

### Step 4. Prompt 4: security review of the diff

```text
Review the ADN relay change as a security reviewer. First list findings only, most serious first, each with file and line, the attack or failure, and the fix. Do not edit anything yet. Then wait for me to say which fixes to apply.

Check specifically:
1. Open relay or SSRF: can any request input change the upstream host, scheme, path or query?
2. CORS and origin: any path where a disallowed or missing origin gets its request processed, or receives Access-Control-Allow-Origin. Bypass tricks: different case, trailing slash, "null" origin, look-alike domains.
3. Access key: constant-time comparison; key in logs, traces, metrics, exception messages, health checks; the key inside the URL path showing up in request logging or OpenTelemetry.
4. Header injection and request smuggling: which headers are copied in either direction.
5. Body limits and memory: any unbounded buffering; a chunked body without Content-Length; a very large form.
6. Retries: any resilience, Polly or retry handler anywhere on this HttpClient (a retry sends the SMS twice).
7. Rate limiting: the partition key behind the reverse proxy (is it per client, or all clients as one IP?).
8. Error responses: any leak of upstream details, stack traces, the upstream URL or configuration.
9. Timeouts: relay timeouts against the sender page timeouts (120 s for send-sms, 60 s for a test SMS, 30 s for everything else) and against the reverse proxy timeouts.
10. Anything that would let someone use this endpoint without both the allowed origin and the access key.
```

### Step 5. Roll out (you do this, no prompt)

1. Generate `<ACCESS_KEY>` (section 2). Put it in the production environment as `AdnRelay__AccessKeys__0`, and the page origin as `AdnRelay__AllowedOrigins__0`.
2. Deploy with `AdnRelay__Enabled=false` first. Check that the platform works as before (OTP, orders).
3. Set `AdnRelay__Enabled=true` and restart.
4. Check the server's outgoing IP: run `curl -s https://api.ipify.org` on the server (inside the container if you use Docker). It must be the IP that ADN has whitelisted.
5. Test from your own computer (a leading space keeps the command out of shell history in many shells; or skip this step and use step 6 only):

```
curl -i -X POST "https://<API_HOST>/sms-relay/<ACCESS_KEY>/api/v1/secure/check-balance" -H "Origin: https://sms.rahimbangla.com" -H "Accept: application/json" --data-urlencode "api_key=<ADN_API_KEY>" --data-urlencode "api_secret=<ADN_API_SECRET>"
```

   Expected: `200`, a header `access-control-allow-origin: https://sms.rahimbangla.com`, and ADN's JSON with your balance. The same call without the `Origin` header must give `403`, and with a wrong access key `404`.

### Step 6. Switch the page

Open the sender page, then API settings:

- API address: `https://<API_HOST>/sms-relay/<ACCESS_KEY>`
- API key and API secret: your ADN key and secret, as before
- Press "Test connection". You should see "Connected. Your balance is ... SMS."

### Step 7. First sends

1. One Test SMS to your own number (the page now checks the connection first and refuses to send when it cannot read ADN's reply).
2. A campaign of 3 rows.
3. Then a real campaign. Keep the tab open while it runs.

## 4. What the page sends (for the prompts above)

- Method POST, `Content-Type: application/x-www-form-urlencoded;charset=UTF-8`, header `Accept: application/json`, no cookies, no other headers, so the browser sends no preflight.
- Always `api_key` and `api_secret`, plus:
  - `check-balance`: nothing else.
  - `sms-status`: `sms_uid`. `campaign-status`: `campaign_uid`.
  - `send-sms`, single or OTP: `request_type` (SINGLE_SMS or OTP), `message_type` (TEXT or UNICODE), `mobile`, `message_body`.
  - `send-sms`, bulk: `request_type=GENERAL_CAMPAIGN`, `message_type`, `mobile` (comma separated, up to 1,000), `message_body`, `campaign_title`, `isPromotional` (TEXT only).
  - `send-sms`, personalised: `request_type=MULTIBODY_CAMPAIGN`, `message_type`, `campaign_title`, and `sms[i][mobile]`, `sms[i][message_body]` for up to 500 messages.
- The page reads ADN's JSON (`api_response_code`, `api_response_message`, `error.error_code`). A lost reply or a 5xx that is not ADN's JSON is shown as "Not confirmed", and the page never retries it by itself.
- Timeouts in the page: 120 s for a send in a run, 60 s for a test SMS, 30 s for balance and status checks.

## 5. Troubleshooting

| What you see in the page | Likely cause | What to do |
|---|---|---|
| "is reachable, but it does not let this page ... read its replies (CORS)" | the relay is off, the origin is not allowed, or something in front strips the header | check `AdnRelay__Enabled`, that `AllowedOrigins` is exactly `https://sms.rahimbangla.com`, and that your reverse proxy does not remove or duplicate `Access-Control-*` headers |
| "ADN replied: HTTP 404 ... proxy_error" | wrong access key or address, or the relay is switched off | retype the address from step 6 |
| "ADN replied: 4004 ... IP address is blocked" | the server that runs the relay does not use the whitelisted IP | check the outgoing IP (step 5.4); use the same server or egress as your OTP traffic |
| "ADN replied: 3001 ..." | wrong ADN key or secret typed in the page | retype them |
| "HTTP 413" | body over `MaxBodyBytes` or over the reverse proxy limit | raise both, or use a smaller "Messages per request" in the page |
| "HTTP 429" | rate limit | raise `RateLimitPerMinute`, or raise "Pause between requests" in the page |
| "Not confirmed" after 502 or 504 | the relay could not reach ADN, or ADN did not answer in time | do not resend blindly: use the Check button in the SMS log first |
| a plain HTML 504 or 524 page | the reverse proxy or CDN timeout is shorter than 125 s | raise it for the relay path |

## 6. Optional later: keep the ADN secret out of browsers

```text
Add an optional mode to the ADN relay: AdnRelay:UseServerCredentials (default false). When true, the relay ignores the api_key and api_secret sent by the page and uses the ADN credentials from our existing configuration, so no browser ever holds the ADN secret. (The sender page still needs non-empty key and secret fields; the user types the word "relay" in both.)
Rewrite only those two fields in the URL-encoded body: split on '&' and '=', keep every other byte and the order of all other fields unchanged, replace or add api_key and api_secret, collapse duplicates. Never log them. Tests: the two fields replaced, all other fields byte-identical, duplicate api_key collapsed, a body with 1,200 fields, Bangla text unchanged, and a test that the credentials never appear in logs.
Document that in this mode the access key is the only secret protecting our SMS balance, so it must stay long and be rotated if it leaks.
```

## 7. Good to know

- The campaigns use the same ADN balance as your customer OTP and order SMS. A big campaign can empty it and break OTPs (ADN error 4005). Use a separate ADN account for campaigns if you can, or set a low-balance alert.
- Not used on purpose: cloud proxies (their IP is not whitelisted) and browser flags or extensions that switch CORS off (unsafe).
- Not verified: I have not seen your backend repo or server, so prompt 1 exists to adapt the rest to your code. Nothing here was run against the real ADN API. The page side (clear messages, test SMS safety check) was tested in a browser against a local fake ADN server.
