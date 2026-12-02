## Herunterladen

| Dein Mac | Datei |
|---|---|
| **Apple-Chip** (M1, M2, M3, M4 …) | `Grundriss-VERSION-arm64.dmg` |
| **Intel-Prozessor** | `Grundriss-VERSION-x64.dmg` |

Welchen Mac du hast: Apple-Menü  → **Über diesen Mac** → Zeile „Chip“ (Apple) bzw. „Prozessor“ (Intel).
Benötigt macOS 12 (Monterey) oder neuer.

## Installieren

1. Die `.dmg`-Datei unten unter **Assets** anklicken und herunterladen.
2. Die heruntergeladene Datei doppelklicken.
3. Im Fenster **Grundriss** auf den Ordner **Programme** ziehen.
4. Grundriss im Programme-Ordner (oder über Launchpad/Spotlight) öffnen.

### Beim allerersten Start

Die App ist nicht bei Apple registriert (das erfordert ein kostenpflichtiges Entwicklerkonto). macOS fragt deshalb einmalig nach:

- **macOS 15 (Sequoia) und neuer:** Es erscheint „Apple konnte nicht überprüfen …“ → **Fertig** klicken. Dann **Systemeinstellungen → Datenschutz & Sicherheit** öffnen, nach unten scrollen und bei „Grundriss“ auf **Dennoch öffnen** klicken, mit Passwort oder Touch ID bestätigen.
- **macOS 12–14:** Im Programme-Ordner **Rechtsklick auf Grundriss → Öffnen → Öffnen**.

Danach startet Grundriss ganz normal per Doppelklick. Sollte macOS die App als „beschädigt“ bezeichnen, einmal im Terminal ausführen:

```
xattr -dr com.apple.quarantine /Applications/Grundriss.app
```

PDFs öffnest du per ⌘O, per Drag & Drop oder im Finder über **Rechtsklick → Öffnen mit → Grundriss**.
