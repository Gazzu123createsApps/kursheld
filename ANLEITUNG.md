# Kursheld – Anleitung

Kursheld ist ein Börsen-Simulator mit Spielgeld. Er läuft im Browser und lässt sich auf Android und Windows wie eine echte App installieren.

- 10.000 € Startkapital für jedes neue Konto
- 1 Spieltag = 5 echte Minuten, 1 Spieljahr = 360 Spieltage (≈ 30 Stunden)
- 47 ausgedachte Anlagen, viele davon mit Dividende: ETFs, Aktien, Anleihen, Rohstoffe (Gold, Öl), Krypto, dazu Tagesgeld
- Kurs-Wecker: Benachrichtigung, wenn ein Kurs einen Wert über- oder unterschreitet
- Limit-Orders: automatisch kaufen oder verkaufen, wenn ein Kurs deinen Wert erreicht
- Vokabeln abfotografieren und abfragen lassen: 20 € pro richtiger Antwort, höchstens 2.000 € pro Kalendertag
- Rangliste der 100 reichsten Spieler, dazu Computer-Gegner mit festen Strategien
- Wettkämpfe mit Freunden (Depot-Duell, Rendite-Rennen, Freundes-Liga) und Gilden mit gemeinsamer Kasse – Einladung per Link oder Code

---

## 1. Online stellen (kostenlos mit GitHub Pages)

Damit man die App installieren kann, braucht sie eine eigene **https-Adresse**.

1. Auf <https://github.com> ein kostenloses Konto anlegen.
2. Oben rechts **+ → New repository**, Name z. B. `kursheld`, auf **Public** stellen, **Create repository**.
3. Auf **uploading an existing file** klicken und **alle Dateien** aus diesem ZIP hineinziehen (es gibt keinen Unterordner). Dann **Commit changes**.
4. Im Repository **Settings → Pages**: bei *Branch* `main` und `/ (root)` wählen, **Save**.
5. Nach 1–2 Minuten ist die App unter `https://DEINNAME.github.io/kursheld/` erreichbar.

## 2. Als App installieren

**Android (Chrome):** Adresse öffnen → Menü ⋮ → **App installieren**. Kursheld steht danach im App-Menü.

**Windows (Edge oder Chrome):** Adresse öffnen → in der Adresszeile auf das Symbol **App installieren** klicken. Kursheld bekommt ein eigenes Fenster, einen Startmenü-Eintrag und lässt sich an die Taskleiste anheften. Alternativ in der App unter **Profil → App installieren**.

**iPhone (Safari):** Teilen → **Zum Home-Bildschirm**.

## 3. Jugendschutz mit Family Link

Nach der Installation über Chrome wird Kursheld von Android als eigene App eingetragen. In der Family-Link-App der Eltern:

**Kind auswählen → Bildschirmzeit/Steuerung → App-Limits → Kursheld** und dann
- **Immer zulassen** (zählt nicht zur Bildschirmzeit, „unbegrenzt“),
- **Limit festlegen** oder
- **Blockieren**.

Bitte einmal ausprobieren, ob Kursheld dort in der Liste auftaucht. Falls nicht: Schritt 5 (echte Android-App über PWABuilder) nehmen – eine App aus dem Play Store lässt sich auf jeden Fall steuern.

## 4. Online-Konten und weltweite Rangliste (Firebase, kostenlos)

Ohne diesen Schritt läuft alles **nur auf dem jeweiligen Gerät**: Konten und Rangliste sieht man nur dort. Für Konten, die auf Handy **und** PC funktionieren, und eine Rangliste mit allen Spielern braucht Kursheld einen Online-Speicher. Dafür braucht man ein Google-Konto (bei Kindern am besten von den Eltern einrichten lassen).

1. <https://console.firebase.google.com> öffnen → **Projekt hinzufügen**, Name z. B. `kursheld` (Google Analytics kann aus bleiben).
2. Auf der Projektseite das Symbol **</> (Web)** anklicken, App-Name `Kursheld`, **App registrieren**. Es erscheint ein Block `const firebaseConfig = { ... }`.
3. Die Werte `apiKey`, `authDomain`, `projectId` und `appId` in die Datei **`firebase-config.js`** eintragen (Beispiel steht in der Datei) und die geänderte Datei wieder bei GitHub hochladen.
4. Links **Build → Authentication → Jetzt starten → Anmeldemethode → E-Mail/Passwort** aktivieren.
   (Kursheld benutzt intern Spielername + Passwort, echte E-Mail-Adressen werden nicht gebraucht.)
5. **Authentication → Einstellungen → Autorisierte Domains → Domain hinzufügen:** `DEINNAME.github.io`
6. Links **Build → Firestore Database → Datenbank erstellen**, Standort z. B. `europe-west3 (Frankfurt)`, **Produktionsmodus**.
7. In Firestore auf **Regeln** gehen, alles löschen, den Inhalt der Datei **`firestore.rules`** einfügen und **Veröffentlichen**.

Danach fragt Kursheld beim Start nach Spielername und Passwort. In der Rangliste steht dann „Online – alle Spieler“.
Der kostenlose Firebase-Tarif reicht für einige Tausend Spieler.

**Datenschutz:** Gespeichert werden nur Spielername, Passwort (verschlüsselt durch Google) und der Spielstand. Den Spielernamen sehen alle in der Rangliste – also keinen echten Namen benutzen. Unpassende Namen kann man in der Firebase-Konsole unter *Firestore → leaderboard* löschen.

## 5. Echte App-Datei für Windows oder den Play Store (optional)

Auf <https://www.pwabuilder.com> die Adresse aus Schritt 1 eingeben → **Package for stores**:
- **Windows:** *Test Package* ergibt eine `.msix`-Datei zum direkten Installieren, *Store Package* ist für den Microsoft Store.
- **Android:** ergibt eine App-Datei für den Google Play Store (dafür braucht man ein Google-Play-Entwicklerkonto, einmalig 25 $). Selbst installierte `.apk`-Dateien werden auf Kinder-Konten oft blockiert.

## Gut zu wissen

- **Vokabeln fotografieren:** Gedruckte Listen (Schulbuch) werden gut erkannt, Handschrift oft schlecht. Nach dem Foto kann man alles korrigieren. Beim ersten Mal lädt die Texterkennung einmalig Daten aus dem Internet. In der Vorschau innerhalb von Claude liest Claude selbst das Foto (meist genauer).
- **Kurse:** Sind für alle gleich und werden aus der Uhrzeit berechnet. Eine falsch gestellte Geräte-Uhr verschiebt die Kurse.
- **Schummeln:** Spielstände werden auf dem Gerät berechnet. Wer sich mit Programmierkenntnissen Mühe gibt, könnte schummeln. Für ein Familien-/Klassenspiel reicht das; einen echten Schummelschutz gäbe es nur mit eigener Server-Logik.
- **Updates:** Geänderte Dateien einfach bei GitHub ersetzen. Die installierte App holt sich die neue Version beim nächsten Start mit Internet.
- Kursheld ist ein **Lernspiel**. Alle Firmen sind ausgedacht, alles ist Spielgeld, nichts davon ist eine Anlageempfehlung.


---

## Kurs-Wecker

Auf der Seite jeder Anlage (und unter **Depot → Kurs-Wecker**) stellst du ein, ab welchem Wert du Bescheid bekommen willst – wahlweise wenn der Kurs **über** den Wert steigt oder **unter** den Wert fällt. Beim ersten Wecker fragt dein Gerät, ob Benachrichtigungen erlaubt sind.

- Es klingelt, solange Kursheld offen ist (auch minimiert oder im Hintergrund).
- Ist die App ganz geschlossen, kann sie nicht klingeln – dafür bräuchte man einen eigenen Server. Beim nächsten Öffnen wird nachgeprüft, ob der Wert inzwischen erreicht wurde, und die App zeigt, *wann* das passiert ist (bis zu 48 Stunden zurück).
- Wecker werden im Spielstand gespeichert (bei Online-Konten also auch auf anderen Geräten).

## Limit-Orders

Auf der Seite jeder Anlage gibt es die Karte **Limit-Order**. Es gibt drei Arten:

- **📥 Günstig kaufen:** Kursheld kauft für deinen Betrag, sobald der Kurs auf deinen Wert fällt (oder darunter). Der Wert muss unter dem aktuellen Kurs liegen.
- **💰 Gewinn mitnehmen:** Kursheld verkauft, sobald der Kurs auf deinen Wert steigt (oder darüber). Dafür musst du die Anlage im Depot haben.
- **🛡️ Verlust begrenzen (Stop-Loss):** Kursheld verkauft, sobald der Kurs auf deinen Wert fällt (oder darunter).

Beim Verkaufen kannst du einen Betrag eingeben oder das Feld leer lassen, dann wird alles verkauft. Orders bleiben gültig, bis sie ausgeführt oder gelöscht werden (höchstens 30 offene). Jede Ausführung kostet wie sonst 1 € Gebühr.

- Bargeld wird **nicht reserviert**. Fehlt es im Moment der Ausführung, wird die Order mit einer Meldung abgebrochen.
- Wird eine Verkaufs-Order ausgeführt und das Depot ist danach leer, werden die anderen Verkaufs-Orders derselben Anlage automatisch gestrichen. So kannst du „Gewinn mitnehmen" und „Verlust begrenzen" gleichzeitig stellen.
- Auch hier gilt: Ist die App geschlossen, wird nichts ausgeführt. Beim nächsten Öffnen prüft Kursheld bis zu 5 Tage zurück und führt die Order zu dem Kurs und der Uhrzeit aus, an der der Wert erreicht wurde.

## Updates ohne Neuinstallation

Neue Version einspielen: im GitHub-Repository **Add file → Upload files**, die neuen Dateien hochladen (gleiche Namen werden ersetzt) und **Commit changes**.

Alle installierten Apps (Handy, Windows) prüfen regelmäßig, beim Öffnen und alle 10 Minuten, ob es eine neue Version gibt, und zeigen dann **„Neue Version verfügbar – Jetzt aktualisieren"**. Der Spielstand bleibt erhalten, es wird nichts zusätzlich installiert. Unter **Profil → Nach Update suchen** geht es auch von Hand. GitHub braucht nach dem Hochladen 1–2 Minuten.

## Ereignisse, Crashs und Booms

Etwa an jedem vierten Spieltag passiert etwas: Nachrichten zu einzelnen Firmen, ganzen Branchen oder dem ganzen Markt. Sie erscheinen groß als Pop-up und unter **Markt → Börsen-Nachrichten**. Selten (etwa einmal pro Tag echter Zeit) gibt es einen **Börsencrash**, bei dem fast alle Kurse um 10–30 % fallen. Ganz selten gibt es einen **Mega-Boom**: Eine Aktie oder Kryptowährung verdoppelt sich oder mehr und fällt dann innerhalb von 3–5 Spieltagen wieder auf ihren normalen Kurs. Die Ereignisse sind für alle Spieler gleich.

## Dividenden

Anlagen mit 💸 zahlen alle 30 Spieltage (≈ 2,5 Stunden) Dividende. Das Geld kommt automatisch zum Bargeld – auch nachträglich, wenn die App geschlossen war.

## Ein Konto auf mehreren Geräten

Bei Online-Konten (Firebase) wird jede Aktion sofort gespeichert und live an alle anderen Geräte geschickt, auf denen du angemeldet bist. Ändern zwei Geräte gleichzeitig etwas, werden die Spielstände **zusammengeführt** statt überschrieben: Alle Käufe, Verkäufe, Vokabel-Belohnungen, Wecker und Orders beider Geräte bleiben erhalten. Ohne Internet wird die Aktion auf dem Gerät gesichert und nachgeholt, sobald wieder Verbindung besteht.

Der kleine Punkt neben dem Vermögen oben zeigt den Zustand: **grün** = überall aktuell, **gelb** = wird gerade gespeichert, **grau** = offline. Das bleibt im kostenlosen Firebase-Tarif (bis 20.000 Speichervorgänge pro Tag).

## Wettkämpfe (nur mit Online-Konto)

Unter **Gemeinsam → Wettkampf starten** gibt es drei Arten:

- **Depot-Duell:** Jeder bekommt für den Wettkampf ein eigenes Duell-Depot mit 10.000 €. Dauer: 1 Stunde, 1 Tag, 3 Tage oder 1 Woche. Wer am Ende das meiste Vermögen hat, gewinnt. Das normale Konto bleibt unberührt. Gehandelt wird auf der Seite jeder Anlage: oben bei **Handeln für** das Duell auswählen. Im Duell gibt es keine Dividenden und kein Tagesgeld.
- **Rendite-Rennen:** Alle spielen mit ihrem normalen Konto. Es gewinnt, wer ab dem Beitritt prozentual am meisten zulegt. Geld aus Vokabeln und aus der Gilde zählt dabei nicht mit.
- **Freundes-Liga:** Eine eigene Rangliste ohne Enddatum, nur mit den eingeladenen Leuten.

**Einladen:** Nach dem Starten erscheint ein Link (z. B. `…/kursheld/?w=K7MX2P`) und ein 6-stelliger Code. Der Knopf **Link teilen** öffnet WhatsApp & Co. Wer den Link öffnet, kann sofort mitmachen. Den Code kann man auch unter **Gemeinsam → Mit Code beitreten** eintippen. Man kann bei höchstens 10 laufenden Wettkämpfen gleichzeitig mitmachen. Wer einen Wettkampf verlässt und wieder beitritt, macht mit seinem alten Stand weiter (ein Duell lässt sich also nicht neu starten).

## Gilden (nur mit Online-Konto)

Unter **Gemeinsam → Gilde gründen** wird man Anführer einer Gilde (höchstens 30 Mitglieder, jeder Spieler in höchstens einer Gilde). Einladen geht genauso per Link oder Code.

- **Einzahlen:** Jedes Mitglied kann Bargeld in die Gildenkasse einzahlen. Das Geld gehört dann der Gilde und zählt nicht mehr zum eigenen Vermögen in der Rangliste.
- **Anlegen:** Nur der Anführer handelt mit der Gildenkasse (**Gildengeld anlegen** oder auf einer Anlagen-Seite bei **Handeln für** die Gildenkasse wählen).
- **Dividenden** der Gildenanlagen werden gleichmäßig an alle Mitglieder verteilt.
- **Verkauft der Anführer etwas,** bleibt das Geld in der Gildenkasse und er kann es sofort neu anlegen. Mitglieder bekommen ihr eingezahltes Geld erst, wenn der Anführer auf der Gilden-Seite **Geld an Mitglieder auszahlen** benutzt: Der Betrag wird anteilig nach dem verteilt, was jeder noch offen hat.
- Ausgezahltes Geld landet automatisch beim Bargeld des Mitglieds, sobald es die App öffnet.
- **Verlassen:** Wer geht, verzichtet auf sein noch offenes Geld. Geht der Anführer, wird das Mitglied Anführer, das am längsten dabei ist. Der Anführer kann die Rolle auch vorher übergeben. Geht das letzte Mitglied, wird die Gilde aufgelöst.
- **Gildenmodus:** Unter *Gemeinsam* öffnest du mit **Gildenmodus** die Gilde. Dann sieht die App orange-grau aus, unten stehen *Gildendepot*, *Markt* und *Gilde*, und oben bringt dich **← Zurück zum eigenen Depot** zurück. Im Gildenmodus siehst du nur das Depot der Gilde (im Markt zeigt „Im Depot“ nur Gildenanlagen); Wecker und Limit-Orders gibt es dort nicht. Dein eigenes Depot ist komplett getrennt. Kaufen und Verkaufen darf nur der Anführer, die anderen sehen zu und können einzahlen.
- **Chat:** Auf der Gilden-Seite und auf der Seite jedes Wettkampfs, bei dem du mitmachst, gibt es einen Chat. Nur Mitglieder bzw. Teilnehmer können lesen und schreiben (höchstens 300 Zeichen pro Nachricht, die letzten 60 werden angezeigt). Wer aus der Gilde entfernt wird oder den Wettkampf verlässt, hat keinen Zugriff mehr.
- **Orders für die Gilde:** Der Anführer kann im Gildenmodus auf der Seite einer Anlage eine Limit-Order für die Gildenkasse anlegen (Günstig kaufen, Gewinn mitnehmen, Verlust begrenzen). Die Order wird auf dem Gerät des Anführers ausgeführt, sobald der Kurs erreicht ist und die App geöffnet ist. Alle Mitglieder sehen die Orders (Anlagen-Seite und Gilden-Seite), nur der Anführer legt sie an und löscht sie. Der Erlös bleibt in der Kasse.
- **Nur Bewerbung (Anführer):** Auf der Gilden-Seite unter *Wer darf beitreten?* kannst du „Nur Bewerbung“ einstellen. Dann kann niemand mehr einfach beitreten, sondern bewirbt sich über den Link/Code und du nimmst die Bewerbung an oder lehnst sie ab.
- **Mitglieder entfernen (Anführer):** Mit dem ✕ neben einem Mitglied wirfst du es raus. Es bekommt sein offenes Geld zurück, soweit Bargeld in der Kasse ist. Wer entfernt wurde, kann nicht frei wieder beitreten, sondern muss sich bewerben.
- Die **Gilden-Rangliste** unter *Gemeinsam* zeigt die 20 reichsten Gilden.

**Wichtig nach dem Update:** Die neuen Regeln aus `firestore.rules` müssen in Firebase veröffentlicht werden (Firestore Database → Regeln → alles ersetzen → Veröffentlichen). Sonst erscheint beim Gründen oder Beitreten „Keine Berechtigung“.

**Wichtig für dieses Update:** Die `firestore.rules` haben sich geändert. Neu in Firebase unter Firestore Database → Regeln einfügen und *Veröffentlichen*.

**Wichtig für dieses Update:** `firestore.rules` hat sich wieder geändert (Feld `orders` ist nur für den Anführer). Neu in Firebase unter Firestore Database → Regeln einfügen und *Veröffentlichen*.

**Wichtig für dieses Update:** `firestore.rules` hat sich wieder geändert (Chat-Regeln). Neu in Firebase unter Firestore Database → Regeln einfügen und *Veröffentlichen*.

## Sprache (Deutsch · English · Français)
Unter **Profil → Sprache** (und auf dem Anmeldebildschirm) kannst du zwischen Deutsch, Englisch und Französisch umschalten. Die App lädt dann neu. Die Sprache wird auf deinem Gerät gespeichert. Zahlen und Datum passen sich an (z. B. 1.234,50 € / €1,234.50).
Neue Texte in der App brauchen künftig `TL('…')` und einen Eintrag im Wörterbuch (`entwicklung/uebersetzung/`).

## Rauswurf zahlt immer voll zurück
Wenn der Gildenanführer ein Mitglied entfernt, bekommt es seine offene Einzahlung immer komplett zurück. Hat die Kasse dafür gerade zu wenig Bargeld (weil alles in Aktien steckt), geht der Rauswurf nicht. Der Anführer muss dann zuerst Aktien der Gilde verkaufen. Der Knopf „Entfernen“ ist so lange gesperrt.

## Admin-Zugang
Es gibt ein besonderes Konto **Adminzugang** (Passwort **Adminzugriff**). Es taucht nicht in der Rangliste auf und hat statt des Spiels eine Verwaltungsseite:
- **Spieler**: alle ansehen, nach Namen suchen, Bargeld korrigieren (+ oder −, mit Pflicht-Grund), Spieler löschen.
- **Herkunft des Geldes**: Tabelle (Startkapital, Vokabeln, Dividenden, Verkäufe, Gilde, Käufe, Gebühren, Zinsen, Admin-Korrekturen) und der komplette Verlauf aller Buchungen.
- **Gilden**: Mitglieder mit Einzahlungen, Depot, Kassenbuch, Kassenbestand korrigieren.
- Eine Korrektur steht im Verlauf (Spieler) bzw. im Kassenbuch (Gilde) und zählt beim Rendite-Rennen nicht als Gewinn.
- Ein gelöschter Spieler wird sofort abgemeldet, kann sich nicht mehr anmelden und der Name bleibt vergeben.

**Wichtig – einmalig einrichten, in dieser Reihenfolge:**
1. Neue `index.html` auf GitHub hochladen.
2. In der App ein **neues Konto** mit Name `Adminzugang` und Passwort `Adminzugriff` anlegen (Reiter „Neues Konto“). Wer den Namen zuerst anlegt, ist der Admin!
3. Erst danach die neuen Regeln (`firestore.rules`) in Firebase unter „Firestore Database → Regeln“ einfügen und „Veröffentlichen“.
Sagt die App beim Anlegen „Name schon vergeben“, hat jemand den Namen schon: dann in der Firebase-Konsole unter „Authentication → Users“ das Konto `adminzugang@spieler.kursheld.invalid` löschen und Schritt 2 wiederholen.

## Rangliste: worauf haben die anderen gesetzt?
In der Rangliste zeigt ein bunter Balken unter jedem Namen die Aufteilung. Tippe auf einen Spieler: dann steht dort in Prozent und Euro, wie viel in Bargeld, Tagesgeld, Aktien mit Dividende, Aktien ohne Dividende, ETFs und Fonds, Krypto, Anleihen und Rohstoffen steckt.

## Gilde: Ø Kaufpreis und Orders im Gildendepot
- Im Gildendepot steht bei jeder Anlage der **Ø Kaufpreis** (Durchschnitt aller Käufe der Gilde). Auf der Seite der Anlage steht er in der Gildenkarte, und im Kurs-Diagramm zeigt eine gelbe gestrichelte Linie ihn an. Das sehen alle Mitglieder.
- Der **Anführer** hat im Gildendepot die Karte „Limit-Orders der Gilde“: Anlage auswählen, Art der Order, Kurs-Wert und Betrag eingeben, speichern. Dort stehen auch alle bisherigen Orders mit „✕“ zum Löschen. Die Mitglieder sehen die Orders nur.

## Marktphasen (ohne Ankündigung in der App)
Ab **30.12.2026, 13 Uhr** (deutsche Zeit) wechselt die Börse zwischen Aufschwung, Abschwung und Seitwärts-Phasen (je ca. 2–10 echte Tage, zufällige Reihenfolge, die erste Phase ist ein Aufschwung). In der App steht dazu nichts. Die Kurse davor bleiben unverändert.
- Die Phasen heben den bisherigen Abwärtsdrift auf (vor allem die Crash-Ereignisse zogen alle Kurse dauerhaft nach unten) und neigen die Kurse je nach Phase nach oben oder unten. Wilde Werte (Krypto) bewegen sich stärker als ETFs und Anleihen.
- **Wichtig:** Lade das Update **vor 30.12. 13 Uhr** hoch. Danach werden die Kurse der Zwischenzeit neu berechnet (kleiner Sprung).

## Kalender
Neuer Reiter **Kalender** in der unteren Leiste: Tag im Monatsblatt antippen und alle Kurse dieses Tages sehen (Schlusskurs, Tageshoch ▲ und Tagestief ▼, Veränderung in %). Sortierbar nach Besten, Schlechtesten oder A–Z. Darunter stehen die Nachrichten des Tages. Auswählbar sind alle Tage seit dem Spielstart (23.11.2026). Antippen einer Anlage öffnet ihre Seite.
