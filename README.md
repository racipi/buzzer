# 🔔 TeamBuzzer

Der Buzzer fürs Teamevent. Der Host zeigt seinen Bildschirm auf dem Beamer, alle anderen buzzern mit dem Handy. Die Fragen stellst du mündlich.

Die App besteht aus **einer Datei** (`index.html`) und läuft auf GitHub Pages. Für die Live-Verbindung zwischen Handys und Beamer nutzt sie eine kostenlose **Firebase Realtime Database** von Google. Die Verbindung läuft über normales HTTPS und funktioniert deshalb auch in Firmen-WLANs und über mobile Daten.

---

## Einmalige Einrichtung (ca. 5 Minuten)

### 1. Firebase-Projekt anlegen
1. Öffne **https://console.firebase.google.com** und melde dich mit einem Google-Konto an.
2. Wähle **Projekt erstellen** und gib einen Namen ein, z. B. `teambuzzer`.
3. Google Analytics kannst du **ausschalten**. Klick danach auf **Projekt erstellen**.

### 2. Realtime Database erstellen
1. Wähle links **Build → Realtime Database** (auf Deutsch: „Erstellen → Realtime Database“).
2. Klick auf **Create Database**.
3. Wähle als Standort **Belgium (europe-west1)**, das ist der nächste zur Schweiz.
4. Wähle **Start in locked mode** und dann **Enable**.

### 3. Regeln setzen
Öffne in der Realtime Database den Tab **Rules**, ersetze den ganzen Inhalt durch Folgendes und klick auf **Publish**:

```json
{
  "rules": {
    "rooms": {
      "$code": {
        ".read": true,
        ".write": true,
        ".validate": "$code.matches(/^[A-Z0-9]{5}$/)"
      }
    }
  }
}
```

Damit kann man nur einzelne Räume lesen und schreiben, deren Code man kennt. Eine Liste aller Räume ist nicht abrufbar, und sonst ist nichts zugänglich.

### 4. Zugangsdaten holen
1. Klick oben links auf das **Zahnrad → Project settings** (Projekteinstellungen).
2. Ganz unten bei „Your apps“ das Symbol **`</>`** (Web) anklicken.
3. Gib einen Namen ein (z. B. `buzzer`) und klick auf **Register app**. Firebase Hosting brauchst du **nicht**.
4. Es erscheint ein Code-Block mit `const firebaseConfig = { ... }`. Diese Werte brauchst du gleich.

> **Achtung:** Prüfe, dass in diesem Block eine Zeile `databaseURL: "https://…firebasedatabase.app"` steht. Fehlt sie, kopiere die Adresse von oben auf der Realtime-Database-Seite (sie beginnt mit `https://` und endet mit `.firebasedatabase.app`).

### 5. Zugangsdaten in `index.html` eintragen
1. Öffne `index.html` in deinem GitHub-Repository und klick auf das **Stift-Symbol** (Edit).
2. Ganz oben steht der Block `window.FIREBASE_CONFIG = { ... }`. Fülle die leeren `""` mit deinen Werten, z. B.:
   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "AIzaSyB…",
     authDomain: "teambuzzer-12345.firebaseapp.com",
     databaseURL: "https://teambuzzer-12345-default-rtdb.europe-west1.firebasedatabase.app",
     projectId: "teambuzzer-12345",
     storageBucket: "teambuzzer-12345.firebasestorage.app",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abc123"
   };
   ```
3. Klick auf **Commit changes**. Nach 1–2 Minuten ist die neue Version online. Lade die Seite neu (am Handy evtl. zweimal).

Diese Zugangsdaten dürfen öffentlich sichtbar sein. Firebase schützt die Daten über die Regeln aus Schritt 3, nicht über den Schlüssel.

---

## Am Event

1. Öffne `https://DEIN-NAME.github.io/teambuzzer/` auf dem Laptop am Beamer und erstelle einen Raum.
2. Alle scannen den QR-Code oder geben den 5-stelligen Code ein.
3. Stell die Frage. Wer zuerst drückt, erscheint gross, darunter die Rangliste mit „+X ms“.

| Taste | Aktion |
|---|---|
| **Leertaste** / R / Enter | Zurücksetzen → nächste Runde |
| **L** | Buzzer sperren / freigeben |
| **Q** | QR-Code & Teilnehmerliste ein/aus |
| **F** | Vollbild |

- **🔗 Host-Link:** Damit steuerst du den Raum auch von einem zweiten Gerät aus. Gib den Link nicht weiter.
- **✕ neben einem Namen** (beim Darüberfahren) entfernt eine Person.
- **✕ Schliessen** löscht den Raum. Alle Handys kehren dann zur Startseite zurück.

## Gut zu wissen

- **Fairness:** Die Zeit jedes Buzzers wird von Firebase beim Eintreffen auf dem Server gestempelt, also nicht auf dem Handy. Wer im gleichen WLAN sitzt, hat praktisch gleiche Bedingungen.
- **Neu laden ist kein Problem.** Raum, Teilnehmende und Rangliste liegen in der Datenbank. Host und Handys sind nach dem Neuladen sofort wieder drin.
- **Kosten:** Der kostenlose Firebase-Plan „Spark“ reicht für Teamevents. Er erlaubt eine begrenzte Zahl gleichzeitiger Verbindungen (zurzeit 100). Bei sehr grossen Gruppen also vorher prüfen.
- **Aufräumen:** Räume, die nicht über „✕ Schliessen“ beendet werden, bleiben in der Datenbank liegen. Sie brauchen kaum Platz. Du kannst sie bei Bedarf in der Firebase-Konsole unter `rooms` löschen.

## Fehlersuche

| Meldung | Lösung |
|---|---|
| „Noch ein Schritt: Firebase verbinden“ | Die Zugangsdaten fehlen in `index.html` (Schritt 5). |
| „Firebase verweigert den Zugriff“ | Die Regeln aus Schritt 3 sind nicht veröffentlicht (**Publish** vergessen?). |
| Lädt ewig / „Keine Verbindung“ | Prüfe, ob `databaseURL` stimmt und das Gerät Internet hat. |
| Handy zeigt noch die alte Version | Seite neu laden. GitHub Pages braucht nach dem Speichern 1–2 Minuten. |

## Lizenzen

- QR-Code-Generator: „QRCode for JavaScript“ © 2009 Kazuhiko Arase (MIT), Node-Fassung aus qrcode-terminal (Apache 2.0), in `index.html` eingebettet.
- Firebase JavaScript SDK (Apache 2.0) wird von gstatic.com geladen.
