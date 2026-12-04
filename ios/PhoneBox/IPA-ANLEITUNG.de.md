# PhoneBox als IPA aufs iPhone bringen

Eine IPA kann nur auf macOS mit Xcode gebaut werden. Ohne eigenen Mac übernimmt das ein kostenloser
macOS-Runner von GitHub Actions (Workflow `.github/workflows/ios-ipa.yml`).

## 1. IPA bauen (ohne Mac)

1. Auf GitHub ein **neues Repository** anlegen (privat ist okay) und den kompletten Inhalt dieses Ordners
   hochladen/pushen, oder `ersinkoc/phonebox` forken und die geänderten Dateien übernehmen:
   - `.github/workflows/ios-ipa.yml`
   - `ios/PhoneBox/project.yml`
   - `ios/PhoneBox/PhoneBox/Assets.xcassets/` (App-Icon)
2. Im Repository: **Actions** → bei Bedarf Workflows aktivieren → **ios-ipa** → **Run workflow**.
3. Nach ca. 5–10 Minuten unten beim Lauf das Artefakt **phonebox-ios-ipa** herunterladen. Darin:
   - `PhoneBox-unsigned.ipa` – für Sideloadly / AltStore / SideStore
   - `PhoneBox-trollstore.tipa` – für TrollStore
   - `SHA256SUMS.txt`

Alternativ ein Tag `ios-v0.1.0` pushen; dann landet die IPA zusätzlich in einem GitHub-Release.

## 2. Aufs iPhone installieren

Die IPA ist **unsigniert** (Apple erlaubt nichts anderes ohne Entwickler-Zertifikat). Sie wird beim
Installieren mit deiner eigenen Apple-ID signiert:

- **Sideloadly** (Windows/macOS, am einfachsten): iPhone per USB anschließen, IPA hineinziehen,
  Apple-ID eingeben, Start. Danach auf dem iPhone unter *Einstellungen → Allgemein → VPN & Geräteverwaltung*
  dem Entwickler vertrauen. Ab iOS 16 zusätzlich *Einstellungen → Datenschutz & Sicherheit → Entwicklermodus*
  einschalten.
- **AltStore / SideStore**: IPA über die App öffnen und installieren.
- **TrollStore** (nur bestimmte iOS-Versionen): `PhoneBox-trollstore.tipa` öffnen – bleibt dauerhaft installiert.

Mit einer kostenlosen Apple-ID läuft die Signatur nach **7 Tagen** ab und muss erneuert werden
(AltStore/SideStore machen das automatisch). Mit einem bezahlten Developer-Account (99 $/Jahr) ein Jahr.

## 3. Mit dem PC koppeln

1. Desktop-Agent installieren (siehe Haupt-README) und in den Einstellungen (`http://127.0.0.1:8765`)
   **Allgemein → WLAN & Tailscale → „Telefon ohne USB-Kabel verbinden lassen“** aktivieren, speichern,
   Agent neu starten.
2. **„Telefon über WLAN koppeln“** wählen → QR-Code erscheint.
3. In der iOS-App **QR-Code scannen**, Prüfcode vergleichen, **Koppeln**. Zugriff aufs **lokale Netzwerk**
   erlauben.

USB funktioniert nach der ersten WLAN-Kopplung ebenfalls (siehe `README.md` in diesem Ordner).

## Einschränkungen gegenüber Android

Die iOS-App ist laut Projekt **experimentell**: kein Live-Event-Stream (Polling, etwas langsamer), keine
Android-spezifischen Funktionen (Helligkeit, Sensoren, Lautstärketasten zum Blättern, Akku des Telefons,
Diktat, Haptik u. a.), die App muss im Vordergrund bleiben.
