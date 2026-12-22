# Web Shell Attack: PCAP Incident Analysis (BTLO) 

Network forensics investigation of a packet capture from the Blue Team Labs Online (BTLO) challenge **Network Analysis – Web Shell**. The capture shows an internal host scanning another internal host, abusing a file upload to plant a PHP web shell, running commands through it, and opening a reverse shell.

> **Disclaimer:** For educational and defensive purposes only. This repository contains analysis and screenshots only. It contains no malware samples and no working payloads. It is not affiliated with Blue Team Labs Online.

| | |
|---|---|
| **Analyst** | Khan Awais |
| **Analysis type** | Network traffic analysis (PCAP) |
| **Tools** | Wireshark; Gobuster 3.0.1 and sqlmap 1.4.7 identified as the attacker's tools |
| **Full report** | [`Report/NETWORK_ANALYSIS_-_WEBSHELL_FULL_REPORT.docx`](Report/NETWORK_ANALYSIS_-_WEBSHELL_FULL_REPORT.docx) |
| **IOCs** | [`iocs/iocs.csv`](iocs/iocs.csv) |

## Key findings

| Question | Answer |
|---|---|
| Scanning host | 10.251.96.4 |
| Target | 10.251.96.5 (Apache/2.4.29, Ubuntu) |
| Scan type and range | TCP SYN (half-open), ports 1–1024 |
| Open ports seen | 80 (web) and 22 returned SYN-ACK |
| Recon tools | Gobuster 3.0.1, sqlmap 1.4.7 |
| Page the upload came from | `editprofile.php` (upload handled by `upload.php`) |
| Web shell | `dbfunctions.php`, stored in `/uploads/` |
| Command parameter | `cmd` |
| First command | `id` |
| Reverse shell | Python payload to 10.251.96.4:4422 launching `/bin/sh` |

## Attack timeline

Times are approximate UTC on 2021-02-07. They are derived from the server's HTTP `Date` headers and Wireshark's relative times (±1 s).

| Time (UTC) | Capture offset | Event |
|---|---|---|
| 16:33:06 | 103.6 s | SYN scan from 10.251.96.4 against 10.251.96.5 |
| 16:33:31 | 128.5 s | First HTTP requests (`/`, `/login.php`) |
| 16:34:05 | 162.7 s | Directory enumeration burst (Gobuster pattern) |
| 16:36:51 | 328.6 s | sqlmap injection attempts |
| 16:40:39 | 557.0 s | PHP web shell uploaded through `upload.php` |
| 16:40:51 | 568.4 s | `cmd=id`, then `cmd=whoami` at 573.6 s |
| 16:42:35 | 673.0 s | Python reverse-shell request, then TCP handshake on port 4422 |
| 16:45:53 | 870.6 s | Interactive session traffic on port 4422 |

# Evidence index

All 16 Wireshark screenshots from the analysis, grouped by investigation stage. Each stage has its own folder, and the figures are numbered in the order of the attack.

| Stage | Folder | Figures | What it shows |
|---|---|---|---|
| 1. Port scan | [`Evidence/01-port-scan/`](01-port-scan) | 1-2 | TCP SYN scan of ports 1-1024; ports 80 and 22 answer SYN-ACK |
| 2. Web reconnaissance | [`02-web-reconnaissance/`](02-web-reconnaissance) | 3-5 | HTTP discovery, directory enumeration (Gobuster pattern), sqlmap 1.4.7 |
| 3. Web shell upload | [`03-web-shell-upload/`](03-web-shell-upload) | 6-10 | PHP web shell `dbfunctions.php` uploaded through `upload.php` |
| 4. Command execution | [`04-command-execution/`](04-command-execution) | 11-13 | Commands run through the `cmd` parameter as `www-data` |
| 5. Reverse shell | [`05-reverse-shell/`](05-reverse-shell) | 14-16 | Python reverse shell to 10.251.96.4:4422, handshake and session traffic |

Times are approximate UTC on 2021-02-07 (derived from HTTP `Date` headers, ±1 s). The full timeline is in the [main README](../README.md).

## 1. Port scan

The attacker sends SYN packets to many ports in quick succession. Closed ports answer `RST, ACK`. Ports 80 and 22 answer `SYN, ACK`, and the scanner resets the port 80 connection instead of completing the handshake.

![Port scan](01-port-scan/01-port-scan-syn-rst.png)
*Figure 1. SYN scan from 10.251.96.4 (frames 117–151). Frame 134 is the SYN-ACK from port 80, and frame 151 is the SYN-ACK from port 22.*

![Port 80 SYN-ACK](01-port-scan/02-port-80-syn-ack.png)
*Figure 2. Packet details for a SYN-ACK from 10.251.96.5:80 (packet 3539, from a later connection during enumeration).*

## 2. Web application reconnaissance

![HTTP discovery](02-web-reconnaissance/03-http-discovery.png)
*Figure 3. The attacker browses the site: `GET /` returns 200, `/favicon.ico` returns 404, and `GET /login.php` returns 200.*

![Directory enumeration](02-web-reconnaissance/04-directory-enumeration.png)
*Figure 4. Rapid requests for guessed paths (`/autologin`, `/automation`, `/avatar` and similar) returning 404, which is the pattern of wordlist-based directory enumeration.*

![sqlmap](02-web-reconnaissance/05-sqlmap-injection.png)
*Figure 5. TCP stream 1101: a POST with the `sqlmap/1.4.7` User-Agent carrying an SQL injection test string.*

## 3. Web shell upload

![HTTP overview](03-web-shell-upload/06-http-request-overview.png)
*Figure 6. HTTP request overview. The upload POST (frame 16102) is followed by `GET /uploads/`, then `dbfunctions.php?cmd=id`, `?cmd=whoami` and the reverse-shell request (frame 16201). Traffic involving other hosts in the capture (172.20.10.x and 34.122.121.32) is outside the scope of this analysis.*

![Upload request](03-web-shell-upload/07-upload-request-packet-16102.png)
*Figure 7. `POST /upload.php` with Referer `editprofile.php` and a multipart body.*

![Web shell source](03-web-shell-upload/08-webshell-source-stream-1270.png)
*Figure 8. Stream 1270: the uploaded file is named `dbfunctions.php` and sent as `application/x-php`. Its body is a short script that runs whatever is passed in the `cmd` parameter. The server replies "The file dbfunctions.php has been uploaded."*

![Uploads directory](03-web-shell-upload/09-uploads-directory-listing.png)
*Figure 9. `/uploads/` now lists `dbfunctions.php` (116 bytes) next to `myphoto.png`.*

![Web shell access](03-web-shell-upload/10-webshell-access-verification.png)
*Figure 10. The attacker requests `/uploads/dbfunctions.php` directly and gets 200 OK. No command was supplied yet, so the body is empty.*

## 4. Command execution and reverse shell

![whoami request](04-command-execution/11-cmd-whoami-request-16144.png)
*Figure 11. `GET /uploads/dbfunctions.php?cmd=whoami` (frame 16144).*

![whoami response](04-command-execution/12-cmd-whoami-response-16146.png)
*Figure 12. The 200 OK response (frame 16146), 4.7 ms after the request.*

![whoami output](04-command-execution/13-cmd-whoami-stream-1273.png)
*Figure 13. Stream 1273: the output is `www-data`, so commands run as the web server user.*

![Reverse shell request](05-reverse-shell/14-python-reverse-shell-request.png)
*Figure 14. Stream 1276: the `cmd` parameter carries a Python one-liner that opens a TCP connection to 10.251.96.4 on port 4422, redirects the shell's input and output to it, and starts `/bin/sh`.*

![Reverse shell handshake](05-reverse-shell/15-reverse-shell-handshake-4422.png)
*Figure 15. Frame 16204: 10.251.96.4:4422 answers with `SYN, ACK`, so the attacker's listener accepted the victim's outbound connection.*

![Reverse shell session](05-reverse-shell/16-reverse-shell-session-traffic.png)
*Figure 16. Many small `PSH, ACK` exchanges between 10.251.96.4:4422 and 10.251.96.5, consistent with an interactive shell session.*

## Indicators of compromise

Full list with times and frame numbers: [`iocs/iocs.csv`](iocs/iocs.csv). All hosts are private (RFC1918) addresses, so there is no geolocation.

| Type | Value |
|---|---|
| Attacker IP | 10.251.96.4 |
| Victim IP | 10.251.96.5 |
| Upload page / handler | `/editprofile.php`, `/upload.php` |
| Web shell | `/uploads/dbfunctions.php` |
| Command parameter | `cmd` |
| Reverse-shell port | 4422/TCP |
| Tool User-Agent | `sqlmap/1.4.7` |

## MITRE ATT&CK mapping

| Behavior | Technique | ID |
|---|---|---|
| Port scanning | Network Service Scanning | T1046 |
| Malicious file accepted by the upload form | Exploit Public-Facing Application | T1190 |
| Web shell | Server Software Component: Web Shell | T1505.003 |
| Command execution | Command and Scripting Interpreter | T1059 |
| Python reverse shell | Python | T1059.006 |

## Detection ideas

These are examples I have not tuned against production data.

- **Port scan:** one host sending SYNs to many distinct ports on a target in a short window.
- **Web shell upload:** an upload of a server-side script (`application/x-php`) followed by requests to the new file.
- **Web shell use:** requests to a file in `/uploads/` carrying a `cmd=` style parameter.
- **Reverse shell:** an outbound connection from a web server to an unusual host and port (here 10.251.96.4:4422).

```spl
index=network src_ip="10.251.96.4" dest_ip="10.251.96.5" tcp_flags="S"
| stats dc(dest_port) as unique_ports by src_ip dest_ip
| where unique_ports > 50
```

```spl
index=web dest_ip="10.251.96.5" uri_path="*/dbfunctions.php*"
| table _time src_ip dest_ip http_method uri_path user_agent
```

## Recommendations

- Isolate the affected server and preserve evidence.
- Remove `dbfunctions.php` after evidence is preserved.
- Restrict uploads to allowed image types, validate content, store files outside the web root and block script execution in `/uploads/`.
- Patch the vulnerable application and review `editprofile.php`.
- Rotate potentially exposed credentials.
- Hunt for other web shells and persistence.
- Alert on web server processes that start shells or make unexpected outbound connections.

## Repository layout

```
├── README.md
├── LICENSE
├── reports/    full incident report (.docx)
├── iocs/       iocs.csv
└── evidence/
    ├── README.md                  index of all evidence
    ├── 01-port-scan/              screenshots 01-02
    ├── 02-web-reconnaissance/     screenshots 03-05
    ├── 03-web-shell-upload/       screenshots 06-10
    ├── 04-command-execution/      screenshots 11-13
    └── 05-reverse-shell/          screenshots 14-16
```

The original `.pcap` is not included. Get it from the BTLO challenge.

## License

MIT. See [LICENSE](LICENSE).
