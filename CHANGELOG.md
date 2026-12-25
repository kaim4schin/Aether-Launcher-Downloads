# Änderungsprotokoll

## [v0.5.4](https://github.com/kaim4schin/Aether-Launcher-Downloads/releases/tag/v0.5.4) · Öffentliche Version für Windows x64

- Die gemeinsame Navigation verbindet Dashboard, Bibliothek, Sammlungen, Statistiken, Customizing und Einstellungen. Mit F11 wechselst du in den Vollbildmodus.
- Automatische Sammlungen gruppieren Spiele nach Titel, Favoriten und Spielzeit. Eigene Sammlungen kannst du separat anlegen und durchsuchen.
- Die Statistik zeigt Spielzeiten nach Zeitraum, Cover und Plattformlogos. Die erweiterte Bildsuche unterscheidet Cover und breite Hintergrundbilder besser.
- Schnellstart, Spiel- und Overlay-Erkennung wurden überarbeitet. Lokale Spiele wie DataCenter Tycoon werden besser zugeordnet.
- Unter **Customizing → Layout** kannst du die neuen Startanimationen für Aether und Spiele ansehen.

### Installation und Grenzen

Beende Aether auch im Infobereich und installiere **Aether-Setup.exe** über die bisherige Desktop-Version. Die lokalen Daten bleiben erhalten. Ab v0.5.3 findest du das Update unter **Einstellungen → Updates → Nach Updates suchen**. Verwende dafür den öffentlichen Kanal ohne Testtoken.

Das Setup ist unsigniert. Intel PresentMon ist optional. Overlay und Spielzeiterkennung hängen vom Spiel und Fenstermodus ab. Die lokale Genrezuordnung nutzt Titelregeln und kann unvollständig sein.

**Aether-Setup.exe** · 268.529.152 Bytes  
SHA-256 `373de3c1f5841485ccd23370fc1899ff590b044d1ccb9a783ba5d7fe8f596667`

## [v0.5.3 · Spiele per Rechtsklick verwalten](https://github.com/kaim4schin/Aether-Launcher-Downloads/releases/tag/v0.5.3)

Auf dem Dashboard und in der Bibliothek öffnet ein Rechtsklick das Menü für das angeklickte Spiel. Das funktioniert auch, wenn gerade ein anderes Spiel ausgewählt ist.

- **Spielen** startet das Spiel direkt.
- **Installationsordner öffnen** zeigt die Spieldateien im Windows-Explorer.
- **Spiel deinstallieren** zeigt zuerst den Spielnamen und den Installationspfad. Du kannst abbrechen. Nach deiner Bestätigung übernimmt Steam oder das zugehörige Deinstallationsprogramm. Ist die Zuordnung unklar, öffnet Aether die Liste der installierten Apps in Windows.

Beende laufende Spiele vor der Deinstallation. Aether löscht selbst keine Spielordner.

**Update von v0.5.2** – Profil und Bibliothek bleiben erhalten. Beende Aether vor der Installation auch im Infobereich.

**Windows x64** · Aether-Setup.exe · 268 MB · Unsignierte Testversion

**SHA-256** · 0d6860dc0a29a6c3a7357370cc62c7674c2cabbb11cd4b93d9968856cfa18e25

---

[Zum Release v0.5.2](https://github.com/kaim4schin/Aether-Launcher-Downloads/releases/tag/v0.5.2)

## v0.5.2 · Dashboard und Spielvorschauen

**Windows x64 · 268 MB · öffentliche Testversion · nicht digital signiert**

[**Aether-Setup.exe herunterladen**](https://github.com/kaim4schin/Aether-Launcher-Downloads/releases/download/v0.5.2/Aether-Setup.exe)

### Dashboard und Spielvorschauen

- Die anklickbare Vorschauleiste zeigt je nach Fensterbreite zwei bis sechs Spiele. Wähle ein Cover für die große Ansicht. Das Spiel startet erst über **Spiel starten**.
- Die dunkle Oberfläche nutzt tiefes Blau und hellere Karten. Das helle Design hat kühlere Flächen. Akzentfarben aus Covern sind dezenter.
- Fehlt ein Hintergrundbild und ein Cover, kann Aether das lokale Spielsymbol vor einem weichgezeichneten Hintergrund zeigen.

### Bibliothek und Customizing

- Wähle eine Plattform und kombiniere den Filter mit der Titelsuche. Der Zähler zeigt Treffer und Gesamtzahl.
- Die Coverbreite passt sich an das Fenster und die geöffnete Detailleiste an.
- Blättere unter **Customizing** durch deine Spiele. Die Live-Vorschau zeigt Hintergrund, Cover, Plattform und erfasste Spielzeit. **Zur Bibliothek** öffnet die Details des ausgewählten Spiels.

### Installation und Update

Mit v0.5.1 kannst du unter **Einstellungen → Updates → Nach Updates suchen** die neue Version abrufen. Für die manuelle Installation beende Aether im Windows-Infobereich und öffne **Aether-Setup.exe**. Die Installation funktioniert offline und ohne Entwicklermodus. Profil und Bibliothek bleiben erhalten.

**SHA-256 · Aether-Setup.exe**

`94782573F64FE97DBFE76EBCB0488E04F218DCF9F8695D8316BAF40354E5F660`

---

[Zum Release v0.5.1](https://github.com/kaim4schin/Aether-Launcher-Downloads/releases/tag/v0.5.1)

## v0.5.1 · Updates im Launcher

Erste öffentliche Testversion für Windows x64. Der Installer ist nicht digital signiert.

### Neu in v0.5.1

- **Updates im Launcher** – Unter **Einstellungen → Updates** kannst du sofort suchen oder die automatische Prüfung beim Start und alle zwölf Stunden einschalten. Für öffentliche Updates brauchst du kein GitHub-Konto.
- **Änderungen vor dem Download** – Aether zeigt die Versionshinweise und die Downloadgröße an. Du entscheidest, wann du das Setup öffnest.
- **Geprüfter Download** – Aether vergleicht Dateigröße und SHA-256-Prüfsumme mit GitHub und verwirft unvollständige Downloads.

### Ebenfalls enthalten

- Eine gemeinsame Bibliothek für Steam, Epic Games, Ubisoft Connect, EA und manuell installierte Spiele.
- Lokales Profil, automatische Spielsuche, anpassbares Dashboard und Spielzeiterfassung.
- Offline-Installation ohne Windows-Entwicklermodus. Intel PresentMon für die FPS-Anzeige ist optional und installiert mit Administratorbestätigung eine App und einen Dienst.

### Installation

1. Lade **Aether-Setup.exe** unter **Assets** herunter (268 MB). Die automatisch erstellten GitHub-Archive enthalten nur die Dokumentation.
2. Falls Aether läuft, beende es über das Symbol im Windows-Infobereich.
3. Öffne das Setup, lies die Testbedingungen und wähle die gewünschten Optionen. Die Installation benötigt keine weiteren Downloads.

### Hinweise

Die automatische Update-Suche ist anfangs ausgeschaltet. Bei der Suche erhält GitHub deine IP-Adresse. Die optionale Online-Bildsuche kann Spieltitel oder Steam-ID und IP-Adresse an die jeweiligen Anbieter übertragen. Profil und Bibliothek werden lokal gespeichert.

**SHA-256 · Aether-Setup.exe**

`DA098FF0220953A7BDB1DD48EA0DB55DAFC88955DDF97E74E7F4F55EB829988C`