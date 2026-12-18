# Evidence index

All 16 Wireshark screenshots from the analysis, grouped by investigation stage. Each stage has its own folder, and the figures are numbered in the order of the attack.

| Stage | Folder | Figures | What it shows |
|---|---|---|---|
| 1. Port scan | [`01-port-scan/`](01-port-scan) | 1-2 | TCP SYN scan of ports 1-1024; ports 80 and 22 answer SYN-ACK |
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
