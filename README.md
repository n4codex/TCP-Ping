# n4codex

`n4codex` ist ein leichtgewichtiges, kontinuierliches TCP-Ping-Skript in Python. Es misst die Netzwerklatenz auf spezifischen TCP-Ports (im Gegensatz zum herkömmlichen ICMP-Ping), führt automatische ASN- und rDNS-Abfragen durch und gibt die Ergebnisse farbig formatiert (mit hellem Grau und Tag `[n4codex]`) im Terminal aus.

## Features

* **Kontinuierlicher TCP-Ping:** Misst die Verbindungszeit in Millisekunden über beliebige TCP-Ports.
* **Interaktives Auswahlmenü:** Fragt beim Starten ohne Host-Argument bequem Ziel-Host/IP, Port, Intervall, Timeout, ASN/rDNS-Lookup und ein optionales Label ab.
* **ASN- & rDNS-Lookup:** Erkennt bei IP-Adressen automatisch die Organisation, das Autonomous System (ASN) oder den Reverse-DNS-Namen.
* **Benutzerdefinierte Labels:** Erlaubt die Vergabe eigener Anzeigenamen für den Stream.
* **Live-Statistiken:** Zeigt beim Beenden (via `Ctrl+C`) eine detaillierte Zusammenfassung der gesendeten/verlorenen Pakete sowie Durchschnitts-, Min- und Max-Latenzen an.
* **Farbige Konsole:** Nutzt ANSI-Farbcodes mit dem Tag `[n4codex]` in hellem Grau für eine übersichtliche Darstellung unter Windows und Unix/Linux.

## Voraussetzungen

* Python 3.6 oder höher.
* Keine externen Python-Bibliotheken erforderlich (nutzt ausschließlich Standardmodule).
* System-Abhängigkeit: `nslookup` (wird standardmäßig für die ASN-Abfrage benötigt und ist auf den meisten Systemen vorinstalliert).

## Verwendung

Das Skript kann interaktiv ohne Parameter oder direkt mit Argumenten über das Terminal gestartet werden:

```bash
python n4codex.py [<host>] [Optionen]
