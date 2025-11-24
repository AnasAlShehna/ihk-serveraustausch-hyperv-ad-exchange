# Migration eines physischen Servers und Übernahme von Hyper‑V‑VMs (AD, DHCP, Exchange)

Dieses Repository dokumentiert das IHK‑Projekt: Austausch eines physischen Hyper‑V‑Hosts und die Migration bzw. Wiederinbetriebnahme der virtuellen Maschinen (Active Directory, DHCP, Exchange). Ziel ist eine sichere, getestete und dokumentierte Migration inkl. Netzwerkkonfiguration (neue Switches, VLANs, Trunking) sowie abschließende Abnahme beim Kunden.

## Inhaltsverzeichnis
- [Kurzbeschreibung](#kurzbeschreibung)
- [Repository‑Struktur](#repository‑struktur)
- [Voraussetzungen](#voraussetzungen)
- [Schnellstart / Erste Schritte](#schnellstart--erste-schritte)
- [Checklisten und Tests](#checklisten-und-tests)
- [Wichtige Hinweise / Sicherheit](#wichtige‑hinweise--sicherheit)
- [Kontakt / Projektverantwortlicher](#kontakt--projektverantwortlicher)

## Kurzbeschreibung
- Projekt: Serveraustausch (physisch) und Übernahme von Hyper‑V‑VMs.  
- Wichtige Dienste: Active Directory (Domain Controller), DHCP, Exchange.  
- Ergebnis: Projektbericht (Projektarbeit), Skripte für Export/Import, Switch‑Konfigurationen und Nachweisdokumentation (Evidence).

## Repository‑Struktur (empfohlen)
- `docs/`        → Projektplan, Netzpläne, Checklisten, Testplan  
- `infra/`       → PowerShell‑Skripte (Export/Import, DHCP‑Migration, FSMO‑Umzug)  
- `configs/`     → Switch‑Konfigurationen und Beispiel‑Templates  
- `reports/`     → Evidence, Logs und Abschlussbericht  
- `README.md`    → Dieses Dokument

> Hinweis: Lege in jedem Ordner eine kleine README oder `.gitkeep` ab, damit die Ordner in GitHub angezeigt werden.

## Voraussetzungen
- Neuer physischer Hyper‑V Host (Windows Server) mit ausreichender CPU/RAM/Storage.  
- Sicherer Speicher für Backups (NAS / externes Storage).  
- Liste mit IP‑Adressen, VLANs, MACs und Switch‑Port‑Mapping.  
- Zugangsdaten (Admin) und Zustimmung zum Wartungsfenster mit dem Kunden.

## Schnellstart / Erste Schritte
1. Falls lokal arbeiten: Klone das Repo:
   ```bash
   git clone git@github.com:AnasAlShehna/ihk-serveraustausch-hyperv-ad-exchange.git
   cd ihk-serveraustausch-hyperv-ad-exchange
   ```
2. Erstelle Ordnerstruktur (falls noch nicht vorhanden):
   ```bash
   mkdir docs infra configs reports
   touch docs/README.md infra/README.md configs/README.md reports/README.md
   git add .
   git commit -m "Initial repository structure"
   git push
   ```
3. Vor dem ersten Test: Vollständiges Backup aller VMs (Export‑VM oder Backup‑Solution), Exchange‑aware Backup, System State für AD.

## Checklisten und Tests (kurz)
- Testwiederherstellung auf Testhost (Import‑VM) ✅  
- AD: `dcdiag`, `repadmin /replsummary` ✅  
- DHCP: Export/Import testen ✅  
- Exchange: Test‑Mailflow intern/extern, Zertifikate prüfen ✅

## Wichtige Hinweise / Sicherheit
- Niemals große Binärdateien (VHDX, EDB) oder Zertifikate in dieses Repo hochladen. Addiere sie zur `.gitignore`.  
- Repository bleibt privat solange sensible Konfigurationen enthalten sind.  
- Verwende `config.example` statt realer Konfigurationsdateien mit Passwörtern.

## Kontakt / Projektverantwortlicher
- Anas AlShehna  
- Repository: `ihk-serveraustausch-hyperv-ad-exchange`

---
Kurz: das README jetzt أفضل كهكيل عام للـProjektarbeit — لاحقاً نضيف التفصيل لكل ملف في `docs/` ونسخ السكربتات في `infra/`.
