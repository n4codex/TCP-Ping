# n4codex

`n4codex` ist ein leichtgewichtiges, kontinuierliches TCP-Ping-Skript in Python. Es misst die Netzwerklatenz auf spezifischen TCP-Ports (im Gegensatz zum herkömmlichen ICMP-Ping), führt automatische ASN- und rDNS-Abfragen durch und gibt die Ergebnisse farbig formatiert (mit hellem Grau und Tag `[n4codex]`) im Terminal aus[cite: 3, 4].

## Features

* **Kontinuierlicher TCP-Ping:** Misst die Verbindungszeit in Millisekunden über beliebige TCP-Ports[cite: 3, 4].
* **Interaktives Auswahlmenü:** Fragt beim Starten ohne Host-Argument bequem Ziel-Host/IP, Port, Intervall, Timeout, ASN/rDNS-Lookup und ein optionales Label ab[cite: 3, 4].
* **ASN- & rDNS-Lookup:** Erkennt bei IP-Adressen automatisch die Organisation, das Autonomous System (ASN) oder den Reverse-DNS-Namen[cite: 3, 4].
* **Benutzerdefinierte Labels:** Erlaubt die Vergabe eigener Anzeigenamen für den Stream[cite: 3, 4].
* **Live-Statistiken:** Zeigt beim Beenden (via `Ctrl+C`) eine detaillierte Zusammenfassung der gesendeten/verlorenen Pakete sowie Durchschnitts-, Min- und Max-Latenzen an[cite: 3, 4].
* **Farbige Konsole:** Nutzt ANSI-Farbcodes mit dem Tag `[n4codex]` in hellem Grau für eine übersichtliche Darstellung unter Windows und Unix/Linux[cite: 3, 4].

## Voraussetzungen

* Python 3.6 oder höher[cite: 4].
* Keine externen Python-Bibliotheken erforderlich (nutzt ausschließlich Standardmodule)[cite: 4].
* System-Abhängigkeit: `nslookup` (wird standardmäßig für die ASN-Abfrage benötigt und ist auf den meisten Systemen vorinstalliert)[cite: 4].

## Verwendung

Das Skript kann interaktiv ohne Parameter oder direkt mit Argumenten über das Terminal gestartet werden[cite: 3, 4]:

```bash
python n4codex.py [<host>] [Optionen]
