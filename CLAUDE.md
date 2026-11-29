# Hinweise für die Arbeit an der App

- Bei jeder Änderung die Version erhöhen, und zwar an zwei Stellen gleich: `CACHE` in `sw.js` und `<meta name="app-version">` in `index.html` (z. B. `sed -i "s/tri-v148/tri-v149/" sw.js index.html`). Ganz unten auf jeder Seite zeigt die App „Version N“, bei abweichender Seite „· Seite …“.
- Neue Fassung auf dem iPhone: die Homescreen-App ganz schließen und neu öffnen. Der Lade-Knopf in der App holt nur Daten, nicht die App.
- iOS zeichnet den Rand unter der Statusleiste weich (direkt nach dem Start breiter, bis zum ersten Scrollen). Scharf erst ab 18 px + safe-area Abstand (16, 14, 10 px leicht unscharf). Entschieden am 25.11.2026: 6 px, Unschärfe bewusst akzeptiert. Nicht wieder auf 18 px stellen, außer auf Wunsch. Siehe Kommentar in `index.html` beim `.app`-Padding für Handys.
- Keine Geheimnisse ins Repo (es ist öffentlich): API-Schlüssel und App-Schlüssel liegen nur in den Skripteigenschaften des Apps Script.

## Trainingsplan planen oder ändern (Blatt „Plan“)

- Sportart „Stabi“ (früher „Mobility“): Dehnen, Mobilisieren und Kräftigen ohne Geräte für zu Hause. Blackroll und Massagepistole stehen nicht in der Einheit, sondern nur als Nachschlage-Karte auf der Seite Heute (nicht im Plan, ohne Abhaken).
- Schwimm-Material (Flossen, Pullbuoy, Paddles, Brett, Schnorchel) steht im Workout am Schritt als „… mit Flossen“ bzw. „mit Pullbuoy und Paddles“. Daraus baut die App unten in der Einheit die Zeile „Material“. Schnorchel nur, wenn eine Übung ihn wirklich braucht.
- Rad: Ausfahren in Stufen mit sinkender Leistung, insgesamt 5 min: „- 2m 55-60%“, „- 2m 50-55%“, „- 1m 45-50%“ (statt einem Block 48-57 %).
- Rad-Grundlage: bei „Rad (Zwift)“ 65-72 % (Zwift zeigt nur die Mitte des Bereichs, bei 59-72 % war das zu locker), bei „Rad“ draußen mit dem Edge 59-72 %. Lockere Rolle und Erholung bleiben bei 59-72 %.
- Titel im Blatt „Plan“: Kraft und Stabi ohne Varianten-Buchstaben („Kraft“, nicht „Kraft A“). Die App blendet solche Buchstaben ohnehin aus.

- Vorher immer beide Kalender prüfen: den Dienstkalender und den privaten Hauptkalender. Ganztägige private Termine (Ausflüge, Lehrgänge, Reisen) sind keine Trainingstage, höchstens Stabi.
- Termine am Tag beachten: Schwimmen nur an Tagen, an denen Zeit fürs Bad ist. Ist ein Tag knapp, dort lieber eine kurze Runde Laufen oder Rad statt Schwimmen.
- Beim Verschieben auch den Zieltag gegen beide Kalender prüfen, nicht nur den Ausgangstag.
- Jede Änderung im Blatt „Plan“ auch im Google-Kalender „Sport“ nachziehen (ganztägige Einträge Laufen, Rad, Schwimmen, Kraft; Stabi steht dort nicht).
- Bei Unsicherheit nachfragen statt selbst entscheiden: wenn unklar ist, wie lange ein privater Termin dauert, oder ob an dem Tag trotzdem trainiert werden soll.
- Gibt es in der Woche keinen passenden freien Tag, die Einheit streichen (Status „löschen“ mit kurzer Notiz) statt die Folgewoche zu überladen.
- Kurze oder lockere Läufe an Tagen mit 12-Stunden-Tagdienst sind in Ordnung.
- Nachtdienste (Beginn ab 17 Uhr) schützen:
  - Am Tag nach einem Nachtdienst keine harte Einheit (Intervalle, Tests, Sweet Spot/Tempo, Kraft mit Steigerung). Nur ganz locker oder Stabi ohne Kraftteil (Kräftigungsübungen wie Copenhagen, Glute Bridge, Wadenheben, Pogo dann streichen oder per Notiz weglassen; Dehnen und Blackroll sind in Ordnung).
  - Zwischen zwei Nachtdiensten höchstens kurz und locker, ausdrücklich optional.
  - Nach zwei oder mehr Nächten am Stück ist auch der erste freie Tag nur locker; harte Einheiten frühestens am zweiten Tag.
  - Am Tag des ersten Nachtdienstes ist eine harte Einheit möglich, dann mit Notiz „vormittags“.
- Keine privaten Termindetails ins Repo schreiben (es ist öffentlich), nur allgemeine Regeln.
