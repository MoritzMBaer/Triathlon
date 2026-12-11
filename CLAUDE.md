# Hinweise für die Arbeit an der App

- Bei jeder Änderung die Version erhöhen, und zwar an zwei Stellen gleich: `CACHE` in `sw.js` und `<meta name="app-version">` in `index.html` (z. B. `sed -i "s/tri-v148/tri-v149/" sw.js index.html`). Ganz unten auf jeder Seite zeigt die App „Version N“, bei abweichender Seite „· Seite …“.
- Neue Fassung auf dem iPhone: die Homescreen-App ganz schließen und neu öffnen. Der Lade-Knopf in der App holt nur Daten, nicht die App.
- iOS zeichnet den Rand unter der Statusleiste weich (direkt nach dem Start breiter, bis zum ersten Scrollen). Scharf erst ab 18 px + safe-area Abstand (16, 14, 10 px leicht unscharf). Entschieden am 25.11.2026: 6 px, Unschärfe bewusst akzeptiert. Nicht wieder auf 18 px stellen, außer auf Wunsch. Siehe Kommentar in `index.html` beim `.app`-Padding für Handys.
- Keine Geheimnisse ins Repo (es ist öffentlich): API-Schlüssel und App-Schlüssel liegen nur in den Skripteigenschaften des Apps Script.
- Blatt „Log“: Der Sync schreibt nur noch, wenn sich etwas geändert hat oder ein Fehler auftrat. Beim Kürzen (300 Zeilen) werden zuerst „Sync“/„Einstellungen“ gelöscht, Einträge wie „Wochencheck“ und „Plan geändert“ bleiben stehen. Nach 3 Fehlversuchen in Folge schickt das Script eine Mail (und eine, wenn es wieder klappt).
- Sicherung: Das Apps Script kopiert das Sheet jeden Sonntag 3–4 Uhr in den Drive-Ordner „Backup Triathlon-Sheet“ (ID in der Skripteigenschaft `BACKUP_ORDNER`) und behält 8 Kopien. Einschalten einmalig mit `sicherungEinschalten`.

## Trainingsplan planen oder ändern (Blatt „Plan“)

- Sportart „Stabi“ (früher „Mobility“): Dehnen, Mobilisieren und Kräftigen ohne Geräte für zu Hause. Blackroll und Massagepistole stehen nicht in der Einheit, sondern nur als Nachschlage-Karte auf der Seite Heute (nicht im Plan, ohne Abhaken).
- Stabi-Aufbau (seit Dezember 2026): Stabi A (Rumpf, Hüftbeuger, Oberkörper), B (Waden, Beinrückseite, Oberschenkel vorn) und C (Gesäß, Adduktoren, Brustwirbelsäule) im Wechsel, je etwa 3–4 Kräftigungs- und 3–4 Dehnübungen. In einer Runde A–B–C wird der ganze Körper einmal gedehnt; Schwerpunkt auf Hüftbeuger, Oberschenkel vorn und hinten, Gesäß, Wade, Brust/Brustwirbelsäule und Lat. Etwa einmal pro Woche „Stabi Ganzkörper“ mit längeren Dehnungen.
- Übungen vom Bikefit/Physio fest einplanen: Hip Airplanes, Single Leg RDL mit Innenrotation, Hamstring Curl mit Gymnastikball, Hüftbeuger mit Band (Stabi); Single Leg RDL mit Innenrotation und Kurzhantel, Bulgarian Split Squat (Kraft).
- Brust: „Bankdrücken mit Kurzhanteln“ statt Brustpresse (entschieden am 01.12.2026), keine geführte Langhantel.
- Schwimm-Technik: keine Wechselatmung mehr (atmet ohnehin alle 3 Züge, entschieden am 11.12.2026). Schwerpunkt ist der Armzug: Hundepaddeln mit Flossen (Ellbogen anwinkeln am Zuganfang) und Durchdrücken (Druckphase bis zur Hüfte) regelmäßig einplanen, gern zusammen mit Fäuste, Einarmig oder Wriggen.
- Schwimm-Material (Flossen, Pullbuoy, Paddles, Brett, Schnorchel) steht im Workout am Schritt als „… mit Flossen“ bzw. „mit Pullbuoy und Paddles“. Daraus baut die App unten in der Einheit die Zeile „Material“. Schnorchel nur, wenn eine Übung ihn wirklich braucht.
- Rad: Ausfahren in Stufen mit sinkender Leistung, insgesamt 5 min: auf Zwift „- 2m 58%“, „- 2m 52%“, „- 1m 47%“, draußen 55-60 %, 50-55 %, 45-50 %.
- Rad (Zwift): je Schritt ein einzelner Wert in % der FTP, weil Zwift keinen Bereich kennt („- 45m 68%“). Grundlage 68 %, lockere Rolle 65 %, Aufwärmen 55 %, Sweet Spot 89 %, Erholung dazwischen 60 %. Draußen („Rad“, Edge mit Powermeter) Bereiche, Grundlage 59-72 %.
- Titel im Blatt „Plan“: Kraft und Stabi ohne Varianten-Buchstaben („Kraft“, nicht „Kraft A“). Die App blendet solche Buchstaben ohnehin aus.

- Vorher immer beide Kalender prüfen: den Dienstkalender und den privaten Hauptkalender. Ganztägige private Termine (Ausflüge, Lehrgänge, Reisen) sind keine Trainingstage, höchstens Stabi.
- Termine am Tag beachten: Schwimmen nur an Tagen, an denen Zeit fürs Bad ist. Ist ein Tag knapp, dort lieber eine kurze Runde Laufen oder Rad statt Schwimmen.
- Beim Verschieben auch den Zieltag gegen beide Kalender prüfen, nicht nur den Ausgangstag.
- Jede Änderung im Blatt „Plan“ auch im Google-Kalender „Sport“ nachziehen (ganztägige Einträge Laufen, Rad, Schwimmen, Kraft; Stabi steht dort nicht).
- Bei Unsicherheit nachfragen statt selbst entscheiden: wenn unklar ist, wie lange ein privater Termin dauert, oder ob an dem Tag trotzdem trainiert werden soll.
- Gibt es in der Woche keinen passenden freien Tag, die Einheit streichen (Status „löschen“ mit kurzer Notiz) statt die Folgewoche zu überladen.
- Kurze oder lockere Läufe an Tagen mit 12-Stunden-Tagdienst sind in Ordnung.
- Nachtdienste (Beginn ab 17 Uhr) schützen:
  - Am Tag nach einem Nachtdienst keine harte Einheit (Intervalle, Tests, Sweet Spot/Tempo, Kraft mit Steigerung). Nur ganz locker oder Stabi. Stabi bleibt dann komplett, auch die Kräftigungsübungen (entschieden am 30.11.2026).
  - Zwischen zwei Nachtdiensten höchstens kurz und locker, ausdrücklich optional.
  - Nach zwei oder mehr Nächten am Stück ist auch der erste freie Tag nur locker; harte Einheiten frühestens am zweiten Tag.
  - Am Tag des ersten Nachtdienstes ist eine harte Einheit möglich, dann mit Notiz „vormittags“.
- Keine privaten Termindetails ins Repo schreiben (es ist öffentlich), nur allgemeine Regeln.
