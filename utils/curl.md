---
aliases:
- curl cheatsheet
- curl command
- HTTP client
- libcurl CLI
tags:
  - linux
  - cli
  - curl
  - http
  - networking
  - cheatsheet
---

# curl: HTTP requests from the command line

> `curl` transfers URLs; for HTTP it gives you explicit control over method, headers, body, redirects, cookies, TLS and retries

## 1. Request anatomy

```text
curl [options] URL...
```

`curl` prints the response body to stdout by default. Options and URLs can be mixed; each `-o`, `-d` and `-H` generally applies to the next URL or accumulates for the command. For HTTP, the default method is GET unless options imply another method:

- `-d` sends a body and switches to POST unless `-X` overrides it;
- `-I` sends HEAD;
- `-T` uploads a file with PUT;
- `-G` keeps GET and appends `--data` values as query parameters.

```mermaid
sequenceDiagram
  participant u as user
  participant c as curl
  participant s as server
  u->>c: options + URL
  c->>c: parse URL, headers, body, TLS, proxy
  c->>s: TCP/TLS + HTTP request
  s-->>c: status, headers, body
  c->>c: follow -L? cookies? retry?
  c-->>u: body / -o file / -w format
```

## 2. Methods, bodies and headers

| Need | Command |
|---|---|
| GET | `curl https://example.com/api/items` |
| GET with query params | `curl -G --data-urlencode 'q=hello world' https://example.com/search` |
| POST JSON | `curl -X POST -H 'Content-Type: application/json' -d '{"name":"Ada"}' https://example.com/users` |
| POST raw JSON | `curl --json '{"name":"Ada"}' https://example.com/users` |
| POST form fields | `curl -d 'user=ada' -d 'role=admin' https://example.com/login` |
| Multipart file upload | `curl -F 'file=@report.pdf' -F 'comment=quarterly' https://example.com/upload` |
| Upload raw file with PUT | `curl -T file.bin https://example.com/files/file.bin` |
| Custom method | `curl -X DELETE https://example.com/items/42` |
| Add header | `curl -H 'Accept: application/json' -H 'X-Request-Id: 123' URL` |

`--json` is a shortcut for sending JSON data with `Content-Type: application/json` and `Accept: application/json` headers (curl 7.82+). `-d` strips newlines from `@file` data? Prefer `--data-binary @file` when exact bytes matter. For form fields containing `@` or `<`, use `--form-string name=value` to prevent curl from interpreting the value as a file reference; this is important when the value is untrusted.

Headers can be removed with a trailing semicolon: `-H 'Expect:'` disables the `Expect` header. Multiple `-H` options are allowed.

## 3. Output and inspection

| Option | Effect |
|---|---|
| `-o FILE` | Write body to a file |
| `-O` | Save using the URL's last path segment as filename |
| `-i` | Include response headers in output |
| `-I` | Show response headers only (HEAD request) |
| `-D FILE` | Write response headers to a file |
| `-s` | Silent: no progress meter or errors |
| `-S` | With `-s`, still show errors |
| `-v` | Verbose request/response details to stderr |
| `-f` | Fail on HTTP errors 400+ instead of printing the error body |
| `-w FORMAT` | Print timing/status information after the transfer |
| `-L` | Follow 3xx redirects |
| `--compressed` | Request and decode compressed responses |
| `--http1.1`, `--http2` | Force HTTP version when needed |

Useful `-w` fields: `%{http_code}`, `%{content_type}`, `%{size_download}`, `%{time_total}`, `%{time_connect}`, `%{time_starttransfer}`, `%{num_redirects}`, `%{url_effective}`. A practical pattern:

```bash
curl -sS -o body.json -w 'status=%{http_code} time=%{time_total}s size=%{size_download}\n' \
  https://example.com/api/items
```

`-f` is a double-edged sword: it makes HTTP 4xx/5xx an error, but `--fail` suppresses writing the error body; use `--fail-with-body` if you need both the failure status and the response body. Scripts should check curl's exit status, not only parse stdout.

## 4. Redirects, cookies and auth

```bash
# follow redirects, keeping headers from the final response
curl -sSL -D headers.txt https://example.com/old

# save cookies, then send them back
curl -sS -c cookies.txt -b cookies.txt https://example.com/login

# basic auth; prefer a netrc file or prompt over shell history
curl -sS -u 'user:password' https://example.com/private
curl -sS --netrc-file ~/.netrc https://example.com/private

# bearer token from an environment variable
curl -sS -H "Authorization: Bearer $API_TOKEN" https://example.com/api/me
```

`-L` follows redirects; by default curl may restrict forwarding credentials to different hosts. `--location-trusted` is the explicit option to trust the new host with credentials — use it carefully. `-b` sends a cookie, `-c` writes the cookie jar after the request. Avoid putting secrets directly in command lines because they appear in process listings and shell history; use environment variables, headers from a file, or `--netrc-file` with restrictive permissions.

## 5. Multipart uploads

```bash
# upload a file with an explicit filename and content type
curl -sS -F 'file=@photo.jpg;type=image/jpeg;filename=photo.jpg' \
  -F 'description=avatar' https://example.com/upload

# form field with an @ in its value: use --form-string
curl -sS -F 'email=user@example.com' --form-string 'handle=@literal' \
  https://example.com/profile

# send JSON as a file
curl -sS --json @payload.json https://example.com/api/items
```

`-F name=@file` reads file content; `-F name=<file` reads file content as a field value. `-F` encodes multipart boundaries correctly. Do not hand-build multipart bodies or try to set `Content-Type: multipart/form-data` yourself; let curl set the boundary.

## 6. Retries, timeouts and failures

```bash
# retry transient failures, with a cap on total time
curl -sS --retry 3 --retry-delay 2 --retry-connrefused \
  --connect-timeout 5 --max-time 30 https://example.com/health

# keep response body and still get a nonzero exit code on HTTP errors
curl -sS --fail-with-body -o response.json -w '%{http_code}\n' URL
```

| Option | Effect |
|---|---|
| `--connect-timeout SECONDS` | Limit connection setup time |
| `--max-time SECONDS` | Limit the whole transfer |
| `--retry N` | Retry transient errors (timeouts, 5xx/429 by default) |
| `--retry-delay SECONDS` | Delay between retries; default uses exponential backoff |
| `--retry-connrefused` | Also retry connection refused |
| `--retry-all-errors` | Retry all errors; can hide permanent failures |
| `--fail`, `-f` | Nonzero exit on HTTP 4xx/5xx |
| `--fail-with-body` | Same, but keep the response body |
| `--retry-max-time SECONDS` | Total time budget for retries |

Retries should be limited for non-idempotent requests. `POST` requests are not safe to retry blindly unless the server supports idempotency keys; `GET`, `HEAD`, `PUT` and `DELETE` are usually safer.

## 7. Proxies, certificates and TLS

```bash
# explicit HTTP proxy
curl -x http://proxy.example:3128 https://example.com

# use an explicit CA bundle for a private CA
curl --cacert /etc/ssl/private/ca.pem https://internal.example

# client certificate
curl --cert client.crt --key client.key https://internal.example

# inspect TLS details with verbose output
curl -v https://example.com 2>&1 | grep -E 'SSL|TLS|subject|issuer'
```

Environment variables `http_proxy`, `https_proxy` and `no_proxy` are read by curl; use `--noproxy` to bypass a proxy for chosen hosts. For testing self-signed endpoints only, `-k`/`--insecure` disables verification — never use it in production automation. Prefer installing the CA or passing `--cacert`.

## 8. URL globbing and config files

```bash
# several URLs in one invocation; quotes protect [] and {} from the shell
curl -sS -O "https://example.com/file[1-3].txt"
curl -sS -O "https://example.com/{a,b}.json"

# read options from a config file (one option per line)
curl -K curl.conf https://example.com/api
```

Globbing is convenient but shell expansion can happen first; quote the URL. Use `--globoff` to disable curl's globbing when literal brackets appear in a URL. Config files keep secrets and repetitive headers out of shell history; protect their permissions.

## 9. Pitfalls

- **`-d` implies POST:** adding `-d` to a URL changes the method. Use `-G` with `--data-urlencode` for GET query parameters.
- **`-X POST` with no body:** not the same as `-d ''`; some servers treat an empty POST differently. Use `--data ''` when an empty body is required.
- **`-s` hides errors:** pair with `-S` or check the exit status; silence alone can make failures look like empty responses.
- **`--fail` discards error bodies:** use `--fail-with-body` when the server's error JSON matters.
- **Redirects and credentials:** `-L` does not blindly forward Authorization headers to other hosts; use `--location-trusted` only when intended.
- **Secrets on the command line:** `-u user:pass` and tokens in `-H` are visible in process listings; use env vars, `--netrc-file`, or a config file with safe permissions.
- **`@` in form values:** `-F 'x=@value'` reads a file; use `--form-string` for literal values.
- **Hand-built multipart bodies:** let `-F` set the boundary and content type.
- **Retrying non-idempotent requests:** retries can duplicate side effects; use idempotency keys or restrict retries by method.
- **TLS verification disabled:** `-k` in production hides MITM and misconfiguration; fix the CA chain instead.

## Sources

- `man 1 curl` — curl 8.23.0: URL syntax, `-d`/`--data`, `--json`, `-F`/`--form-string`, `-L`, `-f`/`--fail-with-body`, `--retry`, `-w`/`--write-out`, proxy and TLS options.
- `curl --version` — `curl 8.23.0` with OpenSSL 4.1.0.
- `man 1 xargs` — safe batch patterns when combining curl with file lists.

## Related

- [[ssh]] — secure remote access and tunneling for private endpoints
- [[ip]] — local interface and route diagnostics when requests fail
- [[ss]] — inspect local sockets and listeners during transfers
- [[grep]] — filter response bodies and logs in pipelines
- [[fd_and_poll]] — non-blocking I/O and event loops for clients
- [[netfilter_conntrack_queue]] — kernel-side connection tracking and queueing
