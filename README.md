# Atemschutz-Verwaltung – Downloads

Programm für den Atemschutzwart (Windows, Mac und Linux) und die App für Atemschutzüberwachung, ASLT und Werkstatt (Android
und Windows-Laptop). Beschreibung mit Bildern: <https://apps.lugerfarm.com/atemschutz/>

Hier liegen nur die fertigen Pakete, unter [Releases](../../releases/latest).

## Dateien eines Releases

| Datei | Wofür |
|---|---|
| `Atemschutz-Setup-<version>.exe` | Programm für Windows 10 und 11 (64 Bit), mit eingebauter Datenbank |
| `Atemschutz-<version>-windows-x64.zip` | dasselbe ohne Setup: auspacken, `Atemschutz.exe` starten |
| `Atemschutz-<version>-macos-arm64.dmg` | Programm für Macs mit Apple-Chip (M1 und neuer), ab macOS 12 |
| `Atemschutz-<version>-macos-x64.dmg` | Programm für Macs mit Intel-Prozessor, ab macOS 12 |
| `Atemschutz-<version>.flatpak` | Programm für Linux-PCs (x86-64), auch für SteamOS |
| `Atemschutz-App-<version>.apk` | App für Android ab 8.0 |
| `Atemschutz-App-Setup-<version>.exe` | App für einen Windows-Laptop |
| `Atemschutz-App-<version>-windows-x64.zip` | dasselbe ohne Setup |
| `Atemschutz-Mobil-Dienst-Setup-<version>.exe` | Mobil-Dienst als Windows-Dienst: verbindet die Apps mit der Datenbank, auch bei geschlossenem Programm |
| `Atemschutz-Mobil-Dienst-<version>-windows-x64.zip` | dasselbe ohne Setup |
| `SHA256SUMS` | Prüfsummen: `sha256sum -c SHA256SUMS` |

Für iPhone und iPad gibt es die App im österreichischen App Store:
[Atemschutz OOE](https://apps.apple.com/at/app/atemschutz-ooe/id6843948946).

Der Mobil-Dienst für Linux-Server und Proxmox liegt in einem eigenen Repository:
[atemschutz-mobil-dienst](https://github.com/SnowfallA/atemschutz-mobil-dienst).

## Erstes Öffnen

**Windows:** Die Setups sind nicht signiert, Windows warnt deshalb: „Weitere Informationen“ und dann „Trotzdem
ausführen“ wählen. Neue Versionen über die alte installieren, die Daten bleiben.

**Mac:** Disk-Image öffnen und „Atemschutz-Verwaltung“ auf „Programme“ ziehen. Das Programm ist nicht bei Apple
notarisiert, macOS blockiert es deshalb beim ersten Öffnen: „Fertig“ wählen, dann in den Systemeinstellungen unter
„Datenschutz & Sicherheit“ ganz unten „Dennoch öffnen“. Nach jedem Update ist das einmal nötig.

**Linux:** `flatpak install --user Atemschutz-<version>.flatpak`. Beim ersten Mal lädt Flatpak die GNOME-Laufzeit von
Flathub dazu.

Die Atemschutz-Verwaltung ist ein eigenständiges Projekt und kein Angebot einer Behörde oder eines
Feuerwehrverbandes.

© David Luger. Es gelten die [Nutzungsbedingungen](NUTZUNGSBEDINGUNGEN.txt), sie liegen jedem Paket bei. Versionen bis 2.16.0 stehen
unter der EUPL-1.2.
