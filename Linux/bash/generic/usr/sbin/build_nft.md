# Doku-Input: nftables-Firewall und GeoIP-Blockliste auf mx02

> Hinweis an die KI: Dieser Text ist Quellmaterial für die Systemdokumentation von mx02.
> Bitte in die bestehende Doku-Struktur einarbeiten (Abschnitt Netzwerk/Sicherheit).
> Stand: 04.11.2026, Regelwerk-Version 2.4.

---

## 1. Kontext

mx02 ist ein öffentlich erreichbarer Debian-Server (eth0, IPv4 89.58.53.182, zusätzlich IPv6) mit folgenden Rollen:

- Mailserver (SMTP, Submission, IMAP/POP3, ManageSieve, Rspamd)
- Webserver (HTTP/HTTPS, Nextcloud, Collabora, WordPress, Froxlor)
- FTP-Server (Passive Mode)
- WireGuard-VPN-Server (Road-Warrior-Zugang des Admins, wg0)
- Docker-Host (docker0) und Webmail-Browser-Container (eigene Bridge br-webbrowser)
- Salt-Minion

Die Firewall ist reines nftables. Docker läuft ohne eigene iptables-Regeln; NAT und Forwarding für Container stehen im Regelwerk.

## 2. Dateien und Build

| Datei | Zweck |
|---|---|
| `/etc/nftables.raw` | Template des Regelwerks. Enthält Platzhalter `{#DATA}` für Hostnamen-basierte Ziele |
| `/etc/nftables.conf` | Fertiges Regelwerk; vom Build-Skript aus dem Template erzeugt (Platzhalter durch aufgelöste IPs ersetzt) |
| `/etc/nftables-geoip/geoip-def-all.nft` | `define`-Variablen für alle Länder (`define CN = 156` usw., ISO-3166-numerisch) |
| `/etc/nftables-geoip/geoip-ipv4-interesting.nft` | Map `geoip4` (IPv4-Netz → Länderwert), nur für die geblockten Länder |
| `/etc/nftables-geoip/geoip-ipv6-interesting.nft` | Map `geoip6`, analog für IPv6 |
| `/root/scripts/nftables-geoip/` | Generator pvxe/nftables-geoip (Git-Klon, `nft_geoip.py`) |
| `/usr/local/sbin/build_nft` | Build-Skript: baut, prüft und lädt die Firewall, erneuert GeoIP, befüllt ET- und Censys-Sets, startet den CrowdSec-Bouncer neu |
| `/var/log/build_nft.log` | Log des Build-Skripts |
| `/var/backups/nftables/` | Letzte 10 `nftables.conf`, `nftables.conf.last_working`, letzte 3 GeoIP-Stände (`geoip.*.tar.gz`) |

Das Regelwerk beginnt mit `flush ruleset` und wird atomar geladen: Ein Fehler beim Laden lässt das bisher aktive Regelwerk unverändert.

Die Firewall wird ausschließlich über `build_nft` geladen, per Cron jede Nacht neu aufgebaut:

```
build_nft --no-partial /etc/nftables.raw /etc/nftables.conf
```

Ablauf:

1. Sicherung der aktuellen `nftables.conf`
2. Hostnamen auflösen (`define host_4/_6 = {#DATA}` → IP-Liste)
3. GeoIP-Maps erneuern, falls älter als 7 Tage (siehe Abschnitt 4)
4. Syntaxprüfung (`nft -c`); scheitert sie mit neuen GeoIP-Daten, werden die alten zurückgespielt und erneut geprüft
5. Atomares Laden (`nft -f`)
6. ET-Sets befüllen (Dshield, Spamhaus DROP von rules.emergingthreats.net)
7. Censys-Sets um die Präfixe der Censys-ASNs ergänzen (RIPEstat)
8. CrowdSec-Bouncer neu starten, damit alle aktiven Bans wieder in den Sets stehen

Schritte 6–8 sind unkritisch: Ein Fehler dort wird geloggt, das Regelwerk bleibt aktiv. Ein Rollback auf `last_working` gibt es nur, wenn das Laden selbst scheitert. Fehler davor (DNS, Syntax) lassen die laufende Firewall unangetastet.

Wichtig: Kein direktes `nft -f /etc/nftables.conf`. Das lädt das Regelwerk ohne ET- und ASN-Daten und leert die CrowdSec-Sets.

## 3. Aufbau des Regelwerks

### Tabellen und Hooks

| Tabelle | Chain | Hook / Priorität | Aufgabe |
|---|---|---|---|
| `ip crowdsec` / `ip6 crowdsec6` | crowdsec-chain | input / -10 | Drop aller von CrowdSec gebannten IPs (Sets werden vom cs-firewall-bouncer befüllt) |
| `ip filter` / `ip6 filter` | prerouting | prerouting / -150 | Reverse-Path-Filter; bei IPv6 zusätzlich Drop von invalid und Non-SYN-Neuverbindungen |
| `ip filter` / `ip6 filter` | geoip-mark-input | input / -1 | Setzt Paket-Mark = Länderwert der Quell-IP (Lookup in Map `geoip4`/`geoip6`) |
| `ip filter` / `ip6 filter` | geoip-mark-output | output / -1 | Setzt Mark nach Ziel-IP (derzeit von keiner Regel ausgewertet) |
| `ip filter` / `ip6 filter` | input | input / 0, policy drop | Eingehender Verkehr zum Host |
| `ip filter` / `ip6 filter` | output | output / 0, policy drop | Ausgehender Verkehr des Hosts |
| `ip filter` / `ip6 filter` | forward | forward / 0, policy drop | VPN, Docker, Webmail-Browser |
| `ip nat` / `ip6 nat` | postrouting | postrouting / 100 (srcnat) | Masquerade für VPN, Docker, Webmail-Browser |

### Netze und Interfaces

| Variable | Wert | Bedeutung |
|---|---|---|
| `if_ext` | eth0 | Internet |
| `if_vpn` / `ip_vpn` / `ip6_vpn` | wg0 / 10.8.0.0/24 / fd42:42:42::/64 | WireGuard |
| `if_docker` / `ip_docker` | docker0 / 172.17.0.0/24 | Docker-Standardbridge |
| `if_browser` / `ip_browser` | br-webbrowser / 172.30.0.0/24 | Webmail-Browser (Chromium), Bridge-Name und Subnetz fest per Compose |
| `admin_hosts_ipv4/6` | 5.252.225.102 / 2a03:4000:69:e09:b4a4:c7ff:fe9c:1928 | Admin-Quellen für privilegiertes SSH |

### Reihenfolge in der Input-Chain (IPv4)

1. **Fast Path:** loopback, `ct state established,related`, SSH von Admin-Hosts
2. **Early Drops:** `ct state invalid`, Webmail-Browser → Host (alle neuen Verbindungen), statische Blacklist `in_block`, ET-Dshield, ET-Spamhaus, Geo-Block
3. **Protokollprüfung:** SYN-Rate pro Quelle, neue TCP-Verbindung nur mit reinem SYN (deckt auch SYN+FIN, XMAS, NULL ab)
4. **Netzprüfung:** LAND (eigene IP als Quelle), RFC1918/Bogons auf eth0, Broadcast/Multicast, Censys (Set `censys4`/`censys6`) und bekannte Angreifernetze

### Blocklisten-Sets

| Set | Inhalt | Befüllung |
|---|---|---|
| `ET-Dshield`, `ET-Spamhaus` (nur IPv4) | Emerging Threats Dshield-Top-Angreifer, Spamhaus DROP | Im Template leer; `build_nft` ersetzt den Inhalt nach jedem Laden |
| `censys4`, `censys6` | Censys-Scanner | Startwerte aus `define censys_ipv4/6` (veröffentlichte Liste, Stand 04.11.2026); `build_nft` ergänzt die angekündigten Präfixe von AS398722, AS398705, AS398324 über RIPEstat. Präfixe größer als /16 (IPv4) bzw. /32 (IPv6) werden verworfen. Fällt RIPEstat aus, bleiben die Startwerte aktiv |

Die Sets haben `flags interval` und `auto-merge`, überlappende Bereiche werden zusammengefasst.
5. **Dienste:** SSH mit Limit pro Quelle, Mail-Ports mit Limit pro Quelle, Standard-Ports, docker0 und wg0 komplett, ICMP (10/s), FTP-Passive, Collabora
6. **Ende:** Log (gedrosselt), TCP-Reset für TCP, Drop für den Rest

IPv6 folgt derselben Logik, mit ICMPv6/ND/MLD vor dem Geo-Block. Unterschiede: keine LAND-, Bogon- und Blacklist-Prüfung; Scan-Prüfung im Prerouting.

### Offene Ports eingehend

| Protokoll | Ports | Dienst |
|---|---|---|
| TCP | 21, 62000–64000 | FTP Control, Passive Data (nur IPv4) |
| TCP | 22 | SSH |
| TCP | 25, 465, 587 | SMTP, SMTPS, Submission |
| TCP | 110, 143, 993, 995 | POP3, IMAP, IMAPS, POP3S |
| TCP | 4190 | ManageSieve |
| TCP/UDP | 53 | DNS |
| TCP | 80, 443 / UDP 443 | HTTP, HTTPS, HTTP/3 |
| TCP | 11371 | HKP-Keyserver |
| TCP | 9980 | Collabora (nur IPv4) |
| UDP | 51820 | WireGuard |

### Rate-Limits (pro Quell-IP)

Umgesetzt mit dynamischen Sets (`update @set { ip saddr limit rate over … }`). Überschreitung springt in eine `log-drop-*`-Chain (gedrosseltes Log, dann Drop).

| Set | Gilt für | Limit | Element-Timeout |
|---|---|---|---|
| `synflood4/6` | alle neuen TCP-SYN | 50/s, Burst 100 | 1 min |
| `sshflood4/6` | neue SSH-Verbindungen (außer Admin-Hosts) | 3/min, Burst 5 | 5 min |
| `mailflood4/6` | neue Verbindungen auf Mail-Ports | 10/min, Burst 5 | 5 min |

Bei IPv6 gilt das Limit pro Adresse, nicht pro /64.

### Ausgehend (output)

- Frei zu jedem Ziel: TCP 22, 25, 53, 80, 443, 465, 587, 4505, 4506; UDP 53, 123; ICMP (Ping, PMTU)
- Zusätzlich hostgebunden (IPs per Build-Skript): Rspamd Fuzzy (11335), Razor (2703), Pyzor (24441/udp), Keyserver (11368–11371), Speedtest (8080), Mailbox.org (993), Salt-Master (4505/4506)
- Hinweis: Die Domain-Gruppen für 80/443 (APT, Let's Encrypt, Nextcloud, WordPress …) sind durch die freien Ports 80/443 derzeit ohne Wirkung. Bewusst so belassen (Entscheidung offen: Allowlist durchsetzen oder Regeln entfernen).

### Forward und NAT

| Richtung | Regel |
|---|---|
| wg0 → eth0 | neue Verbindungen erlaubt, Masquerade (IPv4 und IPv6) |
| eth0 → wg0 | nur established/related |
| docker0 → eth0 | erlaubt, Masquerade |
| eth0 → docker0 | nur established/related |
| br-webbrowser → eth0 | erlaubt, Masquerade |
| eth0 → br-webbrowser | nur established/related |
| alles andere (z. B. wg0 → wg0, wg0 → docker0) | Reject |

MSS-Clamping (`tcp option maxseg size set rt mtu`) für TCP-SYN in und aus wg0 (WireGuard-MTU 1420).

### Webmail-Browser-Isolation

- Host → Container nur TCP 3100 (docker-proxy, output-Regel)
- Container → Host: jede neue Verbindung wird verworfen, auch über die öffentliche IP 89.58.53.182; Antworten an den docker-proxy laufen über established
- Container → Internet über Forward + Masquerade; IPv6 ist im Container deaktiviert

### Designregel: Log und Limit

`limit` ist in nftables ein eigener Match, kein Parameter von `log`. Eine Regel `log … limit rate 5/second drop` verwirft nur unterhalb der Rate; darüber läuft das Paket weiter in nachfolgende Accept-Regeln.

Deshalb gilt im gesamten Regelwerk:

```
<match> limit rate 5/second log prefix "…"     # Regel 1: nur Log, gedrosselt, kein Verdict
<match> drop                                   # Regel 2: Verdict immer
```

Bei Regeln mit Limit pro Quelle stattdessen Sprung in eine Chain `log-drop-*` (Log gedrosselt, danach `counter drop`). Accept-Regeln mit Log folgen demselben Muster (Log gedrosselt, Accept immer).

## 4. GeoIP-Block

### Mechanik

1. `geoip-mark-input` (Priorität -1, vor der Input-Chain) setzt für jedes eingehende Paket `meta mark` auf den Wert der Quell-IP aus Map `geoip4` bzw. `geoip6`. Findet sich keine IP, bleibt die Mark unverändert.
2. Die Input-Chain verwirft neue Verbindungen, deren Mark einem geblockten Land entspricht:
   ```
   meta mark {$CN, $HK, $KP, $RU, $NG, $RO, $IN, $IR, $BY} ct state new drop comment "geo-block";
   ```
3. Die Variablen (`$CN` usw.) kommen aus `geoip-def-all.nft`, die Map aus `*-interesting.nft`. Beide Dateien stammen aus demselben Generatorlauf; die Werte sind ISO-3166-numerisch (CN = 156, HK = 344, KP = 408, RU = 643, IN = 356 …).

Geblockte Länder: China (CN), Hongkong (HK), Nordkorea (KP), Russland (RU), Nigeria (NG), Rumänien (RO), Indien (IN), Iran (IR), Belarus (BY).

Der Geo-Block gilt für alle Dienste inklusive SMTP (bewusste Entscheidung) und WireGuard. Bei Aufenthalt in einem geblockten Land ist auch das VPN nicht erreichbar.

### Erzeugung

Generator: [pvxe/nftables-geoip](https://github.com/pvxe/nftables-geoip), Datenquelle db-ip.com Country Lite (monatlich aktualisiert, URL enthält Jahr-Monat).

```bash
cd /root/scripts/nftables-geoip && git pull
python3 nft_geoip.py --download -o <staging-dir> -c cn,hk,kp,ru,ng,ro,in,ir,by
```

Ergebnis im Staging-Verzeichnis: `geoip-def-all.nft`, `geoip-ipv4-interesting.nft`, `geoip-ipv6-interesting.nft` (plus Komplett-Maps `geoip-ipv4.nft`/`geoip-ipv6.nft`, die nicht eingebunden werden).

Referenzwerte vom 04.11.2026 (Einträge in `geoip-ipv4-interesting.nft`): RU 9950, IN 9102, HK 8795, CN 5314, RO 2656, IR 1738, NG 677, BY 279, KP 12. IPv6: 22603 Einträge gesamt.

### Automatische Aktualisierung

Die Aktualisierung ist Teil von `build_nft` (Funktion `update_geoip`), läuft also mit dem nächtlichen Rebuild. Einen eigenen Timer gibt es nicht mehr.

- Erneuert wird nur, wenn `geoip-ipv4-interesting.nft` älter als 7 Tage ist (db-ip veröffentlicht monatlich).
- Der Generator schreibt in ein temporäres Verzeichnis. Übernommen wird nur, wenn alle drei Dateien vorhanden sind, jedes konfigurierte Land Einträge hat und CN mindestens 3000 IPv4-Einträge hat.
- Vorher wird der alte Stand gesichert. Scheitert danach die Syntaxprüfung oder das Laden, werden die alten Dateien mit ihrem alten Zeitstempel zurückgespielt; die nächste Nacht versucht es erneut.
- Jeder Fehler in diesem Schritt (Download, Generator, Plausibilität) bricht den Build nicht ab: Die Firewall wird mit den bisherigen GeoIP-Daten gebaut.

Konfiguration oben im Skript: `GEOIP_COUNTRIES`, `GEOIP_MAX_AGE_DAYS`, `GEOIP_MIN_CN_ENTRIES`, `GEOIP_TOOL_DIR`. Der Generator wird nicht automatisch per `git pull` aktualisiert (kein ungeprüfter Fremdcode als root); das bei Bedarf manuell tun.

Logs: `grep -i geoip /var/log/build_nft.log`.

Sofortige Erneuerung erzwingen:

```bash
touch -d '30 days ago' /etc/nftables-geoip/geoip-ipv4-interesting.nft
build_nft --no-partial /etc/nftables.raw /etc/nftables.conf
```

### Land hinzufügen oder entfernen

Immer an zwei Stellen gleichzeitig ändern:

1. `GEOIP_COUNTRIES` in `build_nft`, danach Erneuerung erzwingen (siehe oben)
2. `meta mark {…}`-Regel im Template `/etc/nftables.raw` (IPv4- und IPv6-Input-Chain)

Reihenfolge beim Hinzufügen: erst Maps neu erzeugen, dann Regel erweitern. Eine Variable, die nicht in `geoip-def-all.nft` definiert ist, lässt das Laden abbrechen („undefined variable"). Ein Land, das in der Regel steht, aber nicht in der Map, wird stillschweigend nicht geblockt.

Ländercodes: `python3 nft_geoip.py --show-countries`.

### Prüfen

```bash
# Einträge pro Land in der geladenen Map (Werte in Hex, z. B. 0x0000009c = 156 = CN)
nft list map ip filter geoip4 | grep -oE ': 0x[0-9a-f]+' | sort | uniq -c | sort -rn

# Länder-Variablen
grep -E 'define (CN|HK|KP|RU|IN) ' /etc/nftables-geoip/geoip-def-all.nft
```

Hinweis: `nft list` schreibt mehrere Map-Einträge pro Zeile; Einträge mit `grep -o … | wc -l` bzw. `uniq -c` zählen, nicht mit `grep -c`.

### Historie

Bis 04.11.2026 kamen die Dateien in `/etc/nftables-geoip` (Stand 26.11.2025) aus einem eigenen Generator, der pro Land höchstens 1000 Netze schrieb und eigene Hash-Werte als Mark nutzte (z. B. CN = 0x8b4b). Dadurch waren bei RU und IN rund 90 % der Netze nicht geblockt. Die zusätzlich geladenen Sets `geoip4_interesting`/`geoip6_interesting` wurden von keiner Regel genutzt. Seit 04.11.2026 werden die Dateien mit pvxe/nftables-geoip erzeugt.

## 5. Betrieb

### Regelwerk ändern und laden

```bash
# Test ohne Laden
build_nft --dry-run /etc/nftables.raw /etc/nftables.conf
# Bauen und laden
build_nft --no-partial /etc/nftables.raw /etc/nftables.conf
```

`build_nft` startet den CrowdSec-Bouncer nach dem Laden selbst neu. Die dynamischen Rate-Limit-Sets beginnen nach jedem Laden leer.

Bei Arbeiten per SSH: Admin-Hosts sind vor allen Drops freigeschaltet. Von anderen Quellen gilt das SSH-Limit (3/min).

### Kontrollen

```bash
nft list chain ip filter input | grep -c log-drop          # > 0: Regelwerk v2.4 aktiv
nft list set ip filter sshflood4                           # aktuell gedrosselte SSH-Quellen
nft list chain ip filter log-drop-mailflood                # Counter: verworfene Mail-Verbindungen
journalctl -k | grep 'nft/input/drop/'                     # Drop-Logs nach Grund (Prefix)
```

Log-Prefixe folgen dem Schema `nft[-6]/<chain>/<aktion>/<grund>`, z. B. `nft/input/drop/browser`, `nft-6/input/drop/ssh-flood`.

### Bekannte Einschränkungen und offene Punkte

- Egress auf TCP 80/443 ist zu jedem Ziel frei, die Domain-Allowlist dafür ist wirkungslos (Entscheidung offen).
- Active FTP funktioniert nicht (ausgehende Datenverbindung von Port 20 nicht erlaubt); nur Passive.
- FTP-Passive (62000–64000) und Collabora (9980) sind nur über IPv4 freigegeben.
- Port 21 hat kein Rate-Limit pro Quelle.
- Die leeren Docker-Chains (`DOCKER*`) sind ohne Funktion.
- Ein einziger nicht auflösbarer Hostname lässt den nächtlichen Build ausfallen (Zeile behält `{#DATA}`, Syntaxfehler); das laufende Regelwerk bleibt dann bis zur nächsten Nacht aktiv.
- Globaler Schutz gegen verteilte SYN-Floods über SYN-Cookies (`net.ipv4.tcp_syncookies=1`).

## 6. Versionshistorie Regelwerk

| Version | Datum | Änderungen |
|---|---|---|
| 2.4 | 04.11.2026 | Benannte Sets für ET (vorher wirkungslos am Chain-Ende) und Censys (ASN-basiert ergänzt); Censys-Liste aktualisiert; GeoIP-Lookup und RPF nur für neue Verbindungen, geoip-mark-output entfernt; ICMPv6 ohne `ip6 nexthdr`; Log/Limit-Logik korrigiert; Rate-Limits pro Quelle; Salt-Quellport-Regel entfernt; VPN-Forward eingehend nur established; RPF/invalid in Filter-Prerouting; NAT-Priorität 100; ICMP ausgehend; Bogons; Port 20 entfernt; MLD; MSS-Clamping wg0; Geo-Block um HK und KP erweitert |
| 2.3 | 04.11.2026 | SYN-Flood-Regel korrigiert (vorher akzeptierte sie jeden SYN unter 200/s auf jedem Port); Webmail-Browser-Bridge (NAT, Forward, Host-Sperre, Port 3100) |
| 2.2 | 15.04.2026 | SYN-Flood-Schutz, Mail-Rate-Limit per meter, admin_hosts_ipv6 auf /128 |
| 2.1 | 26.11.2025 | Überarbeitung: IPv6-Policy drop, Gruppierung der Domain-Variablen, Phasen-Struktur |
