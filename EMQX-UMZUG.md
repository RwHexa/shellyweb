# 🔄 Broker-Umzug: HiveMQ Cloud → EMQX Serverless

> Dokumentation des MQTT-Broker-Wechsels von SmartHomeRw im Dezember 2026.
> **Ergebnis:** Die App läuft ohne Code-Änderung auf EMQX. Nur die Zugangsdaten
> im Tab **VERBINDUNG** und die MQTT-Einstellungen in den Shellys wurden geändert.

---

## 📌 Anlass

HiveMQ stellt sein Serverless-Angebot (Free / Pay-as-you-go) zum **31.12.2026** ein.
SmartHomeRw brauchte deshalb einen neuen MQTT-Broker in der Cloud.

### Verglichene Alternativen

| Option | Bewertung |
|--------|-----------|
| **EMQX Serverless** | ✅ dauerhaft kostenloses Kontingent (1 Mio. Session-Minuten/Monat, reicht für ~23 Geräte im Dauerbetrieb), TLS und WebSocket inklusive |
| HiveMQ Starter | ❌ kostenpflichtig |
| Eigener Mosquitto-Broker | ❌ GitHub Pages läuft über HTTPS, daher wäre `wss://` mit eigenem Zertifikat und Portfreigabe nötig |

**Entscheidung:** EMQX Serverless. Bis alles umgezogen ist, laufen beide Broker parallel.

---

## 🔀 Was sich ändert und was gleich bleibt

| | HiveMQ Cloud (alt) | EMQX Serverless (neu) |
|---|---|---|
| Host | `xxx.s1.eu.hivemq.cloud` | `xxxxxxxx.ala.eu-central-1.emqxsl.com` |
| MQTT über TLS (Shelly) | Port 8883 | Port **8883** |
| WebSocket über TLS (Browser) | Port **8884** | Port **8084** |
| WebSocket-Pfad | `/mqtt` | `/mqtt` |
| Unverschlüsselt (1883) | nein | nein, nur TLS |
| Region | EU | AWS eu-central-1 (Frankfurt) |
| Benutzerverwaltung | Access Management | Access Control → Authentication |

Die App baut die Broker-Adresse als `wss://<Host>:<Port>/mqtt` aus den Daten im
Tab VERBINDUNG zusammen. Weil EMQX denselben Pfad `/mqtt` nutzt, ist die App
**broker-neutral**. Es ändern sich nur Host und Port.

> ⚠️ **Wichtigster Stolperstein:** Der WebSocket-Port ist bei EMQX **8084**,
> nicht 8884 wie bei HiveMQ. Die App schlägt im Feld PORT WSS noch 8884 vor.

---

## 1️⃣ EMQX Serverless einrichten

1. Konto anlegen auf [emqx.com](https://www.emqx.com/) → **EMQX Cloud** → **Serverless**
2. Deployment anlegen, Region **Europe / AWS (eu-central-1)**
3. In der Übersicht unter **MQTT Connection Information** notieren:
   - Address: `xxxxxxxx.ala.eu-central-1.emqxsl.com`
   - MQTT over TLS/SSL Port: `8883`
   - WebSocket over TLS/SSL Port: `8084`
4. **Access Control → Authentication → Add:** Benutzer und Passwort anlegen.
   Empfehlung: einen Benutzer für die Shellys und einen eigenen für die Web-App.
   Dann lässt sich der App-Zugang sperren, ohne alle Shellys neu einzurichten.
5. Das CA-Zertifikat wird **nicht** gebraucht: Shellys mit „Default TLS“ und
   Browser kennen die ausstellende Zertifizierungsstelle bereits.

---

## 2️⃣ Shelly Gen3 umstellen

Im Webinterface des Shellys unter **Settings → MQTT**:

| Feld | Wert |
|------|------|
| Enable | ✔ |
| Connection type | **Default TLS** |
| Server | `xxxxxxxx.ala.eu-central-1.emqxsl.com` (ohne Port, 8883 ist bei TLS Standard) |
| Username / Password | EMQX-Benutzer für die Shellys |
| MQTT prefix / Client ID | Standard lassen, z. B. `shelly1pmminig3-<MAC>` |
| Enable 'MQTT Control' | ✔ |
| Enable RPC over MQTT | ✔ |
| RPC status notifications over MQTT | ✔ (**davon lebt die App**) |
| Generic status update over MQTT | optional |

Nach **Save settings** startet der Shelly neu und meldet sich bei EMQX an.

> ℹ️ Ältere **Gen1**-Shellys können kein MQTT über TLS und lassen sich daher
> nicht direkt mit EMQX Serverless verbinden.

---

## 3️⃣ Shelly BLU Motion (Bewegungsmelder) mitnehmen

Der Bewegungsmelder hat selbst keine Verbindung zum Broker. Er sendet seine Werte
per Bluetooth (BTHome) in die Umgebung, und ein Shelly in Reichweite leitet sie
als Gateway über MQTT weiter. **Er zieht also mit dem Shelly um, an den er
gekoppelt ist.**

Umgesetzt durch Neukoppeln am neuen Shelly 1PM Mini Gen3:

1. **Settings → Bluetooth → Enable** ✔ → speichern
2. **Components** (Würfel-Symbol) → **Gerät hinzufügen** → Suche starten
3. Am BLU Motion **kurz die Taste drücken**, damit er sofort sendet
4. „Shelly BLU Motion – <MAC>“ auswählen, hinzufügen und benennen

Am Melder selbst ist nichts umzustellen. Er kann vorübergehend an altem und
neuem Shelly gleichzeitig eingetragen sein, beide empfangen dann parallel.

`wohnung.html` braucht keine Änderung. Die Seite nimmt das **erste Gerät der
Geräteliste** als Gateway, abonniert `<Gerät>/events/rpc` und meldet Bewegung,
sobald ein `NotifyStatus` einen `bthomesensor:…` mit `"value": true` enthält.

---

## 4️⃣ App umstellen

In jedem Browser (PC und Handy) einmal:

1. [Project1.html](https://rwhexa.github.io/shellyweb/Project1.html) öffnen → Tab **VERBINDUNG**
2. **Host:** `xxxxxxxx.ala.eu-central-1.emqxsl.com`
3. **Port WSS:** `8084`
4. **Benutzer / Passwort:** EMQX-Benutzer für die App
5. **VERBINDEN** → Status „VERBUNDEN“
6. Tab **GERÄTE** → Device-ID des Shellys eintragen (kleingeschrieben)

Die Daten liegen im localStorage des Browsers und gelten auch für `wohnung.html`.

---

## 🧪 Testen mit dem MQTT-Client der EMQX-Konsole

Unter **Diagnostics → MQTT Client** lässt sich die Verbindung ohne App prüfen.
`PREFIX` steht für den MQTT-Präfix des Geräts, z. B. `shelly1pmminig3-<MAC>`.

| Zweck | Topic | Nachricht |
|-------|-------|-----------|
| Alles vom Gerät mitlesen | Abo `PREFIX/#` | – |
| Alles am Broker mitlesen | Abo `#` | – |
| Online-Status | `PREFIX/online` | `true` / `false` (retained) |
| Laufende Meldungen | `PREFIX/events/rpc` | `NotifyStatus` (u. a. `voltage`, `apower`, Bewegungsmelder) |
| Messwerte anfordern | senden an `PREFIX/command/switch:0` | `status_update` (Format **Plaintext**) |
| Antwort darauf | `PREFIX/status/switch:0` | JSON mit `voltage`, `apower`, `current`, `aenergy` |
| Schalten | senden an `PREFIX/command/switch:0` | `on` / `off` / `toggle` |

### Stolpersteine aus den Tests

- Platzhalter `#` und `+` gelten **nur beim Abonnieren**. Senden an `xyz/#` funktioniert nicht.
- Senden an `/command/switch:0` **ohne Präfix** erreicht den Shelly nicht.
- Das Abo `/#` erfasst nur Topics, die mit `/` beginnen, also keine Shelly-Topics. Richtig ist `#`.
- `status_update` ist kein JSON: Im Web-Client das Format auf **Plaintext** stellen.
- In der App bedeutet „–“ bei Leistung, Strom oder Verbrauch den Wert **0**
  (kein Verbraucher angeschlossen). Das ist kein Verbindungsfehler.

---

## ✅ Ergebnis

| Schritt | Datum | Ergebnis |
|---------|-------|----------|
| EMQX-Deployment angelegt, Test mit MQTTX (Windows) | 28.11.2026 | ✅ Senden und Empfangen über TLS |
| Shelly 1PM Mini Gen3 auf EMQX | 08.12.2026 | ✅ online, liefert Spannung und Frequenz |
| Steuerungs-Seite (`Project1.html`) über EMQX | 13.12.2026 | ✅ verbunden, Schalten ein/aus, Messwerte |
| Shelly BLU Motion am neuen Shelly, Grundriss (`wohnung.html`) | 14.12.2026 | ✅ „Bewegung erkannt“ |

---

## 📝 Offene Punkte

- [ ] App auf dem Handy mit den EMQX-Daten einrichten
- [ ] Eigenen EMQX-Benutzer für die Web-App anlegen
- [ ] Übrige Shellys umstellen, danach BLU Motion am alten Shelly entfernen
- [ ] HiveMQ-Cluster bis 31.12.2026 abmelden
- [ ] Optional im Code (Delphi `Unit1.pas` bzw. `Unit1.html`, `wohnung.html`):
  - Port-Vorgabe `8884` → `8084`
  - Platzhalter `xxx.s1.eu.hivemq.cloud` und die Texte „SHELLY · MQTT · HIVEMQ“
    sowie „mit HiveMQ verbinden“ auf EMQX anpassen
- [ ] Prüfen: Die App abonniert für RPC-Antworten `PREFIX/rpc/reply` und setzt
  dieses Topic als `src`. Laut Shelly-Doku antwortet das Gerät auf `<src>/rpc`,
  also `PREFIX/rpc/reply/rpc`. Dann käme die Anfangsabfrage `Switch.GetStatus`
  nie an, und die Werte füllten sich erst mit dem nächsten `NotifyStatus`.
  Das betrifft beide Broker gleichermaßen.

---

## 🔒 Hinweis zur Sicherheit

Das Repository ist öffentlich. Broker-Adresse, Benutzer und Passwort stehen deshalb
**nicht** im Code und nicht in dieser Doku. Sie werden nur im Browser eingegeben und im
localStorage gespeichert. Für die Doku sind Host und Präfix durch `xxxxxxxx` bzw. `<MAC>` ersetzt.
