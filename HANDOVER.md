# Handover: Website mulligan-playgolf.com

Alles, was man braucht, um an der Website weiterzuarbeiten, ohne das App-Repo lesen zu müssen. Technische Einrichtung (Vercel, DNS, Postfach) steht in `README.md`.

Stand: 26.12.2026

## Worum es geht
- Coming-Soon-Seite für die iOS App **Mulligan: Play Golf** (Name im App Store, auf dem Homescreen "Mulligan").
- Positionierung: Golf-App für **Matchmaking, Netzwerk und Statistik**, deutschlandweit mit allen Golfclubs aus OpenStreetMap, später weitere Länder. Kostenlos für Spieler.
- Nicht mehr verwenden: "Social Golf Club", "Düsseldorf" als Standort der App, "Inner Circle". Düsseldorf bleibt nur als Sitz der GbR in den Rechtstexten.
- Betreiber: Becker & Groß GbR (Louis Becker, David Roman Groß), Talstraße 40, 40217 Düsseldorf. Kontakt `contact@mulligan-playgolf.com`.

## Zwei Repos
| Repo | Inhalt |
|---|---|
| `LoBecker/Mulligan-Play-Golf-Website` (dieses) | Website, Rechtstexte für Web und App Store, QR-Codes |
| `LoBecker/mulligan-ios` | iOS App, Supabase, Produktdoku (`docs/`), To-do-Liste (`docs/10-todo.md`) |

Die Website lag bis zum 1.11.2026 zusätzlich als Ordner `website/` im App-Repo. Der Ordner ist dort entfernt, gepflegt wird nur noch hier.

## Seiten ändern
1. Texte stehen in `_quellen/build.py`: Startseite im Block `T` (`de` und `en`), Partnerseite im Block `P`. Rechtstexte als HTML-Fragmente in `_quellen/rechtstexte/`.
2. Im Repo-Ordner `python3 _quellen/build.py` ausführen. Das erzeugt alle `.html`-Dateien neu. Die `.html`-Dateien nie von Hand ändern.
3. Committen und auf `main` pushen. Vercel veröffentlicht automatisch, Pull Requests bekommen eine Vorschau-Adresse.

Das Skript läuft mit dem Python des Mac (ab 3.9), ohne Zusatzpakete.

## Textregeln
Gleiche Regeln wie in der App:
- Informieren, nicht verkaufen.
- Kein Superlativ, kein Ausrufezeichen, keine Emojis, keine Gedankenstriche.
- Du-Form, kurze Sätze.
- Englisch locker und direkt.

Fester Claim: "Finde Mitspieler. Buche deinen Flight. Spiel öfter Golf." / "Find players. Book your flight. Play more golf."

## Was auf der Seite steht
- **Titel und Vorschau beim Teilen** (WhatsApp, iMessage): "Mulligan · Golf-App für Matches, Netzwerk und Statistik", englisch "Mulligan · The golf app for matches, people and stats". Kommt aus `title` und `desc` in `T`. Das Vorschaubild ist `og-image.jpg`.
- **Startseite:**
  - So funktioniert's: Finden, Spielen mit Karte je Loch, Aufsteigen, Vernetzen.
  - Warum Mulligan: Jede Runde zählt, Wettkampf ohne Startgeld, neue Leute, Statistik und Bestenlisten.
  - Mitmachen: Partner werden, Instagram.
- **Partnerseite:** für Golfclubs, Indoor-Anlagen, Trainer und Marken. Zusagen und Tickets für Events stehen als "folgen", weil sie in der ersten App-Version ausgeblendet sind. News favorisierter Clubs stehen auf der Startseite und im Feed der App. Tarife für Clubs nennt die Seite nicht, sie stehen nur im Portal.
- **Fußzeile auf allen Seiten:** "Mulligan · Play Golf", Partner, Impressum, Datenschutz, AGB, Instagram, Sprachwechsel.

## QR-Codes und Links
| Was | Datei | Ziel |
|---|---|---|
| App | `assets/img/qr-app.svg` | `https://mulligan-playgolf.com/app`. Leitet per `vercel.json` weiter, bis zum Launch auf die Startseite. Zum Launch nur das Ziel in `vercel.json` auf den App-Store-Link ändern, der Code bleibt gleich. |
| Instagram | `assets/img/qr-instagram.png` (400 px fürs Web) | `https://www.instagram.com/mulligan_playgolf/`, erzeugt in der Instagram-App. Original in voller Größe für Druck und Flyer: `_quellen/social/instagram-qr-mulligan_playgolf.png` |

| Private Club-Events | `/e/<token>`, `/en/e/<token>` (seit 29.12.2026) | Öffnet das Event in der App (Universal Links, `.well-known/apple-app-site-association`). Ohne App zeigt `e.html` eine Einladung mit Link zum App Store. Das Token ist der Zugang: `vercel.json` setzt für `/e/*` `Referrer-Policy: no-referrer`. Den Pfad nie in Analysen oder Logs auswerten. |

Auf dem Handy blendet die Seite die QR-Codes aus und zeigt nur Links.

## Rechtstexte
- **Inhalt:** Impressum, Datenschutz und AGB auf Deutsch (verbindlich) und Englisch. Sie gelten auch für die App. App Store Connect verlinkt `/datenschutz`.
- **Übereinstimmung mit der App:** Die Datenschutzerklärung beschreibt, was die App tatsächlich tut. Ändert sich die Datenverarbeitung der App, muss sie hier angepasst werden. Das gilt etwa für einen neuen E-Mail-Dienst (geplant ist Resend für Anmeldecodes), Stripe, Analyse- oder Absturz-SDKs, einen anderen Hoster oder den Wechsel zur UG.
- **Stand 1.11.2026 zum Standort:** Ohne Freigabe sortiert die App ab dem Heimatplatz oder einem selbst gewählten Ort, sonst nach Name.
- **Stand 1.11.2026 zum Feed:** Nach jeder Runde fragt die App, ob die Runde in den Feed soll.

## Offen
- [ ] Datenschutz 29.12.2026 (Statistiken für Clubs, private Events, Linien der Bahnen): erst mergen, wenn die App-Version mit diesen Funktionen erscheint und Louis die Migrationen eingespielt hat. Vorher anwaltlich prüfen lassen, ob Widerspruch für die Statistiken reicht (App-Repo `docs/recht/vor-dem-launch.md`, Nachtrag 29.12.2026).
- [x] Zum Launch (16.11.2026): Ziel von `/app` in `vercel.json` auf den App-Store-Link stellen, "Bald im App Store" in `_quellen/build.py` ändern und das Smart App Banner in beide Startseiten setzen (siehe `README.md`).
- [ ] Datenschutz zu Texas Scramble und App 1.1 (5.12.2026, PR #23): mergen, sobald die Gründer zugestimmt haben. Texas Scramble ist seit 1.12.2026 live, der Teil ist also sofort fällig. Danach im App-Repo den Punkt in `docs/10-todo.md` abhaken.
- [ ] Vercel-Tarif klären: Hobby ist nur für nicht kommerzielle Nutzung, sauber wäre Pro (siehe `README.md`).
- [ ] Zugang zu Vercel für David. Im Hobby-Tarif nicht möglich, im Pro-Tarif über ein Team.
- [x] Datenschutzerklärung ergänzen, sobald das eigene SMTP (Resend) für Anmeldecodes läuft (7.11.2026).
- [ ] Zum Launch: "Hinweis zur Testphase" oben in `_quellen/rechtstexte/datenschutz.html` und `privacy-en.html` entfernen, sobald Löschjobs, Inaktivität, Meldungs-Mail und Moderationsprotokoll (Paket 3 im App-Repo) laufen. Ebenso die Abschnitte zu Testprofilen (DS `#app-berichte`, AGB § 7 `#testprofile`) prüfen.
- [ ] Neue AGB-Fassung: Nummer und Datum in `_quellen/build.py` (`stand=` bei `agb.html` und `en/terms.html`) und in § 3 Abs. 3 ändern, gleichzeitig `private.current_terms_version()` und `LegalVersion.terms` in der App.
- [ ] Datenschutz für Geschäftskonten vervollständigen (Teil D "Konten für Clubs und Trainer", seit 26.12.2026): vor dem Einschalten der Schalter `organizations`, `trainers`, `partners` usw. die übrigen Punkte aus `docs/konten/manuell.md` im App-Repo ergänzen (Portal mit Hosting, Anträge und Rollen, Trainerprofil, Buchungen, Stripe, Partner-Beiträge, Challenges, Zahlen für Clubs). Liste im PR vom 26.12.2026. Vorher vom Anwalt prüfen lassen.
- [ ] Geplante Wortmarke: In `docs/recht/checkliste-gbr.md` im App-Repo steht "Mulligan: Play Golf". Die Markenrecherche steht noch aus.

## Verlauf
- 26.12.2026: Datenschutz an den Stand der App angeglichen (PR `texte/stand-2026-12-26`): News favorisierter Clubs auf Start und im Feed, neuer Abschnitt "Training und Meine Trainer" (gemerkte Trainer, freie Zeiten, Namen im Kalender-Abo des Trainers), neuer Teil D "Konten für Clubs und Trainer" mit Erinnerungen an die Greenfees, Kalenderabgleich im Trainer-Modus und Kalender-Abo für Trainer. Rechte und Änderungen heißen jetzt E und F, die Anker bleiben. Partnerseite: News auch im Feed. Stand 26.12.2026. Vor dem Mergen vom Anwalt prüfen lassen.
- 12.12.2026: Match-Links aus der App (`/m/<code>`, `/en/m/<code>`): Universal Links über `.well-known/apple-app-site-association` (Team `FDL6262UHK`, App `com.mulligan-playgolf.app`), Rewrites in `vercel.json` auf die Seiten `m.html` und `en/m.html` (Einladung mit App-Store-Knopf und Smart App Banner, `noindex`). Die Seite zeigt keine Match-Daten, Club und Zeit stehen im geteilten Text (Entscheidung David).
- 5.12.2026: Datenschutz zu Texas Scramble (seit 1.12.2026 in der Produktion): Teamkarte bei 2 gegen 2 gilt für beide im Team, jede Person aus dem Team kann sie eintragen und ändern, das andere Team bestätigt. Zählt nicht für Statistik und Bestenlisten. Dazu die Funktionen von App 1.1: Karte mit Clubs und Matches (Apple Karten), Standortfrage in der Einführung, Stärke und Baustelle (nur auf dem iPhone), Darstellung und Abschlagsfarbe auf dem Gerät, Demo-Konto für Apples Prüfung, Wortliste für Bahnen-Meldungen und eigene Plätze. Stand 5.12.2026.
- 28.11.2026: Hell und Dunkel (Entscheidung David). Ohne Wahl folgt die Seite dem Gerät, der runde Knopf neben DE/EN schaltet um und merkt sich die Wahl im Browser (localStorage "theme", `assets/theme.js`). Dafür CSP `script-src 'self'` statt `'none'`. Hell im Stil der Instagram-Videos, Farben als Variablen am Anfang und Ende von `assets/site.css`, Logos in Tinte (`*-dunkel.svg`). Datenschutz Abschnitt "Keine Cookies" in beiden Sprachen angepasst, Stand 28.11.2026 (David).
- 25.11.2026: Auf dem Handy ist der Knopf unter dem Hero jetzt ein echter Link zur App im App Store (vorher nur Text, Antippen tat nichts). Beschriftung "Im App Store laden" / "Download on the App Store". Beschreibung für Suchmaschinen und Teilen-Vorschau sagt nicht mehr "bald im App Store" (David).
- 13.11.2026: Prüfung neuer Fotos vor dem Veröffentlichen (App Store Richtlinie 1.2, Entscheidung der Gründer): Datenschutz `#app-fotopruefung` mit Zweck, Rechtsgrundlagen und Fristen, Resend auch für den Hinweis auf wartende Fotos, ersetzte Fotos spätestens am nächsten Tag gelöscht. AGB § 8 Abs. 4 und § 11 Werkzeuge. AGB-Fassung bleibt 1.0, Entscheidung der Gründer offen.
- 24.10.2026: Seite angelegt, Rechtstexte auf die Becker & Groß GbR umgestellt, Kontakt `contact@mulligan-playgolf.com` (Louis).
- 7.11.2026: Rechtstexte für den Launch an die App angeglichen (Prüfbericht vom 7.11.2026, PR `rechtstexte-launch`, übernimmt PR #6): Name nach außen nur mit Initial, Pflichtangaben, Statistik und Bestenlisten, Push und Glocke mit Fristen, Resend in Irland, Code eine Stunde, Wortliste, Meldungen, Feedback, Testumgebung, Hinweis zur Testphase, AGB als Fassung 1.0 mit Anhörung, § 327r BGB, Kündigung nur mit sachlichem Grund, Impressum mit § 5 DDG. Braucht nach Gesellschaftsvertrag § 7 Abs. 3 f die Zustimmung beider Gesellschafter.
- 1.11.2026: Texte auf die neue Positionierung umgestellt, Datenschutz zu Standort und Feed nachgezogen, Instagram mit QR-Code und Fußzeilen-Link ergänzt, `build.py` lauffähig mit Python 3.9 (David, aus PR #9 im App-Repo übernommen).
