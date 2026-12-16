# WordPress-Docker-Testumgebung

Lokale Testumgebung mit WordPress, MariaDB, phpMyAdmin, Wiki.js, Grafana und Nginx Proxy Manager unter Windows 11 mit Docker Desktop.

## Voraussetzungen

- Docker Desktop mit Docker Compose
- Git und Git Bash
- Freie Ports 80, 81 und 443
- OpenSSL zur Erstellung eines lokalen Zertifikats

## Installation

```bash
git clone https://github.com/einsMaxx/wp-int-Witt.git
cd wp-int-Witt
cp .env.example .env
```

In der Datei `.env` eigene Passwörter für DB_PASSWORD, DB_ROOT_PASSWORD, NPM_DB_PASSWORD und NPM_DB_ROOT_PASSWORD festlegen. Bei einer bestehenden Installation die bisherigen Datenbank-Zugangsdaten beibehalten. Die .env darf nicht veröffentlicht werden.

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

## Dienste und Netzwerk

Alle Container befinden sich im gemeinsamen Docker-Netzwerk `wp-net`.

| Anwendung | Adresse | Internes Ziel |
|---|---|---|
| WordPress | https://wp.localhost | wordpress:80 |
| phpMyAdmin | https://pma.localhost | phpmyadmin:80 |
| Wiki.js | https://wiki.localhost | wiki:3000 |
| Grafana | https://grafana.localhost | grafana:3000 |
| Nginx Proxy Manager | http://localhost:81 | npm:81 |

Nur Nginx Proxy Manager veröffentlicht Ports am Host (80, 81 und 443). Die Anwendungen sind über ihre Subdomains erreichbar. Der Proxy leitet Anfragen anhand des Domainnamens intern an den jeweiligen Container weiter. Dadurch werden keine zusätzlichen Host-Ports wie 8080 oder 8081 benötigt.

WordPress verwendet MariaDB 11.8. Für Nginx Proxy Manager wird eine separate MariaDB 10.5 eingesetzt.

## Reverse Proxy einrichten

Nach dem Start http://localhost:81 öffnen und das Administratorkonto einrichten.

Unter Hosts > Proxy Hosts > Add Proxy Host für jede Anwendung einen Eintrag entsprechend der Tabelle erstellen. Als Scheme wird http verwendet. Block Common Exploits und bei Bedarf Websockets Support aktivieren.

![Proxy Hosts](screenshots/npm_proxy_hosts.png)

![Proxy-Konfiguration](screenshots/npm_proxy_config.png)

## HTTPS einrichten

Für die lokale Umgebung wird ein selbstsigniertes Zertifikat verwendet. Let's Encrypt stellt keine öffentlich vertrauenswürdigen Zertifikate für .localhost aus.

Beispiel zur Erstellung eines neuen Zertifikats in Git Bash:

```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout localhost.key -out localhost.crt -subj "/CN=wp.localhost" -addext "subjectAltName=DNS:wp.localhost,DNS:pma.localhost,DNS:wiki.localhost,DNS:grafana.localhost"
```

Unter Certificates ein Custom Certificate hinzufügen und die Zertifikatsdatei sowie den privaten Schlüssel importieren. Den Schlüssel nicht in Git aufnehmen. Bei jedem Proxy Host im SSL-Reiter das Zertifikat auswählen und Force SSL aktivieren. HTTP-Anfragen werden dadurch auf HTTPS umgeleitet.

![SSL-Konfiguration](screenshots/npm_ssl.png)

Firefox meldet bei selbstsignierten Zertifikaten eine Zertifikatswarnung. Für die eigene lokale Testumgebung kann nach Prüfung des Zertifikats eine Ausnahme eingerichtet werden.

![Zertifikatswarnung](screenshots/wiki_zertifikatswarnung.png)

## Passwortschutz für phpMyAdmin

Unter Access Lists eine Liste mit dem Namen phpMyAdmin-Schutz erstellen. Unter Authorization einen Benutzer mit eigenem Passwort hinterlegen. Unter Access keine IP-basierte Freigabe konfigurieren und Satisfy Any deaktiviert lassen, damit die Anmeldung erforderlich ist. Anschließend die Access List dem Proxy Host pma.localhost zuweisen.

Beim Aufruf erscheint eine zusätzliche Basic-Auth-Anmeldung. Danach erfolgt die normale Anmeldung an phpMyAdmin mit den Datenbank-Zugangsdaten.

![Passwortabfrage](screenshots/phpmyadmin_auth.png)

## Datenspeicherung

- db_data: WordPress-Datenbank
- npm_db_data: separate Proxy-Manager-Datenbank
- wiki_data: Wiki.js-Daten
- grafana_data: Grafana-Daten
- wordpress/wp-content: Plugins, Themes und Uploads
- proxy/data: Proxy-Konfiguration und Laufzeitdaten
- proxy/letsencrypt: Zertifikatsdaten

Die Proxy-Ordner werden mit .gitkeep im Repository geführt. Laufzeitdaten und Zugangsdaten werden nicht veröffentlicht. Bei einer neuen Installation müssen die Proxy Hosts, Zertifikate und Access Lists wie oben beschrieben eingerichtet werden.

Der bisherige WordPress-Persistenztest zeigte, dass ein Testbeitrag nach einem Containerneustart weiterhin vorhanden war.

## Screenshots und Funktionstests

### Nginx Proxy Manager

![Dashboard](screenshots/npm_dashboard.png)

### WordPress

Die folgenden Bilder dokumentieren die ursprüngliche WordPress-Einrichtung vor der Reverse-Proxy-Erweiterung.

![WordPress-Installation](screenshots/wordpress.png)

![WordPress-Dashboard](screenshots/wordpress_eingerichtet.png)

### Wiki.js

Beim ersten Aufruf erscheint der Einrichtungsassistent. Als Site URL https://wiki.localhost eintragen.

![Wiki-Einrichtung](screenshots/wiki_setup.png)

### Grafana

Grafana ist über die Subdomain erreichbar. Nach der Anmeldung erscheint die Startseite.

![Grafana](screenshots/grafana_https.png)

### Testübersicht

Die Proxy-Host-Übersicht zeigt alle vier Weiterleitungen als Online. Die Screenshots dokumentieren die Basic-Auth-Abfrage, den Wiki-Einrichtungsassistenten und die Grafana-Startseite. Ein aktueller Screenshot von WordPress mit sichtbarer HTTPS-Adresse sowie ein Screenshot von phpMyAdmin nach der Basic-Auth-Anmeldung sind noch zu ergänzen.

## Docker-Befehle

| Befehl | Funktion |
|---|---|
| `docker compose up -d` | Container starten |
| `docker compose ps` | Containerstatus anzeigen |
| `docker compose logs --tail=50 npm` | Proxy-Protokoll anzeigen |
| `docker compose restart` | Container neu starten |
| `docker compose down` | Container stoppen und entfernen |

Achtung: `docker compose down -v` löscht zusätzlich die Named Volumes und damit gespeicherte Daten.

## GitHub-Workflow

Die ursprüngliche WordPress-Umgebung wurde über Feature-Branches und Pull Requests entwickelt. Die Reverse-Proxy-Erweiterung erfolgt im Branch `feature/reverse-proxy` und wird über einen Pull Request nach `main` übernommen.

Repository: https://github.com/einsMaxx/wp-int-Witt

Die Umgebung ist für lokale Schul- und Entwicklungszwecke vorgesehen, nicht für den öffentlichen Produktivbetrieb. Der Abgabeort im persönlichen Repository ist gegebenenfalls mit der Lehrkraft abzustimmen.
