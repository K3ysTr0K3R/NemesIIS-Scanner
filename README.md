# NemesIIS-Scanner

**ASP.NET fingerprinting and CVE-2026-142748 detection written in Go.**

NemesIIS-Scanner is a concurrent scanner designed to identify ASP.NET deployments and detect potential exposure to CVE-2026-142748 (NemesIIS).

It combines HTTP-based ASP.NET fingerprinting with an active, marker-based vulnerability check. Detection results include supporting evidence, confidence scores and structured output.

## Features

- **ASP.NET fingerprinting** — identifies ASP.NET deployments through HTTP headers, cookies, response bodies and common handler paths.
- **NemesIIS detection** — checks for CVE-2026-142748 using a generated response marker.
- **Three scan modes** — ASP.NET fingerprinting, direct NemesIIS testing and combined scanning.
- **Concurrent scanning** — configurable worker count for scanning multiple targets.
- **Flexible target input** — supports individual hosts, URLs, CIDR ranges, IPv4 ranges and target files.
- **Weighted detection** — assigns confidence weights to fingerprint evidence.
- **Retry handling** — retries selected transient connection failures.
- **Rate limiting and jitter** — configurable request delays.
- **Proxy support** — supports HTTP and HTTPS proxies.
- **User-Agent rotation** — optional rotation between predefined User-Agent strings.
- **TLS configuration** — optional certificate verification.
- **JSONL export** — saves structured scan records.
- **URL export** — saves identified endpoints to a separate file.
- **Graceful interruption** — handles termination signals and preserves partial results.

## Scan modes

| Mode | Description |
|---|---|
| `aspnet` | ASP.NET fingerprinting only. |
| `nemesiis` | Direct CVE-2026-142748 detection. |
| `full` | ASP.NET fingerprinting followed by NemesIIS detection. |

The default mode is `full`.

In full mode, NemesIIS testing is performed after ASP.NET fingerprinting identifies a deployment. The `-force-nemesiis` option bypasses this requirement.

## Detection methodology

### 1. ASP.NET fingerprinting

The scanner checks several HTTP characteristics to identify ASP.NET deployments.

**HTTP headers**
- `X-AspNet-Version`
- `X-AspNetMvc-Version`
- `X-Powered-By`
- `Server`

**Cookies**
- `ASP.NET_SessionId`
- ASP.NET authentication cookies.

**Response body**
- `__VIEWSTATE`
- `__VIEWSTATEGENERATOR`
- `__EVENTVALIDATION`
- `__RequestVerificationToken`
- ASP.NET runtime error pages.
- .NET Framework error signatures.

**HTTP paths**
- `/`
- Randomly generated `.aspx` paths.
- `/trace.axd`
- `/elmah.axd`
- `/web.config`
- `/aspnet_client/`

Each identified fingerprint contributes a weighted score. The scanner combines the evidence, caps the result at 100 and compares it against the configured confidence threshold.

The default threshold is 60%.

### 2. NemesIIS detection

The scanner performs an active HTTP test against the target using a crafted request.

It generates a unique random marker and tests a collection of WinSxS path candidates.

The request attempts to trigger the relevant ASP.NET processing behaviour and append the generated marker to an HTTP response header.

The scanner checks the response for the `X-Marker` header containing that generated value.

A matching marker is treated as a positive NemesIIS detection.

The check does not attempt to execute operating-system commands.

## Requirements

- Go installed.
- Network connectivity to the targets.
- Go module dependency: `golang.org/x/sync`.

## Installation

Clone the repository:

```bash
git clone https://github.com/K3ysTr0K3R/NemesIIS-Scanner.git
cd NemesIIS-Scanner
```

Download dependencies:

```bash
go mod download
```

Build the scanner:

```bash
go build -o nemesiis-scanner nemesiis.go
```

Run it:

```bash
./nemesiis-scanner -h
```

## Usage

### ASP.NET fingerprinting

```bash
./nemesiis-scanner -mode aspnet 192.0.2.10
```

### Direct NemesIIS detection

```bash
./nemesiis-scanner -mode nemesiis 192.0.2.10
```

### Combined scanning

```bash
./nemesiis-scanner -mode full 192.0.2.10
```

### Force NemesIIS testing

Run the NemesIIS check even when ASP.NET fingerprinting has not confirmed the deployment:

```bash
./nemesiis-scanner -mode full -force-nemesiis 192.0.2.10
```

### Multiple targets

```bash
./nemesiis-scanner -t 50 -mode full 192.0.2.10 192.0.2.11
```

### Target file

```bash
./nemesiis-scanner -mode full -f targets.txt
```

The target file supports one target per line and ignores blank lines and lines beginning with `#`.

### Verbose detection evidence

```bash
./nemesiis-scanner -mode full -v 192.0.2.10
```

Verbose mode displays individual fingerprint evidence and additional NemesIIS detection details.

### URL output

```bash
./nemesiis-scanner -mode full -o urls.txt 192.0.2.10
```

### JSONL output

```bash
./nemesiis-scanner -mode full -json results.jsonl 192.0.2.10
```

### Combined output

```bash
./nemesiis-scanner -mode full -v -o urls.txt -json results.jsonl -f targets.txt
```

### Configure concurrency and timeouts

```bash
./nemesiis-scanner -mode full -t 50 -timeout 3s -retries 2 -f targets.txt
```

### Configure request delays

```bash
./nemesiis-scanner -mode full -t 20 -rate 500ms -jitter 200ms -f targets.txt
```

### Use a proxy

```bash
./nemesiis-scanner -mode full -proxy http://127.0.0.1:8080 192.0.2.10
```

### Enable TLS certificate verification

```bash
./nemesiis-scanner -mode full -verify-tls 192.0.2.10
```

**Important:** Place command-line options before positional targets. Go's standard flag parser stops processing options after the first positional argument.

## Target formats

The scanner accepts individual hosts, URLs, CIDR ranges, IPv4 ranges and input files.

Examples:

```text
192.0.2.10
example.com
http://example.com
https://example.com
https://example.com:8443
192.0.2.0/28
192.0.2.10-192.0.2.25
```

When a URL is supplied, the scanner uses its scheme, hostname and port. URL paths and query parameters are not retained.

Bare hostnames and IP addresses are tested over HTTP and HTTPS using their default ports.

## Command-line options

| Option | Default | Description |
|---|---|---|
| `-mode` | `full` | Scan mode: `aspnet`, `nemesiis` or `full`. |
| `-t` | `100` | Concurrent target scans. |
| `-timeout` | `2s` | Per-request timeout. |
| `-retries` | `1` | Retry attempts on selected transient failures. |
| `-retry-base` | `300ms` | Initial retry delay. |
| `-jitter` | `0` | Maximum random delay per request. |
| `-rate` | `0` | Configured request interval per host. |
| `-rotate-ua` | `false` | Rotate User-Agent headers. |
| `-proxy` | — | HTTP or HTTPS proxy URL. |
| `-verify-tls` | `false` | Enable TLS certificate verification. |
| `-o` | — | Output file for identified URLs. |
| `-json` | — | JSONL output file. |
| `-v` | `false` | Enable verbose detection evidence. |
| `-quiet` | `false` | Suppress the startup banner and logger output. |
| `-no-color` | `false` | Disable ANSI colours. |
| `-min-confidence` | `60` | Minimum ASP.NET confidence score. |
| `-force-nemesiis` | `false` | Run NemesIIS testing without ASP.NET confirmation in full mode. |
| `-f` | — | Read targets from a file. |

## Output

The scanner provides several types of information during execution.

**ASP.NET detection**

```text
[+] ASP.NET https://192.0.2.10 (confidence 85%)
```

**NemesIIS detection**

```text
[!] VULNERABLE https://192.0.2.10 (CVE-2026-142748)
```

With verbose mode enabled, additional evidence can include:

- Fingerprint source.
- Matched header, cookie or response signature.
- Evidence weight.
- Detected WinSxS candidate.
- Generated response marker.
- Number of detection attempts.

### JSONL records

Structured results include:

| Field | Description |
|---|---|
| `time` | Scan timestamp in UTC. |
| `host` | Target hostname or IP address. |
| `url` | Identified endpoint, when available. |
| `scheme` | HTTP or HTTPS. |
| `port` | Detected endpoint port. |
| `aspnet` | ASP.NET fingerprinting results. |
| `nemesiis` | NemesIIS detection results. |
| `duration_ms` | Target scan duration in milliseconds. |

The JSONL output includes a record for each processed target, including targets without positive detections.

## Important notes

- ASP.NET fingerprinting does not independently confirm CVE-2026-142748.
- A negative detection is not proof that a system is patched.
- Fingerprinting results depend on exposed application characteristics and available HTTP responses.
- NemesIIS detection actively sends crafted HTTP requests to the target.
- Detection coverage depends on the WinSxS candidates included in the scanner.
- TLS certificate verification is disabled by default. Use `-verify-tls` to enable it.
- Large CIDR ranges can generate substantial numbers of targets and requests.

## Disclaimer

This tool is intended for security research and authorised vulnerability assessments.

Only scan systems you own or have explicit permission to test. You are responsible for how you use this software.
