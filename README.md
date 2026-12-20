# QuickXCP – Handbuch

QuickXCP ist ein schlankes Messtool für Steuergeräte über **XCP on CAN**. Variablen kommen
direkt aus dem **ELF** (DWARF), die Verbindungsdaten aus der **A2L**. Es gibt keine Messgrößen
anzulegen und keine A2L zu pflegen: Variable suchen, auf die Messseite ziehen, **F9** drücken.

**Download:** [neueste Version](https://github.com/kaemmers/QuickXCP-releases/releases/latest)
(`QuickXCP-Setup-<Version>.exe`) · Dieses Handbuch liegt auch im Programmordner
(`HANDBUCH.md`).

## Inhalt

1. [Was QuickXCP kann](#1-was-quickxcp-kann)
2. [Installieren und aktualisieren](#2-installieren-und-aktualisieren)
3. [Schnellstart](#3-schnellstart)
4. [Konfiguration: Geräteprofil anlegen](#4-konfiguration-geräteprofil-anlegen)
5. [Projekt anlegen](#5-projekt-anlegen)
6. [Messen](#6-messen)
7. [Messseiten](#7-messseiten)
8. [Plot, Cursor und Marker](#8-plot-cursor-und-marker)
9. [Aufzeichnen und Aufzeichnungen ansehen](#9-aufzeichnen-und-aufzeichnungen-ansehen)
10. [Parameter schreiben](#10-parameter-schreiben)
11. [Tastenkürzel und Maus](#11-tastenkürzel-und-maus)
12. [VS-Code-Erweiterung](#12-vs-code-erweiterung)
13. [Claude-Skills](#13-claude-skills)
14. [Kommandozeile](#14-kommandozeile-quickxcp-cliexe)
15. [Anwendungsbeispiele](#15-anwendungsbeispiele)
16. [Dateien und Ablageorte](#16-dateien-und-ablageorte)
17. [Fehlersuche](#17-fehlersuche)
18. [Änderungshistorie](#18-änderungshistorie)

---

## 1. Was QuickXCP kann

| Bereich | Möglichkeiten |
|---|---|
| **Variablen** | direkt aus dem ELF (DWARF 2 und neuer): globale und statische Variablen, Struct-Member, Arrays, Bitfelder, Enums. Volltextsuche mit mehreren Wörtern. Großes ELF wird beim ersten Mal parallel gelesen (Sekunden), danach aus dem Cache. |
| **Verbindung** | XCP on CAN über Vector, PEAK (PCAN), Kvaser oder IXXAT. CAN-IDs, Bitrate, Timeouts, Events und DAQ-Daten aus der A2L (`IF_DATA XCPplus`); Bitrate und CAN-IDs (auch 29 Bit) überschreibbar, Seed & Key, Diagnose bei fehlender Antwort. Simulator zum Ausprobieren ohne Hardware. |
| **Messen** | ein Knopf: **F9** verbindet und misst, **2× Esc** stoppt. Polling (Rate je Variable) und **Dynamic DAQ** (Events aus der A2L, bis 1 ms). Automatisches Wiederverbinden nach Steuergeräte-Neustart. |
| **Anzeige** | Messtabelle mit erreichter Rate und Mini-Kurven, alternativ große **Anzeige-Kacheln**; Dezimal/Hex/Binär; physikalische Werte, Einheiten und Texttabellen aus der A2L. |
| **Bussignale** | Signale aus **DBC-Dateien** stehen neben den ELF-Variablen in Suche, Tabelle, Plot und Aufzeichnung (`can:Botschaft.Signal`); **CAN-Trace** mit Filter und Export als Vector-ASC/BLF. Mitgelesen auf dem XCP-Kanal und bis zu 7 **weiteren CAN-Kanälen** (nur lesen), DBC je Kanal. Auch **ganz ohne Steuergerät** nutzbar (Projekt ohne XCP-Bus; antwortet das Steuergerät nicht, läuft die Messung mitlesend weiter). |
| **Plot** | bis zu 9 Plotbereiche (P1–P9, einzeln ausblendbar) mit gemeinsamer Zeitachse, Zoom, zwei Cursor mit Δt/Δy und Statistik dazwischen, Stufenspur, Marker mit Text, ganze Messung im Speicher. |
| **Aufzeichnung** | MDF4 (`.mf4`, in CANape/asammdf lesbar) oder CSV; eigene und fremde Aufzeichnungen wieder anzeigen. |
| **Schreiben** | Parameter im RAM schreiben – standardmäßig gesperrt, mit Prüfung gegen die Speicherkarte, Rücklesen, Haltecheck und Schreib-Log. Flash und Peripherie werden nie beschrieben. |
| **Organisation** | **Projekte** mit mehreren **Messseiten** (farbige Reiter), eine Datei pro Seite, Git-tauglich; alle Seiten in einer Liste (suchen, ausblenden, gruppieren), Kopie speichern und Seite aus Datei hinzufügen, Beschreibung, Schutz und *Geändert am* (mit Git-Stand) je Seite; Versionsangaben (Software-Stand beim Verbinden geprüft, im Kopf der Aufzeichnung). |
| **Sicherheit** | ELF/Firmware-Abgleich per Prüfsumme, Warnung bei anderem XCP-Master auf dem Bus, Warnung ab 60 % Buslast. |
| **Anbindung** | **VS-Code-Erweiterung** (messen, Live-Werte und Plots direkt im C-Code), **Claude-Skills** (u. a. Messseite erstellen, Messung auswerten, XCP-Fehlersuche, siehe Kapitel 13), Kommandozeile. |
| **Bedienung** | Einstellungen auf einer Seite (Strg+,), Erklärungen `[?]` im Log mit Ursache und Abhilfe, helles/dunkles Design, frei andockbare Bereiche mit Layout-Vorlagen, Befehlssuche (Strg+P), Rückgängig für die Messseite, automatische Updates. |

### Unterstützte XCP- und CCP-Funktionen

Bezug: ASAM XCP 1.1 bis 1.5 (XCP on CAN, CAN FD ab 1.3) und CCP 2.1. ✅ unterstützt ·
🟡 teilweise · ❌ nicht unterstützt · ⏸ bewusst nicht enthalten.

| Funktion | Stand | Was das beim Messen bedeutet |
|---|---|---|
| Verbinden, Lebenszeichen, Wiederverbinden | ✅ | nach Timeout wird per SYNCH aufgeräumt, nach einem Neustart des Steuergeräts automatisch neu verbunden (mit Neustart-Analyse) |
| Seed & Key | ✅ | DLL (32/64 Bit) oder Python-Plugin im Geräteprofil; entsperrt nur Kalibrieren und DAQ, sperrt das Steuergerät wieder, wird neu entsperrt |
| Lesen und Schreiben im RAM | ✅ | jede Adresse wird vorher gegen die Speicherkarte geprüft; Schreiben mit Freigabe, Rücklesen und Schreib-Log |
| Block-Modus | ✅ | große Bereiche lesen und schreiben schneller, wenn das Steuergerät ihn anbietet; bei Störungen geht es ohne weiter |
| Prüfsumme (BUILD_CHECKSUM) | ✅ | ELF/Firmware-Abgleich |
| Dynamisches DAQ | ✅ | mit ECU-Zeitstempel, Untersetzung (Prescaler), Prioritäten und Überlast-Anzeige; fehlen Angaben im Steuergerät, kommen sie aus der A2L |
| Gang der ECU-Uhr (GET_DAQ_CLOCK) | ✅ | die Zeitachse bleibt auch bei Messungen über Stunden synchron zu den Bussignalen |
| Meldungen des Steuergeräts (EV_*, SERV_TEXT) | ✅ | stehen im Log; Sitzungsende und Reset führen zu neuem Verbinden |
| Fehlercodes (ERR_*) | ✅ | Wiederholen, wo die Norm es vorsieht (beschäftigt, Programmierung läuft, DAQ läuft noch); sonst Meldung mit Erklärung |
| 29-Bit-IDs, MAX_DLC_REQUIRED | ✅ | aus der A2L, IDs im Profil oder Projekt überschreibbar |
| XCP-Steuergeräte suchen (GET_SLAVE_ID) | ✅ | Konsole `scan ids`, auch ohne A2L |
| XCP über CAN FD | 🟡 | wird aus der A2L gelesen, Frames mit gültiger FD-Länge; an einem echten FD-Steuergerät noch nicht erprobt |
| Statisches DAQ (nur feste Listen im Steuergerät) | ❌ | solche Steuergeräte werden per Polling gemessen (Hinweis im Log) |
| CCP 2.1 | ✅ | Polling, DAQ mit festen Listen, Schreiben mit Rücklesen, Seed & Key; ohne `RASTER` in der A2L nur Polling |
| Seitenumschaltung (SET/COPY_CAL_PAGE) | ⏸ | Parameter werden auf der aktiven RAM-Seite geschrieben |
| Flashen (PROGRAM_*) | ⏸ | ausgeschlossen, auch in der Befehlszeile |
| STIM/Bypassing, RESUME-Modus, Zeitsynchronisation mehrerer Steuergeräte | ⏸ | nicht Ziel eines Messtools |
| XCP on Ethernet (TCP/UDP) | ⏸ | später; die A2L-Angaben werden schon gelesen |

Die ausführliche Bewertung mit Nutzen und geplanter Reihenfolge steht im Quellcode unter
`docs/XCP_LUECKEN.md`.

---

## 2. Installieren und aktualisieren

### Voraussetzungen

- **Windows 10 oder 11, 64 Bit (x64).** Windows auf ARM wird nicht unterstützt (die
  CAN-Treiber der Hersteller fehlen dort meist).
- **CAN-Interface** von Vector, PEAK, Kvaser oder IXXAT mit **aktuellem Herstellertreiber**.
  Unter Windows 11 blockiert die *Speicher-Integrität* (Kernisolierung) ältere Treiber –
  das Interface taucht dann nicht auf.
- **Vector:** zusätzlich die XL-Library `vxlapi64.dll`. Aktuelle Vector-Treiberpakete
  installieren sie **nicht** mehr nach `System32`; sie steckt im separaten Paket
  *XL Driver Library* (kostenlos auf vector.com, Datei im Ordner `bin`) oder liegt bei
  CANoe/CANalyzer im Ordner `Exec64`. Sie wird aus Lizenzgründen nicht mitgeliefert.
  Ablegen in `%APPDATA%\QuickXCP\vector\` (bleibt bei Updates erhalten) oder im
  Unterordner `vector\` neben `QuickXCP.exe`.
- Keine Python-Installation, keine Administratorrechte.

### Installieren

1. `QuickXCP-Setup-<Version>.exe` von der
   [Release-Seite](https://github.com/kaemmers/QuickXCP-releases/releases/latest) laden
   und starten.
2. Die exe ist **nicht signiert**: SmartScreen meldet „Der Computer wurde durch Windows
   geschützt“ → *Weitere Informationen* → *Trotzdem ausführen*. Ist unter Windows 11
   *Intelligente App-Steuerung* aktiv, blockiert Windows das Programm vollständig.
3. Installiert wird pro Benutzer nach `%LOCALAPPDATA%\Programs\QuickXCP`. Optionen:
   Desktop-Symbol, **Erweiterung für Visual Studio Code** (nur sichtbar, wenn VS Code
   installiert ist; vorgewählt).

### Updates

QuickXCP prüft beim Start, ob es eine neue Version gibt (abschaltbar unter
*Datei → Einstellungen …*; von Hand: *Hilfe → Nach Updates suchen …*).
Ein Update lädt den Installer, prüft dessen SHA-256-Prüfsumme, installiert still und
startet QuickXCP neu. Profile, Projekte, Einstellungen und der Ordner `vector\` bleiben
erhalten; die VS-Code-Erweiterung wird mit aktualisiert.

**Testversionen** (*Datei → Einstellungen … → Testversionen erhalten*, Standard aus): Eingeschaltet bietet der
Updater zusätzlich Testbuilds an (vierstellige Nummern wie 0.3.0.1) – immer die neuere aus
fertiger Version und Testversion; der Hinweis nennt sie „Testversion“. Testversionen sind
weniger erprobt und laufen wie alle 0.x-Versionen nach einiger Zeit ab. Wer auf einer
Testversion ist und den Schalter ausschaltet, bleibt auf ihr, bis die nächste fertige Version
erscheint (z. B. von 0.3.0.4 auf 0.3.1).

**An die Taskleiste anheften**: Das angeheftete Symbol bleibt auch nach Updates gültig
(fester Installationsordner, Verknüpfungen mit fester App-Kennung). QuickXCP trägt die
Kennung beim Start auch in ältere Verknüpfungen nach (Startmenü, Desktop, angeheftet).

### Lizenz und Beta-Ablauf

Beta-Versionen (0.x) laufen **90 Tage nach dem Build** ab. Ab 14 Tage vorher zeigt die
Statusleiste „Beta noch n Tage“, beim Start steht ein Hinweis im Log. Nach dem Ablauf sind
**Verbinden, Messen, Aufzeichnen und Schreiben gesperrt** (Schloss in der Statusleiste);
ELF, A2L, Projekte und Messseiten öffnen und bearbeiten, Aufzeichnungen ansehen, Updates
und Hilfe bleiben möglich. Ein Hinweisfenster bietet *Nach Update suchen* und *Lizenz
laden / einfügen* an. Das Zurückstellen der Systemuhr hebt den Ablauf nicht auf (QuickXCP
merkt sich das zuletzt gesehene Datum).

Eine **Lizenzdatei** (`*.qxlic`, Text mit Signatur) ersetzt den Beta-Ablauf. Übernehmen
über *Hilfe → Lizenz … → Lizenzdatei laden* oder *Lizenz einfügen* (als Text), oder
`quickxcp-cli license --install datei.qxlic`. Gesucht wird in dieser
Reihenfolge:

1. `--license datei.qxlic` (Kommandozeile) bzw. Umgebungsvariable `QUICKXCP_LICENSE`
2. `%APPDATA%\QuickXCP\license.qxlic` (persönliche Lizenz)
3. `license.qxlic` neben `QuickXCP.exe`

*Hilfe → Lizenz …* zeigt, welche Lizenzdatei gilt. QuickXCP prüft die Lizenz nur lokal –
es gibt keinen Lizenzserver, keine Aktivierung und keine Telemetrie.

Beim ersten Start (und nach einem Update, das den Text ändert) sind die
**Lizenzbedingungen** zu bestätigen; nachlesen unter *Hilfe → Lizenz … →
Lizenzbedingungen* oder in `LIZENZ.txt` im Programmordner.

### Deinstallieren

*Windows-Einstellungen → Apps* → *QuickXCP*. Persönliche Daten unter
`%APPDATA%\QuickXCP` bleiben stehen und können von Hand gelöscht werden.

---

## 3. Schnellstart

**Ohne Steuergerät (Simulator):**

1. QuickXCP starten, *Datei → Demo-Projekt öffnen* (oder auf der Startseite
   *Demo-Projekt öffnen*). Das legt Demo-ELF, passende A2L-Angaben und drei Busse mit
   Demo-DBCs als Projekt an (XCP-Bus, *Antrieb* 500 kBit/s, *Karosserie* 250 kBit/s mit
   29-Bit-IDs); Hardware ist auf allen Bussen der Simulator.
2. **F9** – drei Beispielvariablen laufen schon.
3. **Strg+P**, „motor“ tippen, Variable mit Enter übernehmen (oder Variablenbaum mit
   **Strg+B** öffnen und per Doppelklick hinzufügen).
4. Die neue Variable läuft sofort mit; **1** legt die markierte Variable in Plotbereich 1.
5. Optional *Steuergerät → Simulator-Szenario*: Fehlerbilder und Werteverläufe nachstellen
   (siehe [Simulator-Szenarien](#simulator-szenarien)).
6. Optional Testablauf: Seite **Fahrzeug** öffnen, Schreiben freigeben (**Strg+Umschalt+W**)
   und in der Konsole `run ablauf_demo.txt` eingeben. Der Ablauf gibt die Fahrgeschwindigkeit
   über einen Override-Schalter als Rampe vor, prüft Gang und Überdrehzahl-Warnung, fragt einmal
   per Karte nach und räumt am Ende auf; `testplan_demo.md` daneben ist der zugehörige Testplan
   (siehe [Betriebszustände stimulieren](#betriebszustände-stimulieren)). `run ablauf_fahrt.txt`
   spielt die aufgezeichnete Beispielfahrt `fahrt_demo.csv` (40 s) mit `gen play` nach.
   `run inbetriebnahme.txt` zeigt eine geführte Inbetriebnahme: Software-Stand, Lebenszeichen,
   Betriebszustand, Sensoren plausibel, Parameterstand, ein Aktortest mit Rückfrage und die
   Abnahme – jeder Schritt mit Marker, am Ende „n Prüfungen OK, m fehlgeschlagen“. Mit
   laufender Aufzeichnung (M) ist das zugleich der Nachweis. Als Vorlage für eigene
   Steuergeräte: Variablen und Grenzen austauschen.

**Mit Steuergerät:**

Die Checkliste **Erste Messung** auf der Startseite führt durch diese Schritte: **ELF · A2L (optional) · Hardware · Variablen · Messen (F9)**.
Erledigte Punkte tragen einen Haken (aus dem echten Zustand), der nächste offene ist farbig
hervorgehoben – auf der Startseite ist *ELF* dabei nur markiert, weil „ELF öffnen …“ als
Hauptknopf direkt darüber steht;
ein Klick öffnet den passenden Dialog (bei *A2L* mit einer gefundenen A2L vorgewählt,
*Variablen* öffnet die Suche Strg+P, *Messen* startet wie F9). Sie verschwindet,
sobald alles erledigt ist; im Demo-Projekt erscheint sie nicht. Eine leere Messtabelle nennt
den nächsten Schritt, solange er fehlt (noch kein ELF, noch keine Hardware für den Bus). Legt das Geräteprofil CAN-IDs und Bitrate fest, gilt *A2L* als erledigt.

Wer gleich ein eigenes Projekt möchte, beginnt mit *Datei → Neues Projekt …* (Strg+N, siehe
[Projekt anlegen](#5-projekt-anlegen)) und wählt ELF und A2L dort; sonst geht es im
Standardprojekt los, gespeichert wird später mit *Projekt speichern unter …*.

1. **ELF** öffnen (*Datei → Projektdateien → ELF öffnen*, Strg+E, oder Datei ins Fenster ziehen) – das ELF
   genau der Software, die im Steuergerät läuft. Beim ersten ELF an einem Arbeitsplatz
   blendet QuickXCP den **Variablenbaum** ein; danach gilt die eigene Wahl (Strg+B).
2. **A2L** öffnen (*Datei → Projektdateien → A2L öffnen*). Sie liefert CAN-IDs, Bitrate
   und Events. Ohne A2L gelten die Werte aus dem Geräteprofil. Die A2L lädt im Hintergrund,
   das Fenster bleibt bedienbar; F9 während des Ladens verbindet, sobald sie da ist (die
   Ladeanzeige zeigt dann *… danach Verbinden*, erneut F9 nimmt das zurück). Hat das Projekt noch keine
   A2L, sucht QuickXCP nach dem Laden des ELF im Ordner des ELF und eine Ebene darüber und
   bietet die Funde im Log an: *[A2L laden]* bzw. ein Link je Datei, *[Andere …]* öffnet den
   Dateidialog. Geladen wird nie automatisch – vorher den Dateinamen prüfen, eine ältere A2L
   im Ordner darüber passt womöglich nicht zur Software. *[Nicht für dieses Projekt]* schaltet
   den Hinweis für dieses Projekt ab. Kein Hinweis im Demo-Projekt, beim erneuten Laden
   desselben ELF und wenn das Geräteprofil CAN-IDs und Bitrate selbst festlegt.
3. **Hardware zuordnen**: Klick auf den Bus-Chip in der Hauptleiste („1× CAN · 1 ohne
   Hardware“, orange, solange keine Hardware zugeordnet ist) öffnet *Busse & Datenbanken*; dort beim
   Bus *Hardware wählen* (Interface und Kanal). **F9** und der Punkt *Hardware* der
   Einstiegs-Checkliste öffnen die Schublade gleich mit aufgeklappter Auswahl; nach der Wahl
   startet **F9** die Messung. Bitrate „aus A2L“
   (ohne A2L oder ohne CAN-Abschnitt darin: „aus Profil“) lassen, außer der Bus läuft anders.
4. Variablen hinzufügen, **F9**. Die Statusleiste zeigt ganz links *Empfang*, daneben
   Meldungen, rechts Buslast, Bitrate, CAN-IDs, Events und das aktive Profil. *Empfang* ist
   das Lebenszeichen der Messung: Der Punkt leuchtet einmal je Sekunde auf und verblasst
   wieder, solange Messwerte vom Steuergerät ankommen (DAQ und Polling, ohne
   Fremdverkehr und Bussignale; ohne XCP-Bus die DBC-Signale). Das Feld steht immer an
   derselben Stelle, auch neben einer Warnung und bei schmalem Fenster; wird es eng, kürzen
   die Felder rechts (Profil, Projekt …) ihren Text mit „…“ (voller Text im Tooltip). Kommt länger als 1 s bzw. 3×
   die kürzeste Messperiode nichts, zeigt es „⚠ Kein Empfang“. Werte je Sekunde und die
   Zähler Kommandos/Timeouts/Fehler stehen im Tooltip des Felds.
5. **Strg+S** speichert das Projekt (siehe [Projekt anlegen](#5-projekt-anlegen)).
6. CANape oder andere XCP-Master vorher beenden – es darf nur einen Master geben.

---

## 4. Konfiguration: Geräteprofil anlegen

Die **Sicherheitskonfiguration eines Steuergerätetyps** steht in einem **Geräteprofil**
(TOML-Datei): die **Speicherkarte** für den Schreibschutz, der ELF-Abgleich, Seed & Key
und die **XCP-CAN-IDs** des Steuergerätetyps. Stehen `master_id`/`slave_id` unter `[xcp]`,
gelten sie **vor der A2L** (Reihenfolge: manuell im Projekt → Geräteprofil → A2L →
Standardwerte). Nennt die A2L andere IDs, warnt QuickXCP beim Laden (Log, Statusleiste in
Warnfarbe, ID-Anzeige orange hinterlegt mit Warndreieck) mit beiden Werten; bleibt CONNECT unbeantwortet, steht die
Abweichung als erste Ursache in der Diagnose (auch in `doctor`). Stimmt die A2L, die
Einträge im Profil löschen. Bitrate, Events und DAQ-Eckdaten kommen aus der A2L, sonst aus dem Profil –
auch bei einer A2L ganz ohne IF_DATA XCP (für CANape erzeugte A2Ls haben oft keine). Das
Projekt verweist auf sein Profil (Pfad relativ zum
Projektordner oder Profilname): *Steuergerät → Geräteprofil …*; das aktive Profil steht
in der Statusleiste. `[can]` (Interface, Kanal) gilt nur noch als Ersatz, solange dem
XCP-Bus an diesem Arbeitsplatz keine Hardware zugeordnet ist.

Hat ein Projekt keinen eigenen Profilverweis (z. B. Projekte aus 0.2.2), greift das zuletzt
am Arbeitsplatz gewählte Profil. Dann meldet QuickXCP einmal je Projekt und Sitzung im Log
(Warnfarbe) „Dieses Projekt hat kein eigenes Geräteprofil …“, und das Profilfeld der
Statusleiste zeigt „Profil: <Name> (Arbeitsplatz)“ orange hinterlegt mit Warndreieck.
Abhilfe: *Steuergerät → Geräteprofil …* wählen (das Projekt speichert den Pfad zur Profildatei) und mit Strg+S speichern. Auch
*Eingebautes Standardprofil* lässt sich dort ausdrücklich zuordnen (`profile = "builtin"` in
der `.qxp`); es gilt dann vor dem Profil des Arbeitsplatzes. Im Demo-Projekt gibt es den
Hinweis nicht.

Ohne eigenes Profil gilt ein neutrales Standardprofil. Es dient nur zum **Lesen**: seine
Speicherkarte ist grob auf einen Controller zugeschnitten, und auf anderen liegen an
denselben Adressen Peripherieregister. **Geschrieben** wird deshalb nur mit einem eigenen
Profil mit korrekter Speicherkarte; mit dem Standardprofil lehnt QuickXCP jedes Schreiben ab
(Tabelle, Parametersatz, Konsole, CLI). Ausnahme ist das Demo-Projekt mit dem Simulator.

**Gelesen** wird nur innerhalb der Bereiche der Speicherkarte (jede Art: `ram`, `flash`,
`sfr`). Eine Variable außerhalb wird weder gepollt noch per DAQ gemessen; ihre Zeile ist
rot mit ⚠ markiert, der Grund steht im Tooltip. Hintergrund: ein Lesezugriff auf nicht
belegte Adressen kann im Steuergerät einen Bus-Fehler und damit einen Neustart auslösen.
Ein Profil ganz ohne `[[memory]]`-Bereiche schränkt das Lesen nicht ein.

### Anlegen

**Am einfachsten:** *Steuergerät → Neues Geräteprofil …* (Schublade links). Sie liest die
Speicherkarte aus der Linker-Map des Steuergeräts (Tabelle `Memory Configuration`; eine
`.map` neben dem ELF wird vorgeschlagen), übernimmt auf Wunsch die Events (aus der A2L bzw.
dem aktiven Profil) und die XCP-CAN-IDs, schreibt `%APPDATA%\QuickXCP\profiles\<name>.toml`
und ordnet das Profil dem Projekt zu. Die Art jedes Bereichs prüfen: nur **RAM** wird
beschreibbar. Von Hand gesetzte IDs wandern dabei ins Profil. Später ändern:
*Steuergerät → Geräteprofil bearbeiten* öffnet die Datei im Editor.

Von Hand:

1. Vorlage kopieren: `%LOCALAPPDATA%\Programs\QuickXCP\profiles_example\beispiel.toml`
2. ablegen unter `%APPDATA%\QuickXCP\profiles\<name>.toml` (Ordner ggf. anlegen) –
   oder in `profiles\` neben `QuickXCP.exe`. Dort wird es automatisch gefunden.
3. anpassen (siehe unten), QuickXCP neu starten oder *Steuergerät → Geräteprofil …* (gilt für das Projekt).
   Das aktive Profil steht rechts in der Statusleiste.

### Aufbau

```toml
name = "Mein Steuergerät"

[can]
interface = "vector"     # vector | pcan | kvaser | ixxat | socketcan
vn_channel = 1           # Vector: Kanal am Gerät, wie beschriftet (1..n)
# vn_serial = 123456     # nur bei mehreren Vector-Geräten
# channel = "0"          # Vector: Kanal der App "QuickXCP" im Hardware Manager (0 = CAN 1)
#                        # andere: z. B. "PCAN_USBBUS1"
bitrate = 500000         # nur ohne A2L

[xcp]                    # nur ohne A2L
master_id = 0x7F0
slave_id = 0x7F1
extended = false
events = [
  { name = "10ms",  channel = 0, cycle_ms = 10 },
  { name = "100ms", channel = 1, cycle_ms = 100 },
]

# Optional: weitere CAN-Kanäle nur mitlesen (Trace, DBC-Signale). Im Profil ist Kanal 1 der
# XCP-Bus; im Projekt kann jeder Bus XCP-Bus sein (Busse & Datenbanken).
# [[bus]]
# number = 2               # 2 … 8
# name = "Antrieb"
# interface = "vector"
# vn_channel = 2           # Vector: Kanal am Gerät (braucht vn_serial)
# vn_serial = 123456
# bitrate = 500000
# fd = false
# listen_only = true       # Standard; Vector, PCAN, Kvaser

# Speicherkarte: "ram" = schreibbar, "flash" / "sfr" = nie schreiben.
# Adressen außerhalb aller Bereiche werden nie beschrieben und nicht gelesen.
[[memory]]
name = "RAM"
start = 0x70000000
size = 0x3C000
kind = "ram"

[[memory]]
name = "Program Flash"
start = 0x80000000
size = 0x10000000
kind = "flash"
```

| Abschnitt | Schlüssel | Bedeutung |
|---|---|---|
| — | `name` | Anzeigename in der Statusleiste |
| `[can]` | `interface` | Treiber-Backend |
| | `vn_channel`, `vn_serial` | Vector: Kanal direkt am Gerät (empfohlen) |
| | `channel` | Vector-App-Kanal bzw. Kanalname anderer Interfaces |
| | `bitrate` | Bit/s, nur ohne A2L |
| `[xcp]` | `master_id`, `slave_id`, `extended` | CAN-IDs des Steuergerätetyps; angegeben gelten sie vor der A2L (abweichend: Warnung) |
| | `max_dlc_required` | ohne A2L: CAN-Frames auf 8 Byte auffüllen (Standard `true`) |
| | `events` | DAQ-Events, nur ohne A2L |
| | `broadcast_id` | ohne A2L: Broadcast-ID für den ID-Scan (`scan ids`) |
| | `seed_key` | Seed & Key: Python-Plugin (`.py`) oder ASAM-DLL, Pfad relativ zum Profil (siehe unten) |
| | `seed_key_helper` | 32-Bit-Hilfsprozess für eine 32-Bit-DLL (nur nötig, wenn weder `seedkey_helper32.exe` beiliegt noch ein 32-Bit-Python installiert ist) |
| | `seed_key_call` | Aufrufkonvention der DLL: `cdecl` (Standard) oder `stdcall` |
| `[[memory]]` | `name`, `start`, `size`, `kind` | Speicherbereiche aus Map-Datei/Linker-Skript |
| `[fwcheck]` | `expected_diff` | Sektionen, die nach dem Build gepatcht werden (Platzhalter `*`, Groß/klein egal); Standard `["*prolog*", "*epilog*", "*chksum*", "*checksum*", "*_crc*"]` |
| | `enabled` | ELF-Abgleich automatisch beim Verbinden (Standard `true`; von Hand über *Steuergerät → ELF mit Steuergerät abgleichen* geht er immer) |
| | `block_size` | Byte je BUILD_CHECKSUM (Standard `0x1000`, erlaubt `0x100` … `0x1000000`) |
| | `pause_ms` | Pause zwischen zwei Blöcken (Standard `2`, 0 … 1000) |

Die Speicherkarte nutzt QuickXCP auch für den ELF/Firmware-Abgleich (Flash-Bereiche).

### Seed & Key

Manche Steuergeräte sperren Messen (DAQ) und Kalibrieren (CAL/PAG), bis das Werkzeug zu
einem Zufallswert des Steuergeräts (*Seed*) den passenden Schlüssel (*Key*) schickt. Die
Berechnung liefert der Hersteller des Steuergeräts. QuickXCP entsperrt beim Verbinden
**nur CAL/PAG und DAQ**, Flashen (PGM) nie.

- **DLL nach ASAM** (`XCP_ComputeKeyFromSeed`): `seed_key = "C:/SeedKey/Geraet.dll"`.
  QuickXCP liest die Bitbreite aus der DLL. Eine 64-Bit-DLL lädt es direkt. Eine
  32-Bit-DLL rechnet ein 32-Bit-Hilfsprozess – ohne Zutun: der Installer bringt
  `seedkey_helper32.exe` mit, sonst nimmt QuickXCP ein installiertes 32-Bit-Python
  (`Python3xx-32`). Nur für einen anderen Ort: `seed_key_helper = "C:/Python312-32/python.exe"`.
- **Python-Plugin**: eine Datei mit `compute_key(resource, seed) -> bytes`, Muster in
  `profiles_example/seedkey_beispiel.py` (passt zum Simulator).

Im Log steht beim Verbinden, was entsperrt wurde bzw. warum nicht. Ohne Eintrag meldet
QuickXCP „Steuergerät sperrt DAQ (Seed & Key) …“, verbindet aber trotzdem (Polling geht
oft auch ohne). DLL und Plugin gehören nicht ins Projekt-Repository. Mit Seed & Key im
Profil sperrt auch der Simulator CAL/PAG und DAQ – so lässt sich das Plugin ausprobieren.

**Persönliche Einstellungen** (Hardware je Bus, Design, Aufzeichnungsformat, zuletzt
geöffnetes Projekt …) merkt sich QuickXCP automatisch in
`%APPDATA%\QuickXCP\session.json` – dafür ist kein Profil nötig.

---

## 5. Projekt anlegen

Ein **Projekt** fasst ELF, A2L, Geräteprofil, **Busse** (Name, Bitrate, CAN FD,
mitlesen, welcher der XCP-Bus ist), DBC-Zuordnung und alle **Messseiten** zusammen. Ohne
eigenes Projekt arbeitet QuickXCP im Standardprojekt unter `%APPDATA%\QuickXCP\Projekt\`.

1. *Datei → Neues Projekt …* (Strg+N). Ein kurzer Dialog fragt:
   - **Name** und **Ordner** – das Projekt bekommt einen eigenen Ordner
     `<Ordner>\<Name>\<Name>.qxp` (der volle Pfad steht darunter). Vorschlag: neben dem
     bisherigen Projekt bzw. im Ordner des ELF. Gibt es das Projekt schon, öffnet *Anlegen* es.
   - **Mit diesen Dateien beginnen** (vorgewählt): **ELF** und **A2L** sind mit dem aktuellen
     Stand vorbelegt, jeweils mit vollem Pfad und Änderungsdatum, und lassen sich ändern
     (*…*) oder leeren. Die A2L ist optional; fehlt sie, schlägt der Dialog eine A2L aus dem
     Ordner des ELF bzw. eine Ebene darüber vor (*Gefunden neben der ELF: … – übernehmen*),
     übernimmt sie aber nicht von selbst. Hat das bisherige Projekt DBC-Dateien, entscheidet
     *DBC-Dateien übernehmen*. Nicht mehr vorhandene Dateien werden nicht eingetragen, der
     Dialog nennt sie.
   - **Leer beginnen**: ohne ELF, A2L und DBC, mit einer leeren Messseite – wie nach
     *Projekt schließen*.
   - **Vorlage**: Busse, Hardware des XCP-Busses und Geräteprofil kommen wie bisher mit und
     stehen als eine Zeile im Dialog. *Danach Busse und Hardware einstellen* öffnet nach dem
     Anlegen *Busse & Datenbanken*.

   Übernommen wird nur, was im Dialog steht; *Abbrechen* ändert nichts. Das Projekt startet
   mit „Messseite 1“.
2. Fehlt noch etwas, ELF bzw. A2L öffnen (*Datei → Projektdateien*).
3. Messseiten anlegen und füllen, mit **Strg+S** (*Datei → Projekt speichern*) sichern.

**Speichern:** Die Projektdateien ändern sich nur bei *Projekt speichern* (Strg+S) bzw.
*Projekt speichern unter …* (Strg+Umschalt+S). Ungespeicherte Änderungen zeigt ein **•**
im Titel („MeinProjekt • — QuickXCP“), dazu ein Punkt hinter dem Namen jeder geänderten Messseite im Reiter. Beim Schließen, beim Wechsel des Projekts und bei
*Neues Projekt*/*Projekt öffnen* fragt QuickXCP „Speichern / Verwerfen / Abbrechen“. Die
Anordnung der Bereiche und das Plot-Zeitfenster werden mitgespeichert, zählen aber nicht
als Änderung. Stürzt QuickXCP ab, bietet der nächste Start die ungespeicherten Änderungen
zur Wiederherstellung an. Wer es wie früher möchte: *Datei → Einstellungen … → Projekt
automatisch speichern* (gilt für diesen Arbeitsplatz). Das **Standardprojekt** speichert immer
automatisch, das **Demo-Projekt** wird bei jedem Öffnen neu erzeugt – beide haben keinen
selbst gewählten Ort, eine Nachfrage wäre dort nur lästig. Aus dem Standardprojekt wird mit *Projekt speichern
unter …* ein eigenes Projekt; das Standardprojekt ist danach leer. Woran man gerade arbeitet, zeigt die Statusleiste rechts:
*Standardprojekt* bzw. *Demo-Projekt – nicht gespeichert* (kursiv; die Demo wird beim
nächsten Öffnen neu erzeugt, Änderungen daran gehen verloren), sonst *Projekt: Name*. Der
Tooltip nennt das Speicherverhalten und den Ordner; ein Klick auf *Standardprojekt* oder
*Demo-Projekt* öffnet *Projekt speichern unter …*.

Öffnen: *Datei → Projekt öffnen …* (Strg+O), über *Datei → Zuletzt verwendet* oder die
`.qxp` ins Fenster ziehen. *Datei → Projekt schließen* beginnt **leer** im Standardprojekt:
ohne ELF, A2L und DBC, mit einer leeren Messseite; Bus-Hardware und Geräteprofil bleiben.
Steht im Standardprojekt noch etwas von früher, fragt QuickXCP zuerst: *Leeren* (der alte
Inhalt geht verloren), *Standardprojekt öffnen* (zeigt ihn wieder) oder *Abbrechen*. Hat das
Projekt ungespeicherte Änderungen, folgt *Speichern* / *Verwerfen* / *Abbrechen*. *Abbrechen*
ändert in beiden Fällen nichts.
Das geht auch, wenn man nie gespeichert hat und noch **im Standardprojekt** arbeitet (ELF,
Variablen oder Seiten eingetragen): Dann gibt es nur eine Frage – *Speichern unter …* legt
den Inhalt als eigenes Projekt ab und beginnt dann leer, *Leeren* verwirft ihn, *Abbrechen*
lässt alles, wie es ist. Ist das Standardprojekt schon leer, ist der Menüeintrag ausgegraut.
Das Demo-Projekt schließt ohne Rückfrage; Änderungen daran gehen verloren (vorher mit
*Projekt speichern unter …* ein eigenes Projekt anlegen, wenn sie bleiben sollen).
Ein Projektwechsel setzt Log, CAN-Trace, Plot und Messzustand zurück; ELF und A2L des
vorigen Projekts bleiben nicht geladen.

```
MeinProjekt/
  projekt.qxp          ELF-/A2L-/Profil-Pfad (relativ), Busse, DBC-Zuordnung
  qxpages/
    motor.qxpage       eine Datei pro Messseite
    diagnose.qxpage
  Messungen/           Aufzeichnungen (Standard-Ablageordner)
```

**Seitenordner:** Ältere Projekte behalten den Ordner „seiten“, neue verwenden „qxpages“.
Umstellen lässt sich ein älteres Projekt mit dem Konsolenbefehl `migrieren --ja`
(Projekt vorher speichern; im Git-Repo die Umbenennung mit dem nächsten Commit übernehmen).

**Dateien aus neueren Versionen:** Öffnet QuickXCP ein Projekt oder eine Messseite mit
höherem `format`, warnt es im Log und liest, was es kennt. Angaben, die es nicht kennt,
bleiben beim Speichern unverändert erhalten (auch in `[[signal]]`- und `[[table]]`-Blöcken),
ebenso das höhere `format` – sie werden nur nicht ausgewertet. Bekannte Angaben, deren
Bedeutung die neuere Version geändert hat, können so aber verloren gehen. Deshalb speichert
QuickXCP ein solches Projekt nicht automatisch, und *Projekt speichern* fragt vorher einmal
nach („Trotzdem speichern“).

**Im Team / mit Git:** Liegen ELF und A2L im Projekt oder daneben, funktionieren die
relativen Pfade auf jedem Rechner. Jede Seite ist eine eigene Datei – legen zwei
Kollegen gleichzeitig Seiten an, gibt es keinen Merge-Konflikt. Dateien werden nur
geschrieben, wenn sich ihr Inhalt ändert. Persönliches steht nicht im Projekt, sondern
am Arbeitsplatz (`session.json`): **welche Hardware zu welchem Bus gehört** (über die
Bus-ID bzw. den Busnamen), Design, Fenster, Spaltenbreiten und die zuletzt aktive
Messseite je Projekt – jedes Projekt öffnet wieder dort (ein Seitenwechsel ist keine
Änderung am Projekt). Öffnet ein Kollege das
Projekt, sieht er die Busse mit ihren Namen und ordnet nur seine Hardware zu – fehlt
sie, ist der Bus-Chip orange und der Bus im Dialog mit *Hardware wählen* markiert.

---

## 6. Messen

### Verbindung

| Haupt- und Titelleiste | |
|---|---|
| **Suche** (Titelzeile, zeigt den Projektnamen) | Strg+P – Befehle, Messseiten, Variablen |
| **Bus-Chip** | Anzahl und Art der gemessenen Busse (XCP-Bus und mitgelesene) und die Hardware dieses Arbeitsplatzes: „3× CAN · VN1630A“ (alle auf einem Gerät, Name wie vom Treiber gemeldet, sonst das Interface, z. B. „PCAN“), „3× CAN · 2 Geräte“, „1× CAN · Simulator“. Orange getönt mit Warnsymbol „3× CAN · 1 ohne Hardware“, wenn einem Bus an diesem Arbeitsplatz keine Hardware zugeordnet ist und es etwas zu messen gibt (ELF geladen; auf der leeren Startseite steht es nur als Hinweis, ohne Orange); im schmalen Fenster nur „3× CAN“ bzw. „3× CAN · 1 fehlt“. Tooltip: je Bus Hardware und Bitrate, welcher der XCP-Bus ist. Klick: *Busse & Datenbanken* (Hardware, Bitrate, CAN FD, DBC). Bei Vector stehen dort die angeschlossenen Geräte mit Seriennummer und Kanal wie am Gerät beschriftet („VN1630A (12345) CH4“) und – nur wenn zugeordnet – die Kanäle der Anwendung **QuickXCP** im *Vector Hardware Manager* („über Hardware Manager → VN1630A (12345) CH2“) |
| **CAN-IDs** (Statusleiste) | Master → Slave mit Quelle („(manuell)“ = im Projekt gesetzt, „(Profil)“ = aus dem Geräteprofil, sonst A2L); Klick ändert sie für dieses Projekt (auch über *Busse & Datenbanken* oder Strg+P „XCP-CAN-IDs“) |
| **Messen** | F9 – verbinden, Polling sofort, DAQ für alle Variablen mit Event |
| **Aufzeichnen** | M – startet/stoppt die Aufzeichnung, zeigt dabei die Laufzeit |
| **Schreiben** | Strg+Umschalt+W – Schreibzugriffe freigeben (Schloss → Stift, orange getönt; der Text bleibt „Schreiben“) |
| **Bereiche** | Symbolknöpfe rechts: Variablen (Strg+B), Messtabellen (Strg+Umschalt+M), Plot (Strg+Umschalt+P), Log (Strg+J), CAN-Trace (Strg+Umschalt+B) ein-/ausblenden; eingeblendet = hinterlegt |

Die drei Knöpfe bilden einen Block und ändern ihre Breite nie: Der Text bleibt kurz
(Messen/Stoppen, Aufzeichnen bzw. Laufzeit, Schreiben), den Zustand zeigen Symbol, Tönung und
Tooltip. In Ruhe ist *Messen* der eine gefüllte Knopf (Graphit), sobald es etwas zu messen gibt – ein ELF ist geladen oder das Projekt hat keinen XCP-Bus, liest also nur mit (auf
der leeren Startseite ist es *ELF öffnen …*); die anderen sind grau. Die Hauptleiste nimmt keinen
Tastaturfokus – ihre Kürzel (F9, M, Strg+Umschalt+W) wirken immer; was
gerade läuft, ist hell getönt: rot = misst (*Stoppen*), grau mit Laufzeit = zeichnet auf,
orange = Schreiben frei oder Verbindung verloren (Warnsymbol; *Stoppen* beendet dann das Warten
auf das Steuergerät). Rot steht nur für Stoppen und Fehler, Orange für „Achtung“. Beim Verbinden ist *Messen* kurz gesperrt, die Statusleiste
zeigt „Verbinde …“.
Auf schmalen Bildschirmen zeigen sie nur noch ihr Symbol (voller Text im Tooltip).

**Esc zweimal** kurz hintereinander stoppt und trennt (eine laufende Aufzeichnung wird
geschlossen). Das erste Esc stoppt noch nichts: Die Statusleiste zeigt „Nochmal Esc: …“
und der Stopp-Knopf leuchtet orange; erst ein zweites Esc innerhalb von 1,5 s stoppt. So
beendet ein reflexhaftes Esc keine Aufzeichnung, und es geht trotzdem einhändig ohne
Maus und Dialog. Startet das
Steuergerät neu, verbindet QuickXCP automatisch wieder, sobald es antwortet. Der Zustand
ist auch in der Taskleiste zu sehen: Das Programmsymbol bleibt gleich, ein Punkt zeigt den
Zustand (grün = misst, neutraler Ring = Aufzeichnung läuft, orange mit „!“ = Verbindung
verloren; bereit = kein Punkt).

War es ein **Neustart** des Steuergeräts (es antwortet erst wieder auf CONNECT, die
Sitzung ist weg) und nicht nur eine Unterbrechung des Busses, steht im Log
„Steuergerät neu gestartet – letzter Befehl: …“: das erste Kommando ohne Antwort und das
letzte beantwortete. Die letzten 50 XCP-Kommandos vor dem Verlust liegen in
`%APPDATA%\QuickXCP\logs\reset_<Datum>_<Zeit>.txt` (die letzten 20 Dateien bleiben).
Der ELF-Abgleich wird nach einem Neustart nicht sofort wiederholt.

**CAN-IDs überschreiben**: In der Schublade *XCP-CAN-IDs* Master (Tool → Steuergerät) und Slave
(Steuergerät → Tool) hexadezimal eingeben, *29-Bit-IDs* für Extended IDs (oder wie in der
A2L mit 0x80000000 davor). *Tauschen* vertauscht beide, *Aus A2L* hebt das Überschreiben
auf. Die Statusleiste zeigt dann „(manuell)“. Die IDs stehen im **Projekt** (gelten nur
dort, auch für Kollegen) und gehen vor Profil und A2L; die A2L bleibt unverändert. Weicht
die A2L ab, nennt der Tooltip ihre IDs.

**CCP-Steuergeräte** (CAN Calibration Protocol 2.1, der Vorgänger von XCP): Enthält die A2L
statt `IF_DATA XCP` ein `IF_DATA ASAP1B_CCP`, spricht QuickXCP automatisch CCP – Statusleiste
und Log zeigen „CCP 2.1“. Aus dem `TP_BLOB` kommen CRO-ID (Master → Steuergerät), DTO-ID,
Stationsadresse, Byte-Reihenfolge und Bitrate; manuell oder im Profil gesetzte IDs gelten wie
bei XCP vorrangig. Messen per Polling und DAQ, Schreiben mit Rücklesen und Schreib-Log
funktionieren wie bei XCP. Unterschiede:

- **DAQ**: Das Steuergerät hat feste DAQ-Listen (Anzahl und Größe fragt QuickXCP ab). Je Event
  und Untersetzung wird eine Liste belegt; passt eine Variable nicht mehr, nennt das Log die
  Liste. `BYTES_ONLY` in der A2L: Einträge zu je 1 Byte, Werte bleiben trotzdem in einer ODT.
  Die Events (Event-Kanal und Takt) stehen in der A2L unter `RASTER`; fehlen sie, gelten die
  Events eines eigenen Geräteprofils (`[xcp] events`); mit dem eingebauten Profil gibt es
  dann nur Polling (wie CANape). Welche
  Kanäle das Steuergerät annimmt und wie schnell sie sind, zeigt die Konsole:
  `ccp events VARIABLE` (je DAQ-Liste die angenommenen Kanäle, gemessene Zykluszeit und
  die Zeilen fürs Profil). Lehnt das Steuergerät den DAQ-Start ab, nennt die Meldung Liste,
  Kanal und Untersetzung und ob DAQ noch gesperrt ist (Seed & Key).
- **Seed & Key**: Die DLL aus `SEED_KEY` der A2L wird neben der A2L und bis zu drei Ordner
  darüber gesucht (bei CANape-Projekten liegt sie meist im Projektordner); ein `seed_key` im
  Geräteprofil hat Vorrang. Nennt `SEED_KEY` je Ressource eine DLL (CAL, DAQ, PGM), gilt
  jede für ihre Ressource. CCP-DLLs (`ASAP1A_CCP_ComputeKeyFromSeed`) sind meist 32-Bit –
  das übernimmt der mitgelieferte Hilfsprozess (siehe Seed & Key).
- **Hängende Sitzung**: Antwortet das Steuergerät nicht auf CONNECT, beendet QuickXCP eine
  alte Sitzung (DISCONNECT mit Sitzungsende) und versucht es noch einmal. Hilft das nicht
  und war vorher ein anderes Tool verbunden: Steuergerät neu starten.
- **Kein ELF-Abgleich** per Prüfsumme und keine rohen XCP-Kommandos in der Konsole.
- Der **Simulator** spricht CCP, wenn die A2L CCP beschreibt (Seed & Key im Profil sperrt
  ihn wie bei XCP).

**Frame-Länge (DLC)**: Auf klassischem CAN gehen XCP-Frames immer mit **DLC 8** raus (wie bei
CANape) – manche Steuergeräte verwerfen kürzere Frames, auch wenn die A2L kein
`MAX_DLC_REQUIRED` nennt. Nur mit `short_frames = true` im Geräteprofil ist der DLC so lang
wie das XCP-Paket. Beschreibt die A2L XCP über CAN FD
(`/begin CAN_FD … MAX_DLC 64`), gehen die Pakete als FD-Frames mit gültiger FD-Länge raus.

**Wenn das Steuergerät nicht antwortet** („Steuergerät antwortet nicht auf CONNECT“), sucht
QuickXCP die Ursache und schreibt sie ins Log:

- Kamen gültige Frames anderer Teilnehmer an, stimmen Bitrate und Kanal. Dann versucht
  QuickXCP ein einziges CONNECT mit **vertauschten IDs** und prüft 11/29 Bit und einen
  anderen XCP-Master.
- Kam nichts an, wird die **Bitrate erkannt** (Nur-Lesen, stört den Bus nicht; Vector,
  PCAN, Kvaser). Weicht sie von der eingestellten bzw. der A2L ab, steht das im Log.
- Findet QuickXCP eine wahrscheinliche Lösung (Bitrate, IDs tauschen, 29 Bit), fragt es,
  ob es sie übernehmen und neu verbinden soll.

**Fehlt in der A2L etwas** (kein `XCP_ON_CAN`, keine Events …), steht beim Laden
„A2L: in der A2L nicht gefunden: …“ im Log. Für CAN-IDs, Bitrate und Events gelten dann die
Werte des Geräteprofils. Den Aufbau der A2L zeigt `quickxcp-cli a2l app.a2l --struktur`
(Texte und CAN-IDs ersetzt, zum Weitergeben). `/include`-Dateien werden mitgelesen.

**Meldungen des Steuergeräts** (XCP-Events und Service-Anfragen) stehen im Log:
Klartext (SERV_TEXT) als „Steuergerät: …“, Zustandswechsel, Schlafmodus usw. Beendet das
Steuergerät die Sitzung (EV_SESSION_TERMINATED) oder verlangt es einen Neuaufbau
(SERV_RESET), verbindet QuickXCP automatisch neu. Braucht es für ein Kommando länger
(EV_CMD_PENDING), wartet QuickXCP bis zu 10 s statt mit Timeout abzubrechen.

**DAQ-Überlast**: Meldet das Steuergerät verworfene Messdaten (Überlast-Bit in der PID oder
EV_DAQ_OVERLOAD), erscheint höchstens alle 5 s eine Warnung mit der Anzahl, „⚠ DAQ-ÜBERLAST“
in der Statusleiste, ein Ereignis „Überlast“ im Plot und in einer laufenden Aufzeichnung
der Wert −1 im Marker-Kanal. Abhilfe: weniger Variablen auf schnelle Events, langsamere
Events oder Polling.

**Verlust in QuickXCP**: Kommt die Oberfläche mit dem Abholen der DAQ-Werte nicht nach und
läuft der Empfangspuffer voll, verwirft QuickXCP Werte und sagt das: höchstens alle 5 s eine
Warnung „QuickXCP hat n DAQ-Werte verworfen …“ im Log, „⚠ n DAQ-Werte verworfen“ in der
Statusleiste, ein Ereignis „Verlust“ im Plot und −1 im Marker-Kanal einer laufenden
Aufzeichnung. In der Aufzeichnung ist das nicht von einer Steuergeräte-Überlast zu
unterscheiden; das Log nennt die Ursache. Abhilfe: weniger Signale im Plot oder auf
schnellen Events.

### Versionsangaben

Damit jede Aufzeichnung sagt, mit welchem Software-Stand gemessen wurde, nennt das Projekt
die Variablen, die den Stand enthalten: *Datei → Projektdateien → Versionsangaben …* – je Zeile eine
**Bezeichnung** (z. B. „SW-Version“, „Commit“) und eine **Variable** aus dem ELF (z. B. ein
Versionsstring oder `fw_git_hash`; beim Tippen schlägt QuickXCP Variablen vor – wie die Suche im Variablenbaum mit vollen Pfaden, auch Struct-Member und Array-Elemente, mehrere Wörter in beliebiger Reihenfolge; ist dort der Regex-Schalter an, gilt die Eingabe auch hier als Ausdruck). Die Reihenfolge der Zeilen ist die im Log und im Kopf der Aufzeichnung; ändern per Ziehen mit der Maus oder Alt+↑/↓.

- **Beim Eingeben** prüft der Dialog schon ohne Steuergerät, was sich prüfen lässt: Schreibweise
  einer Vorlage (Klammern, Format), ob die Variable im geladenen ELF steht und ob das Format zum
  Typ passt (`:A` nicht an einer Kommazahl). Ein Fehler zeigt beim Verlassen der Zelle ein
  Warndreieck in der Spalte **Variable**, der Tooltip nennt den Grund – derselbe Text wie später
  im Log. *Übernehmen* geht trotzdem (das ELF kann sich noch ändern). Ohne ELF wird nur die
  Schreibweise geprüft.
- **Beim Verbinden** liest QuickXCP jede Variable einmal: Zeichenketten als Text, Zahlen als
  Zahl, andere Bytes hexadezimal (höchstens 64 Byte). Das Ergebnis steht im Log
  („Version SW-Version: 1.4.2“) und kurz in der Statusleiste; der Dialog zeigt den zuletzt
  gelesenen Wert.
- **Abgleich mit dem ELF**: Steht der Wert auch im ELF (initialisierte Variable oder
  Konstante), vergleicht QuickXCP. Weicht er ab, meldet das Log „⚠ … Steuergerät hat einen
  anderen Stand als das ELF“ – Adressen und Typen des ELF passen dann womöglich nicht.
  Eine fehlende oder nicht lesbare Variable ist nur ein Hinweis („Versionsangabe „Commit“:
  fw_git_hash fehlt im ELF“); die Messung läuft weiter.
- **Aufzeichnung**: Die gelesenen Werte stehen im Kopf jeder Aufzeichnung („SW-Version:
  1.4.2“, darüber immer „QuickXCP <Version>“ und „ELF <Name>“; MF4 zusätzlich als `common_properties`, CSV als `#`-Zeile). In der CSV nur, wenn
  sie beim Start der Aufzeichnung schon gelesen sind (Aufzeichnung gleich beim Verbinden
  gestartet: CSV ohne Versionsangaben); MF4 trägt sie nach.
- Gespeichert wird die Liste im Projekt (`[[version]]` in der `.qxp`, Format 5; QuickXCP 0.4.0
  und 0.4.1 warnen bei solchen Projekten aus 0.4.2).

**Versionsangabe aus mehreren Variablen (Vorlage):** Steht der Stand als einzelne Zahlen in einer
Struktur, setzt eine Vorlage in der Spalte **Variable** sie zu einer Zeile zusammen. In
geschweiften Klammern steht ein Variablenpfad aus dem ELF, alles andere wird wörtlich übernommen:

| Bezeichnung | Variable | im Log und Aufzeichnungskopf |
|---|---|---|
| SW-Version | `{fw.major}.{fw.minor}.{fw.build}` | `SW-Version: 1.4.12` |
| Device-Tag | `{fw.tag.letter:A}{fw.tag.number}` | `Device-Tag: A81` |

Hinter einem Doppelpunkt steht, wie die Zahl gezeigt wird:

| Format | Bedeutung | Wert → Ergebnis |
|---|---|---|
| `{x}` | Zahl wie gelesen | 12 → `12` |
| `{x:03}` | führende Nullen | 12 → `012` |
| `{x:X}`, `{x:04X}` | hexadezimal (mit Stellen) | 255 → `FF`, `00FF` |
| `{x:A}` | Buchstabe, 1 = A … 26 = Z | 1 → `A` |
| `{x:c}` | ASCII-Zeichen | 65 → `A` |

- Formatiert wird der Rohwert aus dem Steuergerät – eine Umrechnung aus der A2L oder der Text
  eines `enum` gilt hier nicht. Zeichenketten und Arrays erscheinen wie bei einer einzelnen
  Versionsvariable (Text bzw. Hex), dort ohne Format.
- `{{` und `}}` schreiben eine wörtliche Klammer. Rechenausdrücke gibt es bewusst nicht.
- Fehlt eine Variable oder passt ein Wert nicht (z. B. 0 bei `:A`), steht dort `?`, und das Log
  nennt den Grund („Device-Tag: ?81 – fw.tag.letter: 0 ist kein Buchstabe …“); die Messung
  läuft weiter. Verglichen mit dem ELF wird nur, wenn alle Werte dort fest stehen.
- Vorschläge beim Tippen gibt es auch in der Vorlage: Steht der Cursor im Pfad eines
  Platzhalters (`{fw.major}.{fw.mi`), sucht QuickXCP nur diesen Pfad und setzt den Treffer nur
  dort ein – ein Format dahinter und der Rest der Vorlage bleiben stehen, eine fehlende `}`
  wird ergänzt. In wörtlichem Text und hinter dem Doppelpunkt eines Formats kommen keine
  Vorschläge.
- Projekte mit Vorlage speichert QuickXCP im Format 6; ältere Versionen warnen dann beim Öffnen.

**Tipp – Commit-Hash ins ELF bauen:** Ein Build-Schritt erzeugt eine `version.c`, z. B.

```c
/* von der Build-Umgebung erzeugt: git describe --always --dirty --abbrev=12 */
const char fw_git_hash[24] __attribute__((used)) = "a1b2c3d4e5f6-dirty";
```

`__attribute__((used))` verhindert, dass der Linker die unbenutzte Konstante entfernt; 24 Byte
fassen 12 Zeichen Hash, „-dirty“ und das Ende-Zeichen. Dann
in den Versionsangaben „Commit“ → `fw_git_hash` eintragen: QuickXCP vergleicht den Hash im
Steuergerät mit dem im ELF.

### Konsole (Log mit Befehlszeile)

Der Bereich **Konsole** zeigt das Log; seine letzte Zeile (hinter `»`) ist eine
Befehlszeile: ein Klick ins Log setzt den Cursor dorthin, dann tippen wie in einem Terminal
(Ziehen mit der Maus markiert weiter Text zum Kopieren). Einzeltasten-Kürzel (M, N …) lösen dort nicht aus, Strg+C
kopiert weiter markierten Logtext. Die Befehle laufen in der GUI-Sitzung, also über dieselbe
Verbindung, nacheinander mit Polling und DAQ. Enter führt aus, ↑/↓ blättert im Verlauf, Tab
ergänzt – am Zeilenanfang den Befehl (`wr` → `write`), nach `run ` den Ablauf, sonst
Variablennamen –, Esc leert die Zeile, **Bild↑/↓** blättert im Log, `help` zeigt alle Befehle.
Nach `run ` öffnet sich eine **Auswahlliste der Abläufe** (`*.txt` im Projekt- und Seitenordner
und deren Unterordnern, z. B. `qxscripts/`); jedes getippte Zeichen kürzt sie. ↑/↓ oder die Maus
wählen, Enter oder Tab übernimmt den Ablauf in die Zeile, **gestartet wird erst mit einem zweiten
Enter**. Esc schließt die Liste, Tab öffnet sie wieder. Bei einem Vertipper nennt die Meldung
einen Vorschlag, wenn er eindeutig ist („meintest du `write`?“), ausgeführt wird er nie;
`run/abl.txt` bzw. ein Punkt am Dateiende werden als `run abl.txt` gelesen. **Strg+A** nach
einem Klick ins Log (oder bei leerer Befehlszeile) markiert das ganze Log, sonst den Text der
Befehlszeile. Rechtsklick ins Log: *Kopieren*, *Alles markieren*, *Zeilenumbruch*
(umschaltbar, wird gemerkt).

| Befehl | Zweck |
|---|---|
| `vars motor`, `vars /^g_.*speed$` | Variablen im ELF suchen |
| `doctor`, `doctor g_counter`, `doctor --offline` | Inbetriebnahme-Prüfung (siehe unten): A2L, ELF, Profil, Busse, CONNECT, Seed & Key, Lese- und DAQ-Probe – Bericht mit ✓/⚠/✗ und Abhilfe |
| `a2l`, `elfcheck`, `ids` | Verbindungsdaten, DWARF-Prüfbericht, CAN-IDs |
| `a2l --struktur`, `a2l --struktur --offen` | Aufbau der IF_DATA-XCP-Blöcke der geladenen A2L (Texte und CAN-IDs ersetzt bzw. offen) – wie `quickxcp-cli a2l --struktur` |
| `page`, `page test.qxpage --write -o neu.qxpage` | Messseite prüfen wie `quickxcp-cli page`: ohne Datei die offene Seite, sonst die Datei (relativ zum Projekt- bzw. Seitenordner), gegen das geladene ELF, die Events der A2L und die DBC-Dateien; `--write` speichert die bereinigte Datei (nicht die offene Seite) |
| `migrieren`, `migrieren --ja` | älteres Projekt vom Seitenordner `seiten` auf `qxpages` umstellen (siehe [5. Projekt anlegen](#5-projekt-anlegen)): ohne `--ja` nur zeigen, was passiert; mit `--ja` den Ordner umbenennen und `pages_dir` in die Projektdatei schreiben (Format 4, für QuickXCP vor 0.4.0 nicht mehr lesbar). Nur bei gespeichertem Projekt; die Seiten selbst bleiben unverändert |
| `license` | Lizenz und Beta-Ablauf wie `quickxcp-cli license` (nur anzeigen) |
| `info` | verbunden: GET_STATUS, GET_COMM_MODE_INFO |
| `read g_counter g_motor.speed` | einmal lesen |
| `write cal_gain=1.5` | schreiben mit Freigabe (Strg+Umschalt+W), Speicherkarte, Rücklesen und Schreib-Log wie in der Tabelle. Liegt der Wert außerhalb der Grenzen (min/max) der Messseite oder gibt es eine Warnung (64 Bit nicht atomar, Bitfeld), wird nicht geschrieben; die Warnung steht im Log. Werte außerhalb einer Enum- oder Texttabelle prüft nur die Tabelle |
| `write! cal_gain=5` | schreibt trotz Warnung – statt der Rückfrage „Trotzdem schreiben?“ der Tabelle, auch in Abläufen (`run`) |
| `xcp FD`, `xcp F6 00 00 00 00 01 00 70 ; F5 04` | rohe XCP-Kommandos in Hex, mehrere mit `;` ohne Unterbrechung; nur lesend – schreibende Kommandos (DOWNLOAD, SHORT_DOWNLOAD, MODIFY_BITS …) sind gesperrt, weil roh weder Altwert noch Rücklesen möglich sind (dafür `write`) |
| `can 123#0102`, `can 18DA00F1x#01` | CAN-Frame auf dem XCP-Kanal senden (`x` = 29 Bit) |
| `watch g_counter g_motor.speed 100ms` | Werte laufend in der Zeile über der Eingabe zeigen, ohne Messtabelle; `watch` listet, `unwatch g_counter` bzw. `unwatch all` beendet |
| `check g_state==2`, `check g_motor.speed>1000` | einmal lesen und vergleichen (`==`, `!=`, `<`, `<=`, `>`, `>=`; Enum-Namen wie `ST_RUN` erlaubt) |
| `wait g_state==2 5s` | warten, bis die Bedingung gilt (Zeitlimit, Standard 10 s). Startet das Steuergerät dabei neu (etwa durch einen Zündungswechsel) und verbindet QuickXCP wieder, wartet `wait` weiter – das Zeitlimit läuft durch, das Log meldet einmal „Verbindung unterbrochen – wartet weiter“. Trennen beendet das `wait` |
| `mark Ventil auf` | Marker mit Text in Plot und Aufzeichnung (ohne Textfeld), Text an der Linie und im Log |
| `mark --farbe grün Schritt 3 Start` | Marker in Farbe (`--color` geht auch): rot, grün, blau, violett, türkis, gelb, pink, grau oder `#RRGGBB`, je Design in heller bzw. dunkler Variante; Orange bleibt Überlast/Verlust. Die Farbe steht in der MF4 (beim Ansehen wieder da), nicht in der CSV |
| `pause 500ms` | im Ablauf warten |
| `measure`, `measure 10s`, `measure stop` | Messung starten wie mit F9 und warten, bis das Steuergerät antwortet (Zeitlimit, Standard 30 s); läuft sie schon mit Steuergerät, geht es sofort weiter, startet es gerade neu, wartet `measure` mit. Antwortet es nicht, stoppt `measure` die Messung (auch eine, die ohne Steuergerät mitlesen würde) und der Ablauf bricht in dieser Zeile ab – die Ursachen stehen wie beim Verbinden von Hand im Log. Bricht `stop` das Warten ab, endet auch der Verbindungsaufbau. Hat jemand schon F9 gedrückt, wartet `measure` nur mit. Fehlt dem XCP-Bus die Hardware, öffnet sich wie bei F9 *Busse & Datenbanken*. `measure stop` stoppt die Messung, auch im Aufräumteil |
| `record`, `record Lauf3`, `record stop`, `record discard` | Aufzeichnung starten wie mit **M** (die Messung muss laufen, siehe `measure`), stoppen bzw. die letzte Aufzeichnung verwerfen (im Ablauf die eigene, sonst die letzte der Sitzung, auch eine mit **M** gestartete): Sie wandert nach `_rejected\` im Messordner, gelöscht wird nie; der Link **Rückgängig** holt sie zurück. Ohne Namen heißt die Datei wie bei **M** `Messung_<Zeit>`, im Ablauf `<Ablauf>_<Seite>_<Zeit>`, mit Namen `<Name>_<Zeit>` |
| `gen ovr_speed_val ramp 0 80 10s` | Signalgenerator im Hintergrund, siehe [Signalgenerator](#signalgenerator-gen); `gen` listet, `gen stop VAR` bzw. `gen stop all` schreibt den Ausgangswert zurück |
| `gen play fahrt.mf4 12..95 ovr_speed_val=v_fzg` | Aufzeichnung (MF4/CSV) auf bis zu 8 Variablen wiedergeben, siehe [Aufzeichnung wiedergeben](#signalgenerator-gen); `wait gen` wartet auf das Ende |
| `ask "Blinker links betätigen"` | nur im Ablauf: fordert den Tester zu einer Handlung auf. Eine Karte oben im Fenster („Ablauf … · Zeile …“) wartet auf **Weiter** (setzt dann einen Marker mit dem Text) oder **Ablauf stoppen** (wie `stop`). Die Karte sperrt nichts: Messen, Aufzeichnen und Marker bleiben bedienbar. Enter und Esc wirken nur, solange die Karte den Fokus hat – Esc stoppt dort den Ablauf, nicht die Messung |
| `ask "Override-Schalter ausschalten" until ovr_speed_on==0 10s` | wie `ask`, aber die Karte wartet zusätzlich auf eine Bedingung (Syntax wie bei `wait`: `==`, `!=`, `<`, `<=`, `>`, `>=`, Enum-Namen) und schließt sich von selbst, sobald sie gilt – dann Marker mit dem Text, der Ablauf läuft weiter. Die Karte zeigt Bedingung, aktuellen Wert und Restzeit. Zeitlimit wie bei `wait` (Standard 10 s); läuft es ab, bricht der Ablauf ab („abgebrochen in Zeile …“, Aufräumteil läuft). **Trotzdem weiter** übernimmt von Hand: Marker, Ablauf läuft weiter, Warnung „von Hand übernommen“ im Log. Enter löst hier nichts aus |
| `run pruefung.txt` | Ablauf ausführen (Pfad relativ zum Projektordner); `stop` bricht ab |
| `ids 7F0 7F1`, `ids 18DA00F1 18DAF100 x`, `ids a2l` | XCP-CAN-IDs für dieses Projekt setzen bzw. zurück auf Profil/A2L (nur getrennt) |
| `bus`, `bus --roh`, `bus reset` | verbunden: Empfangsstatistik je CAN-Kanal (XCP-Bus und Mitlese-Kanäle) – Frames, Error-Frames, IDs mit Rate, Empfangsfehler, geöffnete Parameter, was der Treiber meldet, Befund; `--roh` zeigt die ersten Frames, `reset` setzt die Zähler zurück. Siehe [Busverkehr fehlt oder stimmt nicht](#busverkehr-fehlt-oder-stimmt-nicht) |
| `ccp events VARIABLE [bis N]` | nur CCP, verbunden, DAQ gestoppt: welche DAQ-Liste welchen Event-Kanal annimmt, gemessener Takt, ankommende DAQ-PIDs, CAN-IDs nur während DAQ; gibt die `events`-Zeile fürs Geräteprofil aus |
| `scan ids`, `scan ids 100` | XCP-Steuergeräte am Bus suchen (GET_SLAVE_ID an die Broadcast-ID aus A2L/Profil bzw. die angegebene) – auch ohne Verbindung; jede Antwort mit passendem `ids …`-Befehl |
| `clear` | Log leeren |

**Abläufe** (`run`): eine Textdatei, je Zeile ein Befehl, `#` leitet Kommentare ein. Beispiel:

```
# Verstärkung setzen und Wirkung prüfen
write cal_gain=2
mark Verstärkung 2
wait g_state==1 7s
check g_motor.speed>1000
check g_temp<200
```

**Aufräumen** (`cleanup`): Was nach einer Zeile `cleanup` steht, läuft immer zum Schluss –
nach dem normalen Ende, nach `stop`, nach *Ablauf stoppen* und nach einem Fehler. Dort gehört
hin, was das Steuergerät wieder in den Normalzustand bringt, z. B. einen Override-Schalter
ausschalten (siehe [Betriebszustände stimulieren](#betriebszustände-stimulieren)):

```
write ovr_speed_val=0
write ovr_speed_on=1
ask "Fahrzeug langsam anfahren"
check g_gear==1
cleanup
write ovr_speed_on=0
write ovr_speed_val=0
mark Aufgeräumt
```

**Handlung von Hand abwarten** (`ask … until`): Muss jemand am Prüfstand etwas tun,
etwa einen Schalter umlegen, wartet die Karte gleich auf das Ergebnis im Steuergerät. Sie schließt
sich, sobald der Schalter umgelegt ist; danach prüfen `wait` und `check` die Wirkung:

```
mark --farbe grün TC_03 Start
ask "Override-Schalter ausschalten" until ovr_speed_on==0 10s
wait g_speed_kmh<85 2s
check g_state==ST_RUN
```

Wird der Schalter nicht innerhalb der Zeit umgelegt, bricht der Ablauf mit Zeilenangabe ab – wie bei
einem abgelaufenen `wait`, denn ohne die Handlung sagen die folgenden Prüfungen nichts aus.
*Trotzdem weiter* ist für den Fall gedacht, dass die Bedingung selbst nicht stimmt (etwa ein
falscher Variablenname im Ablauf), die Handlung aber erfolgt ist: Der Ablauf läuft weiter, die
anschließenden `check`-Zeilen zeigen, ob die Wirkung trotzdem eingetreten ist.

Im Aufräumteil sind nur Befehle erlaubt, die nicht warten (kein `wait`, `ask`, `run`,
`measure` – `measure stop` geht); ein
Fehler dort bricht nicht ab, die übrigen Zeilen laufen trotzdem, am Ende steht „aufgeräumt“
bzw. „Aufräumen mit n Fehlern beendet“. `stop` während des Aufräumens wird nicht angenommen.
Ist die Verbindung weg, kann nicht zurückgeschrieben werden – dann sorgt nur noch der
Selbstrückfall in der Firmware für den Normalzustand.

Eine fehlgeschlagene Prüfung (`check`) wird gezählt, der Ablauf läuft weiter. Am Ende steht
„Ablauf … fertig: n Prüfungen OK, m fehlgeschlagen“ (grün bzw. rot). Ein Fehler in einem
anderen Befehl oder ein überschrittenes Zeitlimit bei `wait` bzw. `ask … until` bricht ab („abgebrochen in
Zeile …“). Während ein Ablauf läuft, nimmt die Befehlszeile nur `stop` an. Schreiben im
Ablauf braucht wie immer die Schreibfreigabe. Enthält ein Ablauf `write`, `write!`, `can` oder
`gen …` und ist das Schreiben gesperrt (etwa weil QuickXCP es nach einem Neustart des
Steuergeräts von selbst sperrt), fragt QuickXCP **vor dem Start** einmal: *Freigeben und
starten* (Enter) gibt frei wie von Hand und startet den Ablauf, *Abbrechen* (Esc) startet ihn
nicht. Die Freigabe bleibt danach an. Ohne Verbindung oder wenn das ELF nicht zum Steuergerät
passt, fragt QuickXCP nicht; der Ablauf meldet die Sperre dann in der ersten schreibenden Zeile.
Läuft kurz nach dem Verbinden noch der ELF-Abgleich, startet der Ablauf nicht und das Log sagt,
dass man ihn danach erneut starten soll.

Ein Ablauf kann Messung und Aufzeichnung selbst starten, an der Maschine reicht dann `run`:

```
measure 20s
wait g_state==1 10s
record
mark --farbe grün Start
wait g_state==2 10s
mark Zustand 2
record stop
cleanup
measure stop
```

Endet der Ablauf ohne `record stop`, stoppt die Aufzeichnung von selbst (nach dem Aufräumteil). Bricht er ab (`stop`, Fehler, Zeitlimit), bleibt die Aufzeichnung erhalten; die Logzeile „Ablauf … abgebrochen – Aufzeichnung … behalten“ bietet **Verwerfen** an.

#### Signalgenerator (`gen`)

`gen` schreibt im Hintergrund einen festen Verlauf auf eine Variable – typisch den Vorgabewert
eines Override-Schalters (siehe [Betriebszustände stimulieren](#betriebszustände-stimulieren)),
z. B. um eine Fahrgeschwindigkeit als Rampe vorzugeben. Ein Ablauf läuft währenddessen weiter,
`wait` und `check` prüfen also *während* der Rampe:

| Form | Befehl | Verlauf |
|---|---|---|
| Rampe | `gen VAR ramp START ZIEL DAUER` | linear von START nach ZIEL, hält dann ZIEL bis `gen stop` |
| Sprung | `gen VAR step WERT` | einmal WERT schreiben und halten |
| Rechteck | `gen VAR rect MIN MAX PERIODE [TASTGRAD%]` | erst MAX, dann MIN (Tastgrad Standard 50 %) |
| Sinus | `gen VAR sine OFFSET AMPLITUDE FREQUENZ` | Frequenz als `0.5Hz` oder Periode als `2s` |

```
write ovr_speed_on=1
gen ovr_speed_val ramp 0 80 20s
wait g_gear==3 15s
check g_overspeed_warn==0
cleanup
write ovr_speed_on=0
gen stop all
```

- **Schreibtakt**: wie die Erfassung der Variable auf der Messseite (Polling-Intervall), sonst
  50 ms; mit `@100ms` am Ende selbst wählen. Höchstens 20 Werte pro Sekunde. Liest ein Task im
  Steuergerät schneller (z. B. 100 Hz), sieht er den Verlauf als feine Treppe.
- **Sicherheit**: Jeder Wert geht über denselben Weg wie `write` (Freigabe, Speicherkarte,
  Rücklesen). Die ganze Kurve muss vor dem Start in die Grenzen (min/max) der Messseite und in
  den Datentyp passen; 64-Bit-Werte und Bitfelder gehen nicht. Ins Schreib-Log kommen der erste
  Wert, das Zurückschreiben und Fehler, nicht jeder Zwischenwert.
- **Ende**: `gen stop VAR`, `gen stop all`, `stop` und das Ende eines Ablaufs (für Generatoren,
  die der Ablauf gestartet hat – erst **nach** dem Aufräumteil, damit der Override zuerst aus
  ist; was der Aufräumteil selbst schreibt, bleibt stehen) schreiben den **Ausgangswert** zurück,
  also den Wert vor dem ersten `gen` auf diese Variable. Ein neues `gen` auf dieselbe Variable
  ersetzt den Verlauf, der Ausgangswert bleibt. `gen stop all` im Aufräumteil ist deshalb nicht
  nötig; wer es schreibt, setzt es hinter `write ovr_speed_on=0`.
- **Abbruch von selbst**: Wird das Schreiben gesperrt oder geht die Verbindung weg, endet der
  Generator und **der letzte Wert bleibt im Steuergerät** – dann hilft nur der Selbstrückfall in
  der Firmware. Weicht der Rücklesewert dreimal hintereinander ab (das Steuergerät überschreibt
  die Variable, es fehlt ein Override-Schalter), endet er mit Fehlermeldung und schreibt zurück.
- Höchstens 8 Generatoren gleichzeitig; laufende stehen mit ∿ in der Zeile über der Eingabe.
  Während einer Messung setzt `gen` beim Start und beim Ende einen Marker.
- `wait gen` (oder `wait gen VAR`) wartet im Ablauf, bis Rampe, Sprung oder Wiedergabe ihren
  Endwert halten; Zeitlimit Standard: Restdauer + 5 s, sonst `wait gen 60s`. Rechteck und Sinus
  laufen ohne Ende – dafür gibt es eine Fehlermeldung.

**Aufzeichnung wiedergeben** (`gen play`): Eine Fahrt einmal aufzeichnen und am Tisch beliebig
oft nachspielen – die Signale aus einer MF4- oder CSV-Datei gehen auf Variablen im
Steuergerät, typisch die Vorgabewerte von Override-Schaltern:

```
gen play fahrt.mf4 12..95 ovr_speed_val=v_fzg ovr_pedal_val=pedal*100 ovr_gear_val=gang
wait gen
check g_overspeed_warn==0
cleanup
write ovr_speed_on=0
gen stop all
```

- **Datei**: MF4 (QuickXCP und andere Werkzeuge, MDF 4.x) oder CSV (erste Spalte Zeit in s);
  Pfad relativ zum Projektordner wie bei `run`. Welche Signale und Marker mit welcher Zeit drin
  sind, zeigt auf der Kommandozeile `quickxcp mdf fahrt.mf4`.
- **Zuordnung** `VAR=KANAL`, bis zu 8 je Wiedergabe; dahinter optional `*FAKTOR` und
  `+OFFSET` bzw. `-OFFSET` (z. B. km/h in die Einheit des Vorgabewerts). Gibt es einen Kanal
  genau so, wie er dasteht (`Temp-1`), gilt er als Name und nicht als Offset. Alle Variablen
  starten gemeinsam und laufen auf derselben Zeitachse der Datei (ab dem frühesten Wert aller
  Kanäle); ein Kanal, der später beginnt, hält bis dahin seinen ersten Wert.
- **Zeitfenster** `VON..BIS` in Sekunden der Datei (`12..95`, `..30`, `500ms..2s`) oder per
  **Marker** der Aufzeichnung (`M2..M5`, `M2..30`, `Warnung_an..`): `M2` trifft den Marker
  „M2 …“ aus QuickXCP, sonst gilt der genaue Name oder ein eindeutiger Teil davon (`_` statt
  Leerzeichen). Welche Marker drin sind, zeigt `quickxcp mdf fahrt.mf4`. Höchstens 1 h je Wiedergabe.
  Ohne Fenster: die ganze Datei.
- **Werte**: Zwischen zwei Messpunkten gilt der letzte gemessene Wert (es wird nichts
  dazwischen erfunden); nach dem Ende halten alle Variablen ihren letzten Wert bis `gen stop`.
- **Takt**: 50 ms (20 Werte/s), mit `@100ms` gröber. Ist die Aufzeichnung feiner, meldet
  QuickXCP, dass kürzere Spitzen verloren gehen.
- **Vor dem Start** liest QuickXCP die Datei im Hintergrund und prüft die ganze Kurve jeder
  Variable gegen Datentyp, Speicherkarte des Profils und Grenzen der Messseite (nach Faktor und
  Offset). Ist eine A2L geladen, vergleicht QuickXCP die Einheit des Kanals mit der Einheit
  der Variable (`km/h` gegen `m/s` → Hinweis mit Vorschlag `*3.6`); hat die Variable dort eine
  Umrechnung, die nicht 1:1 ist, weist das Log darauf hin, dass Rohwerte geschrieben werden.
  Beides sind Hinweise, kein Abbruch. `gen stop all` oder `stop` während des Lesens bricht ab.
  Im Log steht je
  Variable, was woher kommt, mit Min/Max und Anzahl der Werte; Marker bei Start und Ende.
- **Schreibweg**: Nach dem ersten Wert (liest den Ausgangswert, Schreib-Log) gehen die Werte
  eines Takts gemeinsam ins Steuergerät, Variablen an aufeinanderfolgenden Adressen (z. B.
  ein Override-Struct) in einem Zugriff; zurückgelesen wird jeder 10. Wert. Schätzt QuickXCP
  die Last auf dem Bus über 30 %, steht ein Hinweis im Log.
- Ende, Abbruch und Sicherheit wie oben: `gen stop all`, `stop` und das Ablaufende schreiben die
  Ausgangswerte zurück, Schreibsperre oder Trennung beenden die Wiedergabe (letzter Wert
  bleibt). Für Größen, die das Steuergerät jeden Zyklus selbst setzt, braucht es einen
  Override-Schalter in der Firmware – sonst bricht die Wiedergabe nach drei Abweichungen beim
  Rücklesen ab.
- **Alle oder keine**: Scheitert eine Größe (Rücklesen weicht dreimal ab, Schreibfehler), endet
  die ganze Wiedergabe – alle Variablen gehen auf ihren Ausgangswert zurück. Eine halbe Fahrt
  wäre ein Verhalten, das es so nie gab.
- **Im Ablauf**: Scheitert ein Generator, den der Ablauf gestartet hat (auch `gen` ohne `play`),
  bricht der Ablauf mit Fehler ab und räumt auf – sonst prüfte `check` das Ergebnis einer
  falschen Vorgabe.
- Nicht dabei: mehrere Dateien, Wiederholen, Formeln, MDF 3 (vorher in MF4 umwandeln),
  BLF/ASC. Für schnelle Tasks (100 Hz) und viele Größen wäre XCP STIM nötig.

**Laufende Werte** (`watch`) stehen in einer eigenen Zeile über der Eingabe und werden in der
gewählten Periode gelesen (mindestens 50 ms), zusätzlich zum Polling der Messtabelle.

Sicherheit: `xcp` nimmt nur lesende Kommandos, und Lesen geht nur innerhalb der Speicherkarte.
Schreibende XCP-Kommandos (DOWNLOAD & Co.) sind immer gesperrt, auch mit Schreibfreigabe –
geschrieben wird mit `write`. UPLOAD geht nur nach einem SET_MTA in derselben Zeile (sonst wäre
die Adresse unbekannt). CONNECT/DISCONNECT, Seed & Key, DAQ-Aufbau, Seitenumschaltung und Flashen
sind gesperrt. `can` sendet nur bei freigegebenem Schreiben und nie auf den XCP-IDs.

### Inbetriebnahme-Prüfung (`doctor`)

Für das erste Verbinden mit einem neuen Steuergerät: `doctor` in der Konsole (oder
`quickxcp-cli doctor`) prüft der Reihe nach alles, woran eine Inbetriebnahme typischerweise
hängt, und schreibt einen Bericht – je Befund ✓ (in Ordnung), ⚠ (prüfen), ✗ (so geht es
nicht) oder – (übersprungen), darunter die Abhilfe. Dauer: wenige Sekunden, bei großem
Flash wegen des Prüfsummenabgleichs bis etwa 10 s länger, mit CCP ohne `RASTER` bis etwa
eine Minute. Während der Prüfsumme ruht das Polling, eine laufende DAQ läuft weiter.

| Schritt | Was geprüft wird |
|---|---|
| A2L | Protokoll (XCP oder CCP mit Stationsadresse), CAN-IDs und ihre Quelle, Bitrate (gegen die Einstellung), Events bzw. `RASTER`, fehlende Blöcke |
| ELF | DWARF-Info, Byte-Order gegen die A2L, A2L/ELF-Abgleich wie `a2lcheck`: veraltete A2L-Adressen sind ✓ („gemessen wird mit dem ELF“); ⚠ nur, wenn Größe oder Datentyp nicht passen (mit Namen) oder die meisten Messgrößen der A2L im ELF fehlen |
| Profil | eingebautes oder eigenes Profil, Speicherkarte (Variablen außerhalb), Events, Seed & Key ladbar (Pfad, 32/64 Bit, Hilfsprozess, auch die DLL aus `SEED_KEY` der A2L) |
| ohne XCP-Bus | Projekt ohne XCP-Bus: A2L/ELF dürfen fehlen, CONNECT/Lesen/DAQ werden übersprungen; während der Messung die Mitlese-Busse |
| Busse | 2 s mithören vor dem ersten eigenen Frame: Verkehr, nur Error-Frames (Bitrate, Abschluss), Mitlese-Kanäle im Nur-Lesen-Modus ohne ACK. Vector: Zustand des Kanals im Treiber – schon von einer anderen Anwendung (CANape, CANoe, Hardware Config …) oder einem liegengebliebenen Zugriff aktiv mit anderer Bitrate oder stummem Ausgang (✗), mit gleicher Bitrate mitbenutzt (⚠), eigene Ports mehrfach bzw. ohne Verbindung noch offen (⚠); „incompatible settings“ beim Öffnen oder Bitrate-Erkennen als eigener Befund; nur Error-Frames auf mehreren Kanälen desselben Interfaces → „Zustand am Interface“ (Programme schließen, Interface neu anstecken) statt Verkabelung |
| CONNECT | mit Ursachensuche wie beim Verbinden; weicht die eingestellte Bitrate von der A2L ab, ist das die erste Abhilfe; Error-Frames erst beim Senden = fehlendes ACK; hing das Steuergerät noch in einer alten Sitzung, steht das als ⚠ da. Ohne Antwort öffnet `doctor` den Kanal danach im Nur-Lesen-Modus und erkennt die Bitrate auf dem Bus (A2L-Bitrate zuerst; Vector, PCAN, Kvaser) – sendet das Steuergerät von sich aus nichts, gibt es dort keinen Verkehr zum Erkennen |
| Seed & Key | was nach dem Entsperren noch gesperrt ist |
| Lesen | eine Variable (angegeben oder die erste lesbare im RAM der Speicherkarte); nennt die A2L `ADDR_EPK`, auch die EPK im Steuergerät gegen das **ELF** (Inhalt des ELF an dieser Adresse). Weicht nur die EPK der A2L ab, ist das ✓ mit dem Hinweis „A2L älter als der Build“; liegt die Adresse nicht im ELF, wird ersatzweise mit der A2L verglichen (⚠ statt ✗) |
| Prüfsumme | ELF gegen das Steuergerät per `BUILD_CHECKSUM` (wie beim Verbinden, siehe `[fwcheck]` im Profil): weicht Code ab, ✗ „ELF passt nicht zum Steuergerät“, auch wenn die EPK gleich ist (dann wurde sie beim Build nicht hochgezählt). Weichen neben unverändertem Code nur Daten ab oder sind Sektionen im Profil als erwartet eingetragen: kein ✗ (hat das ELF keinen prüfbaren Code, entscheiden die Daten). Höchstens 10 s, sonst ⚠ mit dem Hinweis, dass der Rest ungeprüft ist; unbekanntes Kommando, CCP oder im Profil abgeschaltet: übersprungen mit Grund |
| DAQ | kurze Messung auf dem Event nahe 10 ms; CCP ohne `RASTER`: probiert die Event-Kanäle aus wie `ccp events` und liefert die Zeilen fürs Profil; Steuergerät ohne DAQ: ⚠ „nur Polling“ |

Ist QuickXCP schon verbunden, nutzt `doctor` diese Sitzung (kein zweites CONNECT, eine
laufende DAQ-Messung bleibt unberührt). Sonst öffnet es mit den eingestellten Werten eine
eigene kurze Verbindung und trennt danach wieder. Das Steuergerät wird nur gelesen; die
DAQ-Listen sind danach wieder leer. `doctor --offline` prüft nur A2L, ELF und Profil.

```
quickxcp-cli doctor app.elf --a2l app.a2l --iface profile --out inbetriebnahme.txt
quickxcp-cli doctor app.elf --a2l app.a2l --iface vector --vn-channel 2 --var g_counter
```

Exit-Code 1, wenn ein ✗ dabei ist. Den Bericht (`--out`) kann man weitergeben; er enthält
CAN-IDs und Variablennamen.

### Variablen hinzufügen

- **Strg+P** (Befehls- und Variablensuche) oder **Strg+F** (Variablensuche): mehrere
  Wörter = alle müssen vorkommen, z. B. `motor speed`.
- Steht ein Treffer schon auf der Messseite, zeigt Strg+P statt Typ und Adresse, wo er
  liegt (z. B. „Tabelle 2 · P2“), und **Enter springt zur Zeile** – in jeder Tabelle der
  Seite, ohne die Variable doppelt anzulegen.
- Steht er nur auf **anderen** Messseiten, zeigt Strg+P vorn „auch auf Motor“ (bei mehreren
  „auch auf Motor +2“, alle im Tooltip, auch im Variablenbaum). **Enter fügt ihn trotzdem der
  aktiven Seite hinzu.** Ein **Klick auf den Hinweis** (beim Überfahren unterstrichen) wechselt
  auf diese Seite und markiert dort die Zeile; bei mehreren Seiten öffnet sich ein kleines Menü.
  Während einer Aufzeichnung bleibt die Seite gesperrt.
- **Regulärer Ausdruck**: Schalter **.\*** rechts im Suchfeld (bleibt gemerkt, gilt für
  Strg+F und Strg+P) oder `/` am Anfang des Suchtexts, z. B. `/^g_motor[12]?\..*speed$`.
  Gesucht wird im vollen Pfad inklusive Struct-Member, Array-Index und `@datei`,
  Groß-/Kleinschreibung egal (`(?-i:…)` für einen Teil mit Beachtung). Sonderzeichen wie
  `.` `[` `]` mit `\` schützen. Angezeigt werden höchstens 500 Treffer („500 von 12 345“).
  Ein ungültiger Ausdruck färbt das Feld rot, die Meldung steht im Tooltip, die bisherigen
  Treffer bleiben stehen.
- **Variablenbaum** (Strg+B): Doppelklick = in die Tabelle (steht die Variable schon auf der
  Seite, springt er zu ihrer Zeile); Ziehen auf einen Plotbereich
  = in Tabelle und Plot. Ein Struct oder Array bringt alle Elemente mit (ab 64 Elementen
  fragt QuickXCP nach).
  Per Tastatur: im Suchfeld **Tab** oder **↓** springt in die Trefferliste (erster Treffer
  markiert), **Enter** übernimmt die markierten Einträge wie ein Doppelklick (auch mehrere,
  Umschalt+↑/↓), der Fokus bleibt in der Liste. **Tab** danach springt zur eben übernommenen
  Zeile in der Messtabelle (markiert, z. B. gleich weiter mit F2 oder Strg+↑/↓).
  **Esc**, **Umschalt+Tab** oder **↑** auf dem
  obersten Eintrag führen zurück ins Suchfeld; → / ← klappen Structs und Arrays auf und zu.
  Esc im Suchfeld leert es; ist es leer, zählt Esc wie überall als erstes Esc zum Stoppen
  der Messung. **Während einer Messung** gehört Esc in Liste und Suchfeld dem Stoppen:
  zweimal Esc stoppt auch von dort aus, Suchtext bleibt stehen (zurück ins Suchfeld dann
  mit Umschalt+Tab oder ↑).
- Aus **VS Code**: Rechtsklick auf die Variable → *In QuickXCP messen* (siehe
  [Abschnitt 12](#12-vs-code-erweiterung)).
- Pfadschreibweise: `g_motor.speed`, `g_wheels[2].pressure`, funktionsstatische Variablen
  `Funktion::name`, gleichnamige dateistatische `name@datei`. Beim Dateiteil sind
  `name@datei`, `name@datei.c` und `name@src/datei.c` gleichwertig; bei eindeutigem Namen
  ist `@datei` unnötig, wird aber akzeptiert. Gespeichert wird immer die Schreibweise aus
  dem Variablenbaum.

### Erfassung: Polling oder DAQ

In der Spalte **Erfassung** je Variable:

- **Polling** – QuickXCP fragt mit der eingestellten *Rate [ms]* ab. Gut für Parameter
  und langsame Größen.
- **Event (DAQ)** – das Steuergerät sendet die Werte selbst im Takt des Events (aus der
  A2L). Für schnelle Signale und Flanken, die man nicht verpassen darf. *Rate* zeigt dann
  den Event-Takt.

**Untersetzung (Prescaler) bei DAQ:** In *Rate [ms]* lässt sich bei DAQ ein Vielfaches des
Event-Takts wählen, z. B. beim 10-ms-Event `100` – dann sendet das Steuergerät nur jeden
10. Zyklus. Das senkt die Buslast, ohne die Variable aufs Polling zu stellen, und der Wert
bleibt synchron zum Event. Eingetippte Werte werden auf ein Vielfaches gerundet; bei
Events ohne festen Takt steht `÷n`. Dasselbe im Rechtsklick-Menü *Erfassung →
DAQ-Untersetzung*. Variablen mit gleichem Event und gleicher Untersetzung teilen sich eine
DAQ-Liste. Kann das Steuergerät keine Untersetzung (A2L ohne `PRESCALER_SUPPORTED` bzw.
GET_DAQ_PROCESSOR_INFO), verwirft QuickXCP die Zwischenwerte selbst – die Anzeige stimmt,
die Buslast sinkt dann aber nicht (Hinweis im Log).

**DAQ-Prioritäten:** Laufen DAQ-Listen mit unterschiedlichem Takt, bekommt die schnellere
die höhere Priorität (SET_DAQ_LIST_MODE) – bei Überlast bedient das Steuergerät sie
zuerst. Lehnt es Prioritäten ab, laufen alle Listen mit Priorität 0 (Detail-Log).

**Zeitachse bei langen Messungen:** Mit ECU-Zeitstempeln fragt QuickXCP während der
Messung alle 5 s die Uhr des Steuergeräts ab (GET_DAQ_CLOCK) und gleicht deren Gang
gegenüber dem PC aus (nach etwa 30 s; Detail-Log „Uhrabgleich … ppm“). Ohne Ausgleich
liefe die Zeitachse bei 100 ppm um 0,36 s je Stunde gegen die Bussignale auseinander.
Kennt das Steuergerät GET_DAQ_CLOCK nicht, bleibt es beim bisherigen Abgleich über die
Empfangszeiten.

**Wie genau Zeit und Wert sind:** Zwei Dinge spielen zusammen – wie alt der Wert ist und
wie genau seine Zeit stimmt.

- *DAQ mit ECU-Zeitstempel* ist am genauesten: Die Abstände zwischen den Werten kommen von
  der Uhr des Steuergeräts, die ganze Zeitachse ist nur um die kürzeste Übertragungszeit
  verschoben. Für lange Messungen sollte das Steuergerät GET_DAQ_CLOCK können (siehe
  oben), sonst laufen Zeitachse und Bussignale langsam auseinander.
- *DAQ ohne ECU-Zeitstempel* nimmt die Empfangszeit am PC. Wartezeiten im Steuergerät
  und auf dem Bus (hohe Buslast, viele ODTs je Event) gehen in die Zeit ein.
- *Polling*: Ein Wert ist bis zu ein Abfrageintervall alt, die Zeit ist die der Antwort.
  Für zeitkritische Auswertungen und Vergleiche mit Bussignalen DAQ verwenden.
- Bei DAQ ist ein Wert bis zu einen Event-Takt alt: Ändert sich die Variable direkt nach
  dem Event, sieht man das erst beim nächsten.
- Interfaces mit **Hardware-Zeitstempeln** (z. B. Vector) machen CAN-Trace, Bussignale und
  DAQ ohne ECU-Zeitstempel deutlich genauer als solche, bei denen der Treiber die Zeit
  erst am PC vergibt.
- Die **Anzeige** (Plot, Tabelle, Trace, Kacheln) läuft der Messung etwas hinterher, weil
  sie nur in festen Abständen neu gezeichnet wird. Die Zeitstempel und die Aufzeichnung
  betrifft das nicht.

*erreicht [Hz]* zeigt die tatsächliche Rate. Änderungen während der Messung werden sofort
übernommen (DAQ wird neu aufgesetzt). Mehrere Zeilen markieren und eine davon ändern =
gilt für alle markierten. 64-Bit-Werte sind mit ⚠ markiert: Sie werden in zwei Teilen
gelesen und sind nicht garantiert konsistent.

### Bussignale (DBC) und CAN-Trace

Neben den XCP-Variablen kann QuickXCP **Signale anderer Steuergeräte** vom CAN-Bus
anzeigen – gelesen auf dem Bus, über den XCP läuft (**XCP-Bus**), und auf bis zu 7 weiteren
CAN-Bussen (siehe unten), ohne etwas zu senden.

1. *Steuergerät → Busse & Datenbanken …* (oder *Datei → Projektdateien → DBC und
   Busse …*): DBC-Datei auf den Bus ziehen. Die Zuordnung steht im **Projekt** (Pfad
   relativ zum Projektordner) und wird beim nächsten Öffnen automatisch geladen. Zum
   Ausprobieren: *Datei → Demo-Projekt öffnen* (Demo-DBC zum Simulator).
2. Suchen wie gewohnt: Variablenbaum und **Strg+P** finden XCP-Variablen und Bussignale
   gemeinsam; Bussignale tragen in der Typspalte bzw. in Strg+P den Hinweis **Bus**. Ohne
   Suchtext steht oben im Baum der Zweig *Bus (DBC)* mit allen Botschaften; eine
   **Botschaft** ziehen oder doppelklicken übernimmt alle ihre Signale.
3. Die Zeile verhält sich wie jede andere: Wert (mit Einheit, Wertetabellen als Text,
   z. B. `D1 (1)`), Plot, Mini-Kurve, Aufzeichnung (Quelle „Bus“), Hex/Bin. Unterschiede:
   *Erfassung* zeigt fest **Bus**, *Rate* die Zykluszeit aus der DBC, *Adresse* die CAN-ID,
   *erreicht [Hz]* die gemessene Botschaftsrate. Bussignale sind **nur lesbar**.
4. Kommt eine Botschaft länger als dreimal ihre Zykluszeit (mindestens 0,5 s) nicht, wird
   der Wert **grau**; der Tooltip nennt die Zeit seit dem letzten Empfang. „kein Empfang“
   = seit dem Verbinden noch nie gesehen.

Pfade: `can:Botschaft.Signal`. Sind DBCs mehreren Bussen zugeordnet (Projektdatei,
`channel = 2`), heißen sie `can1:…`, `can2:…` – die Zahl ist die feste Nummer des Busses im
Projekt; ältere Messseiten mit `can:` zeigen dann auf den XCP-Bus. Faktor/Offset, Vorzeichen, Byte-Reihenfolge (Intel/Motorola), Multiplexer
und Wertetabellen kommen aus der DBC.

**Busse & Datenbanken** (Bus-Chip in der Hauptleiste, Zahnrad im Titel des CAN-Trace,
*Steuergerät → Busse & Datenbanken …* oder *Datei → Projektdateien → Busse & Datenbanken …*):
alle CAN-Busse an einem Ort. Busse (Name, Bitrate, CAN FD, mitlesen, XCP-Bus) und
DBC-Zuordnung gehören zum **Projekt**, die Hardware je Bus zum **Arbeitsplatz**. Ein Bus
des Projekts, dem hier noch keine Hardware zugeordnet ist, zeigt in der Spalte *Hardware*
ein Auswahlfeld *Hardware wählen …*; ohne eigenen Namen heißt er „XCP-Bus“ bzw. „CAN 2“.

*Busse & Datenbanken* ist eine **Schublade links** im Hauptfenster, kein eigenes Fenster:
Messtabelle und Plot bleiben daneben sichtbar. Sie nimmt den Platz des Variablenbaums ein
(der kommt beim Schließen mit seiner Breite zurück). Sie öffnet so breit, dass **alle Spalten
ganz zu sehen** sind (mindestens 700 px; braucht der Inhalt mehr, z. B. ein langer Status nach
*Erkennen*, wird sie breiter), höchstens so breit, dass rechts 560 px für Messtabelle und Plot
bleiben. Die **rechte Kante** ist ein Griff: Ziehen ändert die Breite (mindestens 440 px),
QuickXCP merkt sie sich am Arbeitsplatz, auch über einen Neustart; **Doppelklick** auf den
Griff holt die Standardbreite zurück. Zieht man über den freien Platz hinaus, legt sie sich
**über die Messseite** (höchstens bis zum Fensterrand); zurückgezogen rückt sie wieder daneben.
Auch diese Breite bleibt gemerkt – beim nächsten Öffnen liegt sie wieder darüber, bis man
doppelt auf den Griff klickt. Ist daneben zu wenig Platz (schmales Fenster, viele
Bereiche nebeneinander), liegt sie ebenfalls in ihrer Breite über der Messseite – mit Griff und
„← Zurück zur Messung“; das Fenster wird nie breiter. Der Bus-Chip ist
umrandet, solange sie offen ist; derselbe Klick, **Esc**, × oder **Strg+B** (zeigt dann den
Baum) schließen sie. Jede Änderung gilt **sofort**, ein OK gibt es nicht; **Strg+Z** nimmt sie
zurück – auch nach einem Klick in die Messseite, bis dort etwas geändert wird. Während einer Messung gelten Hardware und
Bitrate ab dem **nächsten Messen**: der geänderte Wert trägt einen Punkt in der Akzentfarbe,
der Tooltip nennt den Wert, mit dem noch gemessen wird. Busse und DBCs lassen sich erst nach
dem Stopp entfernen. Die Schublade gehört nicht zur Anordnung: nach Seitenwechsel, Layout-
Vorlage, Projektwechsel oder Neustart ist sie zu.

- Über der Liste steht die **Werkzeugzeile**: *Erkennen* · *Bus hinzufügen* · *DBC
  hinzufügen …* · *Automatisch zuordnen* und rechts die Symbolknöpfe *Rückgängig* (Strg+Z) und
  *Entfernen* (Entf) – der Tooltip nennt sie (in einer schmalen Schublade auf zwei Zeilen). Unter der Liste stehen nur Angaben: die XCP-CAN-IDs (mit
  *CAN-IDs ändern …*) und Hinweise.
- **Feste Busse:** Jeder Bus ist eine Zeile, die Liste ist immer **nach Busnummer
  sortiert** (angeschlossene Hardware ohne Bus steht unten). Die Nummer gehört zum Bus wie
  sein Name und steht grau vor ihm: „CAN 1 Diagnose“, „CAN 2 Antrieb“. An ihr hängen die
  DBC-Zuordnung und die Bussignal-Pfade (`can2:…`), und überall heißt der Bus so: im
  CAN-Trace „CAN 1 · XCP“, „CAN 2 · Antrieb“ (ohne Namen nur „CAN 3“), in Meldungen
  „Antrieb (CAN 2)“. Die Hardware steht in der Spalte *Hardware* und im Tooltip der Spalte
  *Bus* des CAN-Trace, nicht im Kurznamen. *Bus hinzufügen* nimmt die kleinste freie
  Nummer; Lücken (CAN 1, 2, 5) bleiben erlaubt.
- Bearbeitet wird direkt in der Tabelle: **Haken** = beim Messen mitlesen. **Name**: In der
  markierten oder überfahrenen Zeile steht rechts am Namen ein **Stift** – ein Klick darauf
  (oder Doppelklick, F2, Klick auf den markierten Namen) benennt den Bus um („Antrieb“). Ein
  Bus ohne Namen zeigt grau „Name eingeben“.
- **Hardware** ist das Auswahlfeld des Busses (kleiner Pfeil): ein Klick (oder Enter/F2)
  öffnet die Auswahl (Vector, PCAN, Kvaser, IXXAT, SocketCAN; eigener Kanal per Eintippen,
  z. B. „PCAN · PCAN_USBBUS3“). Nutzt ein anderer Bus den Kanal schon, nennt die Auswahl ihn
  („– tauscht mit CAN 3 · Karosserie“): die beiden Busse **tauschen ihre Hardware**. Nummer,
  Name, DBCs und Signalpfade bleiben beim Bus, das Projekt ändert sich nicht – die Hardware
  je Bus gilt nur für diesen Arbeitsplatz. **Strg+Z** nimmt den Tausch zurück.
  **PEAK**: Die Auswahl fragt den PEAK-Treiber und zeigt nur angeschlossene Kanäle mit
  Gerätename, z. B. „PCAN-USB · PCAN_USBBUS1“. Fehlt der Kanal (Adapter abgezogen, anderer
  Kanal gewählt) oder der Treiber (PCANBasic.dll), sagt die Meldung das mit Abhilfe.
- **Bitrate**: Auswahl per Klick; „500 kBit/s · A2L“ heißt: Vorgabe aus der A2L (bzw.
  „· Profil“ aus dem Geräteprofil). *CAN FD* und *Nur lesen* stehen im Rechtsklick-Menü.
- **Nummer ändern** (selten, Rechtsklick auf den Bus): wählt eine andere Busnummer; eine schon
  vergebene **tauscht** mit dem anderen Bus (das Menü nennt ihn). Die DBCs wandern mit ihrem
  Bus, und die Signalpfade aller Messseiten des Projekts werden umgeschrieben (`can2:` ↔
  `can3:`, auch auf geschützten Seiten). `can:` ohne Nummer bleibt, wie es ist: es zeigt auf
  den einzigen Bus mit DBC, gibt es mehrere, auf den XCP-Bus. **Strg+Z** nimmt es zurück.
  Während einer Messung ist die Nummer gesperrt (erst nach dem Stopp änderbar).
- **Status** nach *Erkennen*: „✓ 131 Frames/s“, wenn die erkannte Bitrate zur eingestellten
  passt; sonst eine Warnkapsel „⚠ 250 kBit/s erkannt“. Die ganze Meldung steht im Tooltip. Je
  DBC steht, wie viele der gesehenen IDs sie kennt („100 % IDs bekannt“).
- **Vector-Hardware** gibt es auf zwei Wegen, die Auswahl zeigt sie getrennt:
  - **direkt** – das Gerät mit Seriennummer und Kanal, wie am Gerät beschriftet:
    „VN1630A (12345) CH2“. Unabhängig von jeder Einstellung im Vector Hardware Manager;
    die empfohlene Wahl.
  - **über Hardware Manager** – ein Kanal der Anwendung **QuickXCP**, dem im *Vector
    Hardware Manager* ein Gerätekanal zugeordnet ist: „über Hardware Manager → VN1630A
    (12345) CH2“. Folgt einer dort geänderten Zuordnung. Nicht zugeordnete App-Kanäle
    erscheinen nicht; bevor *Erkennen* die Zuordnung gelesen hat, steht nur der bereits
    gewählte da. Zeigt ein App-Kanal auf dieselbe Hardware wie ein anderer Bus, lässt er
    sich dort nicht wählen.
- Spalte **XCP**: der Kreis mit Punkt (Akzentfarbe) markiert den XCP-Bus, ein Klick auf einen
  leeren Kreis macht diesen Bus zum XCP-Bus. Die Zeilen bleiben dabei, wo sie sind. Die Messung
  übernimmt das, der bisherige XCP-Bus liest als normaler Bus weiter mit. Jeder Bus
  behält dabei seine Nummer und ID: DBC-Zuordnung, Bussignal-Pfade (`can2:…`) und die
  Hardware je Bus bleiben beim Bus – auch bei Kollegen, die das Projekt öffnen.
  Ein Klick auf den ausgefüllten Kreis (oder Rechtsklick → *Kein XCP-Bus (nur
  mitlesen)*) wählt den XCP-Bus ab: Das Projekt hat dann **keinen XCP-Bus**, der bisherige
  XCP-Bus liest wie alle markierten Busse nur mit, und der Dialog zeigt statt der
  XCP-CAN-IDs einen Hinweis. Siehe [Messen ohne Steuergerät](#messen-ohne-steuergerät).
- **Entf** oder **Rücktaste** entfernt den markierten Bus (bzw. die markierte DBC), ebenso
  *Entfernen*. **Strg+Z** oder *Rückgängig* nimmt das – und jede andere Änderung in
  diesem Dialog – zurück; *Abbrechen* verwirft ohnehin alles. Den XCP-Bus entfernt man,
  indem man erst einen anderen Bus zum XCP-Bus macht oder die XCP-Markierung abwählt.
- **Spalten** wie in der Messtabelle: Breite am Spaltenrand ziehen, Spalten am Kopf
  verschieben, Rechtsklick auf den Kopf blendet Spalten ein und aus (*Zurücksetzen* stellt
  den Anfangszustand her). Die Einstellung merkt sich QuickXCP am Arbeitsplatz.
- **Erkennen** sucht die angeschlossenen Vector- und PEAK-Kanäle und ermittelt je Kanal die
  Bitrate (500 k, 1 M, 250 k, 125 kBit/s nacheinander, im Nur-Lesen-Modus – der Bus wird
  nicht gestört) und die IDs, die dort laufen. Ist für den Bus *Nur lesen* ausgeschaltet
  („sendet ACK“) und beim XCP-Bus, bestätigt der Kanal auch beim Erkennen die Frames – nötig,
  wenn nur das Steuergerät am Kanal hängt: im Nur-Lesen-Modus kommen dann bei jeder Bitrate
  nur Error-Frames, und die Statusspalte rät, *Nur lesen* auszuschalten. Manche Adapter (PEAK)
  liefern dann stattdessen nur eine ID, endlos wiederholt – auch dafür steht der Hinweis in der
  Statusspalte und beim Messen im Log. Überwiegen bei einer Bitrate die Error-Frames, gilt
  sie nicht als erkannt; Erkennen probiert weiter und nimmt sonst die sauberste, mit dem
  Zusatz „unsicher“. Kanäle, die sich nicht öffnen lassen (z. B. PEAK-Adapter nicht
  eingesteckt), nennt die Abschlusszeile in Warnfarbe. Jede Hardware wird nur einmal geprüft;
  zwei Zeilen auf demselben Kanal zeigen „dieselbe Hardware wie …“. Der **Tooltip der
  Statusspalte** zeigt je probierter Bitrate Frames, Error-Frames und IDs sowie, was der
  Treiber geöffnet hat; dasselbe steht im Detail-Log. Auch im Simulator lässt sich
  erkennen. Während einer Messung sind die Kanäle belegt; dann erst trennen.
- **DBC-Dateien** hängen als Unterpunkte am Bus: aus dem Explorer auf einen Bus ziehen,
  mit der Maus auf einen anderen Bus schieben, *DBC hinzufügen …*. Beim Ziehen ist der
  Ziel-Bus hinterlegt, eine Linie zeigt, wo die DBC in seiner Liste landet; **Alt+↑/↓**
  verschiebt markierte DBCs um eine Stelle, am Rand weiter auf den Bus darüber bzw.
  darunter. Die Reihenfolge zählt: Gibt es eine
  Botschaft in mehreren DBCs eines Busses, dekodiert die obere. **Doppelklick** öffnet
  die DBC mit dem zugeordneten Programm. Sind IDs bekannt (nach *Erkennen* oder einer
  Messung), zeigt jede DBC, wie viele davon sie kennt; *Automatisch zuordnen* hängt jede
  DBC an den Bus, dessen IDs sie am besten abdeckt (ab 50 %).
- *Bus hinzufügen* legt einen Bus von Hand an (Hardware dann per Klick wählen).

Bis zu 7 Busse neben dem XCP-Bus. Sie gehen beim Verbinden (F9) mit auf und werden
**nur gelesen**: bei
Vector, PCAN und Kvaser im Nur-Lesen-Modus (kein ACK, keine Error-Frames – ein Kanal mit
falscher Bitrate stört den Bus dann nicht). **Ausnahme:** Hängt an einem Bus nur ein
einziger Sender und sonst kein Teilnehmer, der bestätigt (ACK), wiederholt der Sender jeden
Frame endlos – QuickXCP sieht dann nur Error-Frames, CANalyzer (sendet ACK) dagegen sauberen
Verkehr. Dann für diesen Bus *Nur lesen* im Rechtsklick-Menü ausschalten (Bitrate-Spalte:
„· sendet ACK“); QuickXCP sendet dort weiterhin nichts außer dem ACK. Andere Schnittstellen können das in
QuickXCP nicht; das Log weist darauf hin. Ein Kanal, der nicht aufgeht, wird gemeldet
und übersprungen, XCP läuft weiter; ein Bus ohne Hardware wird mit Hinweis im Log nicht
geöffnet. Legt das Projekt keine Busse fest, kommen sie aus dem Geräteprofil (`[[bus]]`,
siehe Profil).
Im Simulator-Betrieb ist jeder Zusatzkanal mit der Hardware **Simulator** ein simulierter
Bus (im Demo-Projekt alle). Ein Bus mit echter Hardware (PEAK, Vector …) liest auch dann
nur diese – ohne angesteckten Adapter kommt dort nichts an. Der simulierte Bus spielt die DBCs ab,
die ihm zugeordnet sind (Zykluszeit aus `GenMsgCycleTime`, sonst 100 ms; Werte laufen als
Sinus bzw. schalten durch) – so lassen sich auch eigene DBCs ohne Fahrzeug ansehen. Ohne
DBC bzw. mit den Demo-DBCs gelten die Demo-Busse:

| Demo-Bus | Bitrate | Besonderheit |
|---|---|---|
| **Antrieb** (`antrieb.dbc`) | 500 kBit/s, 11 Bit | alle 30 s für 4 s eine Lastspitze (~65 %, Botschaft `LoadBurst`) – die Buslast-Warnung ab 60 % |
| **Karosserie** (`karosserie.dbc`) | 250 kBit/s, 29-Bit-IDs | alle 15 s ein Schwall Fehlerframes (Zeile „Fehlerframe“ im Trace) |

Welcher Demo-Bus es ist, folgt aus dem Busnamen (Antrieb/Karosserie), sonst aus der Bitrate
(250 k = Karosserie). Stimmt die eingestellte Bitrate nicht mit der des Demo-Busses
überein, kommen – wie am echten Bus – nur Fehlerframes an; *Erkennen* findet die richtige.

Zeitbasis: Alle Kanäle und XCP werden auf dieselbe Zeitbasis umgerechnet. Kanäle desselben Geräts
(z. B. die vier Kanäle einer VN1630) nutzen die Hardware-Zeitstempel und sind
untereinander genau; zwischen verschiedenen Geräten ist mit Abweichungen im
Millisekundenbereich zu rechnen. Auch Fehlerframes tragen den Hardware-Zeitstempel.
Eigene Frames (XCP-Kommandos, Befehl `can`) stehen mit „Tx“ hinter der ID im Trace; ihre
Zeit ist die Übergabe an den Treiber, das tatsächliche Senden kann bei voller
Warteschlange etwas später liegen. Im ASC/BLF-Export sind sie als Tx markiert.
Bei Interfaces mit Hardware-Zeitstempeln stammen Tx und Rx von **verschiedenen Uhren**:
Eigene Frames tragen die Zeit des PCs, empfangene die Uhr des Interfaces, auf die PC-Zeit
umgerechnet. Der Abstand zwischen einem Kommando (Tx) und seiner Antwort (Rx) ist deshalb
ein Richtwert; unter Empfangsframes desselben Geräts gilt das nicht.

**Buslast**: Die Statusleiste zeigt die höchste Last aller Kanäle (XCP-Bus und
Mitlese-Busse), darunter eine dünne Pegellinie mit Marken bei 60 % und 80 %. Ab 60 %
erscheint ein Warndreieck und das Feld wird orange, ab 80 % rot. Ein Klick auf das Feld
(oder Enter bzw. Leertaste) klappt **Buslast je Kanal** auf: jeder Kanal mit Last und Pegel, der XCP-Bus
oben, Error-Frames nur, wenn welche gezählt wurden. Esc oder ein Klick daneben schließt die
Liste. Der Tooltip nennt ebenfalls jeden Kanal mit Last, Frames und Error-Frames.
Warnungen der übrigen Statusleistenfelder (CAN-IDs, Profil, Beta-Ablauf) sehen genauso aus:
orange hinterlegt mit Warndreieck.

**Wo welche Meldung steht**:

- **Log** = Protokoll: alles, was später noch zählt (Vorgang fertig oder gescheitert,
  Warnung, Fehler), mit Uhrzeit.
- **Statusleiste links** = letzte Meldung, im selben Wortlaut wie im Log (zu lange Zeilen
  enden mit „…“). Warnungen und Fehler stehen 15 s in Warnfarbe, Ergebnisse (grün im Log,
  z. B. „Projekt gespeichert“, „Verbunden“) 5 s; normale Meldungen ersetzen eine Warnung in
  dieser Zeit nicht, nur eine neuere Warnung (laufend wiederkehrende wie die DAQ-Überlast
  lassen die Messzeile durch, Trennen räumt auf). Kurze Rückmeldungen auf eine Bedienung
  („P3 ist leer“, „Rückgängig: …“) stehen nur hier, wenige Sekunden, nicht im Log.
  Kommen mehrere Meldungen kurz nacheinander (beim Verbinden „Verbunden“, „DAQ gestartet“,
  „ELF passt …“), steht jede mindestens 1 s, die nächste folgt der Reihe nach.
  Während der Messung erscheint dazwischen die Messzeile „Verbunden | DAQ läuft …“.
- **Statusleiste rechts** = Zustand (Verbindung, Empfang, Buslast, CAN-IDs, Profil), im
  Warnfall orange mit Warndreieck.

#### Messen ohne Steuergerät

QuickXCP lässt sich auch als reines CAN-Trace- und DBC-Werkzeug nutzen – Busse mitlesen,
DBC-Signale in Tabelle und Plot, Aufzeichnung –, ganz ohne XCP-Steuergerät:

- **Projekt ohne XCP-Bus**: in *Busse & Datenbanken* die XCP-Markierung abwählen (Klick
  auf den ausgefüllten Kreis in der Spalte XCP). **F9** öffnet dann ohne Rückfrage nur die
  markierten Busse; Log und Statusleiste melden „Nur mitlesen – kein XCP-Bus“. Die
  Statusleiste zeigt „Kein XCP-Bus“ statt Bitrate, CAN-IDs und Events. Ein Projekt ohne
  XCP-Bus braucht weder A2L noch ELF. Ohne Hardware lassen sich die Mitlese-Busse auch
  auf **Simulator** stellen (Demo-Busverkehr bzw. die zugeordneten DBCs, siehe oben).
- **Steuergerät antwortet nicht**: Bleibt die Antwort auf CONNECT aus, bricht die Messung
  nicht mehr ab. QuickXCP schreibt die Ursachensuche (Bitrate, CAN-IDs) ins Log, öffnet
  den XCP-Bus im Nur-Lesen-Modus und die übrigen markierten Busse und misst mitlesend
  weiter – ohne Rückfrage, mit dem Hinweis „Steuergerät antwortet nicht – nur mitlesen“ in
  der Statusleiste. Ein gefundener Lösungsvorschlag steht im Log; neu verbinden: Messung
  stoppen (2× Esc) und wieder starten (F9).
- XCP-Variablen der Messtabellen zeigen währenddessen „ohne Steuergerät“; Bussignale,
  CAN-Trace, Plot, Marker und Aufzeichnung laufen normal. DAQ, Schreiben und der
  ELF-Abgleich brauchen das Steuergerät und bleiben aus.
- `doctor` prüft ohne XCP-Bus nur Dateien und – während der Messung – die Mitlese-Busse.

Ein Projekt ohne XCP-Bus speichert QuickXCP mit `format = 2` und `xcp_bus = false`;
ältere Versionen warnen beim Öffnen (sie würden sonst Bus 1 zum XCP-Bus machen). Projekte
mit XCP-Bus bleiben im bisherigen Format.

#### Busverkehr fehlt oder stimmt nicht

Drei Werkzeuge, die nichts senden, liefern Rohdaten zum Weitergeben:

1. **Beim Messen** schreibt QuickXCP 3 s nach dem Verbinden und danach alle 30 s eine
   Kanalstatistik ins Detail-Log (`%APPDATA%\QuickXCP\logs\detail.log`; grau im Log mit
   *Datei → Einstellungen … → Debug-Meldungen im Log anzeigen*). Bleibt ein Mitlese-Kanal nach 3 s ohne
   Verkehr, steht eine Warnung mit Befund im Log. Empfangsfehler des Treibers werden
   gezählt und gemeldet statt verschluckt.
2. **Befehl `bus`** in der Konsole (verbunden): je Kanal Frames, Error-Frames, IDs mit
   Rate, Empfangsfehler, die geöffneten Parameter (Interface, Kanal, Seriennummer,
   Bitrate, Nur-Lesen), was der Treiber meldet (*Treiber meldet*, bei Vector z. B.
   „Application QuickXCP: CAN 2“) und welchen Kanal er in jedem Frame angibt
   (`msg.channel`). `bus --roh` zeigt die ersten 20 Frames je Kanal.
3. **Ohne GUI und ohne XCP**: `quickxcp-cli canprobe` öffnet die angegebenen Kanäle
   **gleichzeitig** im Nur-Lesen-Modus, hört zu und schreibt denselben Bericht – vorweg die
   Vector-Geräte und die Zuordnung der App-Kanäle im Hardware Manager:

   ```
   quickxcp-cli canprobe 2@500k 3@250k 4@500k --seconds 10 --roh --out probe.txt
   quickxcp-cli canprobe --bitrate auto          (alle Vector-Kanäle, Bitrate je Kanal ermitteln)
   quickxcp-cli canprobe 12345:2@500k app1@500k  (Gerät mit Seriennr. / App-Kanal)
   ```

   Weitere Angaben: `pcan:PCAN_USBBUS1@500k`, `kvaser:0@250k`, `--fd`, `--active` (nicht
   nur lesen). Zum Ausprobieren ohne Hardware: `sim:Antrieb@500k sim:Karosserie@250k`.

Befunde: *kein Verkehr* (nichts angeschlossen, falscher Kanal, oder falsche Bitrate –
im Nur-Lesen-Modus meldet der Controller dann oft gar nichts), *nur Error-Frames*
(im Nur-Lesen-Modus oft fehlendes ACK, siehe oben; sonst Bitrate, CAN FD,
Verkabelung/Abschluss), *Frames eines anderen Kanals* (Kanalzuordnung),
*Empfang schlägt fehl* (Treiber).

**CAN-Trace** (*Ansicht → Bereiche → CAN-Trace*, Knopf rechts in der Hauptleiste,
**Strg+Umschalt+B**). Er steht als Spalte **rechts über die volle Höhe** (etwa 40 % der
Breite) – so sind viele Frames untereinander lesbar; die Layout-Vorlagen (Alt+1 … Alt+4)
ordnen die übrigen Bereiche links davon an. Eine ältere Anordnung mit dem Trace unten wird
beim Laden nach rechts gesetzt. In der
Titelleiste: **Ansicht** (*Chrono* / *Fest*), **Zeit** (Zeitbasis, s. u.), **Änderungen**
(siehe unten), **Details** (Detailbereich ein/aus), Pause, Suchen, Exportieren, Leeren, *Busse &
Datenbanken*. Ansicht, Zeit und Änderungen schalten bei jedem Klick weiter; Symbol und
Kurztext zeigen den aktuellen Zustand, der Tooltip den nächsten. Ist der Trace schmal,
zeigen die Knöpfe nur ihr Symbol. Ist der Trace **angehalten**, ist der Weiter-Knopf orange hinterlegt
und mit „Angehalten“ beschriftet (Klick oder Leertaste: weiter).

- **Zeit**: jeder Klick schaltet weiter, Symbol und Kurztext zeigen die aktuelle Zeitbasis:
  *rel.* (Stoppuhr) = Sekunden seit Messbeginn → *Δ* = Abstand zur vorigen Zeile in
  Sekunden (wie die relative Zeit im CANalyzer; Buslast-Zeilen zählen nicht mit, mit Filter
  die vorige angezeigte Zeile; in der festen Ansicht der Abstand der letzten beiden Frames
  derselben ID) → *Uhrzeit* (Uhr) = hh:mm:ss.mmm des Empfangs, z. B. zum Abgleich mit
  Notizen oder anderen Logs. Sekunden mit 4 Nachkommastellen (0,1 ms). Die Zeitspalte
  passt ihre Breite der Zeitbasis und der Schriftgröße (Strg+Plus/Minus) an, die Uhrzeit
  steht immer samt Stunde da; eine von Hand gezogene breitere Spalte bleibt.

- **Chronologisch**: die letzten 500 Frames untereinander, wie sie ankommen; *Δt* ist der
  Abstand zum vorigen Frame derselben ID, geänderte Bytes und Signale gegenüber diesem
  Frame sind markiert. **Feste Position**: je ID eine Zeile, *Zyklus* (geglättet, damit er
  lesbar bleibt) und *Anzahl*; Änderungen werden hervorgehoben, eine Botschaft, die länger als 3 × ihren Zyklus fehlt,
  wird **gedämpft** dargestellt (veraltet).
- **In Messtabelle, Plot oder Kacheln ziehen**: eine Signalzeile bringt dieses Signal mit,
  eine Botschaftszeile alle Signale der Botschaft – auch ohne geladenes ELF. Ohne Maus:
  Rechtsklick → *Zur Messtabelle hinzufügen* (aktive Tabelle). IDs ohne DBC-Zuordnung
  lassen sich nicht ziehen.
- **Sortieren** (nur feste Position): Klick auf einen Spaltenkopf – *Zeit*, *Zyklus*,
  *Bus*, *ID*, *DLC*, *Daten*, *Anzahl* oder *Botschaft* – sortiert aufsteigend, der zweite
  Klick absteigend, der dritte stellt die Standardreihenfolge (Bus, ID) wieder her; ein
  Pfeil im Kopf zeigt die Sortierung. Sie bleibt beim Auffrischen erhalten (laufende Werte
  wie *Anzahl* oder *Zeit* werden höchstens einmal je Sekunde nachsortiert, damit die
  Zeilen nicht ständig springen; neue IDs sofort einsortiert), die markierte
  Zeile wandert mit ihrer ID, aufgeklappte Signale bleiben unter ihrer Botschaft. Bei
  gleichem Wert gilt die ID-Reihenfolge; Fehler-/Buslastzeilen und (nach Namen) IDs ohne
  DBC stehen immer unten. Die chronologische Ansicht bleibt in Zeitreihenfolge, die
  Sortierung der festen Ansicht gilt beim Zurückwechseln wieder und wird mit der Sitzung
  gespeichert.
- **Spalte Botschaft** (vor DLC und Daten, wie im CANalyzer): der Name der Botschaft; der
  Tooltip zeigt zusätzlich alle Signale mit Wert. Die Spalte *Daten* steht in Schrift mit
  fester Zeichenbreite – die Bytes springen nicht, wenn sich Werte ändern. Bei Fehlerframe- und Buslast-Zeilen steht
  hier die Art, die Angaben stehen unter *Daten*.
- **Signale**: Botschaften aus der DBC lassen sich aufklappen – je Signal eine Zeile über
  die ganze Breite mit Wert, Rohwert und Einheit; Name links, Wert rechtsbündig, die Werte
  stehen bündig untereinander. Der **Verlauf** der letzten 10 s steht im Detailbereich.
  Der Knopf mit dem Doppelpfeil vorn in der Filterzeile klappt alle Botschaften auf bzw.,
  wenn etwas aufgeklappt ist, alle zu (auch im Rechtsklick-Menü).
- **Detailbereich** unten (Knopf **Details** in der Titelleiste blendet ihn aus, die
  Einstellung bleibt gespeichert): die markierte Zeile mit allen Signalen (Wert, Rohwert,
  Einheit, Lage im Frame, Verlauf); die Bytes stehen in der Spalte *Daten*. Die Liste
  darüber läuft weiter, die Markierung bleibt erhalten.
- **Spalten** per Rechtsklick auf den Kopf ein-/ausblenden (Δt, DLC, Daten, ASCII, …);
  dort auch *Fehlerframes als Zeilen* und *Buslast als Zeile* (je Sekunde und Bus:
  Last in %, Frames/s, Fehlerframes/s). Die Einstellungen bleiben gespeichert.
  Wird der Trace breiter gezogen, wachsen alle Spalten gleichmäßig mit; schmaler als ihr
  Inhalt werden sie nicht (dann scrollt die Liste waagrecht), außer man zieht eine Spalte
  von Hand schmaler. *Spalten zurücksetzen* stellt
  auch die Breiten wieder her.
- **Filter**: Begriffe mit Leerzeichen, mehrere = oder: `0x200` bzw. `200` (ID; mit `x`
  am Ende nur 29 Bit), `0x100-0x1FF` (Bereich), `Motor` (Teil des Botschaftsnamens),
  `-Diag` / `-0x7DF` (ausschließen). Einfacher: **Rechtsklick auf eine oder mehrere markierte
  Zeilen** (Strg+ bzw. Umschalt+Klick) → *Nur … zeigen*, *… ausblenden*, *„Name“ ausblenden*
  oder *Filter leeren* – der Befehl schreibt die Begriffe ins Filterfeld. Solange ein Filter
  wirkt, zeigt das Feld links einen Trichter und einen farbigen Rand, die Infozeile nennt, wie viele IDs er
  ausblendet. **↓** im Filterfeld (oder der Pfeil rechts darin) zeigt die letzten 10 Filter in einer
  Liste, die auch lange Filter ganz zeigt;
  der Verlauf bleibt über einen Neustart erhalten. **☰** öffnet die **ID-Liste** mit einem Haken je ID,
  *Alle an / Alle aus* und der Rate je ID; bei mehreren Bussen mit eigener Spalte *Bus*.
  Klick auf einen Spaltenkopf sortiert nach ID, Bus, Botschaft oder Rate. *Nur IDs ohne DBC* zeigt, was keine DBC des
  Busses kennt; steht die ID in der DBC eines anderen Busses, sagt das die Zeile.
- **Suchen** (**Strg+F** oder Lupe, hält den Trace an): *ID* (wie der Filter), *Signal*
  (`Torque > 40`, `MotorData.Gear = D2`) oder *Daten* (`01 A8 ??`, `??` = beliebig).
  Durchsucht wird der ganze Puffer; **F3** / **Umschalt+F3** springt zum nächsten /
  vorigen Treffer, die Liste zeigt die Frames um ihn herum.
- **Tastatur**: **Strg+5** springt in die Liste, **Strg+L** in den Filter (dort führt **Strg+F** in die Trace-Suche, nicht in die Variablensuche), **Enter** übernimmt
  Signal bzw. Botschaft der markierten Zeile in die aktive Messtabelle, **Strg+C** kopiert die
  markierten Zeilen als Text (sichtbare Spalten, mit Tabulatoren; mehrere untereinander),
  **Strg+Umschalt+C** setzt von Hand gezogene Spaltenbreiten zurück (wie in der Messtabelle). Ansicht, Zeitbasis,
  Hervorhebung, Leeren und Export gibt es auch in der Befehlspalette (**Strg+P**, „CAN-Trace“).
- **J1939**: Botschaften, die die DBC als J1939 kennzeichnet, werden über die PGN
  zugeordnet – auch wenn Priorität oder Source Address am Fahrzeug abweichen („Name
  (J1939-PGN, SA 17)“).
- **Pause/Play** (Symbol oder **Leertaste**) hält nur die Anzeige an; empfangen und
  exportiert wird weiter. Die Leertaste wirkt auf den Bereich, in den zuletzt geklickt
  wurde (auch die Titelleiste): CAN-Trace oder Plot. Ist der Trace verdeckt, eingeklappt
  oder das Fenster minimiert, ruht die Anzeige (kostet keine Rechenzeit).
- **Zoom**: Strg+Mausrad oder Strg+Plus/Minus (Strg+0 zurück), wenn der Trace angeklickt
  ist; die Größe bleibt gespeichert. Mit mehreren Kanälen zusätzlich die Kanalauswahl.
- **Exportieren** (Symbol mit Pfeil nach unten in der Titelleiste) speichert den ganzen Puffer (bis 1 Mio. Frames, etwa 2 min bei
  Volllast) mit allen Kanälen als **Vector-ASC** oder **BLF** (für CANalyzer/CANoe,
  asammdf, python-can); Fehlerframes als Error Frames, Buslast-Zeilen nicht. Jede neue
  Messung (F9) beginnt mit leerem Trace.

**Änderungen hervorheben** (*Ansicht → Änderungen hervorheben*, im Trace auch in der
Titelleiste) gilt für Messtabelle und Trace gleich: **Aufblitzen** (Standard: eine neue
Änderung bekommt einen Bernstein-Hintergrund, der in 1 s verblasst – nur wenn der Wert
vorher mindestens 1 s stillstand; schnell laufende Werte wie Zähler oder Drehzahl blitzen
also nicht dauernd), **Fett** (1 s, jede Änderung) oder **Aus**. **Gedämpfte Schrift** (etwas blasser, gut lesbar) heißt
immer: veraltet – länger als 3 × Zyklus (mind. 0,5 s) kein neuer Wert.

**CAN FD**: Eigenschaft des Busses (*Busse & Datenbanken*, Rechtsklick auf den Bus →
CAN FD). Der Bus wird beim nächsten Verbinden als FD geöffnet, damit FD-Botschaften
anderer Teilnehmer ankommen. Standard aus; XCP selbst bleibt klassisches CAN.

Hinweis: Bei aktivem Hardware-Filter (nur XCP-IDs, ohne Buslast-Anzeige) kommen keine
fremden Botschaften an – dann bleiben Trace und Bussignale leer.

### Tabelle und Anzeige

- **Messtabelle**: Wert, Typ, Adresse, Rate, Mini-Kurve (Strg+K). Die Mini-Kurve zeigt
  die letzten 10 s und skaliert nur über diese Werte; ein konstanter Wert liegt in der
  Mitte, einzelne Ausreißer stoßen an den Rand, statt die Kurve flachzudrücken.
  Geänderte Werte werden hervorgehoben (*Ansicht → Änderungen hervorheben*: Aufblitzen,
  fett oder aus), veraltete gedämpft. Strg+Mausrad oder Strg+Plus/Minus (Tabelle angewählt) = Schriftgröße – nur dieser
  Tabelle, gemerkt in der Messseite –, Spalten per Ziehen verschieben und
  per Rechtsklick auf den Kopf ein-/ausblenden. Zeilen per Ziehen oder Alt+↑/↓ umsortieren.
- **Kommazahlen** in Tabelle und Kacheln: mit dem Format aus der A2L (z. B. `%8.3` →
  3 Nachkommastellen), sonst höchstens 4 Nachkommastellen, aber mindestens 4 gültige Stellen
  (`0.001235`). Aufzeichnung, Konsole und CLI behalten die volle Genauigkeit.
- **Sortieren**: Klick auf einen Spaltenkopf sortiert die Tabelle nach dieser Spalte –
  erster Klick aufsteigend, nächster absteigend, der Pfeil im Kopf zeigt die Richtung.
  Zahlenspalten (Wert, Rate, Ist, Plot, Adresse, Neuer Wert) sortieren nach Zahl, die
  übrigen nach Text (ohne Groß/Klein, `x2` vor `x10`); leere Zellen kommen ans Ende.
  Sortiert wird **einmal**: die neue Reihenfolge wird zur Reihenfolge der Messseite
  (Projekt ungespeichert, Strg+Z nimmt sie zurück), die Tabelle sortiert nicht laufend
  mit. Danach wie gewohnt per Ziehen oder Alt+↑/↓ umsortieren – dann verschwindet der
  Pfeil. Spalten am Kopf verschieben sortiert nicht.
- **Spaltenbreiten passen sich selbst an**: jede Spalte so breit wie ihr Inhalt, den Rest
  bekommt der Name. Wird es eng, gehen Name und Wert vor; Typ, Adresse usw. rücken nach
  rechts in den Rollbereich. Ein zu langer Name wird **vorne** gekürzt – erst fällt der
  Strukturpfad weg (`…[2].pressure`, dann `…pressure`), die Variable selbst bleibt
  stehen; der volle Pfad steht im Tooltip. Eine von Hand gezogene Spalte behält ihre
  Breite, bis *Spaltenbreiten automatisch anpassen* (Rechtsklick) sie zurücksetzt. Das
  Häkchen dort zeigt, ob gerade alle Breiten automatisch sind.
- **Spaltensatz je Tabelle**: Der Knopf im Titel jeder Messtabelle zeigt das Symbol des
  aktiven Satzes mit ▾ (den Namen im Tooltip); sein Menü schaltet zwischen *Standard* (zum Messen: Variable, Wert, Erfassung, Rate, Plot), *Minimal* (nur
  Variable und Wert), *Parametrieren* (Variable, Wert, Neuer Wert) und der *Großen Anzeige*
  (Kacheln, Strg+Umschalt+A) um; ein Satz holt die Tabelle auch aus der Anzeige zurück. *Diese
  Ansicht für alle Tabellen der Seite* (unten im selben Menü) überträgt Satz, Zoom und Namen auf
  die übrigen Tabellen der Seite (Kapitel 7, *Mehrere Messtabellen*). Das
  geht auch mit Rechtsklick auf den Spaltenkopf, auf den Titel oder in die Tabelle (*Ansicht*)
  und in **Strg+P** (*Spalten: Minimal* usw.). Jeder Satz hat seine **eigene
  Spaltenauswahl** (*Spalten für „…“*, nur im Menü des Spaltenkopfs): z. B. in *Parametrieren* zusätzlich
  *Typ* oder *Schritt*. Sie gilt für alle Tabellen mit diesem Satz; Variable und Wert (in
  *Parametrieren* auch Neuer Wert) bleiben immer. *Zurücksetzen* stellt die Spalten des
  Satzes ab Werk wieder her. Dazu *Spaltenköpfe zeigen* an/aus – in *Minimal* ab Werk
  aus (Variable und Wert erklären sich selbst), in den anderen Sätzen an; eine eigene Wahl
  merkt sich die Seite. Ohne Spaltenkopf sortiert der Rechtsklick in die Tabelle
  (*Sortieren nach* Variable, Wert …). Und die
  **Namen**: ganzer Pfad
  (`g_motor.limits.max_speed`) oder mit Haken *Namen ohne Strukturpfad* nur die Variable
  (`max_speed`). Dann bleiben so viele ganze Namensteile davor stehen, wie nötig sind, um
  Zeilen zu unterscheiden – ein Array-Index steht nie allein (`g_wheels[0].speed`,
  `g_wheels[1].speed`); der volle Pfad steht im Tooltip. Die Seite merkt sich das
  je Tabelle. Bei langen Pfaden steht der Anfang gedämpft, der Rest (die letzten zwei
  Namensteile, mit Array davor bis zu drei, z. B. `g_ctrl.`**`loop[2].pid.kp`**) in voller
  Schrift – so findet das Auge die Variable, ohne dass die Schreibweise sich ändert.
- **Fensterknöpfe** (Maximieren, Lösen, Ausblenden) erscheinen erst, wenn die Maus über dem
  Bereich ist oder er den Fokus hat; ihr Platz bleibt frei, nichts verschiebt sich.
  Maximiert und gelöst sind sie immer zu sehen. F11 und Doppelklick auf den Titel gehen
  jederzeit.
  Sind die Spaltenköpfe ausgeblendet, holt der Rechtsklick in die Tabelle sie zurück
  (*Spaltenköpfe zeigen*). Die Mini-Kurven schaltet *Ansicht → Messtabelle* (Strg+K) für alle
  Tabellen.
- **Große Anzeige** (Strg+Umschalt+A): Kacheln mit großen Werten, z. B. für den
  Prüfstand; Vollbild mit Umschalt+F11. Jede Messtabelle hat im Titel ihren eigenen
  Umschalter (Knopf mit dem Satznamen → *Große Anzeige*).
- **Mehrere Messtabellen** je Seite (Strg+Umschalt+T), siehe [Messseiten](#7-messseiten).
- **Rechtsklick** – je nach Stelle ein eigenes Menü, keins tiefer als zwei Ebenen:
  - *Zeile/Kachel* (die markierten Variablen): Plotbereich (Tasten 1–9, 0), Erfassung,
    Zahlenformat Dez/Hex/Bin (D/H/B), physikalisch/roh (A2L-Umrechnung), Schrittweite für ±,
    *In Tabelle* (verschieben/kopieren), *Aus Messtabelle entfernen* und als letzte Zeile
    *Tabelle „…“* mit dem Tabellenmenü. Auf ausgegrauten Zeilen („nicht im ELF/DBC“)
    Entfernen und das Tabellenmenü.
  - *Spaltenkopf*: Spaltensatz, Spaltenauswahl, Namen, Spaltenköpfe, Spaltenbreiten.
  - *Titel, Reiter oder freie Fläche* (die Tabelle): Ansicht (Standard / Minimal /
    Parametrieren / Große Anzeige), Namen ohne Strukturpfad, Spaltenköpfe, Spaltenbreiten,
    Neu / Umbenennen / Löschen, alle Tabellen anordnen. Fensterbefehle (Bereiche, Maximieren,
    Einpassen, Layout) stehen unter *Ansicht* und im Knopf *Layout ▾*.

### Anordnung

Variablen, Tabelle, Plot und Konsole (Log) sind Bereiche, die sich frei andocken lassen (Titel
ziehen), auch als eigenes Fenster. F11 maximiert den aktiven Bereich – ein gelöster Bereich
(eigenes Fenster) füllt dabei den Bildschirm, auf dem er liegt. Rechtsklick auf
einen Titel bietet Layout-Vorlagen (bei Messtabellen unter *Fenster*; auch per **Alt+1 … Alt+4** oder mit dem Knopf **Layout ▾**
in der Werkzeugzeile, direkt rechts neben den Knöpfen für Variablen, Messtabelle, Plot, Log und
Trace: Vorlagen mit Bild, darunter *Bereich maximieren* (F11) und *An Bildschirm einpassen*).
Die Anordnung wird je Messseite gemerkt.

**Reitergruppen:** Lässt man einen Bereich mitten auf einem anderen fallen, liegen beide als
Reiter übereinander. Wieder lösen: den Reiter aus der Reiterleiste herausziehen (dann wird er
zunächst ein eigenes Fenster, das sich wieder andocken lässt) oder **Rechtsklick auf den Reiter →
„… aus Reitergruppe lösen“** – der Bereich liegt dann neben bzw. unter der Gruppe.

**Startansicht:** Solange kein ELF und keine DBC-Signale geladen sind, zeigt QuickXCP nur
die Startansicht (ELF/Projekt/Demo öffnen, zuletzt verwendete Dateien als Kacheln mit Art und
Änderungsdatum – Pfeiltasten wechseln zwischen ihnen –, Einstiegs-Checkliste) – alle Bereiche
sind ausgeblendet. Im Hintergrund läuft ein angedeuteter CAN-Trace als reine Gestaltung (keine
echten Daten); er steht, sobald das Fenster minimiert oder ein anderes Programm aktiv ist, und
bei ausgeschalteten Windows-Animationen. Mit dem Laden kommt die gewohnte Anordnung
zurück, ebenso, wenn man selbst einen Bereich einblendet (Knöpfe der Werkzeugzeile,
*Ansicht → Bereiche*), F11 oder ein Layout wählt oder mit F9 misst (auch nur mitlesend,
ohne Steuergerät). Bei einer Warnung oder einem Fehler erscheint die Konsole unter der
Startansicht. Die Anordnung geht dabei nicht verloren, auch nicht beim Beenden.

Unter Windows sitzen Menü, Suchfeld und die Fensterknöpfe in einer Zeile, ohne die
übliche Windows-Titelleiste; Rückgängig/Wiederholen stehen als Pfeile direkt hinter dem
Menü. Das **Suchfeld** in der Mitte zeigt in Ruhe den Projektnamen („Demo • — QuickXCP“,
• = ungespeichert; voller Titel und Pfad im Tooltip). Klick oder **Strg+P** öffnet die
Befehls- und Variablensuche. Bei schmalem Fenster wird das Feld stufenweise kürzer, zuletzt
bleibt nur die Lupe; reicht auch dafür der Platz nicht, fällt es weg (Strg+P wirkt weiter).
Links und rechts davon lässt sich das Fenster ziehen, Doppelklick maximiert. Wer die
Windows-Titelleiste lieber behält (z. B. bei Remote Desktop, Citrix oder gemischter
Bildschirm-Skalierung): *Datei → Einstellungen … → Windows-Fensterrahmen verwenden*
(wirkt nach einem Neustart); das Suchfeld steht dann rechts neben dem Menü.

**Einstellungen** (*Datei → Einstellungen …*, **Strg+,**): Was man einmal einstellt, steht
auf einer Seite der Schublade links – Sprache, Dunkles Design (auch *Ansicht*, Strg+D),
Projekt automatisch speichern, Debug-Meldungen im Log, Update-Suche beim Start,
Testversionen und ganz unten der Windows-Fensterrahmen. Änderungen gelten sofort und für
diesen Arbeitsplatz; es gibt kein OK. Sprache und Fensterrahmen wirken erst nach einem
Neustart: Dann steht unten „Nach einem Neustart: …“ mit dem Knopf *Jetzt neu starten*
(gesperrt während Messung oder Aufzeichnung). Derselbe Weg, Esc oder × schließt die Seite.
Schalter für die tägliche Arbeit (Mini-Kurven, Aufzeichnungsformat, ECU-Zeitstempel,
Schreibwünsche aus dem Editor …) bleiben bei ihrem Thema im Menü.

**Sprache der Oberfläche**: *Datei → Einstellungen … → Sprache / Language* – Deutsch oder
Englisch. Die Wahl gilt nach einem Neustart (*Jetzt neu starten* auf derselben Seite). Ohne eigene Wahl richtet sich die Sprache nach Windows. Namen, die
im Projekt stehen (Messseiten, Messtabellen), Ordner wie *Messungen* und die Kanalnamen
in Aufzeichnungen bleiben beim Umschalten unverändert.

### A2L und ELF abgleichen

Adressen und Typen kommen immer aus dem **ELF**; die A2L liefert nur Verbindungsdaten und
Umrechnungen (Zuordnung über den Namen). Ob eine A2L zum geladenen Build passt, zeigt
*Steuergerät → A2L/ELF-Abgleich …* (ELF und A2L müssen geladen sein). Jedes MEASUREMENT und
CHARACTERISTIC der A2L wird gegen das ELF geprüft:

| Kategorie | Bedeutung |
|---|---|
| übereinstimmend | Name im ELF gefunden, Adresse, Datentyp und Elementzahl gleich |
| abweichende Adresse | A2L-Adresse veraltet (älterer Build) – unkritisch, gemessen wird mit der Adresse aus dem ELF |
| abweichender Typ | Größe, Vorzeichen, Gleitkomma oder Elementzahl passen nicht; die Umrechnung wird dann nicht verwendet |
| nur in A2L | Name im ELF nicht vorhanden (umbenannt, entfernt) |
| nur in ELF | globale Variable, zu der die A2L nichts enthält |

**Die A2L muss nicht nach jedem Build aktualisiert werden.** Abweichende Adressen sind
der Normalfall, wenn das ELF frisch gebaut, die A2L aber nicht nachgezogen wurde; die
Zusammenfassung meldet dann ✓ „A2L-Adressen veraltet – gemessen wird mit dem ELF“ und wie
viele Variablen eine Umrechnung bekommen. ⚠ gibt es nur, wenn es die Messung betrifft:
Größe oder Datentyp eines Namens passen nicht (die Umrechnung wird dann verworfen; mit
Beispielen) oder die meisten Messgrößen der A2L fehlen im ELF (ELF und A2L gehören nicht
zusammen). Fehlende Parameter sind nur ein Hinweis: ein getrennt gebauter Datenstand steht
oft gar nicht im ELF.
Dieselbe Bewertung zeigen das Log, `quickxcp-cli a2lcheck` (letzte Zeile) und `doctor`.
Schon beim Laden (im Hintergrund, einmal je Paar) warnt das Log, wenn ELF und A2L offenbar
nicht zusammengehören; sonst bleibt es still.

Bei CHARACTERISTIC kommt der Datentyp aus dem RECORD_LAYOUT (FNC_VALUES); Kennlinien und
Kennfelder werden nur auf Name und Adresse geprüft. Steht ein `SYMBOL_LINK` in der A2L,
gilt dessen Name im ELF. Die Zusammenfassung steht im Log, der ganze Bericht im Dialog und
in `logs\detail.log`. Dasselbe auf der Kommandozeile: `quickxcp-cli a2lcheck app.elf app.a2l`.

**A2L für andere Werkzeuge nachziehen** (CANape, INCA, Kollegen): `quickxcp-cli a2lupdate app.elf
app.a2l -o app_neu.a2l` schreibt eine Kopie, in der die veralteten Adressen (ECU_ADDRESS von
MEASUREMENT, Adresse von CHARACTERISTIC) durch die aus dem ELF ersetzt sind – genau die, die
`a2lcheck` als „abweichende Adresse“ meldet. Das Original bleibt unverändert; in der Kopie ändern
sich nur diese Zahlen (Schreibweise wie vorher), Zeilen, Kommentare und Zeichensatz bleiben.
Passen Typ oder Größe nicht, wird nichts ersetzt, nur gemeldet. Nicht angefasst werden AXIS_PTS,
die EPK-Adresse und Objekte in `/include`-Dateien. Sind alle Adressen um denselben Betrag
verschoben (Adress-Alias), sagt der Bericht das – dann prüfen, ob das andere Werkzeug den Alias
braucht. Ohne `-o` entsteht `app_updated.a2l` daneben; eine vorhandene Datei wird nur mit
`--force` überschrieben, das Original nie. Fehlt der Ausgabeordner, legt `a2lupdate` ihn an.

*Im Build-Prozess* (Batch nach dem Linken) sagt der Exit-Code, ob alles geklappt hat: **0** alle
Adressen ersetzt bzw. schon richtig, **1** Fehler (Datei fehlt oder ist nicht lesbar, Ausgabe gibt
es schon ohne `--force`), **2** nur mit `--strict`: Objekte blieben unangepasst (Typ oder Größe
abweichend, im ELF nicht gefunden, Adresse im Text nicht gefunden). Die Ausgabedatei wird auch bei
2 geschrieben, die letzte Zeile des Berichts nennt den Grund.

```bat
quickxcp-cli a2lupdate build\app.elf a2l\app.a2l -o build\a2l\app.a2l --force --strict
if errorlevel 1 exit /b %errorlevel%
```

Soll der Build bei unangepassten Objekten nur warnen, vor der zweiten Zeile `if errorlevel 2 echo A2L nicht vollständig angepasst & goto weiter` einfügen (`errorlevel N` heißt „N oder höher“).

Beim Laden der A2L meldet das Log, wie viele Größen eine Umrechnung haben – getrennt nach
*mit Faktor/Offset* (LINEAR, RAT_FUNC), *1:1* (Faktor 1, Offset 0) und *Texttabellen* – und
wofür es keine gibt, mit Grund (z. B. `NO_COMPU_METHOD`, `FORM`, `TAB_INTP`, „COMPU_METHOD
fehlt“). Nicht unterstützt sind Formeln (FORM), Zahlentabellen (TAB_INTP/TAB_NOINTP) und
quadratische RAT_FUNC.

### Sicherheitshinweise beim Messen

- **ELF-Abgleich**: Nach dem Verbinden vergleicht QuickXCP Prüfsummen der Flash-Bereiche
  des ELF mit dem Steuergerät und warnt, wenn das ELF nicht zur Software passt – dann
  stimmen Adressen nicht (*Steuergerät → ELF-Abgleich beim Verbinden*). Sektionen, die erst
  nach dem Build gepatcht werden (Prolog, Epilog, Prüfsummen; Muster im Geräteprofil unter
  `[fwcheck]`), gelten als „erwartet abweichend“ und werden nicht geprüft. Die Prüfsummen
  werden in kleinen Blöcken mit Pause gebildet (`[fwcheck] block_size`, `pause_ms`), damit
  das Steuergerät nicht lange blockiert ist; `enabled = false` schaltet den automatischen
  Abgleich für dieses Gerät ab. Steht in der A2L
  eine **EPK** (`MOD_PAR` mit `EPK` und `ADDR_EPK`), liest QuickXCP die Kennung aus dem
  Steuergerät und meldet im Log „EPK gleich“ oder „EPK ABWEICHEND“.
  Der Abgleich läuft **nach dem DAQ-Start**: Die Messwerte kommen sofort, im Log steht
  „ELF wird mit dem Steuergerät abgeglichen …“, in der Statusleiste läuft die Ladeanzeige, das
  Ergebnis nennt die Dauer. Schreiben lässt sich erst nach dem Abgleich freigeben; passt
  das ELF nicht, wird Schreiben gesperrt. **Kurzprüfung**: Wurde dasselbe ELF schon einmal
  vollständig gegen ein Steuergerät mit derselben EPK geprüft, genügt beim nächsten
  Verbinden eine Stichprobe von Blöcken über alle Sektionen (Bruchteil einer Sekunde).
  Weicht dabei etwas ab, folgt der vollständige Abgleich. Ohne EPK in der A2L wird immer
  vollständig geprüft. *Steuergerät → ELF mit Steuergerät abgleichen* prüft immer
  vollständig.
- **Neues ELF**: Wird das ELF neu gebaut, lädt QuickXCP es nach und löst alle Variablen
  neu auf. Variablen, die es nicht mehr gibt, bleiben ausgegraut mit ihren Einstellungen
  stehen.
- **Anderer XCP-Master** auf denselben CAN-IDs (z. B. CANape läuft noch): Warnung in
  Statuszeile und Log.
- **Buslast**: orange ab 60 %, rot ab 80 %.

---

### Simulator-Szenarien

Für Tests und Vorführungen ohne Steuergerät spielt der Simulator **Szenarien** ab:
*Steuergerät → Simulator-Szenario* (wirkt beim nächsten Verbinden mit dem
Simulator). Mitgeliefert sind: Timeout beim DAQ-Start, fremder Master auf der ID,
Steuergerät ohne optionale Kommandos, Verbindungsabbruch, gestörter Bus, Seed & Key,
Werteverläufe und ein Eingang, der geschriebene Werte überschreibt. Was das Szenario tut,
steht orange im Log („SIM-Szenario 3.0 s: …“).

Eigene Szenarien sind TOML-Dateien (*Szenario-Datei wählen …*):

```toml
name = "Timeout beim DAQ-Start"
beschreibung = "Antwort auf START_STOP_SYNCH bleibt einmal aus"

[[schritt]]
bei = "verbunden"          # Auslöser: verbunden oder kommando:NAME …
nach = 0.5                 # … plus Verzögerung in s; oder t = 5.0 (s seit Start)
aktion = "antwort_auslassen"
kommando = "START_STOP_SYNCH"
anzahl = 1
```

| Aktion | Wirkung | Angaben |
|---|---|---|
| `antwort_auslassen` | Antwort fehlt (Kommando wird trotzdem ausgeführt) | `kommando` (leer = alle), `anzahl` (0 = immer), `dauer`, `ausfuehren` |
| `antwort_verzoegern` | Antwort kommt später | `kommando`, `ms`, `anzahl`, `dauer` |
| `fehlercode` | Antwort mit Fehlercode | `kommando`, `fehler` (z. B. `ERR_CMD_BUSY`, CCP `ERR_BUSY`), `anzahl`, `dauer` |
| `unbekannt` | Kommando(s) künftig unbekannt (XCP `ERR_CMD_UNKNOWN`, CCP `ERR_UNKNOWN_COMMAND`) | `kommando` (auch Liste) |
| `fremder_master` | Frames eines zweiten Masters auf der Master-ID | `anzahl`, `abstand_ms`, `daten`, `antworten` |
| `abbruch` / `einschalten` | Steuergerät aus/an (wie Neustart) | `dauer` (danach wieder an) |
| `busfehler` | Error-Frames, optional ohne Antworten | `anzahl`, `dauer` |
| `seed_key` | Ressourcen sperren/entsperren | `ressourcen` (`CAL_PAG`, `DAQ` …; CCP `CAL`, `DAQ`), `sperren` |
| `wert` | Werteverlauf einer Variablen (Rohwert) | `variable`, `verlauf` (`konstant`, `rampe`, `sinus`, `sprung`, `rauschen`), `von`, `bis`, `wert`, `dauer`, `periode` |
| `ueberschreiben` | Steuergerät setzt eine Variable nach jedem Schreiben von außen zurück (wie ein Eingang; zeigt den Haltecheck) | `variable`, `wert` (Rohwert; ohne = Wert beim Start), `verzoegerung` (s, Standard 0.1) |
| `meldung` | Text ins Log | `text` |

Optional `name_en`/`beschreibung_en` für die englische Oberfläche. Kommandonamen wie in der
XCP-Norm (`GET_STATUS`, `SHORT_UPLOAD`, `START_STOP_SYNCH` …).

**CCP-Simulator** (A2L mit `ASAP1B_CCP`): Szenario mit `protokoll = "ccp"` beginnen; dann
gelten die CCP-Namen – Kommandos `UPLOAD`, `DNLOAD`, `SET_MTA`, `GET_CCP_VERSION` …,
Fehlercodes `ERR_BUSY`, `ERR_ACCESS_LOCKED`, `ERR_UNKNOWN_COMMAND` …, Ressourcen `CAL`, `DAQ`,
`PGM`. Mitgeliefert: *CCP: UPLOAD antwortet zu spät* und *CCP: Kalibrieren und DAQ
gesperrt*. Ein Szenario für das andere Protokoll wird beim Verbinden nur im Log gemeldet,
nicht abgespielt.

## 7. Messseiten

Eine **Messseite** ist eine Watch-Liste mit ihren Plots und ihrer Anordnung. Mehrere Seiten
erscheinen als farbige Reiter; gemessen wird die aktive Seite. Die Seite lässt sich
während der Messung wechseln (Polling und DAQ ziehen mit), nur während einer
Aufzeichnung nicht.

| Aktion | |
|---|---|
| neue Seite | **+** am Reiter, Strg+T oder Rechtsklick neben die Reiter |
| wechseln | Klick, Strg+Tab / Strg+Umschalt+Tab (überspringt ausgeblendete Seiten) |
| alle Seiten auflisten, suchen | **▾** rechts neben **+** oder Strg+Umschalt+L (siehe unten) |
| umbenennen | Doppelklick auf den Reiter |
| Reihenfolge | Reiter ziehen; in der Liste ziehen oder Alt+↑/↓ |
| ausblenden | Rechtsklick auf den Reiter → *Ausblenden* (Strg+Z macht es rückgängig) oder Haken in der Liste |
| gruppieren | in der Liste (siehe unten) oder Rechtsklick auf den Reiter → *In Gruppe* |
| Seite schützen / Schutz aufheben | Rechtsklick auf den Reiter → Haken *Seite schützen* oder *Bearbeiten → Messseite schützen* (siehe unten) |
| Beschreibung | Rechtsklick auf den Reiter → *Beschreibung …* oder *Bearbeiten → Beschreibung der Messseite …* (siehe unten) |
| Farbe, Duplizieren, Löschen | Rechtsklick auf den Reiter |
| Kopie an einen anderen Ort (z. B. für ein anderes Projekt oder einen Kollegen) | *Datei → Kopie der Messseite speichern unter …*: aktueller, auch ungespeicherter Stand als ungeschützte `.qxpage`; das Projekt bleibt unverändert. Die Seite selbst liegt ohnehin im Projektordner (`qxpages`), gespeichert wird sie mit *Projekt speichern* |
| im Editor bearbeiten | Rechtsklick auf den Reiter → *Öffnen mit* (VS Code, Notepad++, Windows-Editor – soweit installiert – oder Standardprogramm; ist `.qxpage` mit QuickXCP verknüpft, öffnet *Standardprogramm* den Editor aus *Bearbeiten* im Explorer, also den Windows-Editor); ungespeicherte Änderungen vorher speichern lassen |
| nach dem Bearbeiten übernehmen | automatisch, sobald im Editor gespeichert wird (Seite ohne eigene Änderungen, keine Messung); sonst Knopf *neu laden* in der Statusleiste oder Rechtsklick → *Aus Datei neu laden* |
| Seite eines Kollegen übernehmen | Doppelklick auf die `.qxpage` im Explorer (Installer-Aufgabe *Messseiten (.qxpage) per Doppelklick in QuickXCP öffnen*, vorgewählt; läuft QuickXCP schon, kommt die Seite ins offene Fenster, gehört die Datei schon zum offenen Projekt, wechselt QuickXCP nur auf diese Seite; hat Windows für `.qxpage` schon ein anderes Programm fest gewählt, einmal *Öffnen mit → QuickXCP → Immer*), `.qxpage`-Datei ins Fenster ziehen, Rechtsklick neben die Reiter → *Seite aus Datei hinzufügen …* oder *Datei → Messseite aus Datei hinzufügen …* |
| Rückgängig / Wiederholen | Strg+Z / Strg+Y – für alles, was das Projekt ändert (siehe unten) |
| neue Messtabelle auf der Seite | Strg+Umschalt+T, *Ansicht → Messtabelle → Tabellen dieser Seite*, Rechtsklick auf Titel oder Tabelle |
| Messtabelle umbenennen | Klick auf den Titel (direkt in der Leiste), Doppelklick auf ihren Reiter, *Ansicht → Messtabelle → Tabellen dieser Seite*, Rechtsklick auf Titel oder Tabelle |
| Messtabelle löschen | *Ansicht → Messtabelle → Tabellen dieser Seite*, Rechtsklick auf Titel, Reiter oder Tabelle |
| Tabelle ↔ große Anzeige | Ansichtsknopf im Titel (Symbol mit ▾), Rechtsklick auf Titel oder Reiter, Strg+Umschalt+A |
| Variablen in andere Tabelle | Zeilen hinüberziehen (mit Strg: kopieren), Rechtsklick → *In Tabelle* → *Verschieben nach* bzw. *Kopieren nach* |

### Alle Seiten: suchen, ausblenden, gruppieren

Bei vielen Messseiten bleibt die Reiterzeile übersichtlich: Der Knopf **▾** rechts neben
**+** (oder **Strg+Umschalt+L**) öffnet die Liste aller Seiten; die Zahl am Knopf nennt die
ausgeblendeten. Die Liste ist kein Dialog – Esc oder ein Klick daneben schließt sie.

- **Suchen:** Das Suchfeld hat sofort den Fokus; Tippen filtert, **Enter** öffnet die erste
  passende Seite, ↓ springt in die Liste.
- **Ausblenden:** Haken = Reiter sichtbar (Leertaste schaltet). Graue Namen haben keinen
  Reiter. Öffnet man eine ausgeblendete Seite (Liste, Strg+P), erscheint ihr Reiter
  vorübergehend in kursiver Schrift, bis man zu einer anderen Seite wechselt. Eine Seite
  bleibt immer sichtbar.
- **Sortieren:** Einträge ziehen oder **Alt+↑/↓**; die Reiterzeile folgt sofort.
- **Gruppen** bilden eine zweite Ebene der Liste: mehrere Seiten wählen (Strg/Umschalt),
  Rechtsklick → *Neue Gruppe aus Auswahl*, Namen eintippen. Seiten per Ziehen hinein und
  heraus (oder Rechtsklick auf den Reiter → *In Gruppe*), **F2** oder Doppelklick benennt die
  Gruppe um, **Entf** löst sie auf (die Seiten bleiben). Der Haken der Gruppe blendet alle
  ihre Reiter aus und ein; der eigene Haken jeder Seite bleibt dabei erhalten. Die Seiten
  einer Gruppe stehen in der Reiterzeile immer zusammen – zieht man einen Reiter aus seiner
  Gruppe, springt er an ihren Rand. Der Tooltip am Reiter nennt die Gruppe.
- **Rechtsklick** auf eine Seite in der Liste zeigt dasselbe Menü wie am Reiter.
- **Strg+Z** nimmt Ausblenden, Gruppieren und Sortieren zurück.

### Rückgängig und Wiederholen

**Strg+Z** und **Strg+Y** (auch die Pfeile in der Titelzeile und *Bearbeiten*) wirken auf
einen gemeinsamen Verlauf für das ganze Projekt: Variablen und Tabellen, neue, duplizierte
und gelöschte Seiten, Name, Farbe, Beschreibung, Schutz, Reihenfolge, Ausblenden und Gruppen,
Busse und Datenbanken, Geräteprofil, XCP-IDs und Versionsangaben – und die Ansicht:
Seitenwechsel, Anordnung der Bereiche (Vorlagen, Ziehen, Ein-/Ausblenden, auch des CAN-Trace),
maximierter Bereich, Zoom und Zeitfenster im Plot, Zoom der Messtabellen und die Cursor-Box.
Jeder Schritt bleibt über das Speichern hinaus erhalten (bis zu 100 Schritte). Strg+Z zeigt,
was es zurücknimmt: Liegt der Schritt auf einer anderen Seite, wechselt QuickXCP dorthin; wurde
er in einer Schublade gemacht (*Busse & Datenbanken*, Beschreibung, Versionsangaben), geht
diese wieder auf. Das Menü *Bearbeiten* nennt, was zurückgenommen wird („Rückgängig machen:
Messseite „Antrieb“ löschen“).

- **Nicht im Verlauf:** Speichern, das Öffnen von ELF und A2L, Einstellungen und Schreiben
  ins Steuergerät. Bei der Ansicht zählt nur, was man selbst tut: Fenster vergrößern/verkleinern,
  Schublade öffnen/schließen, Live-Mitlaufen und Anhalten sind keine Schritte. Mehrere
  Zoomschritte oder Seitenwechsel kurz hintereinander (Mausrad, Strg+Bild ↓) sind einer.
- **Eingabefelder:** Hat das Feld mit dem Cursor eigene Eingaben (z. B. Text in der
  Variablensuche), nimmt Strg+Z zuerst diese zurück, danach wirkt es auf das Projekt. Felder in
  den Messtabellen (z. B. Rate) geben Strg+Z immer an das Projekt weiter.
- **Schublade:** Steht der Cursor in *Busse & Datenbanken* oder in der Beschreibung, wirkt
  Strg+Z zuerst dort.
- **Geschützte Seite:** Strg+Z nimmt das Schützen selbst zurück; den Aufbau einer geschützten
  Seite ändert es nicht.
- **Während der Messung** nimmt Strg+Z keine Änderungen an Bussen und XCP-IDs zurück (wie in
  der Schublade); erst die Messung stoppen.
- Mit einem neuen oder geöffneten Projekt beginnt der Verlauf neu; *Speichern unter* behält ihn.

Ausgeblendet heißt nicht gelöscht: Die Seite bleibt im Projekt und wird weiter gespeichert.
Ausgeblendete Seiten und Gruppen stehen in der Projektdatei (`hidden_pages`, `[[group]]`)
und gelten für alle, die das Projekt öffnen.

### Beschreibung

Jede Messseite kann einen kurzen Text tragen: was mit ihr geprüft oder beobachtet wird,
woher die Aufgabe kommt, woran man ein gutes Ergebnis erkennt. Das Feld ist freiwillig –
eine Seite muss keinem Test gehören („alles zum Lageregler“ ist ebenso gut).

- **Öffnen**: Rechtsklick auf den Reiter → *Beschreibung …* (auch über Strg+P).
  Die Schublade links zeigt den Text **formatiert**.
- **Lesen**: Ein Klick in den Text bearbeitet nicht – man kann markieren, kopieren und Links
  öffnen (im Browser bzw. Standardprogramm). `file:`-Links öffnen nur Dokumente auf diesem
  Rechner (.md, .txt, .pdf, Bilder, .csv, .mf4, Office …), nie Programme, Skripte,
  Verknüpfungen oder Netzpfade – sonst steht eine Warnung im Log. Ist die Beschreibung leer,
  genügt ein Klick zum Schreiben.
- **Abschnitte auf- und zuklappen**: Der Pfeil ▾ vor einer Überschrift klappt alles bis zur
  nächsten gleich- oder höherrangigen Überschrift zu (▸), ein weiterer Klick wieder auf. Das
  ändert nur die Ansicht, nicht den Text, und wird nicht gespeichert; beim Seitenwechsel ist
  alles wieder offen.
- **Extern öffnen**: Der Knopf neben dem Stift schreibt die Beschreibung als `<Seitenname>.md`
  (schreibgeschützt) in den Temp-Ordner unter `QuickXCP\description\` und öffnet sie im
  Standardprogramm für Markdown – praktisch zum Lesen auf einem zweiten Bildschirm. Nur lesen:
  Änderungen in dieser Datei übernimmt QuickXCP nicht; der Pfad steht im Log. Bilder (siehe
  unten) kopiert QuickXCP daneben in `<Seitenname>_bilder\`, damit jeder Betrachter sie anzeigt.
- **Hinweiskästen**: Ein Zitat, dessen erste Zeile eine Kennung wie auf GitHub trägt, wird ein
  farbiger Kasten mit Titel – `> [!NOTE]` Hinweis (blau), `> [!TIP]` Tipp (grün),
  `> [!IMPORTANT]` Wichtig, `> [!WARNING]` Achtung (orange), `> [!CAUTION]` Vorsicht (rot):

  ```markdown
  > [!WARNING]
  > Vor dem Schreiben von `k_regler` den Parametersatz sichern.
  ```

  Ein Zitat ohne Kennung bleibt ein Zitat. GitHub, VS Code und der externe Reader zeigen
  dieselben Kästen.
- **Sprünge zu Überschriften**: `[Ablauf](#ablauf)` springt zur Überschrift „Ablauf“ (Anker wie
  auf GitHub: klein geschrieben, Leerzeichen → `-`, Satzzeichen weg; doppelte Überschriften
  `#ablauf-1` …). Liegt sie in einem zugeklappten Abschnitt, klappt er auf. So lässt sich oben
  eine Sprungliste („Inhalt: …“) schreiben.
- **Variablen zeigen**: Ein Name als Inline-Code (`` `g_sine` ``, auch `` `g_motor.speed` `` oder
  `` `arr[3]` ``), der genau so auf der Seite steht, ist mit der Messung verbunden. Hat er eine
  Kurve, steht davor ihr Farbstrich wie in der Messtabelle. Zeigt man mit der Maus darauf, wird
  seine Zeile in allen Tabellen getönt und nach kurzem Verweilen die Kurve im Plot
  hervorgehoben. Ein Klick (oder Tab bis zum Namen, dann Enter) zeigt die Tabelle und wählt die
  Zeile, wie ein Treffer in Strg+P – geschrieben wird dabei nichts. Andere Namen, Dateinamen
  und Codeblöcke bleiben normaler Text.
- **Bilder**: `![Text](bild.png)` zeigt ein Bild, z. B. Fotos vom Aufbau oder eine Soll-Kurve.
  Der Pfad gilt relativ zum Ordner der Messseiten-Datei (`.qxpage`); erlaubt sind nur lokale
  Bilddateien (.png, .jpg, .gif, .bmp, .svg, .webp), nichts aus dem Netz und keine Netzpfade.
  Zu breite Bilder werden auf die Lesebreite verkleinert. Fehlt die Datei oder ist sie nicht
  erlaubt, steht stattdessen der Text mit Hinweis da. Das Bild gehört nicht zur Seite: Wer die
  Seite weitergibt, gibt die Bilddatei mit. Am besten liegen die Bilder deshalb in einem Ordner
  neben der Messseite (z. B. `img\`) und werden relativ angegeben (`img/aufbau.png`): Dann
  passt der Pfad auch beim Kollegen, wenn er den Ordner samt Messseite bekommt. Absolute Pfade
  (`C:\Fotos\…`) funktionieren nur auf dem eigenen Rechner.
- **Spickzettel**: „?“ oben rechts zeigt alle Schreibweisen auf einen Blick – links der
  Quelltext, rechts, wie er in der Schublade aussieht. Ein Klick auf ein Beispiel kopiert es;
  der Spickzettel bleibt beim Schreiben offen.
- **Bearbeiten**: Stift oben rechts, Doppelklick in den Text oder Klick in den Text und F2 → Quelltext (Markdown: `**fett**`,
  `*kursiv*`, Listen, `` `Code` ``, Tabellen, Links, `#` Überschriften). Zurück zur
  formatierten Ansicht mit dem Haken, Esc oder einem Klick daneben. Es gibt keinen OK-Knopf:
  jede Änderung gilt sofort. Strg+Z/Strg+Y (und die Pfeile in der Titelzeile) nehmen
  Textänderungen zurück, auch in der formatierten Ansicht; jede Seite hat ihren eigenen
  Verlauf, das Schützen der Seite leert ihn. Esc in der formatierten Ansicht schließt die
  Schublade.
- **Seitenwechsel**: Die Schublade bleibt offen und zeigt die Beschreibung der neuen Seite.
  Sie schließt mit ×, Esc oder wenn eine andere Schublade aufgeht.
- **Schriftgröße**: Strg+Mausrad bzw. Strg+Plus/Minus im Text, Strg+0 zurück; die Größe
  bleibt über den Neustart erhalten.
- **Sehen**: Der Tooltip am Reiter zeigt Name und Anfang der Beschreibung (Überschriften
  verkleinert, gekürzt; Links dort nicht klickbar).
- **Aufzeichnung**: Beim Start einer Aufzeichnung kommt der Text unverändert in den Kopf der
  Datei (MF4: Dateikommentar, den auch CANape und asammdf zeigen; CSV: `#`-Zeilen am Anfang),
  darunter QuickXCP-Version und ELF. Änderungen während einer Aufzeichnung gelten ab der nächsten.
  `quickxcp-cli mdf Datei.mf4` zeigt den Kopf, der Skill *Messung auswerten* liest ihn.
- **Datei**: `description` in der `.qxpage` (mehrzeilig). Seiten mit Beschreibung haben
  Format 5; QuickXCP bis 0.4.1 würde den Text beim Speichern verlieren und warnt deshalb
  (0.4.0 und 0.4.1 warnen bei Projekten und Seiten aus 0.4.2).
  Der Skill *Messseite erstellen* füllt das Feld aus dem Gespräch.
- Nicht unterstützt: Bilder, Mermaid, Formeln, Fußnoten, Syntaxfarben, Emoji-Kürzel,
  eingebettetes HTML (bleibt als Text stehen).

**Geändert am und Git** (INT-08): Unter dem Text steht „Geändert am *Datum, Uhrzeit*“ – der
Zeitpunkt, zu dem die Seite zuletzt **inhaltlich** gespeichert wurde (Variablen, Tabellen,
Beschreibung …; Anordnung der Bereiche, Zeitfenster und Reihenfolge der Reiter zählen nicht).
Die Zeit stammt von der Uhr des Rechners, der gespeichert hat; sie steht als `modified` in der
`.qxpage`, ein Name nie. Auch der Tooltip am Reiter zeigt sie.

Liegt die Seite in einem **Git-Ordner**, kommt eine zweite Zeile dazu: „Eingecheckt von
*Autor* · *Datum*“, im Tooltip Kurz-Hash und Commit-Nachricht. Weicht die Datei vom letzten
Commit ab oder ist sie noch gar nicht eingecheckt, steht hinter dem Datum „• nicht
eingecheckt“ (dann „Zuletzt eingecheckt von …“). Das erledigt, wer Git verwaltet – für das
Messen spielt es keine Rolle. Der Name wird nur aus der vorhandenen Git-Historie gelesen,
nicht in der Datei gespeichert und nicht übertragen. QuickXCP fragt Git nur lesend und im
Hintergrund (höchstens 2 s); ohne Git oder außerhalb eines Repositorys erscheint nur das
Datum. Ausschalten: *Datei → Einstellungen … → Git-Angaben an Messseiten anzeigen*
(persönlich, nicht im Projekt).

*Warum sehe ich keinen Autor?* Git ist nicht installiert bzw. nicht im Pfad, die Seite liegt
nicht in einem Repository oder auf einem Netzlaufwerk, das Git als fremd ablehnt („dubious
ownership“), oder die Seite wurde noch nie eingecheckt.

### Seite schützen

Eine fertige Referenzseite lässt sich vor versehentlichem Ändern schützen – auch vor
Kollegen, die das Projekt öffnen: Rechtsklick auf den Reiter → Haken **Seite schützen** (für
die aktive Seite auch *Bearbeiten → Messseite schützen*, über Strg+P findbar). Der
Reiter zeigt dann einen durchgestrichenen Stift (das Schloss bedeutet weiterhin „während der
Aufzeichnung nicht wechselbar“). Aufheben geht genauso, ohne Passwort und ohne Rückfrage.

- **Geschützt** ist der Aufbau: Variablen hinzufügen oder entfernen, Messtabellen anlegen,
  umbenennen oder löschen, Reihenfolge und Sortierung, Plotbereiche, Erfassung (Polling/DAQ,
  Rate, Untersetzung), Zahlenformat, Umrechnung, Schrittweite, Name und *Ziel und
  Beschreibung*. Ein Versuch bewirkt nichts; die Statusleiste sagt „Seite ist geschützt –
  Rechtsklick am Reiter: Schutz aufheben“.
- **Frei** bleiben Messen, Aufzeichnen, Marker und Kalibrieren (das hat seine eigene
  Schreibsperre), Farbe und Reihenfolge der Reiter. Zoom, Spalten, Kacheln und die Lage der
  Cursorbox lassen sich zum Ansehen umstellen, werden aber nicht in die Seite übernommen.
- **Datei**: Der Schalter steht in der `.qxpage` (`protected = true`, Format 5) und wirkt mit
  dem nächsten Speichern. Zusätzlich setzt QuickXCP das Windows-Schreibschutzattribut der
  Datei – VS Code und Notepad++ melden dann „schreibgeschützt“. Das eigene Speichern (auch
  automatisch und *Speichern unter*) hebt das Attribut kurz auf und setzt es wieder; da Git
  das Attribut nicht speichert, setzt QuickXCP es beim Öffnen des Projekts neu. Wird die
  Datei im Editor bewusst überschrieben, lädt QuickXCP sie wie gewohnt neu.
- **Kopien sind nie geschützt**: *Duplizieren*, *Seite aus Datei hinzufügen* und *Kopie speichern unter* liefern eine
  frei bearbeitbare Seite. *Projekt speichern unter* behält den Schutz (dasselbe Projekt an
  anderem Ort).
- `quickxcp-cli page … --write` (auch in der Konsole) überschreibt keine geschützte Seite;
  mit `-o andere.qxpage` entsteht eine ungeschützte Kopie. Die VS-Code-Erweiterung kann auf
  einer geschützten Seite keine Variablen hinzufügen oder entfernen.

### Mehrere Messtabellen

Eine Seite kann mehrere Messtabellen haben – z. B. „Eingänge“, „Ausgänge und Zustände“,
„Parameter“. Jede steht in einem eigenen Bereich mit ihrem Namen als Titel; neue
Tabellen erscheinen **rechts neben** der vorigen, alle gleich breit. Rechtsklick auf eine
Titelleiste (*Alle Tabellen anordnen*) oder *Ansicht → Messtabelle → Tabellen dieser Seite*:
**Messtabellen nebeneinander / untereinander / in Reihen / als Reiter**. *In Reihen* legt so
viele Tabellen nebeneinander, wie lesbar breit Platz haben (etwa 260 px je Tabelle), den Rest
gleichmäßig in weitere Reihen darunter (10 Tabellen → 2 Reihen à 5); jede Reihe ist so hoch
wie ihre längste Tabelle, der Rest geht an die letzte. Wie jeder Bereich lassen sie sich auch einzeln an der Titelleiste
verschieben oder als eigenes Fenster lösen. Die Anordnung merkt sich die Seite;
Layout-Vorlagen (Alt+1 … Alt+4) legen die Tabellen nebeneinander.

**An Bildschirm einpassen** (Strg+Umschalt+F) legt Messtabellen, die nebeneinander zu schmal
für Name und Wert wären, zuerst **in Reihen** – so viele, wie in die Höhe passen (je Reihe
Titel, Spaltenkopf und etwa drei Zeilen). Erst wenn auch die Höhe nicht reicht, kommen die
übrigen Tabellen als Reiter auf ihre Nachbarin. **Strg+Z** nimmt das Einpassen in einem Schritt
zurück – Anordnung, Fenstergröße und von Hand gezogene Spaltenbreiten (*Bearbeiten → Rückgängig
machen: An Bildschirm einpassen*).

**Diese Ansicht für alle Tabellen der Seite** (Ansichtsknopf ▾ im Titel, Rechtsklick auf den
Spaltenkopf oder den Titel, *Ansicht → Messtabelle → Tabellen dieser Seite*) überträgt
Spaltensatz, Anzeige (Tabelle oder Große Anzeige), Zoom, *Namen ohne Strukturpfad* und
*Spaltenköpfe zeigen* dieser Tabelle auf alle anderen der Seite – z. B. erst *Minimal* wählen,
dann für alle übernehmen. Spaltenbreiten und Sortierung bleiben. Wären die Tabellen danach zu
schmal, passt QuickXCP sie gleich an den Bildschirm ein. Ein Strg+Z nimmt beides zusammen
zurück (*Ansicht übertragen und einpassen*). Auf einer geschützten Seite gilt es nur zum
Ansehen.

- Doppelklick und Enter im Variablenbaum sowie Strg+P fügen in die **aktive** Tabelle ein
  (steht die Variable schon auf der Seite, springen sie stattdessen zu ihrer Zeile; eine
  zweite Kopie in einer anderen Tabelle: Ziehen oder Rechtsklick → *In Tabelle* → *Kopieren nach*):
  die zuletzt angeklickte, über ihren Reiter gewählte oder neu angelegte. Ihr Titel ist
  gedämpft in der Signalfarbe (Heide), sobald die Seite mehrere Tabellen hat. Ziehen aus dem Baum fügt dort ein, wo man
  ablegt.
- Der Bereich, in dem die Tastatur gerade wirkt (zuletzt angeklickt: Plot, CAN-Trace, Log,
  Variablen oder eine Tabelle), hat einen in der Signalfarbe **unterstrichenen** Titel. Dorthin gehen
  Leertaste, Strg+Plus/Minus und Strg+0. Hat eine Tabelle den Fokus, ist sie zugleich die
  aktive.
- Gemessen werden **alle Tabellen der aktiven Seite**. Steht eine Variable in mehreren
  Tabellen, wird sie trotzdem nur einmal gemessen; Erfassung, Rate, Plotbereich, Format
  und Grenzwerte gelten je Variable und sind in allen Tabellen gleich.
- Entf oder Rücktaste entfernt die Zeile nur aus der aktiven Tabelle; gemessen wird die Variable, bis
  sie in keiner Tabelle der Seite mehr steht.
- Beim Löschen einer Tabelle fragt QuickXCP nach, wenn Variablen darin stehen. Was nur
  dort stand, fällt aus der Seite; Strg+Z stellt Tabelle und Variablen wieder her.
- Tabelle oder große Anzeige und die Zeilengröße stellt jede Tabelle selbst ein; die
  Spalten gelten für alle.
- Aus einer Tabelle in die große Anzeige einer anderen ziehen (oder umgekehrt)
  verschiebt die Variable; mit Strg gedrückt wird sie kopiert.

Neue, kopierte und importierte Seiten bekommen die erste noch freie Farbe der Palette
(sind alle vergeben, die am seltensten benutzte). Bringt eine importierte Datei eine Farbe
mit, die schon eine andere Seite hat, wird sie ebenfalls neu vergeben.

Messseiten speichern nur **Namen** von Variablen, keine Adressen – sie funktionieren
deshalb mit jedem neuen Build weiter. Das Dateiformat ist einfaches TOML und lässt sich
auch von Hand oder vom [Claude-Skill](#13-claude-skills) erzeugen:

```toml
format = 1
name = "Drehzahl"

[[signal]]
path = "g_motor.speed"
event = 1          # DAQ-Event-Kanal, -1 = Polling
period_ms = 100    # Polling-Rate
prescaler = 10     # nur bei DAQ: jeder 10. Event-Zyklus (fehlt = jeder)
plot = true
area = 0           # Plotbereich 0..8 (P1–P9; ab 4 = Format 3)
fmt = "dec"        # dec | hex | bin
color = 3          # Plotfarbe als Palettenplatz 1–10 (fehlt = beim Plotten vergeben)
```

Mit mehreren Messtabellen stehen die Tabellen als `[[table]]`-Blöcke im Kopf, in ihrer
Reihenfolge; jedes Signal nennt seine Tabelle (`table`, 0 = erste) und optional weitere
(`also`). Je Tabelle optional `view = "tiles"`, `columns = "minimal"` (Minimal) bzw.
`columns = "param"` (Parametrieren; ältere Seiten mit `compact = true` werden als
Minimal gelesen),
`header = false` (ohne Spaltenköpfe) und `names = "leaf"` (nur die Variable). Seiten älterer Versionen und Seiten mit nur einer Tabelle kommen ohne diese
Angaben aus und werden unverändert gespeichert.

```toml
[[table]]
name = "Eingänge"

[[table]]
name = "Ausgänge"
view = "tiles"     # große Anzeige

[[signal]]
path = "g_motor.speed"
table = 0
also = [1]         # steht zusätzlich in „Ausgänge“, gemessen wird einmal

[[signal]]
path = "g_motor.limit_active"
table = 1
```

---

## 8. Plot, Cursor und Marker

- **Plotbereiche P1–P9** (P = Plotbereich): Spalte *Plot* bzw. Tasten **1–9** legen markierte
  Variablen in Bereich P1–P9, **0** nimmt sie heraus. Alle Bereiche teilen die Zeitachse; leere
  Bereiche werden nicht gezeigt. Die Nummer bleibt fest – sind nur P1, P3 und P4 belegt,
  bleibt es dabei; umsortieren geht mit den Tasten 1–9. Haben alle Signale eines Bereichs dieselbe Einheit, steht sie an
  seiner Y-Achse.
- **Plotbereiche ausblenden**: In der Titelleiste des Plots steht je belegtem Bereich eine
  Ziffer (`1 3 4`, ab zwei belegten Bereichen). Klick blendet den Bereich aus bzw. wieder ein,
  **Alt+Klick** zeigt nur diesen Bereich (nochmals: alle). Tastatur: **Strg+Umschalt+1…9**
  (im Menü *Ansicht → Plot → Plotbereiche* sind leere Bereiche ausgegraut); alle wieder
  einblenden: Alt+Klick erneut oder dort *Alle Plotbereiche einblenden*. Ausgeblendete Signale
  messen und zeichnen weiter auf und behalten ihren Verlauf; mindestens ein Bereich bleibt
  sichtbar. Einstellungen aus dem Rechtsklickmenü eines Bereichs (z. B. *Log Y*) bleiben bei
  diesem Bereich, auch beim Aus- und Einblenden, bis er leer wird. Ab sechs belegten
  Bereichen wird aus den Ziffern ein Knopf *Bereiche ▾* mit Häkchen. Die Maus über einer
  Ziffer oder über der Plot-Auswahl einer Tabellenzeile tönt den Bereich im Plot leicht.
  Beim Wechsel der Messseite sind wieder alle Bereiche sichtbar.
- **Legende**: Jeder belegte Plotbereich hat oben links eine kleine Box mit Farbstrich, Name
  und (gedämpft) Einheit seiner Kurven; ab acht Kurven stehen die Namen in Spalten
  nebeneinander. Dieselbe Box zeigt bei gesetztem Cursor die Werte (siehe *Cursor*) – Legende
  und Cursorwerte sind ein Element, mit einer Lage und einem Rechtsklickmenü. Der
  Legenden-Knopf in der Titelleiste schaltet genau diese Box ein und aus (Cursorlinien und
  Punkte am Cursor bleiben).
- **Kurven direkt im Plot umräumen**: eine Zeile der Legende greifen und
  - auf einen **anderen Plotbereich** ziehen = dorthin verschieben,
  - auf den **Papierkorb** ziehen, der beim Ziehen unten mittig im untersten Plotbereich (über der Zeitachse) erscheint = aus dem
    Plot nehmen (die Variable bleibt in der Messtabelle, Strg+Z holt die Kurve zurück),
  - in eine Messtabelle ziehen = dort hinzufügen.

  Rechtsklick auf eine Zeile bietet dasselbe als Menü (*Aus dem Plot entfernen*, *In
  Plotbereich n*, auch einen neuen Bereich), dazu – auch per Rechtsklick auf den Griff bzw.
  die Kopfzeile – *Statistik zwischen den Cursorn* (mit Cursor), *Lage zurücksetzen* (wenn
  verschoben) und *Legende ausblenden*. Ein einfacher Klick auf den **Farbstrich** blendet
  die Kurve aus und ein (die Zeile wird grau, ebenso der Farbstrich in der Messtabelle), ein Klick auf den **Namen** (oder die Werte
  dahinter) wählt sie für Cursor und Messtabelle (die Zeile wird markiert und ins Bild
  gescrollt). Das alles geht mit und ohne Cursor gleich.
  An der Kurve selbst zu ziehen geht bewusst nicht: Links ziehen im Plot bleibt das
  Zoom-Rechteck, so wird nie versehentlich eine Kurve verschoben.
- **Zeitfenster** mit **+ / −**, oder hineinzoomen und mit **F5** weiterlaufen lassen –
  der Zoom wird dann als Zeitfenster übernommen und mit der Messseite gespeichert.
- **Zoomen**: links ziehen = Zoom-Rechteck, Mausrad (über einer Achse nur diese),
  rechts ziehen = Achsen strecken, Mitte ziehen = verschieben. Beim Zoomen bleibt die
  Ansicht stehen; **F5** bzw. **Leertaste** = live folgen / anhalten (die gezoomte
  Breite bleibt dabei als Zeitfenster erhalten), **F** = ganze
  Messung, **Y** = Y-Achsen anpassen. Steht der Plot, zeigt der Knopf in der Titelleiste
  wie im CAN-Trace ein orangefarbenes „Angehalten“ – auch wenn ein Klick (Cursor) oder
  Zoomen ihn angehalten hat; die Leertaste lässt ihn dann wieder laufen. Angehalten
  zeichnet er auch keine neuen Messwerte mehr (gemessen und aufgezeichnet wird weiter);
  **F** holt die ganze Messung bis jetzt, *Weiter* den Live-Betrieb. Leeren (**L**) oder
  ein Seitenwechsel ändern daran nichts: Der Plot bleibt leer, bis er weiterläuft.
- **Cursor**: Klick in den Plot setzt Cursor 1; **,** und **.** schalten Cursor 1/2 ein.
  Die Legende jedes Bereichs wird dann zur Cursorbox: Hinter den Namen kommen die Werte an C1
  und C2 samt Differenz (Spalte *Δ*) dazu, die Namensspalte bleibt, wie sie war, und die Box
  wächst nur von ihrer Ecke weg. Die Einheit steht beim Namen, die Werte ohne. In der Box des
  gewählten Bereichs steht unter den Spaltenköpfen einmal die Zeile *t (s)* mit den Zeiten
  von C1 und C2 und Δt in der Spalte *Δ*; 1/Δt (Hz) erscheint bei aufgeklappter Statistik
  daneben. Mit nur einem Cursor ist der Aufbau derselbe, nur mit der Spalte C1. Mit Cursor
  zeigt die Box höchstens zehn Kurven, darunter „… n weitere“.
  Enums, A2L-Texttabellen und DBC-Wertetabellen erscheinen dort wie in der Messtabelle
  als „Text (Wert)“, z. B. `ST_RUN (1)`.
  **Statistik zwischen den Cursorn**: Mit beiden Cursorn steht oben links in jeder Cursorbox,
  rechts neben dem Griff ⠿, ein kleines umrahmtes **+**. Ein Klick hängt in dieser Box hinter
  einem dünnen Trennstrich die Spalten *Δy/Δt* (mittlere Steigung zwischen C1 und C2,
  (y(C2) − y(C1)) / (t2 − t1) in Einheit pro Sekunde), *Min*, *Max* und *Ø* (Mittelwert)
  an; aus dem **+** wird **−**, ein weiterer Klick klappt sie wieder zu. Derselbe Schalter
  steht im Rechtsklickmenü der Box (*Statistik zwischen den Cursorn einblenden/ausblenden*).
  Mit nur einem Cursor fehlt das Kästchen. Jeder Plotbereich klappt für sich auf. Gerechnet wird über alle
  gemessenen Punkte im Intervall (einschließlich der Punkte genau am Cursor), nicht über die
  ausgedünnten Zeichenpunkte – live, angehalten (bis zum Anhaltezeitpunkt) und bei einer
  geladenen Aufzeichnung. Enums und Texttabellen zeigen Min/Max als „Text (Wert)“ und keinen
  Mittelwert, Schalter (bool, 1-Bit-Bitfeld) statt des Mittelwerts den Anteil „ein“
  (`25 % ein`); bei beiden steht unter *Δy/Δt* „–“, ebenso bei Δt = 0. Liegt kein Punkt
  zwischen den Cursorn, steht „–“.
  **Nachkommastellen**: je Zeile gleich viele für alle Zahlen (C1, C2, Δy, Δy/Δt, Min, Max,
  Ø), nach dem Wertebereich zwischen den Cursorn (Max − Min, mit einem Cursor der Betrag):
  ab 100 keine, ab 10 eine, ab 1 zwei, darunter drei; z. B. Drehzahl 800–2500 → `1650`,
  Spannung 12,1–13,9 → `12.95`; ändert sich ein großer Wert kaum (Spanne unter 0,001),
  drei Stellen. Ganzzahlen, Schalter und Enums ohne Nachkommastellen (Ø und Δy/Δt bekommen
  dort eigene Stellen nach derselben Regel, z. B. `0.667 /s`), sehr kleine Werte (unter
  0,001) mit drei gültigen Ziffern.
  Die Cursor sind in der Schriftfarbe gezeichnet (C1 gestrichelt, C2 Strich-Punkt), damit sie
  sich von keiner Kurve abheben müssen.
- **Legende bzw. Cursorbox verschieben**: Über der Box erscheint der Griff – bei der Legende
  quer mittig auf der Oberkante (**⋯**, die Namen stehen bündig), bei der Cursorbox oben
  links (**⠿**); nur, solange die Maus darüber ist. Daran, an der Oberkante bzw. an der Kopfzeile (Spaltenköpfe, Zeitzeile)
  lässt sich jede Box an eine andere Stelle ihres Bereichs ziehen; Zeilen mit Kurven ziehen
  weiterhin die Kurve. Das geht auch während der laufenden Messung: Die
  Werte in der Box laufen weiter, die Box bleibt unter der Maus. Die Box bleibt immer ganz im Bereich und behält den
  Abstand zur nächsten Ecke, auch wenn der Bereich kleiner wird oder die Box durch Aufklappen
  breiter. Doppelklick auf Griff oder Kopfzeile (oder *Lage zurücksetzen* im Menü) stellt
  wieder auf automatische Platzierung: ohne Cursor oben links, mit Cursor die Ecke, die beim
  Setzen der Cursor am wenigsten Cursorpunkte verdeckt – sie wird nur neu gewählt, wenn
  Cursor dazukommen oder wegfallen, nicht beim Ziehen eines Cursors oder während der Messung.
  Seit 0.4.2 gilt eine verschobene Lage für die Box mit und ohne Cursor, also auch für
  die Legende. Aufgeklappte Bereiche und Positionen gehören zur
  **Messseite** (seit 0.4.2; vorher je Arbeitsplatz): Jede Seite hat ihre eigene Lage, sie wird
  mit *Projekt speichern* gespeichert und gilt für alle, die das Projekt öffnen (auf einer
  geschützten Seite nur zum Ansehen). Nach dem Update übernehmen die Seiten ohne eigene Lage
  die bisher gemerkte, bis das Projekt einmal gespeichert ist.
- **Marker**: **N** setzt einen nummerierten Marker – im Plot (grau gepunktet) und als Kanal
  *Marker* in der Aufzeichnung. Der Zeitpunkt ist der Tastendruck; direkt am Marker öffnet
  sich ein kleines Textfeld: Text tippen, **Enter** übernimmt, **Esc** lässt den Marker ohne
  Text (nur mit Nummer), ein Klick woanders übernimmt ebenfalls; N im noch leeren Feld setzt
  gleich den nächsten Marker (schnell N, N, N). Messung, Plot und
  Aufzeichnung laufen währenddessen weiter. **Doppelklick auf einen Marker** (Linie oder
  Beschriftung) ändert den Text später; solange dieselbe Aufzeichnung läuft, landet die
  Änderung auch in der Datei. In der MF4 stehen die Marker als Ereignisse (Name „M3 Text“,
  Kommentar = Text), wie sie MF4-Werkzeuge (z. B. asammdf) anzeigen; in der CSV stehen alle Marker
  als Zeilen `# Marker;Zeit [s];Name;Text` am Dateiende, sobald einer davon Text hat (ohne
  Markertext nur die Nummern im Kanal *Marker*, Dateiformat wie bisher; beim Einlesen mit eigenen
  Skripten `#`-Zeilen als Kommentar überspringen, z. B. pandas `comment='#'`). Beim *Ansehen* einer Aufzeichnung erscheinen
  sie wieder im Plot (dort nur lesbar). *Überlast* und *Verlust* (DAQ) erscheinen als orange
  gepunktete Linie. Liegen Marker dicht, stehen ihre Beschriftungen in bis zu vier Reihen;
  was dann nicht mehr passt, wird mit „…“ gekürzt (voller Text im Tooltip, beim Hineinzoomen
  wieder ganz). **Umschalt+N** (oder der Marker-Umschalter in der Titelleiste) blendet alle
  Marker samt Überlast/Verlust aus und wieder ein – nur die Ansicht, die Aufzeichnung bleibt,
  wie sie ist; **N** blendet sie wieder ein.
- **Stufenspur**: Ganzzahlen, Schalter (bool, 1-Bit-Bitfelder) und Enums werden als Stufen
  gezeichnet – der Wert gilt bis zum nächsten Messpunkt, schräge Zwischenwerte, die es nie
  gab, entstehen so nicht. Das richtet sich nach dem Datentyp aus ELF bzw. DBC, einen Schalter
  je Kurve gibt es nicht. Als Linie bleiben Kommazahlen und umgerechnete Werte (A2L-Formel bei
  physikalischer Anzeige, DBC-Signale mit Faktor oder Offset, außer Schaltern und
  Wertetabellen). Zwischen zwei Messpunkten steht der zuletzt gemessene Wert, auch in der
  Cursorbox. Ändert sich ein Wert so oft, dass mehrere Wechsel auf ein Pixel fallen (z. B. ein
  ADC-Rohwert), zeichnet der Plot je Pixelspalte Minimum und Maximum wie bei einer Linie –
  Spitzen bleiben sichtbar. Beim *Ansehen* einer Aufzeichnung gilt die Einstellung der
  aktuellen Messseite (Kanäle, die nicht auf der Seite stehen, bleiben Linien).
- **Kurvenfarben**: im hellen Design gedämpfte, tiefe Farben, im dunklen Design leuchtende
  Neonfarben – je Platz dieselbe Farbfamilie (Cyan/Petrol, Gelb/Ocker, Pink/Himbeere,
  Violett …). Sie unterscheiden sich auch bei Farbfehlsichtigkeit; die ersten vier
  erinnern an keine Zustandsfarbe (Rot, Grün, Orange).
- **Feste Farbe je Variable**: Eine Variable behält ihre Farbe, solange sie auf der
  Messseite steht – auch wenn andere Kurven dazukommen, wegfallen oder sie den Bereich
  wechselt; die Seite speichert sie mit. Eine neue Kurve bekommt eine noch freie Farbe, die
  sich im selben Plotbereich am deutlichsten von den vorhandenen abhebt.
- **Tabelle und Plot gekoppelt**: Fährt die Maus über eine Zeile, tritt ihre Kurve nach vorn
  und die übrigen werden blasser. Fährt sie über eine Kurve, wird deren Zeile in allen
  Tabellen der Seite getönt (ohne Auswahl, ohne Scrollen). Alle Variablennamen beginnen an
  derselben Kante, auch die ohne Kurve.
- Die ganze Messung bleibt im Plot (bis ca. 25 Mio. Messpunkte). Jede Spitze bleibt
  sichtbar; beim Hineinzoomen erscheinen die echten Messpunkte (**P**).
- **Symbole in der Titelleiste des Plots**: Anhalten/Live folgen, Plot leeren, dann
  die Umschalter Legende (mit und ohne Cursor dieselbe Box), Messpunkte (**P**), Marker (**Umschalt+N**) und Raster (**G**) – eingeschaltet
  hinterlegt, wie die Ansicht-Umschalter der Messtabelle.

---

## 9. Aufzeichnen und Aufzeichnungen ansehen

- **M** (oder der Knopf mit rotem Punkt) startet/stoppt die Aufzeichnung – ohne Nachfrage,
  bei Bedarf wird erst verbunden. Datei: `Messung_JJJJMMTT_hhmmss.mf4` im Ablageordner
  (Standard: `Messungen\` im Projektordner).
- Format unter *Messung → Aufzeichnungsformat*: **MF4** (MDF4, CANape/asammdf; jedes
  Signal mit seinen echten Zeitpunkten) oder **CSV** (`;`-getrennt). Signale ohne einen
  einzigen Messpunkt (etwa der Kanal `Marker`, wenn kein Marker gesetzt wurde) stehen
  nicht in der MF4-Datei. Die Zeit je Signal läuft nie rückwärts: Korrigiert QuickXCP den
  DAQ-Zeitbezug während der Messung nach, bekommt ein früher liegender Messpunkt die Zeit
  des vorigen.
- *Messung → Aufzeichnen unter …* fragt nach Name und Ort; *Ablageordner …* ändert den
  Standardordner, *Ablageordner öffnen* (**Strg+Umschalt+O**) zeigt ihn im Explorer. Geschrieben wird **MDF 4** immer mit der Endung **`.mf4`**. Die Endung
  `.mdf` steht für MDF 3 (CANape würde die Datei als MDF 3 lesen); wer sie eintippt, bekommt
  stattdessen `.mf4`, das Log sagt es. Zum *Ansehen* öffnet QuickXCP auch `.mdf`-Dateien,
  sofern sie MDF 4 enthalten.
- **Aufzeichnen vergessen?** *Messung → Plotverlauf als Aufzeichnung speichern*
  (**Umschalt+M**, auch im Rechtsklickmenü des Plots) speichert alles, was der Plot seit dem
  Messstart hält, als Aufzeichnung – Format, Ablageordner und Dateiname wie bei M, mit Markern,
  ohne Nachfrage. Das geht während der Messung (sie läuft weiter) und nach dem Stoppen bis zum
  nächsten Messstart (F9), *Leeren* (L) oder Wechsel der Messseite. Enthalten sind nur Signale,
  die im Plot liegen (auch in ausgeblendeten Plotbereichen); Signale nur in der Tabelle nennt
  das Log. Ist der Plotspeicher voll (rund 25 Mio. Messpunkte über alle Signale), fehlt der
  Anfang – auch das sagt das Log. Nach einer Messung ab 30 s ohne Aufzeichnung erinnert eine
  Logzeile mit Link *Plotverlauf speichern* daran. Gesperrt ist es, wo die Lizenz das
  Aufzeichnen sperrt.
- **Absturzsicher**: Während der Aufzeichnung liegen die Messdaten in einem Arbeitsordner
  (`%LOCALAPPDATA%\QuickXCP\recording\`). Beim Stoppen entsteht zuerst `Name.mf4.part`, die
  erst nach vollständigem Schreiben in `Name.mf4` umbenannt wird – eine halbe Datei trägt
  nie den endgültigen Namen. Scheitert das Schreiben (Datenträger voll, Ordner gesperrt),
  bleiben die Messdaten erhalten.
- **Wiederherstellen**: Endete QuickXCP während einer Aufzeichnung (Absturz, Strom weg) oder
  konnte die Datei nicht geschrieben werden, fragt der nächste Start nach – mit Dateiname,
  Startzeit und Größe:
  - *Wiederherstellen* schreibt die Datei in den ursprünglichen Aufzeichnungsordner (gibt es
    den nicht mehr, in den aktuellen; ist der Name belegt, mit `_2`, `_3` …).
  - *Verwerfen* löscht die Messdaten endgültig.
  - *Später* (auch Esc) lässt sie liegen und fragt beim nächsten Start wieder – ein
    versehentlicher Klick kostet so keine Messung.
  Laufende Aufzeichnungen eines zweiten QuickXCP-Fensters werden dabei nie angeboten.
- **Ansehen**: *Datei → Aufzeichnung anzeigen …* (Strg+M) oder Datei ins Fenster ziehen.
  Auch fremde MF4- und CSV-Dateien (CSV: erste Spalte Zeit in s, Einheit aus
  `Name [Einheit]`). Cursor und Zoom wie live; F9 kehrt zur Live-Messung zurück. Marker
  mit Text aus der Datei (auch Ereignisse/Marker anderer MF4-Werkzeuge) stehen im Plot.
- **Kopf der Datei**: Beschreibung der Messseite (siehe *Beschreibung* in Kapitel 7),
  QuickXCP-Version, ELF und Versionsangaben des Steuergeräts (siehe *Versionsangaben* in Kapitel 6) stehen im
  Dateikommentar (MF4) bzw. in den `#`-Zeilen am Anfang (CSV).
- Optional *Messung → ECU-Zeitstempel verwenden*, wenn die A2L DAQ-Zeitstempel vorsieht.
- **Lange Messungen**: Im Simulator getestet sind 8 Stunden am Stück mit 5 Signalen auf
  einem 1-ms-Event, Plot und MF4-Aufzeichnung (CAN-Trace geschlossen; rund 26 Mio.
  Abtastungen je Signal, MF4 gut 2 GB). Alles Gesendete kam an, nichts wurde verworfen, die
  Datei war vollständig; der Speicherbedarf blieb nach dem Füllen der Plot-Puffer bei etwa
  1,3 GB. Die Anzeige kann zwischendurch kurz stehen (meist unter 0,2 s, selten bis etwa
  0,6 s). Verwirft QuickXCP dabei Messwerte, sagt es das Log („DAQ-Werte verworfen“, siehe
  *Messen*). Ein gleich langer Lauf am Steuergerät steht noch aus.

---

## 10. Parameter schreiben

Schreiben ist nach jedem Start **gesperrt** und lässt sich erst **mit Verbindung** freigeben
(nach dem ELF-Abgleich). Trennen, ein Verbindungsverlust oder ein nicht passendes ELF sperren
es automatisch wieder.

1. *Messung → Schreiben freigeben / sperren* (**Strg+Umschalt+W**). Das gibt ohne Rückfrage frei; das
   Log sagt, was das heißt (nur RAM, Flash gesperrt). Nur wenn das ELF laut Abgleich nicht
   zum Steuergerät passt, fragt QuickXCP vorher nach.
2. In der Spalte *Neuer Wert* tippen (oder **F2**), **Enter** schreibt. Die Spalte zeigt die
   Spaltensatz *Parametrieren* (Ansichtsknopf im Tabellentitel oder Rechtsklick auf den
   Spaltenkopf); ist sie ausgeblendet, schaltet **F2** die Tabelle dorthin um. Bei Enum-Variablen
   und A2L-Texttabellen öffnet sich eine **Auswahlliste** „Name (Zahl)“ mit dem aktuellen
   Wert vorausgewählt; Tippen filtert, ein Klick auf einen Eintrag schreibt sofort. Eine
   freie Zahl geht weiterhin – ist sie kein definierter Wert, fragt QuickXCP nach.
   **Schrittweise mit − / +**: In der Zeile unter der Maus bzw. in markierten Zeilen zeigt
   *Neuer Wert* zwei Knöpfe (nur mit Schreibfreigabe), dazu **Strg+↑ / Strg+↓**. Umschalt
   = ×10, Strg = ÷10 (Maus). Ohne Einstellung ist der Schritt automatisch: Ganzzahl 1,
   Gleitkomma die letzte Stelle des Werts (12,5 → 0,1), mit A2L-Umrechnung eine
   Stufe der Umrechnung, Enum/Texttabelle/Ja-Nein der nächste Wert. Rechtsklick auf − / +
   oder *Kontextmenü → Wert → Schrittweite …* stellt ihn je Variable ein (gespeichert in
   der Seite). Wer viele Parameter einstellt, blendet die Spalte **Schritt** ein
   (Rechtsklick auf den Spaltenkopf → *Spalten für „…“*): grau und kursiv = automatisch, eintippen setzt einen
   eigenen, leer lassen = wieder automatisch. Ohne Schreibfreigabe zeigt
   der Spaltenkopf *Neuer Wert* ein Schloss und die Zellen öffnen kein Eingabefeld. Schnelle Klicks werden gesammelt und nach 0,3 s Ruhe einmal geschrieben;
   an den Grenzen (*min*/*max*, Typbereich) bleibt ± stehen – darüber hinaus nur per
   Eintippen mit Rückfrage. Jeder Schritt läuft über denselben Weg wie das Eintippen
   (Prüfung, Rücklesen, Schreib-Log).
3. QuickXCP prüft vorher: nur skalare Werte, nur Adressen, die laut Geräteprofil im
   **RAM** liegen; Flash, Peripherie und unbekannte Bereiche sind gesperrt. Warnungen
   bei Werten außerhalb `min`/`max`, 64-Bit-Werten (nicht atomar) und Bitfeldern.
4. Nach dem Schreiben wird zurückgelesen; jeder Schreibvorgang landet im **Schreib-Log**
   (*Kalibrierung → Ordner mit Schreib-Log öffnen*, Datei `write_log.csv`).
   Ist `write_log.csv` in einem anderen Programm geöffnet (z. B. Excel), wird nicht
   geschrieben – Datei schließen und erneut schreiben.
5. **Haltecheck**: 300 ms nach dem Schreiben liest QuickXCP den Wert im Hintergrund noch
   einmal. Hat das Steuergerät ihn inzwischen selbst überschrieben, steht im Log (orange)
   „ÜBERSCHRIEBEN *Variable*: *geschrieben* -> *gelesen* nach 300 ms – das Steuergerät setzt
   den Wert selbst (Eingang?) …“, die Zeile bekommt ein ⚠ mit Hinweis im Tooltip, und das
   Schreib-Log einen Eintrag mit `ÜBERSCHRIEBEN` in der Spalte *OK*. Es gibt keinen
   Dialog; Messung und DAQ laufen weiter. Das gilt für jeden Schreibweg: Messtabelle, ± ,
   Konsole (`write`), VS-Code-Erweiterung und Parametersatz (dort gebündelt, siehe unten).
   Ein erneutes Schreiben derselben Variable nimmt das ⚠ wieder weg. Typische Ursache: Die
   Variable ist ein **Eingang** oder ein Zwischenwert, den das Programm jeden Zyklus neu
   berechnet – siehe [Betriebszustände stimulieren](#betriebszustände-stimulieren).
   Ein Zähler, den das Steuergerät herunterzählt (Selbstrückfall wie `ovr_speed_ticks`), gilt
   nicht als überschrieben: Ist ein ganzzahliger Wert kleiner geworden, liest QuickXCP 100 ms
   später noch einmal und meldet nichts, wenn er im selben Tempo weiter gesunken ist. Läuft
   der Zähler erst los, wenn danach der Schalter geschrieben wird (`ovr_speed_ticks`, dann
   `ovr_speed_on=1`), sinkt er beim zweiten Lesen schneller – dann liest QuickXCP ein drittes
   Mal und meldet nichts, wenn er nun gleichmäßig weiterläuft. Ein Eingang springt dagegen
   erst auf seinen eigenen Wert – das wird gemeldet, ebenso jeder Gleitkommawert.

### Betriebszustände stimulieren

Wer einen Betriebszustand nachstellen will (Sensorwert, Schalterstellung, Zustand einer
Ablaufsteuerung), schreibt oft auf eine Variable, die das Steuergerät selbst jeden Zyklus
neu setzt. Der Wert wirkt dann höchstens einen Zyklus lang – der Haltecheck meldet das.
Abhilfe schafft ein **Override-Schalter** im eigenen Steuergeräte-Code:

```c
volatile uint8  ovr_speed_on;     /* Schalter: 1 = Vorgabewert verwenden */
volatile float  ovr_speed_val;    /* Vorgabewert */
volatile uint16 ovr_speed_ticks;  /* Selbstrückfall: so viele Zyklen, dann aus */

speed = read_speed_sensor();
if (ovr_speed_on) {
    speed = ovr_speed_val;
    if (ovr_speed_ticks == 0 || --ovr_speed_ticks == 0) ovr_speed_on = 0;
}
```

Geschrieben werden dann `ovr_speed_val`, `ovr_speed_ticks` und zuletzt `ovr_speed_on` – das
sind Parameter im RAM, die das Programm nicht selbst überschreibt. In einem Ablauf (`run`) gehört
`write ovr_speed_on=0` in den Aufräumteil nach `cleanup`, dann ist der Schalter auch nach
`stop` oder einem Fehler sofort wieder aus. Der **Selbstrückfall**
sorgt dafür, dass das Steuergerät nach Ablauf (oder nach einem Neustart: RAM-Wert 0) wieder
mit dem echten Eingang arbeitet. Solche Schalter gehören hinter einen Build-Schalter, der in
Serien-Software aus ist. Ein KI-Assistent (z. B. Claude Code im Firmware-Projekt) kann sie
auf Wunsch einbauen; ob und wo, entscheidet der Anwender.

Im Simulator ausprobieren: Das **Demo-Projekt** hat genau diesen Schalter. `g_speed_kmh` setzt
der Simulator alle 10 ms selbst (`write g_speed_kmh=120` meldet „ÜBERSCHRIEBEN“), mit
`ovr_speed_on`, `ovr_speed_val` und `ovr_speed_ticks` übernimmt er den Vorgabewert. Davon hängen
`g_gear` (Gang 1 … 6) und `g_overspeed_warn` (über `cal_overspeed_kmh`, Hysterese 2 km/h) ab.
Seite *Fahrzeug*, Ablauf `ablauf_demo.txt` und Testplan `testplan_demo.md` liegen im
Demo-Ordner, dazu das Inbetriebnahme-Beispiel `inbetriebnahme.txt`.
Außerdem: *Steuergerät → Simulator-Szenario → Eingang überschreibt
geschriebenen Wert* – dann setzt der Simulator `g_motor.mode` 100 ms nach jedem Schreiben
zurück auf 0; `cal_gain` bleibt stehen.

Es gibt keine Seitenumschaltung (Referenz-/Arbeitsseite): geschrieben wird direkt in den
RAM, nach einem Neustart des Steuergeräts gelten wieder die Werte aus dem Flash.

### Parametersatz schreiben (DCM/CSV)

*Kalibrierung → Parametersatz schreiben …* lädt eine Datei mit vielen Werten auf einmal und
vergleicht sie mit dem Steuergerät. **Auch hier gilt: nur RAM, keine Seitenumschaltung –
die Werte gehen beim Neustart verloren.** Einen EPROM-/Flash-Datensatz dauerhaft
einspielen kann QuickXCP nicht (das wäre Flashen).

**Formate** (Werte immer *physikalisch*, also wie angezeigt; ohne A2L als Rohwerte):

- **DCM** (DAMOS-Format aus INCA, CANape, MATLAB): `FESTWERT` (Zahl oder Text einer
  Texttabelle, z. B. `TEXT "EIN"`) und `FESTWERTEBLOCK` (Array). `KENNLINIE`, `KENNFELD`,
  Stützstellen und `TEXTSTRING` erscheinen als „nicht unterstützt“ und werden nie geschrieben.
- **CSV**: `Name;Wert;Einheit;Kommentar` (Kopfzeile optional, Dezimalpunkt oder -komma);
  ein Array als Werte mit Leerzeichen, oder einzelne Elemente `g_tab[3]`.

```
FESTWERT cal_gain
   EINHEIT_W "-"
   WERT 1.5
END
```

**Ablauf:**

1. Verbinden (Schreiben muss dafür noch nicht freigegeben sein).
2. Datei wählen. Namen werden über das ELF aufgelöst (A2L-Namen und `SYMBOL_LINK` gehen
   auch), Werte mit der A2L-Umrechnung in Rohwerte umgerechnet.
3. Die **Vergleichstabelle** zeigt je Parameter Datei, Steuergerät, Einheit und Status:
   *gleich*, *abweichend*, *nicht im ELF*, *gesperrt* (Flash, Peripherie, außerhalb der
   Speicherkarte), *nicht unterstützt*, *Fehler* (z. B. falsche Anzahl, Wert passt nicht in
   den Typ). Vorausgewählt sind die abweichenden, schreibbaren Werte. Ein Klick auf einen
   Spaltenkopf **sortiert** (Zahlen als Zahlen; Häkchenspalte: Ausgewählte zuerst), an den
   Kanten der Kopfzeile lassen sich die **Spaltenbreiten ziehen**. Lange Namen sind rechts
   gekürzt, der Tooltip zeigt sie ganz; wird die Schublade breiter, wächst die Namensspalte mit.
4. Werte **außerhalb der A2L-Grenzen** (LOWER/UPPER_LIMIT) sind rot und nicht
   vorausgewählt; sie werden nur geschrieben, wenn man sie ausdrücklich anhakt.
5. *Ausgewählte schreiben …* – nur mit *Schreiben freigeben* (Strg+Umschalt+W). Eine Rückfrage nennt
   die Anzahl der Werte und den Hinweis auf den Neustart.
6. Vorher speichert QuickXCP automatisch eine **Sicherung** der aktuellen Werte
   (`%APPDATA%\QuickXCP\Kalibrierung\Sicherung_<Datum>_<Zeit>.dcm`). Dann wird Wert für Wert
   geschrieben, zurückgelesen und ins **Schreib-Log** eingetragen. Beim ersten harten Fehler
   bricht der Vorgang ab; die übrigen Zeilen stehen auf *nicht geschrieben*.
7. 300 ms nach dem letzten Wert liest der **Haltecheck** alle geschriebenen Werte auf einmal
   nach (benachbarte Adressen in einem Block). Was das Steuergerät überschrieben hat, steht
   in der Tabelle auf *vom Steuergerät überschrieben* (orange) und im Log; mehr als acht
   Werte fasst das Log zu „… und N weitere“ zusammen.

*Kalibrierung → Sicherung zurückschreiben …* öffnet den Sicherungsordner und führt durch
denselben Dialog – so lässt sich ein Parametersatz rückgängig machen.

*Kalibrierung → Parametersatz aus Steuergerät speichern …* liest alle Kenngrößen der A2L
(CHARACTERISTIC VALUE/VAL_BLK) oder die Variablen der aktuellen Messseite und speichert sie
als DCM oder CSV.

---

## 11. Tastenkürzel und Maus

Die vollständige, immer aktuelle Liste zeigt **F1** (*Hilfe → Tastenkürzel und Maus*) als
Seite der Schublade links, nach Menüs, Fenster, Tabelle und Mausbereichen gegliedert. Das
Suchfeld oben hat sofort den Fokus und filtert über Taste, Funktion und Gruppe (z. B.
„marker“); **↓** springt in die Liste, **↑** in der obersten Zeile zurück. **Esc** leert erst
die Suche, ein weiteres Esc oder ein zweites **F1** schließt die Seite. Die Liste sperrt keine
Kürzel: F9, N usw. wirken weiter, man kann nachschlagen und gleich ausprobieren. Ist gerade
eine Dialogseite wie *Neues Projekt* offen, bleibt sie mit ihren Eingaben stehen (Hinweis in
der Statusleiste); *Busse & Datenbanken* wird gewechselt. Mehr als zwei Tastenfolgen für eine
Funktion stehen im Tooltip der Zeile.
Einzeltasten wirken nicht, während in einem Eingabefeld getippt wird.

| Taste | Funktion |
|---|---|
| **F9 / Esc Esc** | Messung starten / stoppen und trennen (Esc zweimal innerhalb 1,5 s) |
| **M** | Aufzeichnung starten/stoppen |
| **Umschalt+M** | Plotverlauf nachträglich als Aufzeichnung speichern |
| **N** | Marker setzen (Textfeld am Marker: Enter übernimmt, Esc ohne Text) |
| **Umschalt+N** | Marker im Plot ein-/ausblenden (samt Überlast/Verlust) |
| **Strg+P** | Befehle und Variablen suchen (Befehlspalette) |
| **Strg+F** | Variablensuche |
| **Strg+B** | Variablenbaum ein/aus |
| **Tab / ↓**, dann **Enter** | Variablenbaum: vom Suchfeld in die Trefferliste, Markierte in die Tabelle (Esc zurück ins Suchfeld, während der Messung Umschalt+Tab); **Tab** danach: zur Zeile in der Tabelle |
| **Strg+Umschalt+M / Strg+Umschalt+P / Strg+J** | Messtabellen / Plot / Log ein/aus (eingeblendet: Fokus hinein) |
| **Strg+1 … Strg+5** | Gehe zu Variablen (Suchfeld) / Messtabelle / Plot / Konsole (Eingabezeile) / CAN-Trace – blendet bei Bedarf ein; Strg+2 erneut: nächste Messtabelle |
| **Tab / Umschalt+Tab** | zwischen Suchfeld, Variablenbaum, Messtabelle … weiter; in der Tabelle wandern die Pfeiltasten |
| **Strg+N / Strg+O** | neues Projekt / Projekt öffnen |
| **Strg+S / Strg+Umschalt+S** | Projekt speichern / speichern unter |
| **Strg+E** | ELF öffnen |
| **Strg+M** | Aufzeichnung (MF4/CSV) anzeigen |
| **Strg+Umschalt+O** | Ablageordner der Aufzeichnungen im Explorer öffnen |
| **Strg+T** | neue Messseite |
| **Strg+Tab / Strg+Umschalt+Tab** | nächste / vorige Messseite |
| **Strg+Umschalt+L** | Liste aller Messseiten (suchen, ausblenden, sortieren, gruppieren) |
| **Strg+Z / Strg+Y** | rückgängig / wiederholen – alles, was das Projekt ändert (Abschnitt 7) |
| **Strg+Umschalt+W** | Schreiben freigeben / sperren |
| **F2** | neuen Wert für die markierte Variable eingeben; auf einem Messseiten-Reiter (anklicken): Seite umbenennen, dort wechseln **←/→** die Seite; auf einem Messtabellen-Reiter: Tabelle umbenennen |
| **Entf / Rücktaste** | markierte Variablen aus der aktiven Messtabelle entfernen |
| **Strg+Umschalt+T** | neue Messtabelle auf der aktiven Seite |
| **Strg+Umschalt+B** | CAN-Trace ein/aus |
| **F3** | Schublade *Busse & Datenbanken* öffnen / schließen (im CAN-Trace: weitersuchen) |
| **Alt+↑ / Alt+↓** | Zeile verschieben |
| **Strg+↑ / Strg+↓** | Wert der markierten Variablen einen Schritt ändern (mit Umschalt ×10; nur mit Schreibfreigabe) |
| **Klick auf Spaltenkopf** | Messtabelle danach sortieren (nochmal: absteigend) |
| **1–9 / 0** | markierte Variablen in Plotbereich P1–P9 / aus dem Plot |
| **Strg+Umschalt+1…9** | Plotbereich P1–P9 aus-/einblenden |
| **H / D / B** | Anzeige Hex / Dezimal / Binär |
| **F5 / Leertaste** | Plot: live folgen / anhalten |
| **F** | Plot: ganze Messung |
| **Y** | Plot: Y-Achsen anpassen |
| **+ / −** | Zeitfenster halbieren / verdoppeln |
| **Strg++ / Strg+−** | Plot angewählt: Y-Achsen strecken / stauchen; Messtabelle angewählt: Schrift- und Zeilengröße größer / kleiner; Log, Variablenbaum oder Beschreibung angewählt: Schrift größer / kleiner |
| **← → ↑ ↓** | Plot verschieben (nach Klick in den Plot) |
| **, / .** | Cursor 1 / Cursor 2 |
| **Umschalt+← / →** | Plot angeklickt: aktiven Cursor zum vorigen / nächsten Messpunkt (mit Strg: große Schritte); ohne Cursor setzt es Cursor 1 |
| **L / G / P** | Plot leeren / Raster / Messpunkte |
| **Strg+K / Strg+Umschalt+K** | Mini-Kurven in Tabelle / Anzeige |
| **Strg+Umschalt+A** | Tabelle ↔ große Anzeige |
| **Strg+0**, Strg+Mausrad | Zeilengröße der Tabelle (Strg+0 = Standard); im Variablenbaum und in der Beschreibung die Schriftgröße |
| **Strg+Umschalt+C** | Spaltenbreiten aller Messtabellen wieder automatisch (von Hand gezogene vergessen); im CAN-Trace die des Trace |
| **F11 / Umschalt+F11** | Bereich maximieren / Vollbild |
| **Strg+Umschalt+F** | An Bildschirm einpassen (Messtabellen in Reihen, reicht die Höhe nicht, als Reiter stapeln; Fenster auf den Monitor) |
| **Alt+1 … Alt+4** | Layout-Vorlage: 1 Standard, 2 drei Spalten, 3 Plot breit, 4 Plot groß |
| **Strg+,** | Einstellungen (Sprache, Design, automatisch speichern, Updates …) öffnen/schließen |
| **Strg+D** | dunkles Design (beim allerersten Start wie in Windows eingestellt) |
| **F1** | alle Tastenkürzel (Schublade mit Suche; nochmals F1 schließt) |
| **Enter / Esc / Tab** | in Rückfragen: gefüllter Knopf / Abbrechen / nächster Knopf |

Rückfragen und Meldungen nach einer Aktion erscheinen als Karte mitten im Fenster, das
dahinter abgedunkelt ist. Der gefüllte Knopf steht rechts und gilt für **Enter**; bei
riskanten Fragen (Löschen, Schreiben) ist das die sichere Wahl. Solange die Karte offen ist,
wirken die übrigen Tastenkürzel (F9, Strg+S …) nicht. Meldungen, die von selbst kommen (z. B.
„ELF passt nicht zum Steuergerät“), liegen oben ohne Abdunkelung: Messen und Stoppen bleiben
bedienbar. Kurze Eingaben (Name einer Messseite oder Messtabelle, Auswahl des Geräteprofils,
der DBC-Zuordnung oder der Werte zum Speichern) sind dieselbe Karte mit Eingabefeld bzw. Liste:
Pfeiltasten wählen, **Enter** übernimmt, **Esc** bricht ab.

Die größeren Dialoge erscheinen als **Schublade links** im Hauptfenster, wie *Busse &
Datenbanken* (siehe dort): *Neues Projekt*, *Neues Geräteprofil*, *XCP-CAN-IDs* und
*Parametersatz schreiben*. Messtabelle und Plot bleiben daneben sichtbar; **Esc** und ×
brechen ab. *Neues Projekt* und *Neues Geräteprofil* gelten erst mit **Anlegen**, die
CAN-IDs mit *OK*. Es ist immer nur eine Seite offen. Wie *Busse & Datenbanken* schließt sie
auch bei Seitenwechsel (nur die *Beschreibung* bleibt dabei offen), Layout-Vorlage, Projektwechsel und **Strg+B** – bei diesen Seiten gilt
das als **Abbrechen**, Eingaben gehen verloren. *XCP-CAN-IDs* schließt sich, sobald eine
Messung startet; *Parametersatz schreiben* beim Trennen und wenn ELF oder A2L neu geladen
werden (dann neu öffnen, damit die Adressen stimmen).

| Maus | Funktion |
|---|---|
| Klick in den Plot | Cursor setzen |
| links ziehen / Mitte ziehen / rechts ziehen | Zoom-Rechteck / verschieben / strecken |
| Mausrad im Plot | zoomen (über einer Achse nur diese) |
| Doppelklick im Variablenbaum | Variable in die Tabelle |
| Variable auf einen Plotbereich ziehen | in Tabelle und diesen Plotbereich |
| Zeile der Legende ziehen | auf anderen Plotbereich = verschieben, auf den Papierkorb = aus dem Plot |
| Klick auf Namen in der Legende | Kurve für Cursor und Messtabelle wählen |
| Ziehen am Griff ⠿ (erscheint über der Box) bzw. an der Kopfzeile | Legende/Cursorbox verschieben (Doppelklick: wieder automatisch) |
| **+** / **−** oben links in der Box neben dem Griff (zwei Cursor) oder Rechtsklick auf die Box | Δy/Δt, Min, Max, Ø zwischen den Cursorn ein-/ausblenden |
| Klick auf Farbstrich in der Legende | Kurve aus- / einblenden |
| Rechtsklick in der Legende | aus dem Plot entfernen / in anderen Bereich, Statistik, Lage zurücksetzen, Legende ausblenden |
| Datei ins Fenster ziehen | ELF, A2L, Aufzeichnung, Messseite oder Projekt öffnen |
| Titel eines Bereichs ziehen / doppelklicken | andocken / maximieren |
| Reiter eines Bereichs herausziehen / Rechtsklick → *aus Reitergruppe lösen* | aus der Reitergruppe lösen |
| Klick auf den Titel einer Messtabelle | umbenennen (Enter übernimmt, Esc bricht ab) |
| Doppelklick auf den Reiter einer Messtabelle | umbenennen |
| Rechtsklick auf Titel/Reiter einer Messtabelle | Ansicht (Spaltensatz/Anzeige), Namen, Spaltenköpfe, Anordnung; am Titel *Fenster* |

---

## 12. VS-Code-Erweiterung

Die Erweiterung verbindet **Visual Studio Code** mit einem laufenden QuickXCP: Variablen
direkt aus dem C-Code messen, Live-Werte neben dem Code sehen und Parameter schreiben. Sie
spricht nie selbst mit dem Steuergerät – Verbindung, Schreibsperre, Prüfungen und
Schreib-Log bleiben in QuickXCP.

### Installieren

- **Mit dem QuickXCP-Installer** (empfohlen): Option „Erweiterung für Visual Studio Code
  installieren“ angehakt lassen. Sie erscheint, wenn VS Code installiert ist. Updates von
  QuickXCP aktualisieren die Erweiterung mit.
- **Nachträglich / von Hand**: in einer Eingabeaufforderung

  ```
  code --install-extension "%LOCALAPPDATA%\Programs\QuickXCP\vscode\quickxcp-vscode.vsix" --force
  ```

  oder in VS Code: *Erweiterungen* → *…* → *Aus VSIX installieren …* und die Datei
  `quickxcp-vscode.vsix` wählen (liegt im Programmordner unter `vscode\` und am
  [Release](https://github.com/kaemmers/QuickXCP-releases/releases/latest)).
- VS Code danach neu laden (auch nach jedem Update der Erweiterung: *Entwickler: Fenster neu
  laden*). Für die Erkennung funktionsstatischer Variablen hilft ein
  C/C++-Sprachserver (z. B. die Microsoft-C/C++-Erweiterung).

### Benutzen

QuickXCP muss laufen und das passende ELF geladen haben. Die Statusleiste von VS Code
zeigt, ob QuickXCP läuft, ob das Steuergerät verbunden und ob Schreiben freigegeben ist.

| In einer C/C++-Datei | |
|---|---|
| **In QuickXCP messen** | Rechtsklick auf die Variable oder **Strg+Alt+M** – landet auf der aktuellen Messseite |
| **Abschnitt messen** | Mehrere Zeilen (oder einen Ausdruck wie `a = b + c`) markieren, dann **Strg+Alt+M**: Alle Variablen darin mit fester Adresse (global, `static`) kommen auf die Messseite, lokale Variablen und Typnamen werden übergangen. Das Panel „QuickXCP“ zeigt sie danach als Liste, der Cursor bleibt im Editor |
| **Wert beim Überfahren** | Hover zeigt aktuellen Wert, Typ und Adresse, mit Links zum Messen, Plotten und Schreiben |
| **Live-Werte im Editor** | alles, was gemessen wird, steht am Zeilenende, mit Mini-Verlauf (`▁▂▃▅▇`) |
| **Live-Plot** | Rechtsklick → *Im Live-Plot anzeigen* oder **Strg+Alt+P** – Panel „QuickXCP“ unten mit laufenden Kurven, Min/Max, Zeitfenster 10–120 s; Achse auf glatten Werten, Maus über der Kurve zeigt Zeit und Wert (auch angehalten), jede Karte behält ihre Farbe |
| **Liste** | Im Panel „QuickXCP“ oben links *Karten \| Liste*: Die Liste zeigt alles, was QuickXCP misst, in der Reihenfolge der Messtabelle – Name, Wert, Mini-Verlauf (kurze Spitzen bleiben sichtbar), ✎ zum Schreiben und das Kurvensymbol zum Anheften in die Karten. Klick auf den Namen (oder Enter) springt zur Definition im Code (braucht einen C/C++-Sprachserver). Spalten, Sortieren und Eingabe in der Zeile gibt es bewusst nur in QuickXCP |
| **Wert schreiben** | Rechtsklick → *Wert in QuickXCP schreiben …* oder **Strg+Alt+W** – nur, wenn in QuickXCP freigegeben (Strg+Umschalt+W). QuickXCP fragt bei **jedem** Schreibwunsch aus dem Editor nach (Variable, alter → neuer Wert, Herkunft; vorausgewählt ist *Abbrechen*), danach dieselben Prüfungen wie in QuickXCP |

Erkannt werden Ausdrücke wie `g_motor.speed` oder `arr[3].x`; Zugriffe über Zeiger
(`p->x`) nicht, weil die Adresse erst zur Laufzeit feststeht. Steht der Cursor außerhalb
einer Funktion auf einem einzelnen Struct-Element (etwa in der Typdeklaration im Header),
nehmen Messen, Live-Plot, Entfernen, Lesen und Schreiben den vollen Pfad, wenn das Element
nur in einer Variablen vorkommt (`speed` → `g_motor.speed`); sonst listet QuickXCP die
Kandidaten. Maßgeblich ist der Name, nicht der Typ unter dem Cursor – der volle Pfad steht
deshalb in jeder Meldung und im Schreibdialog. Dafür braucht es einen C/C++-Sprachserver
(ohne ihn ist unklar, ob der Cursor in einer Funktion steht). Der Hover macht das nicht.

**Einstellungen** (VS Code → Einstellungen → „quickxcp“): `inlineValues`, `hover`,
`sparkline`, `sparklineSeconds`, `bridgeFile`.

**Nicht vertraute Ordner:** Im eingeschränkten Modus von VS Code (*Restricted Mode*) läuft die
Erweiterung mit allen Befehlen, denn sie spricht nur mit dem lokalen QuickXCP, und jedes
Schreiben fragt QuickXCP selbst ab. Nur `bridgeFile` wird dort aus den Arbeitsbereich-
Einstellungen des Ordners nicht übernommen, sondern nur aus den Benutzereinstellungen – ein
fremder Ordner kann die Verbindung so nicht auf eine andere `bridge.json` umlenken.

**Verbindung:** QuickXCP öffnet beim Start eine Schnittstelle nur auf `127.0.0.1`
(zufälliger Port, Zugangstoken in `%APPDATA%\QuickXCP\bridge.json`). Mit der
Umgebungsvariable `QUICKXCP_NO_BRIDGE=1` startet QuickXCP ohne diese Schnittstelle.

**Schreiben über die Schnittstelle:** Den Zugangstoken kann jedes Programm lesen, das
unter demselben Benutzer läuft. Deshalb meldet sich jeder Client mit einer Rolle an,
und nur die Rolle *Editor* (die VS-Code-Erweiterung ab 0.2.3) darf Schreibwünsche
schicken; alle anderen dürfen nur lesen und messen. Jeder Schreibwunsch erscheint in
QuickXCP als eigene Rückfrage „Schreibwunsch aus dem Editor“ mit Variable, altem und
neuem Wert und Herkunft; vorausgewählt ist *Abbrechen*. Freigeben kann die Schnittstelle
das Schreiben nie. Mit dem Haken **„Bis zum Trennen nicht mehr fragen“** und *Schreiben*
gehen weitere Schreibwünsche des Editors ohne Rückfrage durch (bei Warnungen wie
Grenzwertverletzungen fragt QuickXCP trotzdem; im Log steht einmal „Schreibwünsche aus
dem Editor bis zum Trennen ohne Rückfrage“). Das gilt nur bis zum Trennen, Sperren oder
erneuten Freigeben, einem Projektwechsel oder Neustart und wird nie gespeichert; danach
fragt QuickXCP wieder. Mit *Abbrechen* zählt der Haken nicht. Wer die Rückfrage nicht möchte: *Messung → Schreibwünsche aus dem
Editor ohne Rückfrage ausführen* (Standard aus, gilt für diesen Arbeitsplatz; bei
Warnungen wie Grenzwertverletzungen fragt QuickXCP trotzdem). Vorsicht: Dann kann jedes
Programm unter Ihrem Benutzer, das `bridge.json` liest (Skript, KI-Assistent), sich als
Editor ausgeben und ohne Rückfrage schreiben, solange Schreiben freigegeben ist. Der
Parameter kommt erst nach der Bestätigung auf die Messseite. Wird während der Rückfrage
gesperrt oder getrennt, schreibt QuickXCP nicht. Eine ältere Erweiterung erhält beim
Schreiben die Meldung, sie zu aktualisieren.

**Messseiten über die Schnittstelle:** Jeder angemeldete Client – auch ohne Rolle *Editor*,
z. B. `quickxcp-cli page --send` – darf eine Messseite übergeben (`page.import`). QuickXCP
prüft sie gegen das geladene ELF und legt sie nur als neue Seite an; ins Steuergerät wird
dabei nie geschrieben, und das Schreiben wird nicht freigegeben.
`files.open` (Doppelklick auf eine `.qxpage`, ab Brückenprotokoll 4) übernimmt Messseiten-Dateien
wie das Ziehen ins Fenster – ohne Prüfung, als neue Seite oder als Wechsel auf die Seite, deren
Datei es ist – und holt das Fenster nach vorn; auch das schreibt nie. Ist die Brücke
abgeschaltet oder die laufende QuickXCP älter, öffnet ein Doppelklick ein zweites Fenster.
`add.many` (Abschnitt messen in VS Code, ab Brückenprotokoll 5) nimmt eine Liste von Ausdrücken
und legt nur die auf die Messseite, die im ELF eine feste Adresse haben – eine `static`-Variable
nur aus der umgebenden Funktion; eine geschützte Seite bleibt unverändert, geschrieben wird nie.
Heißt eine lokale Variable wie eine globale, wird die globale gemessen (ohne Compiler lässt sich
das nicht unterscheiden). Ab Protokoll 5 trägt das Ereignis `values` außerdem die Reihenfolge der
Messtabelle (`order`).

---

## 13. Claude-Skills

Skills bringen dem KI-Assistenten Claude bei, typische Aufgaben rund um QuickXCP zu
erledigen. Sie arbeiten nur mit Dateien (Quellcode, ELF, A2L, Messseiten,
Aufzeichnungen, Parametersätze, Map-Dateien) – sie verbinden sich nie mit dem Steuergerät
und schreiben keine Werte. Parametersätze, die ein Skill vorschlägt, schreibt man selbst in
QuickXCP (*Kalibrierung → Parametersatz schreiben …*).

> **Andere KI-Assistenten** (Copilot, Codex, Cursor …) verstehen diese Skills nicht. Für sie
> einmal je Projekt im Projektordner `quickxcp-cli agents --out AGENTS.md` aufrufen, siehe
> [Andere KI-Assistenten](#andere-ki-assistenten-copilot-codex-cursor-). Claude Code braucht
> das nicht.

| Skill | Wofür |
|---|---|
| `quickxcp` | Grundwissen: holt bei jeder Frage zu QuickXCP das KI-Handbuch der installierten Version (`quickxcp-cli agents`) – Oberfläche, Konsole, `doctor`, Kommandozeile, Regeln |
| `measurement-page` | die passende Messseite zu einem Fehlerbild, einer Funktion, einer Code-Änderung oder einem Testplan bauen |
| `analyze-measurement` | eine Aufzeichnung gegen Testplan oder Fehlervermutung prüfen, jede Aussage mit Beleg |
| `xcp-troubleshooting` | Ursache finden, wenn Verbinden, Messen, DAQ oder Schreiben nicht klappt – aus Log, CAN-Trace und Diagnose |
| `check-parameter-set` | einen Parametersatz (DCM/CSV) vor dem Schreiben gegen ELF, A2L und Geräteprofil prüfen, jeden Befund mit Abhilfe |
| `new-build` | beim Wechsel auf ein neues ELF: was an Messseiten und Parametersätzen anzupassen ist, Korrekturen als neue Dateien |
| `device-profile` | Geräteprofil aus Map-Datei und A2L anlegen, jeden Speicherbereich begründen |
| `test-plan` | Testplan mit messbaren Erwartungen aus einer Änderung, einem Ticket oder einer Vermutung – passend zu `analyze-measurement` |
| `test-run` | einen vorhandenen Testplan (eigen oder fremd, ganz oder einzelne Testfälle) als geführten Ablauf für die Konsole: Stimuli echt/erzeugt festlegen, Overrides, `run`-Datei mit den Testfall-IDs |
| `suggest-calibration` | aus Messung, Code und Ziel begründete Kenngrößen-Änderungen als Parametersatz zum Schreiben in QuickXCP |

> **Vertraulichkeit:** Was Claude liest, geht an den KI-Dienst. In claude.ai werden ELF,
> A2L und Aufzeichnungen dafür hochgeladen; in Claude Code bleiben sie auf dem Rechner
> und Claude sieht nur die Ausgaben der Befehle (Pfade, Kennwerte). Ob und mit welchem
> Konto Firmen- oder Kundendaten verarbeitet werden dürfen, vorher im eigenen Haus klären.

### Messseite erstellen

Ob man einen Fehler eingrenzt, eine Funktion verstehen will oder eine Änderung testet –
man muss wissen, **welche Variablen** man beobachten und verstellen muss. Der Skill
**„measurement-page“** bringt dem KI-Assistenten Claude bei, das zu erledigen:

- nimmt, was gerade bekannt ist: das **Fehlerbild und die Vermutungen**, die man im
  Gespräch mit Claude untersucht, die **Funktion**, um die es geht, eine
  **Code-Änderung** (Diff, Commit, Ticket) oder einen **Testplan** – ein Testplan ist
  nicht nötig,
- sucht die messbaren Größen: **Eingänge**, die die Logik speisen, **Ausgänge, Zustände
  und Fehlerbits**, die das Ergebnis zeigen, und **Parameter**, mit denen man stimuliert;
  beim Fehler eingrenzen den Signalweg Stufe für Stufe und zu jeder Vermutung eine
  Größe, die sie bestätigt oder widerlegt; für lokale Variablen die globale Quelle,
- schlägt die **exakten Pfade im ELF** nach, statt sie zu raten,
- wählt **Polling oder DAQ-Event** (aus der A2L), **Plotbereiche** (Analogwerte, Flags
  und Zustände getrennt), Hex-Anzeige für Bitmasken und `min`/`max` für Parameter,
- schreibt eine importierbare **`.qxpage`**, **prüft** sie gegen ELF und A2L und
  korrigiert, bis keine Fehler mehr kommen,
- liefert eine Tabelle **Variable | Rolle | Warum | Woran man es erkennt** und sagt, was
  nicht messbar ist,
- **ergänzt eine vorhandene Seite**, statt sie neu zu schreiben („da fehlt noch …“). Er
  ändert dann nur die Variablen in der Datei im Projekt, und Anordnung, Spalten und Zoom
  bleiben erhalten. Vorher einmal *Projekt speichern* (Strg+S, auch mit „automatisch
  speichern“), danach Rechtsklick auf den Reiter → *Aus
  Datei neu laden* (ein erneuter Import legt eine zweite Seite an).

Der Skill erstellt nur die Datei – er verbindet sich nie mit dem Steuergerät und schreibt
keine Werte.

### Installieren

Die Skills liegen im Programmordner unter `skills\` (Ordner) und `skills-zip\` (ZIP) sowie
als ZIP am [Release](https://github.com/kaemmers/QuickXCP-releases/releases/latest)
(`measurement-page.zip`, `analyze-measurement.zip`, `xcp-troubleshooting.zip`,
`check-parameter-set.zip`, `new-build.zip`, `device-profile.zip`,
`test-plan.zip`, `test-run.zip`, `suggest-calibration.zip`, `quickxcp.zip`). Die Skills haben englische
Namen (die Anleitungen darin sind deutsch); bis 0.4.2.9 hießen sie `messseite-erstellen`,
`messung-auswerten`, `xcp-fehlersuche`, `parametersatz-pruefen`, `neuer-build`,
`geraeteprofil-erstellen`, `testplan-erstellen` und `kalibrierung-vorschlagen`, davor
`messseite-aus-testplan`. Unveränderte Kopien unter den alten Namen entfernt das Setup in
Claude Code selbst; selbst geänderte bleiben mit einem Hinweis stehen. In claude.ai löscht man
die alten von Hand.

Für Copilot, Codex, Cursor und andere gibt es keine Skills, dafür
`quickxcp-cli agents --out AGENTS.md` im Projektordner (siehe
[Andere KI-Assistenten](#andere-ki-assistenten-copilot-codex-cursor-)).

- **Claude Code**: Das Setup richtet die Skills mit der (vorgewählten) Aufgabe
  *Claude-Skills für Claude Code einrichten* unter `%USERPROFILE%\.claude\skills\` ein (gilt
  für alle Projekte) und hält sie bei jedem Update aktuell, auch beim Update aus QuickXCP
  heraus. Ersetzt werden nur Skill-Ordner, die unverändert aus einer QuickXCP-Auslieferung
  stammen, auch früher von Hand kopierte. Einen Skill, den man selbst angepasst hat, und
  fremde Skills gleichen Namens lässt das Setup stehen. Die neue Fassung legt es nach
  `%USERPROFILE%\.claude\skills\.quickxcp-neu\` und zeigt einen Hinweis (beim Update aus
  QuickXCP heraus beim nächsten Start im Log). Eigene Änderungen
  dann übernehmen und den Ordner ersetzen. Was man in `.quickxcp-neu` bearbeitet, bleibt
  ebenfalls erhalten. Die Deinstallation entfernt nur die Ordner, die das Setup angelegt hat
  und die unverändert sind.

  Skills, die eine neue Version nicht mehr mitbringt (umbenannt oder durch einen anderen
  ersetzt), entfernt das Setup nach derselben Regel: unverändert werden sie gelöscht.
  Geänderte lässt es stehen und nennt sie einmal im Hinweis. Als geändert gilt auch, was man
  ans Ende einer SKILL.md anhängt. Eine ältere QuickXCP-Version setzt neuere Skills nicht
  zurück und entfernt keine, die sie nicht kennt. Von Hand geht dasselbe mit:

  ```powershell
  quickxcp-cli skills install
  ```

  `quickxcp-cli skills` zeigt je Skill, ob er fehlt, aktuell, veraltet oder geändert ist.
  Für ein einzelnes Projekt kann man die Ordner auch nach `.claude\skills\` im Repository
  der Firmware kopieren. Diese Kopie hält das Setup nicht aktuell. Claude benutzt in jedem
  Fall `quickxcp-cli` aus dem Programmordner.

- **claude.ai / Claude Desktop**: *Einstellungen → Fähigkeiten (Skills)* → die ZIP-Dateien
  hochladen. Die ZIPs bringen die Offline-Befehle von QuickXCP mit (`scripts\qx.py`:
  `vars`, `page`, `a2l`, `a2lcheck`, `elfcheck`, `mdf`, `trace`, `params check`, `elfdiff`,
  `profile new`), sodass Claude auch dort Pfade gegen das hochgeladene ELF prüfen,
  Aufzeichnungen auswerten, CAN-Traces dekodieren, Parametersätze prüfen und Builds
  vergleichen kann. Hochgeladene Skills aktualisiert das Setup nicht: nach einem Update
  mit geändertem Skill die ZIP aus `skills-zip\` neu hochladen.

**Veraltete Skills erkennen:** Jeder Skill trägt eine *Skill-Fassung*. Sie ändert sich nur,
wenn sich der Skill ändert, nicht bei jeder neuen Programmversion. `quickxcp-cli --version`
nennt die Programmversion und die Fassungen der mitgelieferten Skills. Claude fragt das beim
ersten Befehl ab und sagt Bescheid, wenn der Skill nicht zum installierten QuickXCP passt.
`quickxcp-cli --version` nennt außerdem den Ordner mit den ZIPs. In claude.ai gibt es kein
`quickxcp-cli`, dort merkt Claude das nur, wenn eine Datei (etwa ein Supportpaket) eine neuere
QuickXCP-Version nennt. Nach einem Update deshalb `quickxcp-cli skills` aufrufen oder die
Fassungen aus `quickxcp-cli --version` mit denen der hochgeladenen Skills vergleichen und
geänderte neu hochladen.

### Anwenden

In Claude Code im Repository der Firmware, z. B. mitten in einer Fehlersuche:

> Mach mir eine Messseite, mit der ich am Fahrzeug sehe, welche der beiden Vermutungen
> stimmt.

oder für einen Test:

> Erstelle mir eine Messseite für den Test von Commit `abc1234`. Testplan liegt in
> `docs/testplan_drehzahl.md`, ELF ist `build/app.elf`, A2L `build/app.a2l`.

Claude erkennt den Skill an solchen Formulierungen automatisch; ausdrücklich geht es mit
`/measurement-page`.

Ergebnis: eine `.qxpage`-Datei plus Begründungstabelle. In QuickXCP die Datei **ins
Fenster ziehen** (oder Rechtsklick auf einen Reiter → *Seite aus Datei hinzufügen …*), F9 – fertig.
Oder ohne Maus: `quickxcp-cli page --send seite.qxpage` übergibt sie an das laufende
QuickXCP (siehe unten).

#### Prüfbefehl (auch ohne Claude nutzbar)

```
quickxcp-cli page firmware.elf seite.qxpage --a2l projekt.a2l --write
```

- meldet unbekannte Pfade mit Vorschlägen („meinten Sie: g_motor.speed …“) und
  Event-Kanäle, die es in der A2L nicht gibt (Exit-Code 1 bei Fehlern),
- `--write`: löst Strukturen und Arrays in ihre Elemente auf, entfernt Doppelte,
  korrigiert ungültige Werte und speichert im Standardformat (`-o` = andere Zieldatei).

#### Messseite an das laufende QuickXCP übergeben

Ist QuickXCP offen, geht die Seite auch direkt hinein; geprüft wird dort mit deren ELF, A2L
und DBC-Dateien:

```
quickxcp-cli page --send seite.qxpage [--dry-run] [--force]
```

Die Seite kommt immer als **neue** Seite hinzu und wird aktiv (gleicher Name → „Name (2)“);
keine offene oder ungespeicherte Seite wird überschrieben, ins Steuergerät wird nie
geschrieben (läuft eine Messung, misst sie mit der neuen Seite weiter – wie beim Ziehen
einer Datei ins Fenster). Mit Fehlern (z. B. unbekannter Pfad) wird sie nicht übernommen,
die Befunde stehen in der Ausgabe; `--force` übernimmt trotzdem, `--dry-run` prüft nur.
Exit-Code 0 übernommen bzw. mit `--dry-run` fehlerfrei, 1 Fehler oder abgelehnt (z. B.
Dialog offen), 2 falsche Angaben, 4 keine laufende QuickXCP.

Im Log von QuickXCP steht „Messseite von außen (…)“ mit der Herkunft. Während einer
Aufzeichnung bleibt die Messseite fest, die Übergabe wird dann abgelehnt. Ohne geladenes
ELF lässt sich die Seite nicht prüfen und wird ebenfalls abgelehnt.

### Messung auswerten

Nach dem Test liegt eine Aufzeichnung vor (`.mf4` oder `.csv`). Der Skill
**„analyze-measurement“** prüft sie gegen den Testplan:

- verschafft sich eine Übersicht (Signale, Takt, Wertebereiche),
- ordnet jedem Testschritt ein Signal und eine Prüfart zu: Zustand wechselt, Grenzwert
  überschritten, Wert nach einem Ereignis, Reaktionszeit, bleibt im Bereich,
- macht die Schritte an den Zeitpunkten fest, zu denen Parameter verstellt wurden,
- liefert je Schritt **bestanden / nicht bestanden / nicht nachweisbar** mit Zeitpunkt
  und Messwert als Beleg, weist auf zu grobe Erfassung hin (Polling-Takt) und sagt,
  welches Signal auf der Messseite fehlt,
- ordnet bei mehreren Aufzeichnungen jede Datei über ihre Marker (Testfall-IDs aus `run`)
  und ihren Kopf den Testfällen zu,
- führt **einen Testbericht je Testplan und Softwarestand** und schreibt ihn mit jeder
  Auswertung fort: je Testfall das neueste Ergebnis mit Beleg und Datei, frühere Durchläufe
  im Verlauf, alle Aufzeichnungen in einer Liste. Der Testplan selbst bleibt unverändert;
  eine Berichtsvorlage des Projekts hat Vorrang,
- schlägt am Ende sprechende Dateinamen vor (`TC_042_TC_045_Warnung_20261216-1830.mf4`) und
  benennt nach **einer** Bestätigung um – nur den Namen, nie den Inhalt,
- macht auf Wunsch **Inventur** eines Ordners voller Aufzeichnungen (Kopf, Marker, Dauer,
  Softwarestand je Datei) – auch ganz ohne Testplan,
- auf Wunsch Diagramme der entscheidenden Abschnitte.

Beispiel: „Werte `Messung_0412.mf4` gegen `docs/testplan_drehzahl.md` aus.“ oder „Was ist
in `D:\Messungen\Dezember` alles drin?“

#### Auswertebefehl (auch ohne Claude nutzbar)

```
quickxcp-cli mdf messung.mf4                          Übersicht aller Signale, Kopf und Marker
quickxcp-cli mdf messung.mf4 state flag --changes     Wertwechsel mit Zeit
quickxcp-cli mdf messung.mf4 --when "speed > 3000"    Abschnitte, in denen das gilt
quickxcp-cli mdf messung.mf4 --at 12.5 30             Werte zu Zeitpunkten
quickxcp-cli mdf messung.mf4 speed --csv auszug.csv   Auswahl als CSV
quickxcp-cli mdf Messungen --when "g_temp > 90"       in welchen Aufzeichnungen des Ordners das gilt
quickxcp-cli mdf "Messungen\**\*Fahrt*.mf4" --when …  dasselbe über ein Muster, ** auch in Unterordnern
```

`--from`/`--to` begrenzen auf ein Zeitfenster (Sekunden ab Aufzeichnungsbeginn).

**Ordner oder Muster** statt einer Datei geht nur mit `--when`. Gelesen werden `*.mf4` und
`*.csv`, bei einem Ordner nur die Dateien direkt darin (nicht `_rejected` o. Ä.). Je Bedingung
steht eine Zeile je Aufzeichnung da, in der sie gilt: Anzahl der Abschnitte, erster Zeitpunkt,
Dauer zusammen. Aufzeichnungen ohne das Signal, mit mehreren passenden Signalen oder nicht
lesbare werden nur gezählt. Das Muster in Anführungszeichen setzen, damit die Konsole es nicht
selbst auflöst. Der Befehl endet auch ohne Treffer mit 0. Einen Tippfehler im Signalnamen zeigt
„N ohne Signal '…'“. `--changes`, `--at`, `--csv` und Signalmuster gelten nur für eine einzelne Datei.

### XCP-Fehlersuche

Verbindet QuickXCP nicht, bricht die Verbindung ab, bleiben DAQ-Werte leer oder wird
Lesen/Schreiben verweigert, hilft der Skill **„xcp-troubleshooting“**. Claude nimmt, was
vorliegt – Log von QuickXCP, CAN-Trace, Ausgabe von `quickxcp-cli diag`, A2L und
Geräteprofil – und liefert:

- die **Ursache** mit Beleg (Logzeile bzw. Zeitpunkt und Frame im Trace),
- die **Abhilfe** konkret: welche Einstellung in Profil, A2L oder Sitzung, welcher
  Handgriff an der Hardware,
- bei unklarer Lage die Kandidaten und den nächsten Schritt, der entscheidet.

In Claude Code kann Claude `quickxcp-cli diag` selbst ausführen – es fragt vorher, weil
dabei ein CONNECT auf den Bus geht. Beispiel: „QuickXCP verbindet nicht, hier der Trace
aus CANalyzer: `messung.asc`.“

#### Trace-Befehl (auch ohne Claude nutzbar)

```
quickxcp-cli trace mitschnitt.asc                    XCP-IDs automatisch erkennen
quickxcp-cli trace mitschnitt.blf --a2l projekt.a2l  IDs, Bitrate, T1 aus der A2L
quickxcp-cli trace mitschnitt.asc --from 12 --to 14 --all
```

Liest Traces aus CANoe/CANalyzer (`.asc`, `.blf`), PCAN-View (`.trc`) und candump
(`.log`) und zeigt: Buslast und Fehlerframes, jedes Kommando mit Antwortzeit und
Ergebnis, **Befunde** mit Zeitpunkt und Erklärung (keine Antwort, Fehlercodes wie
`ERR_ACCESS_LOCKED`, verspätete Antworten, zweiter Master, DAQ-Überlast, Lücken je DAQ-PID).

### Parametersatz prüfen

Vor dem Schreiben eines Parametersatzes prüft **„check-parameter-set“** jede Zeile gegen
ELF, A2L und Geräteprofil: Gibt es den Namen, passt die Anzahl der Werte, liegt der Wert in
den A2L-Grenzen, ist die Adresse schreibbar (RAM)? Für jeden Befund nennt Claude Ursache und
Abhilfe – z. B. „`cal_limit` heißt im neuen Build `cal_limit_max`“ oder „liegt im Flash,
QuickXCP schreibt nur ins RAM“ – und legt auf Wunsch eine korrigierte Kopie an.

### Neuer Build

Kommt ein neues ELF, vergleicht **„new-build“** es mit dem alten, prüft alle Messseiten
und Parametersätze dagegen und schlägt Korrekturen vor: entfernte und umbenannte Variablen
(mit Vorschlag für den neuen Namen), geänderte Datentypen, geänderter Aufbau von
Strukturen. Korrigierte Messseiten und Sätze entstehen als neue Dateien; was fachlich zu
entscheiden ist (Typwechsel, Variable ohne Ersatz), steht als offene Frage im Ergebnis.

### Geräteprofil erstellen

**„device-profile“** baut aus der Linker-Map (Tabelle *Memory Configuration*) und
der A2L ein Geräteprofil (siehe [4](#4-konfiguration-geräteprofil-anlegen)) und begründet
jeden Speicherbereich: was RAM (schreibbar) ist, was Flash oder Peripherie (nie
beschreiben). Im Zweifel bleibt ein Bereich gesperrt. Das Profil gehört in den eigenen
Profilordner, nicht in ein Repository.

### Testplan erstellen

**„test-plan“** macht aus einer Code-Änderung, einem Ticket oder einer
Fehlervermutung einen Testplan: Vorbedingungen, je Schritt ein Stimulus und eine messbare
Erwartung (Signal, Bedingung, Grenzwert, Zeit), Grenzfälle, Gegenprobe und
Abbruchkriterien. Dazu die Messseite (über `measurement-page`). Nach dem Test wertet
`analyze-measurement` die Aufzeichnung gegen genau diesen Plan aus.

### Testablauf erstellen

**„test-run“** führt einen vorhandenen Testplan aus – einen aus
`test-plan` oder einen fremden (Excel, Word, CSV, Export aus dem
Testmanagement), ganz oder nur ausgewählte Testfälle:

- schlägt je Größe vor, ob sie **echt** angesteuert (Handlung am Fahrzeug → `ask`) oder
  **erzeugt** wird (`write`/`gen`); bei Eingängen, die das Steuergerät selbst setzt, sucht er
  einen vorhandenen Override-Schalter oder schlägt einen vor (siehe
  [Betriebszustände stimulieren](#betriebszustände-stimulieren)). Entscheiden tut der
  Anwender, in einer Rückfrage für alle Größen;
- schreibt die Ablaufdatei für `run` mit den **Testfall-IDs des Plans** als Marker, Prüfungen
  als `wait`/`check` und einem `cleanup`-Teil, der Generatoren stoppt und Overrides abschaltet;
- nicht automatisch prüfbare Erwartungen fragt der Ablauf als `ask` beim Tester ab.

Danach Aufzeichnung starten, `run ablauf_….txt`, und `analyze-measurement` ordnet die
Ergebnisse über die Marker den Testfällen zu.

### Kalibrierung vorschlagen

Mit Aufzeichnung, Quellcode und einem Ziel („Drehzahl schwingt über, höchstens 5 %“)
bestimmt **„suggest-calibration“** die Ist-Kennzahl, verfolgt im Code, welche
Kenngröße wie wirkt, und schlägt wenige, kleine Änderungen vor – als Parametersatz (DCM/CSV)
mit altem Wert und Begründung, geprüft mit `params check`, plus Prüfschritt für die nächste
Messung. Geschrieben wird in QuickXCP; die Sicherung davor entsteht automatisch.

#### Offline-Befehle (auch ohne Claude nutzbar)

```
quickxcp-cli params check app.elf satz.dcm --a2l app.a2l        Parametersatz ohne Steuergerät prüfen
quickxcp-cli elfdiff alt.elf neu.elf [Muster]                   zwei Builds vergleichen
quickxcp-cli profile new "Mein Gerät" --map app.map -o p.toml   Geräteprofil vorschlagen
```

- `params check`: je Wert *schreibbar*, *nicht im ELF*, *gesperrt* (Flash, außerhalb der
  Speicherkarte), *nicht unterstützt* oder *Fehler*, mit Begründung; Exit-Code 1 bei
  Befunden. `--profile datei.toml` vor `params` prüft gegen ein bestimmtes Profil.
- `elfdiff`: *entfernt* (mit „vielleicht: …“ für ähnliche neue Pfade gleichen Typs),
  *Typ geändert*, *Lage geändert* (Member im Struct verschoben), *neu*, *Adresse geändert*;
  Exit-Code 1 bei den ersten drei.
- `profile new`: Bereiche aus der Map, Art geraten (beschreibbar → RAM, Flash-Namen →
  Flash) – bitte prüfen; `--a2l … --events`/`--ids` übernimmt Events bzw. CAN-IDs fest ins
  Profil, ohne `-o` wird nur angezeigt, vorhandene Dateien nur mit `--force` überschrieben.

### Andere KI-Assistenten (Copilot, Codex, Cursor …)

Die Skills oben versteht nur Claude. Andere Assistenten, die Befehle im Terminal ausführen
können, lesen stattdessen eine Datei **`AGENTS.md`** im Arbeitsordner (Projektordner). Sie
einmal je Projekt anlegen:

```
quickxcp-cli agents --out AGENTS.md       kurzer Verweis in den aktuellen Ordner (--force überschreibt)
quickxcp-cli agents                       ganze Referenz anzeigen
```

`quickxcp-cli agents` ist das **KI-Handbuch** für das ganze Programm (englisch, für die KI
geschrieben): Oberfläche und Abläufe, alle Menüs, alle Konsolenbefehle, die Meldungen mit `[?]`
samt Abhilfe, Dateien und Ablageorte, Regeln und jeder Kommandozeilen-Befehl. Es enthält keine
Projekt- oder Gerätedaten, und QuickXCP selbst sendet nichts an KI-Dienste. Claude Code holt es
über den Skill `quickxcp` von selbst.

Im Projektordner steht damit nur ein **kurzer Verweis** mit den festen Regeln (nie ins
Steuergerät schreiben, Befehle mit Hardware nur nach Rückfrage, ELF/A2L/Messdaten nicht ohne
Zustimmung an fremde Dienste). Die ganze Referenz – alle Befehle mit Optionen, Beispiel und was
jeder Befehl berührt – ruft der Assistent selbst mit `quickxcp-cli agents` ab, also immer
passend zur installierten Version: Nach einem Update ist nichts zu tun. Kann der Assistent
keine Befehle ausführen, kennt er so wenigstens die Regeln. Wer die ganze Referenz als Datei
will: `--out … --full` (liegt auch als `AGENTS.md` im Programmordner, veraltet im Projekt aber
mit jedem Update).

Gibt es im Projektordner schon eine `AGENTS.md`, den Verweis dort anhängen. Claude Code braucht
die Datei nicht, es nutzt den Skill `quickxcp`. (Neuere Fassungen von Claude Code lesen eine
`AGENTS.md` zwar selbst, aber nur, wenn im Ordner keine `CLAUDE.md` liegt.) Für die Vertraulichkeit gilt dasselbe wie oben: Was der
Assistent liest, geht an seinen KI-Dienst.

---

## 14. Kommandozeile (`quickxcp-cli.exe`)

Liegt im Programmordner (`%LOCALAPPDATA%\Programs\QuickXCP\`). Der Installer trägt ihn in den
PATH des Benutzers ein (Aufgabe *Kommandozeile …*, vorgewählt): danach geht `quickxcp-cli` in
jeder **neu geöffneten** Eingabeaufforderung. Ohne diesen Eintrag (portable Version aus dem
ZIP, ältere Installation) den vollen Pfad angeben:
`"%LOCALAPPDATA%\Programs\QuickXCP\quickxcp-cli.exe" …`

| Befehl | Zweck |
|---|---|
| `quickxcp-cli gui` | Oberfläche starten (dasselbe wie `QuickXCP.exe`) |
| `quickxcp-cli demo-elf demo.elf` | Demo-ELF für den Simulator erzeugen |
| `quickxcp-cli vars app.elf "motor speed"` | Variablen suchen (Adresse, Größe, Typ, Pfad) |
| `quickxcp-cli vars app.elf --regex "^g_motor[12]?\..*speed$"` | dasselbe mit regulärem Ausdruck (auch `"/muster"`); `--limit` = Anzahl, Exit-Code 2 bei ungültigem Ausdruck |
| `quickxcp-cli elfcheck app.elf` | Prüfbericht: ist das DWARF vollständig? |
| `quickxcp-cli a2l app.a2l` | Verbindungsdaten und Events aus der A2L, Hinweise auf fehlende Angaben |
| `quickxcp-cli a2l app.a2l --struktur` | Aufbau der IF_DATA-XCP-Blöcke, Texte und CAN-IDs ersetzt (zum Weitergeben); `--offen` ohne Ersetzen |
| `quickxcp-cli a2lcheck app.elf app.a2l` | A2L/ELF-Abgleich: Adresse, Typ und Größe je MEASUREMENT/CHARACTERISTIC (`--limit` = Zeilen je Kategorie) |
| `quickxcp-cli a2lupdate app.elf app.a2l -o neu.a2l` | Kopie der A2L mit den Adressen aus dem ELF (nur abweichende Adressen; Typabweichungen nur gemeldet; `--force` überschreibt eine vorhandene Ausgabe, nie das Original; `--strict`: Exit-Code 2, wenn Objekte nicht angepasst wurden) |
| `quickxcp-cli page app.elf seite.qxpage --a2l app.a2l` | Messseite prüfen (siehe [13](#prüfbefehl-auch-ohne-claude-nutzbar)) |
| `quickxcp-cli page app.elf seite.qxpage --dbc bus.dbc` | dabei auch Bussignale (`can:…`) gegen die DBC prüfen; eine Botschaft wird in ihre Signale aufgelöst |
| `quickxcp-cli page --send seite.qxpage` | Messseite an das laufende QuickXCP übergeben: dort geprüft und als neue Seite übernommen (siehe [13](#messseite-an-das-laufende-quickxcp-übergeben)); `--dry-run` nur prüfen, `--force` auch mit Fehlern; Exit-Code 4 ohne laufendes QuickXCP |
| `quickxcp-cli vars app.elf "speed" --dbc bus.dbc` | gemeinsame Suche in ELF und DBC (`--dbc datei:2` = Kanal 2, mehrfach möglich) |
| `quickxcp-cli mdf messung.mf4 --changes` | Aufzeichnung auswerten (siehe [13](#auswertebefehl-auch-ohne-claude-nutzbar)) |
| `quickxcp-cli trace mitschnitt.asc --a2l app.a2l` | CAN-Trace als XCP dekodieren, Befunde (siehe [13](#trace-befehl-auch-ohne-claude-nutzbar)) |
| `quickxcp-cli read app.elf g_motor.speed --iface profile --a2l app.a2l` | Werte einmalig lesen; `--iface` ist bei `read` und `params diff`/`save` Pflicht (`sim` = Simulator, die Ausgabe sagt es dann dazu) |
| `quickxcp-cli params check app.elf satz.dcm --a2l app.a2l` | Parametersatz ohne Steuergerät prüfen: Namen, Anzahl, Grenzen, Schreibschutz (Exit-Code 1 bei Befunden) |
| `quickxcp-cli elfdiff alt.elf neu.elf [Muster]` | zwei Builds vergleichen: entfernt, Typ/Lage geändert, neu, Adresse geändert |
| `quickxcp-cli profile new "Name" --map app.map [--a2l app.a2l] -o p.toml` | Geräteprofil aus der Map-Datei vorschlagen (ohne `-o` nur anzeigen) |
| `quickxcp-cli params diff app.elf satz.dcm --iface profile --a2l app.a2l` | Parametersatz mit dem Steuergerät vergleichen (Exit-Code 1, wenn Werte abweichen); geschrieben wird nur in der Oberfläche |
| `quickxcp-cli params save app.elf satz.dcm --iface profile --a2l app.a2l [NAME …]` | Werte aus dem Steuergerät als DCM/CSV speichern (ohne Namen: alle CHARACTERISTIC) |
| `quickxcp-cli read app.elf g_temp --sim-scenario szenario.toml` | mit dem Simulator ein Szenario abspielen (`--sim-scenario` setzt `--iface sim`) |
| `quickxcp-cli doctor app.elf --a2l app.a2l --iface profile` | Inbetriebnahme-Prüfung mit Bericht (siehe [6](#inbetriebnahme-prüfung-doctor)); `--offline` nur Dateien, `--var` Probe-Variable, `--out` Bericht speichern; Exit-Code 1 bei ✗ |
| `quickxcp-cli diag --vn-channel 1 --a2l app.a2l` | CAN/XCP-Diagnose am Vector-Interface |
| `quickxcp-cli diag --scan --bitrate all` | alle Vector-Kanäle und Standard-Bitraten nach XCP absuchen |
| `quickxcp-cli canprobe 2@500k 3@250k --seconds 10` | CAN-Kanäle gleichzeitig nur lesend abhören, Botschaften je Kanal berichten (siehe [Busverkehr fehlt oder stimmt nicht](#busverkehr-fehlt-oder-stimmt-nicht)); `--bitrate auto` ermittelt die Bitrate, `--roh` zeigt Rohdaten, `--out` speichert |
| `quickxcp-cli support --out C:\Temp\` | Supportpaket als Zip (ohne `--out` nur Vorschau; `--online` mit Verbindungsprüfung), siehe [17](#supportpaket-für-eine-fehlermeldung) |
| `quickxcp-cli license` | Lizenz bzw. Beta-Ablauf anzeigen (Exit-Code 3, wenn abgelaufen) |
| `quickxcp-cli license --install datei.qxlic` | Lizenzdatei prüfen und übernehmen |
| `quickxcp-cli agents --out AGENTS.md` | Verweis für KI-Assistenten ohne Claude-Skills in den Projektordner (`--full`: ganze Referenz; ohne `--out`: anzeigen) (siehe [13](#andere-ki-assistenten-copilot-codex-cursor-)) |

### Kommandozeile oder Oberfläche?

Die Oberfläche ist für das Arbeiten am Steuergerät da: messen, plotten, aufzeichnen,
schreiben. Die Kommandozeile lohnt sich, wenn etwas **ohne Zusehen**, **wiederholt** oder
**in einem Skript** laufen soll, oder wenn ein Text zum Weitergeben gebraucht wird.

| Aufgabe | Oberfläche | Kommandozeile |
|---|---|---|
| Messen, plotten, aufzeichnen | ja | nein (nur `read`: Werte einmalig lesen) |
| Parameter schreiben | ja, nach Freigabe | nie (`params diff`/`save` lesen nur) |
| Messseite anlegen, in eine laufende Messung laden | ja | nein (`page` prüft und bereinigt nur) |
| Viele Messseiten gegen ein neues ELF prüfen | einzeln | `page`, Exit-Code 1 bei Fehlern |
| Zwei Builds vergleichen | – | `elfdiff`, Exit-Code 1 bei entfernt/Typ/Lage geändert |
| Parametersatz vor dem Schreiben prüfen | Vorschau beim Laden | `params check`, Exit-Code 1 bei Befunden |
| Aufzeichnung ansehen | Plot mit Cursor | `mdf`: Wertwechsel, Bedingungen, Werte zu Zeitpunkten, CSV |
| Viele Aufzeichnungen auswerten | einzeln | `mdf` je Datei im Skript |
| CAN-Mitschnitt als XCP lesen | – | `trace` |
| Erste Verbindung prüfen | Konsole `doctor` | `doctor`, mit `--out` als Datei |

Ohne Steuergerät und Hardware gehen alle Befehle außer `diag`, `read`, `params diff`/`save`,
`canprobe`, `doctor` ohne `--offline` und `support --online`. `read`, `params` und `doctor`
arbeiten mit `--iface sim` auch am Simulator, `canprobe` mit `sim:…` als Kanal.

Beispiele (PowerShell):

```powershell
# alle Messseiten gegen das neue ELF prüfen, z. B. nach dem Build oder in der CI
$fehler = 0
Get-ChildItem qxpages\*.qxpage | ForEach-Object {      # ältere Projekte: seiten\
    quickxcp-cli page app.elf $_.FullName --a2l app.a2l
    if ($LASTEXITCODE -ne 0) { $fehler++ }
}
if ($fehler) { exit 1 }

# in welchen Aufzeichnungen gilt speed > 3000 (eine Zeile je Datei)
quickxcp-cli mdf messungen --when "speed > 3000"

# Diagnose ohne Oberfläche, Bericht als Datei
quickxcp-cli doctor app.elf --a2l app.a2l --iface profile --out bericht.txt
```

Die erste Schleife ist für eine Skriptdatei gedacht (`exit` beendet sonst die Konsole).
Auch `trace` endet bei Fehler-Befunden mit Exit-Code 1.

### Sprache, Lizenz und gemeinsame Optionen

Sprache der Ausgaben: wie in der Oberfläche gewählt, sonst die Windows-Sprache;
`--lang en` bzw. `--lang de` vor dem Befehl wählt sie für diesen Aufruf
(`quickxcp-cli --lang en elfcheck app.elf`).

Nach Ablauf der Beta bzw. der Lizenz sind `read`, `params diff|save`, `diag` und `doctor`
gesperrt (Meldung „GESPERRT …“, Exit-Code 3); `vars`, `elfcheck`, `a2lcheck`, `a2lupdate`, `a2l`, `page`,
`mdf`, `trace`, `params check`, `elfdiff`, `profile`, `demo-elf`, `canprobe`, `doctor --offline`,
`support` und `license` gehen weiter.

Gemeinsame Optionen: `--profile datei.toml` (Geräteprofil), `--license datei.qxlic`,
`--bitrate 500k`, `--master-id 7F0 --slave-id 7F1` (`--extended` = 29 Bit; überschreibt die
A2L), `--iface sim|profile|vector|pcan|kvaser|ixxat|socketcan`, `--channel`, `--vn-channel`, `-v`.
`read`, `params` und `doctor` nutzen Seed & Key aus dem Geräteprofil, bei CCP sonst die DLL
aus `SEED_KEY` der A2L.

---

## 15. Anwendungsbeispiele

Was man mit Befehlszeile, Abläufen und Kommandozeile im Alltag anfangen kann: je Beispiel die
Situation, ein paar Zeilen und das Ergebnis. Alle Beispiele gehen mit dem heutigen Stand; die
Variablennamen stammen aus dem Demo-Projekt, sodass sich jedes im Simulator nachvollziehen
lässt (*Datei → Demo-Projekt öffnen*, **F9**).

### Befehlszeile oder Kommandozeile?

> **Mit Fenster → Befehlszeile, ohne Fenster → Kommandozeile.**

- Die **Befehlszeile** in der Konsole (siehe [Konsole](#konsole-log-mit-befehlszeile)) ist
  für den Menschen an der laufenden Messung da. Sie nutzt dieselbe Verbindung, Messseite,
  Aufzeichnung und Schreibfreigabe wie das Fenster und kann warten, markieren, stimulieren
  und nachfragen. Sie ist das Cockpit.
- Die **Kommandozeile** `quickxcp-cli` (siehe [14](#14-kommandozeile-quickxcp-cliexe)) ist
  für Skripte und Automatisierung ohne Fenster da: Jeder Aufruf steht für sich, liefert ein
  Ergebnis und einen Exit-Code und endet. Sie ist das Werkstattwerkzeug für Build-Server, CI
  und Stapelauswertungen.

Warum zwei Wege: Schreiben braucht einen Menschen, der die Messung sieht. `mark`, `wait`,
`gen` und `ask` brauchen eine laufende Messung. Und ein CAN-Kanal kann nicht von zwei
Programmen gleichzeitig als XCP-Master genutzt werden. Gleichnamige Befehle (`read`, `vars`,
`page`, `doctor`) machen in beiden dasselbe.

| Beispiel | Weg |
|---|---|
| [Inbetriebnahme an der Maschine](#inbetriebnahme-an-der-maschine) | Befehlszeile |
| [Neuer Build: passt noch alles?](#neuer-build-passt-noch-alles) | Kommandozeile |
| [Sporadischen Fehler einfangen](#sporadischen-fehler-einfangen) | Befehlszeile |
| [Parameter schrittweise abstimmen](#parameter-schrittweise-abstimmen) | Befehlszeile + Kommandozeile |
| [Fahrt an der Werkbank nachstellen](#fahrt-an-der-werkbank-nachstellen) | Befehlszeile |
| [Viele Aufzeichnungen auf einmal durchsuchen](#viele-aufzeichnungen-auf-einmal-durchsuchen) | Kommandozeile |
| [Supportpaket für eine Fehlermeldung](#supportpaket-für-eine-fehlermeldung) | Kommandozeile |

### Inbetriebnahme an der Maschine

**Situation:** Ein Steuergerät geht zum ersten Mal an einer neuen Anlage in Betrieb. Jeder
Schritt soll gleich ablaufen und hinterher belegbar sein.

1. In der Konsole `doctor` eingeben: Die Prüfung sagt mit ✓/⚠/✗, ob A2L, ELF, Profil, Bus,
   CONNECT und Seed & Key stimmen, und nennt bei Problemen die Abhilfe (siehe
   [Inbetriebnahme-Prüfung](#inbetriebnahme-prüfung-doctor)).
2. Schreiben freigeben (**Strg+Umschalt+W**), Aufzeichnung starten (**M**) und
   `run inbetriebnahme.txt` eingeben. Der Ablauf aus dem Demo-Ordner hat folgenden Aufbau
   (gekürzt):

```
mark IB_01 Software-Stand
read c_version
wait g_counter>0 5s
mark IB_03 Sensoren
check g_temp>=150
check g_temp<=350
ask "IB_05 Aktortest: 30 km/h werden vorgegeben – Weiter, wenn die Anlage frei ist"
write ovr_speed_ticks=60000
write ovr_speed_val=30
write ovr_speed_on=1
wait g_speed_kmh>28 5s
check g_overspeed_warn==0
ask "IB_06: Anlage in Ordnung?"
cleanup
write ovr_speed_on=0
```

**Ergebnis:** Am Ende steht im Log „n Prüfungen OK, m fehlgeschlagen“. Die Aufzeichnung
enthält zu jedem Schritt einen Marker, also auch die Antworten des Testers auf die Karten.
Der Aufräumteil schaltet den Aktor auch nach einem Abbruch wieder ab. Für das eigene
Steuergerät die Datei kopieren und Variablen, Grenzen und Texte austauschen. Klemmt es,
`quickxcp-cli support --out …` (siehe [Supportpaket für eine Fehlermeldung](#supportpaket-für-eine-fehlermeldung)).

### Neuer Build: passt noch alles?

**Situation:** Die Firmware wurde neu gebaut. Bevor jemand an die Maschine geht, soll klar
sein, ob Messseiten und Parametersätze noch passen. Am besten prüft das der Build-Server.

```powershell
quickxcp-cli elfdiff alt.elf neu.elf                       # entfernt, Typ/Lage geändert, neu
quickxcp-cli a2lupdate neu.elf app.a2l -o app_neu.a2l --strict   # Adressen der A2L nachziehen
Get-ChildItem qxpages\*.qxpage | ForEach-Object {
    quickxcp-cli page neu.elf $_.FullName --a2l app_neu.a2l
}
quickxcp-cli params check neu.elf satz.dcm --a2l app_neu.a2l
```

**Ergebnis:** `elfdiff`, `page` und `params check` enden bei Befunden mit Exit-Code 1,
`a2lupdate --strict` mit 2, wenn Objekte nicht angepasst werden konnten: Die CI wird rot.
Im Bericht steht, welche Variable entfallen ist oder ihren Typ geändert hat und welche Seite
oder welcher Parameter davon betroffen ist. Mit `page … --write -o neu.qxpage` in der
Befehlszeile lässt sich eine Seite danach bereinigen.

### Sporadischen Fehler einfangen

**Situation:** Ein Wert läuft ab und zu aus dem Ruder, aber nur selten. Niemand will
stundenlang auf den Plot starren.

```
# fehler_fangen.txt
measure
watch g_temp g_state 500ms
record Dauerlauf
wait g_temp>290 3600s
mark --farbe rot Temperatur über 290
pause 10s
record stop
```

`run fehler_fangen.txt` startet Messung und Aufzeichnung und wartet bis zu einer Stunde.
`watch` zeigt die beiden Werte dabei in einer Zeile über der Eingabe, ohne Messseite.

**Ergebnis:** Tritt der Fehler auf, setzt der Ablauf einen roten Marker, zeichnet noch
10 s weiter auf und stoppt. In der Aufzeichnung springt man direkt zum Marker. Tritt er
nicht auf, bricht `wait` nach dem Zeitlimit ab, und das Log sagt in welcher Zeile. Die
Aufzeichnung bis dahin bleibt erhalten. Startet das Steuergerät zwischendurch neu, wartet
`wait` weiter.

### Parameter schrittweise abstimmen

**Situation:** Wie wirkt die Verstärkung `cal_gain` auf die Drehzahl? Mehrere Werte
nacheinander, jeweils gleich lang, ein kleiner Versuchsplan.

```
# gain_reihe.txt
record Gain-Reihe
write cal_gain=0.8
mark gain 0.8
pause 5s
write cal_gain=1.0
mark gain 1.0
pause 5s
write cal_gain=1.2
mark gain 1.2
pause 5s
record stop
cleanup
write cal_gain=1.0
```

Danach in der Eingabeaufforderung auswerten:

```powershell
quickxcp-cli mdf Gain-Reihe_<Zeit>.mf4                         # Marker mit Zeitpunkten
quickxcp-cli mdf Gain-Reihe_<Zeit>.mf4 --when "g_motor.speed > 1800"
```

**Ergebnis:** Je Stufe steht ein Marker in der Aufzeichnung, `mdf` zeigt, ab welcher Stufe
die Drehzahl eine Schwelle überschreitet. Der Aufräumteil stellt den Ausgangswert wieder her.
Geschrieben wird wie immer nur mit Schreibfreigabe, mit Rücklesen und Schreib-Log. Wer die
Auswertung lieber erklärt bekommt, nimmt den Skill [Messung auswerten](#messung-auswerten).

### Fahrt an der Werkbank nachstellen

**Situation:** Ein Fehler tritt nur auf einer bestimmten Fahrt auf. Die Fahrt liegt als
Aufzeichnung vor, das Steuergerät steht aber auf dem Tisch.

```
write ovr_speed_val=0
write ovr_speed_ticks=60000
write ovr_speed_on=1
gen play fahrt_demo.csv ovr_speed_val=v_fzg
wait g_overspeed_warn==1 30s
mark Warnung an
wait gen
cleanup
write ovr_speed_on=0
gen stop all
```

**Ergebnis:** `gen play` gibt die aufgezeichnete Geschwindigkeit über den Override-Schalter
ins Steuergerät (bis zu 8 Variablen, auch ein Ausschnitt wie `12..95`, siehe
[Signalgenerator](#signalgenerator-gen)). Die Fahrt lässt sich so beliebig oft wiederholen,
etwa nach jeder Änderung an der Firmware. Im Demo-Projekt: `run ablauf_fahrt.txt`.

### Viele Aufzeichnungen auf einmal durchsuchen

**Situation:** Nach einer Woche Erprobung liegen hundert Aufzeichnungen im Ordner. In welchen
war die Temperatur zu hoch?

```powershell
quickxcp-cli mdf Messungen --when "g_temp > 290"
quickxcp-cli mdf "Messungen\**\*Fahrt*.mf4" --when "g_state == 2"
```

**Ergebnis:** Eine Zeile je Aufzeichnung, in der die Bedingung gilt: Anzahl der Abschnitte,
erster Zeitpunkt, Dauer zusammen. Nur diese Dateien muss man dann im Plot ansehen; mit
`--csv` lässt sich ein Ausschnitt für Excel ziehen (siehe
[Auswertebefehl](#auswertebefehl-auch-ohne-claude-nutzbar)).

### Supportpaket für eine Fehlermeldung

**Situation:** Bei einem Kollegen an der Anlage klappt etwas nicht, und man selbst sitzt
woanders.

```powershell
quickxcp-cli support                    # Vorschau: was käme ins Paket
quickxcp-cli support --out C:\Temp\     # Zip schreiben
```

**Ergebnis:** Ein Zip mit Versionsangaben, Treiberstand, Prüfbericht und Logs, das man per
Mail weitergibt; die Vorschau zeigt vorher, was drin ist. Ohne Eingabeaufforderung geht
dasselbe über *Hilfe → Supportpaket erstellen …*. Mit `--online` prüft das Paket zusätzlich
die Verbindung. Mehr dazu unter
[Supportpaket für eine Fehlermeldung](#supportpaket-für-eine-fehlermeldung).

---

## 16. Dateien und Ablageorte

| Was | Wo |
|---|---|
| Programm, `quickxcp-cli.exe`, Handbuch, Skill, VS-Code-Erweiterung | `%LOCALAPPDATA%\Programs\QuickXCP\` |
| Vector-DLL (optional) | `%APPDATA%\QuickXCP\vector\vxlapi64.dll` oder `vector\` neben der exe |
| Geräteprofile | `%APPDATA%\QuickXCP\profiles\*.toml` oder `profiles\` neben der exe |
| Persönliche Einstellungen, Hardware je Bus | `%APPDATA%\QuickXCP\session.json` |
| Ungespeicherte Projektänderungen (Absturzschutz) | `%APPDATA%\QuickXCP\recovery.json` – nur solange etwas ungespeichert ist |
| Demo-Projekt | `%LOCALAPPDATA%\QuickXCP\cache\demo\` (wird beim Öffnen neu erzeugt) |
| Standardprojekt | `%APPDATA%\QuickXCP\Projekt\` |
| Schreib-Log, Programm-Log (`quickxcp.log`) | `%APPDATA%\QuickXCP\` |
| Sicherungen vor dem Schreiben eines Parametersatzes | `%APPDATA%\QuickXCP\Kalibrierung\` – *Kalibrierung → Ordner mit Sicherungen öffnen* |
| Detail-Log (alles inkl. Debug-Hinweise, rotierend 4 × 2 MB; jeder Start beginnt mit einer Zeile mit Version und Umgebung) | `%APPDATA%\QuickXCP\logs\detail.log` – *Hilfe → Detail-Log öffnen* oder Rechtsklick ins Log |
| Verlauf vor einem Steuergerät-Neustart (letzte 50 XCP-Kommandos) | `%APPDATA%\QuickXCP\logs\reset_*.txt` |
| Verbindungsdaten für VS Code | `%APPDATA%\QuickXCP\bridge.json` |
| Lizenz, bestätigte Lizenzbedingungen, zuletzt gesehenes Datum | `%APPDATA%\QuickXCP\license.qxlic`, `license_state.json` |
| Lizenzbedingungen | `LIZENZ.txt` im Programmordner |
| ELF-Cache (darf gelöscht werden) | `%LOCALAPPDATA%\QuickXCP\cache\` |
| Projekte, Messseiten, Aufzeichnungen | frei wählbar (Projektordner, `Messungen\`) |
| Busse, DBC-Zuordnung, Geräteprofil-Verweis | in der Projektdatei (`.qxp`, Abschnitte `[[bus]]`, `[[dbc]]`, Schlüssel `profile`) |

---

## 17. Fehlersuche

Erster Schritt bei einem neuen Steuergerät oder wenn nichts geht: **`doctor`** in der Konsole
bzw. `quickxcp-cli doctor` (Abschnitt *Inbetriebnahme-Prüfung*) – der Bericht nennt je
Befund die Abhilfe.

**`[?]` im Log**: Steht hinter einer Meldung ein `[?]`, zeigt ein Klick darauf in einem
kleinen Feld Ursache und Abhilfe (Esc oder Klick daneben schließt es; der Text lässt sich
markieren). Bei „Keine Antwort auf CONNECT“ startet ein Knopf im Feld gleich die
Inbetriebnahme-Prüfung. Alle Erklärungen (dieselben Texte, aus `quickxcp/hints.py` erzeugt):

<!-- hints:start (python -m quickxcp.hints --update) -->

| Meldung (`[?]` im Log) | Ursache | Abhilfe |
|---|---|---|
| Keine Antwort auf CONNECT | Das Steuergerät hat innerhalb der Wartezeit nicht geantwortet. Meist stimmen Bitrate oder CAN-IDs nicht, oder das Gerät ist aus bzw. an einem anderen Kanal. | 1. Spannung und Kanal prüfen (Statusleiste *Empfang*: kommen überhaupt Frames?). 2. Bitrate und CAN-IDs mit der A2L vergleichen (*Busse & Datenbanken*). 3. Inbetriebnahme-Prüfung ausführen – sie nennt die wahrscheinlichste Ursache. |
| Zugriff gesperrt (Seed & Key) | Das Steuergerät schützt Messen oder Schreiben mit Seed & Key (ERR_ACCESS_LOCKED) und lehnt den Befehl ohne passenden Schlüssel ab. | 1. Seed-&-Key-DLL beim Lieferanten des Steuergeräts besorgen. 2. DLL im Geräteprofil eintragen ([xcp] seed_key, *Geräteprofil bearbeiten*). 3. Messung neu starten. |
| CAN-IDs: Profil und A2L weichen ab | Das Geräteprofil legt andere XCP-CAN-IDs fest als die A2L. QuickXCP nimmt die aus dem Profil – passen sie nicht zum Steuergerät, kommt keine Antwort. | 1. Stimmt die A2L: Ersatz-IDs im Geräteprofil löschen (*Geräteprofil bearbeiten*). 2. Stimmt das Profil (Gerät umkonfiguriert): Hinweis übergehen. |
| Steuergerät neu gestartet | Das Steuergerät hat während der Verbindung neu gestartet (Reset, Spannungseinbruch, Watchdog). QuickXCP hat sich danach neu verbunden. | 1. Messwerte rund um den Zeitpunkt prüfen. 2. Bei wiederholten Neustarts *Supportpaket erstellen …* (Hilfe) – es enthält die letzten Befehle davor. |
| Optionale Befehle nicht unterstützt | Das Steuergerät kennt einige optionale XCP-Befehle nicht. Das ist erlaubt und häufig. | Nichts tun: QuickXCP nimmt die Angaben stattdessen aus der A2L. |
| DAQ-Speicher im Steuergerät voll | Die DAQ-Konfiguration ist zu groß für den Speicher, den das Steuergerät dafür reserviert hat (ERR_MEMORY_OVERFLOW). | 1. Weniger Variablen per DAQ messen oder einige auf Polling stellen. 2. Variablen auf weniger Events verteilen (jedes Event braucht eine eigene Liste). |
| Befehl nicht erlaubt, solange DAQ läuft | Das Steuergerät lehnt den Befehl ab, weil gerade DAQ läuft (ERR_DAQ_ACTIVE). | Messung stoppen (F9), Befehl wiederholen, Messung neu starten. |
| DAQ-Überlast im Steuergerät | Das Steuergerät schafft es nicht, alle Messdaten rechtzeitig zu senden, und verwirft Abtastungen. Meist liegen zu viele Variablen auf schnellen Events. | 1. Schnelle Events (1 ms) nur für Variablen nehmen, die es brauchen. 2. Übrige Variablen auf langsamere Events oder Polling stellen. |
| Empfangspuffer voll (PC) | Der PC kam mit dem Anzeigen nicht nach und hat Messwerte verworfen. Das Steuergerät hat korrekt gesendet. | 1. Weniger Signale gleichzeitig im Plot zeigen. 2. Schnelle Events nur für die nötigen Variablen nehmen. 3. Andere rechenintensive Programme schließen. |
| Buslast durch DAQ zu hoch | Die gewählten Variablen und Events erzeugen mehr CAN-Frames, als der Bus bei dieser Bitrate sicher trägt. Frames gehen verloren. | 1. Variablen von 1-ms-Events auf langsamere Events legen. 2. Nicht benötigte Variablen aus der Messung nehmen. |
| Variable wird per Polling gemessen | Per DAQ geht sie nicht: kein skalarer Wert, Größe unbekannt oder das Event gibt es im Steuergerät nicht. Polling ist langsamer, die übrigen laufen per DAQ. | 1. Nichts tun, wenn die Rate reicht (Spalte *Rate [ms]*). 2. Struktur oder Array: die einzelnen Elemente eintragen. 3. Event fehlt: in der Spalte *Erfassung* ein anderes Event wählen. |
| Schreiben ist gesperrt | Schreiben ist standardmäßig gesperrt, damit kein Wert versehentlich im Steuergerät landet. | 1. *Schreiben* in der Hauptleiste freigeben (Strg+Umschalt+W). 2. Nach dem Schreiben wieder sperren. |
| Adresse nicht beschreibbar | Die Adresse liegt im Flash, in der Peripherie oder in keinem RAM-Bereich der Speicherkarte des Geräteprofils. Dort schreibt QuickXCP nie. | 1. Prüfen, ob die richtige Variable gemeint ist (Kalibrierwerte liegen im RAM). 2. Fehlt ein RAM-Bereich: Speicherkarte ergänzen (*Geräteprofil bearbeiten*). |
| ELF passt nicht zum Steuergerät | Prüfsumme oder EPK der Software im Steuergerät weichen vom geladenen ELF ab. Adressen und Typen können falsch sein; Schreiben wurde gesperrt. | 1. Das ELF des Software-Stands laden, der im Steuergerät läuft. 2. Oder das Steuergerät mit der Software zum ELF flashen. |

<!-- hints:end -->

| Problem | Lösung |
|---|---|
| CAN-Interface erscheint nicht | Herstellertreiber aktualisieren; unter Windows 11 Speicher-Integrität prüfen. Vector: `vxlapi64.dll` vorhanden? Der Vector-Treiber bringt sie nicht mehr mit – *XL Driver Library* von vector.com holen und nach `%APPDATA%\QuickXCP\vector\` legen (Abschnitt *Voraussetzungen*). |
| Verbinden schlägt fehl („antwortet nicht auf CONNECT“) | Die Ursachen stehen im Log (Abschnitt *Verbindung*): Bitrate (erkannt/A2L), IDs vertauscht, 11/29 Bit, anderer Master, kein Verkehr. Vorschlag übernehmen oder Kanal, Bitrate und CAN-IDs (Klick in der Statusleiste) prüfen. `quickxcp-cli diag --scan --bitrate all` sucht XCP auf allen Kanälen. Mit einem CAN-Trace zeigt `quickxcp-cli trace` (oder der Skill `xcp-troubleshooting`), was auf dem Bus passiert. |
| „A2L: in der A2L nicht gefunden: XCP_ON_CAN …“ | Der Block fehlt oder hat einen ungewöhnlichen Aufbau. Es gelten die Werte des Profils. `quickxcp-cli a2l app.a2l --struktur` zeigt den Aufbau (anonymisiert). Liegt der Block in einer `/include`-Datei, muss sie neben der A2L liegen. |
| „QuickXCP hat … DAQ-Werte verworfen (Empfangspuffer voll …)“ bzw. „⚠ … DAQ-Werte verworfen“ | Nicht das Steuergerät, sondern die Oberfläche kam nicht nach (sehr viele Signale im Plot, schwacher Rechner). Weniger Signale im Plot oder auf schnellen Events; in Kurven und Aufzeichnung fehlen an der Stelle Abtastungen (Ereignis „Verlust“, Marker −1). |
| „DAQ-Überlast: das Steuergerät hat …× Messdaten verworfen“ | Das Steuergerät schafft die DAQ-Last nicht (oder der Bus). Weniger Variablen auf schnelle Events, langsamere Events, einzelne Variablen auf Polling. Lücken im Plot sind dann echte fehlende Abtastungen. |
| „Steuergerät hat nicht genug DAQ-Speicher für …“ (ERR_MEMORY_OVERFLOW) | Die DAQ-Konfiguration passt nicht in den DAQ-Speicher des Steuergeräts. Weniger Variablen per DAQ, Variablen auf weniger Events verteilen (jedes Event braucht eine eigene Liste) oder einzelne auf Polling stellen. |
| Log: „ERR_DAQ_ACTIVE – laufende DAQ-Listen gestoppt“ | Das Steuergerät sendete noch DAQ einer früheren Sitzung (z. B. nach einem Absturz des PCs). QuickXCP stoppt diese Listen und konfiguriert neu – kein Handlungsbedarf. |
| Log: „Block-UPLOAD/Block-DOWNLOAD gestört …“ | Das Steuergerät meldet den Block-Modus, beherrscht ihn aber nicht zuverlässig. QuickXCP liest bzw. schreibt für diese Verbindung ohne ihn weiter (langsamer, sonst gleich). |
| ERR_ACCESS_LOCKED, „Steuergerät sperrt … (Seed & Key)“ | Seed & Key im Geräteprofil eintragen (`[xcp] seed_key`, Abschnitt 4). „nicht entsperrt“: falscher Schlüssel bzw. DLL-Fehler; „kein 32-Bit-Hilfsprozess gefunden“: 32-Bit-Python installieren oder `seed_key_helper` setzen. |
| „App-Kanal … keinem Hardware-Kanal zugeordnet“ | Der App-Kanal ist im *Vector Hardware Manager* nicht zugeordnet. QuickXCP nimmt dann den direkten Kanal mit derselben Nummer und meldet das im Log. Dauerhaft: direkten Kanal wählen oder die Zuordnung im Hardware Manager setzen (QuickXCP ändert die Vector-Konfiguration nie selbst). |
| Log: „0 mit Faktor/Offset“ | Die Größen haben in der A2L 1:1-Umrechnungen oder Methoden, die QuickXCP nicht auswertet – das Log nennt Anzahl und Art („ohne Umrechnung: FORM: …“). *Steuergerät → A2L/ELF-Abgleich* zeigt, ob Namen und Typen zum ELF passen. |
| Warnung „anderer XCP-Master“ | Ein anderes Programm spricht auf denselben IDs – beenden. |
| Warnung beim ELF-Abgleich | Das ELF passt nicht zur Software im Steuergerät: passendes ELF laden oder flashen. |
| „EPK ABWEICHEND“ | Die Software-Kennung im Steuergerät ist eine andere als im ELF – passendes ELF laden. „A2L nennt eine andere EPK“: die A2L ist älter als der Build – unkritisch, gemessen wird mit dem ELF. |
| Abgleich meldet Prolog/Epilog/Prüfsummen-Sektionen als abweichend | Eigene Namen solcher Sektionen im Geräteprofil unter `[fwcheck] expected_diff` eintragen. |
| Variable ausgegraut („nicht im ELF“) | Im geladenen ELF gibt es sie nicht (umbenannt, entfernt, `#ifdef`). Passendes ELF laden oder entfernen: Zeile markieren, Entf oder Rechtsklick → *Aus Messtabelle entfernen*. |
| Hauptleiste passt nicht auf den Bildschirm | Sie wird von selbst kompakter (Bus-Chip kürzer, Knöpfe als Symbol). Ist das Fenster schmaler als ca. 800 px, stehen die letzten Knöpfe hinter » am rechten Rand. Das Suchfeld in der Titelzeile wird ebenso kürzer bis zur Lupe; statt Klick ins Suchfeld geht immer Strg+P. |
| Spalten in der Messtabelle zu schmal/breit | Rechtsklick auf den Spaltenkopf → *Spaltenbreiten automatisch anpassen* (vergisst von Hand gezogene Breiten). Für schmale Tabellen: Spaltensatz *Minimal* (Ansichtsknopf im Tabellentitel). |
| Kurve soll aus dem Plot | Zeile der Legende (mit Cursor: der Cursorbox) auf den Papierkorb ziehen (erscheint beim Ziehen unten mittig über der Zeitachse), Rechtsklick auf den Eintrag → *Aus dem Plot entfernen*, oder Zeile markieren und **0**. |
| DAQ-Variable bleibt bei „–“ | Event in der A2L prüfen, Buslast prüfen; zum Test auf Polling stellen. |
| Zeile mit ⚠ „DAQ nicht möglich … per Polling gemessen“ | Die Variable lässt sich nicht per DAQ messen (z. B. Struktur/Array, unbekannter Event-Kanal). Sie wurde auf Polling gestellt, alle anderen laufen weiter per DAQ. Grund im Tooltip und im Log. |
| Schreiben verweigert | Strg+Umschalt+W gedrückt? Adresse im Geräteprofil als `ram` eingetragen? |
| Zeile rot mit ⚠ „liegt in keinem Speicherbereich … nicht gelesen“ | Die Adresse steht in keinem `[[memory]]`-Bereich des Geräteprofils; QuickXCP liest sie absichtlich nicht. Fehlt der Bereich im Profil, dort nachtragen (Werte aus Map-Datei/Linker-Skript). |
| „Steuergerät neu gestartet – letzter Befehl: …“ | Das Steuergerät hat während der Messung neu gestartet. Der genannte Befehl ist der wahrscheinlichste Auslöser (z. B. Lesen einer ungültigen Adresse, lange Prüfsumme). Verlauf der letzten 50 Kommandos: `logs\reset_*.txt`. Tritt es beim ELF-Abgleich auf: `[fwcheck] block_size` verkleinern, `pause_ms` erhöhen oder `enabled = false`. |
| Beim Start erscheint ein zweites Taskleisten-Symbol neben dem angehefteten | Ältere Verknüpfung ohne App-Kennung: QuickXCP einmal starten (trägt die Kennung nach) und neu starten. Hilft das nicht, das angeheftete Symbol lösen und QuickXCP neu anheften. |
| „Beta-Version abgelaufen“ / Schloss in der Statusleiste | *Hilfe → Nach Updates suchen* (neue Beta) oder *Hilfe → Lizenz …* eine Lizenzdatei laden. Öffnen, Ansehen und Exportieren gehen weiter. |
| „Sitzung nicht lesbar … gesichert als …session.json.bak“ (rot im Log) | `session.json` war beschädigt; QuickXCP startet mit Standardeinstellungen. Die Original-Datei liegt daneben als `.bak` (Ordner `%APPDATA%\QuickXCP`, z. B. über *Kalibrierung → Ordner mit Schreib-Log öffnen*) – zur Fehlersuche aufheben oder Hardware/Bitrate neu einstellen. |
| „Lizenz nicht übernommen: Signatur ungültig“ | Die Datei wurde verändert (z. B. Zeilen umgebrochen) oder stammt nicht vom Herausgeber – Originaldatei verwenden bzw. den Text vollständig von `-----BEGIN` bis `-----END` einfügen. |
| Bussignal bleibt grau / „kein Empfang“ | Die Botschaft kommt auf dem Kanal der DBC nicht an: DBC dem falschen Bus zugeordnet (*Busse & Datenbanken*, dort zeigt jede DBC, wie viele IDs des Busses sie kennt), anderer Bus (Kanal/Bitrate), Teilnehmer aus, falsche DBC (ID). Im CAN-Trace nach der ID filtern. FD-Botschaften nur, wenn der Bus in *Busse & Datenbanken* als CAN FD eingestellt ist. |
| Zusatzkanal: keine Frames, Error-Frames im Buslast-Tooltip | Läuft CANalyzer o. Ä. sauber: niemand bestätigt (ACK) – *Nur lesen* für diesen Bus ausschalten. Sonst Bitrate falsch, oder der Kanal hängt an keinem Bus. Im Nur-Lesen-Modus stört das den Bus nicht. |
| CAN-Trace bleibt leer | Hardware-Filter aktiv (nur XCP-IDs) oder Beta/Lizenz abgelaufen (Mitlesen gesperrt). |
| „DBC … nicht lesbar“ | Syntaxfehler in der DBC; Datei in einem DBC-Editor prüfen. Doppelte Botschaften auf demselben Kanal werden übersprungen (Hinweis im Log). |
| Update lässt sich nicht installieren | QuickXCP-Fenster schließen, Installer von der Release-Seite von Hand starten. |
| Sonstiges | Log-Bereich im Fenster und `%APPDATA%\QuickXCP\quickxcp.log` ansehen; für den Support alles gesammelt: *Hilfe → Supportpaket erstellen …* (unten). Mehr Einzelheiten: *Datei → Einstellungen … → Debug-Meldungen im Log anzeigen* (Debug-Hinweise grau im Log-Bereich) bzw. *Hilfe → Detail-Log öffnen* oder Rechtsklick ins Log. |
| Hinweis zu fehlenden optionalen Befehlen (GET_DAQ_PROCESSOR_INFO …) | Harmlos: das Steuergerät kennt diese optionalen XCP-Befehle nicht, die DAQ-Eckdaten kommen dann aus der A2L. Steht nur noch im Detail-Log. |

### Supportpaket für eine Fehlermeldung

Für eine Fehlermeldung an den Support: *Hilfe → Supportpaket erstellen …* bzw.
`quickxcp-cli support --out C:\Temp\` (ohne `--out` nur die Vorschau). Das spart die
üblichen Rückfragen nach Version, Treiber und Logs. Die Zip-Datei enthält nur:

| Datei im Paket | Inhalt |
|---|---|
| `info.txt` | QuickXCP-Version und Build, Python, Windows-Version, Lizenzstand, eingestelltes CAN-Interface, Vector-Treiber (Pfad und Version der `vxlapi64.dll`) und angeschlossene Vector-Kanäle mit ihrem Zustand (aktiv, Bitrate, Ausgang stumm, eigene offene Ports; ohne Seriennummer) |
| `doctor.txt` | Bericht der Inbetriebnahme-Prüfung (im Fenster nur die Dateiprüfung; mit Verbindung: `doctor` in der Befehlszeile – das Ergebnis steht dann im Log – bzw. `support --online` in der CLI) |
| `quickxcp.log` | Programm-Log (die letzten 2 MB) |
| `logs/detail.log`, `logs/detail.log.1` | Detail-Log der letzten Sitzung |
| `logs/reset_*.txt` | Verlauf vor einem Steuergerät-Neustart, falls vorhanden |

**Nicht** enthalten sind ELF, A2L, Map-Dateien, Messdaten, Projekte, Messseiten, DBCs und
Geräteprofile. Vor dem Speichern zeigt QuickXCP die Liste mit Größe und Herkunft jeder Datei;
den Speicherort wählen Sie selbst. **QuickXCP versendet nichts.** Logs und Prüfbericht können
Daten Ihres Steuergeräts und Projekts enthalten – Pfade und Dateinamen (oft mit Kunden- oder
Projektnamen), CAN-IDs, Variablennamen mit Adressen und Inhalte von CAN-Frames. Das Paket
deshalb vor der Weitergabe ansehen. Der CLI kann man ein ELF und `--a2l` für den doctor-Bericht mitgeben; die Dateien
selbst kommen nicht ins Paket.

---

## 18. Änderungshistorie

### 0.4.3

**Beim Update von 0.4.2 beachten:** vorher `%APPDATA%\QuickXCP` und die Projektordner sichern; 0.4.3 läuft 90 Tage nach dem Bau ab. Mit dem eingebauten Standardprofil wird nicht mehr geschrieben
(nur noch im Demo-Projekt mit dem Simulator) – zum Schreiben ein eigenes Geräteprofil anlegen.
`quickxcp-cli read`, `params diff` und `params save` brauchen jetzt `--iface`; Skripte, die
sich auf den stillen Simulator verlassen haben, mit `--iface sim` ergänzen. Projekte, deren
Versionsangaben eine Vorlage aus mehreren Variablen nutzen, haben Format 6 und sollten nicht mehr
mit 0.4.2.4 oder älter gespeichert werden. Die Claude-Skills haben englische Namen
(`measurement-page`, `analyze-measurement`, `test-plan`, neu `test-run` …); unveränderte Kopien
unter den alten Namen entfernt das Setup in Claude Code selbst, in claude.ai die alten von Hand
löschen (Kapitel 13).

- **Messen und Aufzeichnen im Ablauf:** `measure [ZEIT]` startet die Messung wie F9 und wartet
  auf das Steuergerät; antwortet es nicht, wird die Messung gestoppt und der Ablauf bricht ab.
  `measure stop` beendet sie. `record [NAME]`, `record stop` und `record discard` zeichnen im
  Ablauf auf; ein abgebrochener Ablauf behält seine Datei (Link *Verwerfen* schiebt sie nach
  `_rejected`, nie gelöscht).
- **Schreibfreigabe vor dem Start:** Ein Ablauf, der schreibt (`write`, `can`, `gen` …), fragt bei
  gesperrtem Schreiben einmal vor dem Start („Freigeben und starten“ / „Abbrechen“).
- **Befehlszeile:** Tab ergänzt je nach Stelle Befehl, Ablauf oder Variable; nach `run ` erscheint
  eine Auswahlliste der Abläufe, bei Vertippern ein Vorschlag („meintest du `write`?“).
- **Strg+Z/Strg+Y für alles:** ein gemeinsamer Verlauf für Inhalt (Variablen, Seiten, Busse,
  Profil, Versionsangaben) und Ansicht (Seitenwechsel, Anordnung, maximierter Bereich, Zoom);
  er übersteht Seitenwechsel, Neuladen des ELF und Speichern.
- **Haltecheck:** Ein herunterzählender Zähler, der erst nach dem Schreiben anläuft, gilt nicht
  mehr als „überschrieben“.
- **Detail-Log:** Mit *Debug-Meldungen im Log anzeigen* stehen ELF-Stand (Prüfsumme) und
  Seitenwechsel als graue Zeilen im Log.
- **Handbuch:** neues Kapitel 15 *Anwendungsbeispiele*; Demo-Ablauf `inbetriebnahme.txt`.
- **VS Code (Erweiterung 0.2.6):** Das Panel zeigt die Werte der Messseite wahlweise als
  kompakte *Liste*; *Auswahl messen* (Strg+Alt+M) nimmt alle messbaren Variablen eines markierten
  Codeabschnitts auf. Plots im Panel neu gezeichnet, neues Symbol.
- **Aufzeichnungen eines Ordners durchsuchen:** `quickxcp-cli mdf Messungen --when "g_temp > 90"`
  zeigt, in welchen Aufzeichnungen des Ordners eine Bedingung gilt – je Datei Anzahl der Abschnitte,
  erster Zeitpunkt und Dauer. Statt des Ordners geht auch ein Muster wie `"Messungen\**\*Fahrt*.mf4"`.
- **Aufzeichnen vergessen:** *Messung → Plotverlauf als Aufzeichnung speichern* (Umschalt+M,
  auch im Rechtsklickmenü des Plots) speichert, was der Plot seit dem Messstart hält, als MF4
  bzw. CSV im Ablageordner – während der Messung oder nach dem Stoppen bis zum nächsten F9.
  Nach einer Messung ab 30 s ohne Aufzeichnung erinnert eine Logzeile mit Link daran.
- **KI-Handbuch:** `quickxcp-cli agents` gibt jetzt ein Handbuch für KI-Assistenten über das
  ganze Programm aus – Oberfläche und Abläufe, alle Menüs, alle Konsolenbefehle (u. a. `doctor`),
  die Meldungen mit `[?]` samt Abhilfe, Dateien und jeden Kommandozeilen-Befehl. Der neue
  Claude-Skill `quickxcp` (vom Setup eingerichtet) lässt Claude Code es bei Fragen zu QuickXCP
  selbst abrufen. Andere Assistenten siehe Kapitel 13.
- **Breite Messseiten lesbar:** Neue Anordnung *Messtabellen in Reihen* (Rechtsklick auf den
  Titel einer Messtabelle bzw. *Ansicht → Messtabelle → Tabellen dieser Seite*): so viele
  Tabellen nebeneinander, wie lesbar Platz haben, der Rest in weiteren Reihen. *An Bildschirm
  einpassen* legt zu schmale Tabellen jetzt zuerst in Reihen und stapelt erst als Reiter, wenn
  auch die Höhe nicht reicht. Neu: *Diese Ansicht für alle Tabellen der Seite* überträgt
  Spaltensatz, Zoom und Namensmodus einer Tabelle auf alle anderen (Kapitel 7, *Mehrere
  Messtabellen*). Einpassen nimmt jetzt **Strg+Z** zurück (auch die Fenstergröße); der Link
  *Rückgängig* in der Logzeile entfällt.
- **Messtabellen nach dem Einpassen:** Nach *An Bildschirm einpassen*, *Rückgängig*, Verschieben
  oder Maximieren bleibt keine leere Reiterleiste mehr stehen; eine Tabelle steht nie zugleich
  als Reiter und als eigener Bereich.
- **Plot-Raster:** Im dunklen Design ist das Raster nur noch halb so kräftig, im hellen etwas
  deutlicher.
- **Suche auf anderen Messseiten:** Steht ein Strg+P-Treffer nur auf anderen Seiten, zeigt der
  Grautext „auch auf …“; Enter fügt ihn weiter der aktiven Seite hinzu, ein Klick auf den Hinweis
  wechselt zur Seite und markiert die Zeile. Im Variablenbaum steht der Hinweis im Tooltip.
- **Update verfügbar:** Lange Versionshinweise lassen sich mit Maus und Tastatur scrollen, statt
  am Fensterrand abgeschnitten zu werden; gekürzte Hinweise enden mit „…“.
- **Abläufe über einen Neustart:** `wait` und `ask … until` warten weiter, wenn das Steuergerät
  während des Wartens neu startet (z. B. Zündungswechsel) und QuickXCP wieder verbindet; das
  Zeitlimit läuft durch; ein `wait`, das erst während des Wiederverbindens beginnt, wartet
  ebenso. `check` zählt dann mit „Verbindung unterbrochen“ als fehlgeschlagen. Kein
  Konsolenbefehl zeigt bei Neustart oder Trennen mehr einen internen Python-Fehlertext (INT-24).
- **Testabläufe:** `ask "TEXT"` fordert im Ablauf zu einer Handlung auf und wartet auf
  *Weiter* (setzt dann einen Marker); Zeilen nach `cleanup` laufen immer zum Schluss, auch nach
  `stop` oder einem Fehler.
- **Testabläufe:** `ask "TEXT" until BEDINGUNG [ZEIT]` wartet auf eine Handlung des Testers und
  schließt die Karte von selbst, sobald die Bedingung im Steuergerät gilt (z. B. `ask
  "Override-Schalter ausschalten" until ovr_speed_on==0 10s`); die Karte zeigt Bedingung, Wert und
  Restzeit. Zeitlimit überschritten bricht ab wie `wait`, *Trotzdem weiter* übernimmt von Hand.
  Das Demo-Projekt zeigt es im Testfall TC_03 von `ablauf_demo.txt`.
- **Signalgenerator `gen`:** Rampe, Sprung, Rechteck und Sinus laufen im Hintergrund über den
  normalen Schreibweg; `gen stop` schreibt den Ausgangswert zurück, `wait gen` wartet auf den
  Endwert. `gen play fahrt.mf4 M2..M5 VAR=KANAL …` spielt eine Aufzeichnung (MF4/CSV) auf bis zu
  8 Variablen gemeinsam ab, mit Zeitfenster per Marker und Hinweis bei abweichender Einheit.
  Am Ablaufende gehen die Ausgangswerte erst nach dem Aufräumteil zurück.
- **Demo-Projekt:** Fahrzeugmodell mit Override-Schalter, Demo-Abläufe und eine Demo-Fahrt.
- **Markerfarbe per Konsole:** `mark --farbe rot Schritt 3 Ende` (auch `--color red`, `#RRGGBB`)
  färbt den Marker im Plot – praktisch in Abläufen (`run`), um START und Ende eines Testfalls
  zu unterscheiden. In der MF4 steht die Farbe im Kommentar des Ereignisses (ASAM
  `common_properties`); ältere Versionen und andere MF4-Werkzeuge lesen Name und Text wie bisher.
  Die CSV bleibt ohne Farbe, ihre Markerzeilen ändern sich nicht.
- **Marker im Plot:** Liegen viele Marker dicht, überdecken sich ihre Beschriftungen nicht
  mehr – was nicht passt, endet auf „…“ (voller Text im Tooltip, beim Hineinzoomen wieder ganz).
  **Umschalt+N** bzw. der neue Marker-Umschalter in der Titelleiste des Plots blendet alle Marker
  samt Überlast/Verlust aus und wieder ein (gemerkt für den nächsten Start); **N** blendet sie
  wieder ein. Im leeren Markerfeld tippt Umschalt+N jetzt ein großes „N“.
- **Kurvenfarben hell:** Platz 4 ist jetzt ein tiefes Violett statt Indigo und lässt sich so
  auch als dünne Linie klar von Platz 1 (Blau) trennen; gespeicherte Seiten übernehmen es von selbst.
- **A2L im Build-Prozess:** `quickxcp-cli a2lupdate … --strict` endet mit Exit-Code 2, wenn
  Objekte nicht angepasst wurden (Typ/Größe abweichend, nicht im ELF, nicht im Text); die Datei
  wird trotzdem geschrieben. Ein fehlender Ausgabeordner wird angelegt statt mit einer unklaren
  `.tmp`-Meldung abzubrechen.
- **Versionsangaben aus mehreren Variablen:** In der Spalte „Variable“ setzt eine Vorlage wie `{fw.major}.{fw.minor}.{fw.build}` oder `{fw.tag.letter:A}{fw.tag.number}` die Werte zu einer Zeile zusammen (Formate `03`, `X`, `04X`, `A`, `c`). Projekte mit Vorlage haben Format 6. Vorschläge beim Tippen gelten auch im Platzhalter am Cursor.
- **Version:** Die erste Zeile im Log nennt die QuickXCP-Version („QuickXCP <Version> gestartet“), und der Kopf jeder Aufzeichnung (CSV und MF4) enthält „QuickXCP <Version>“.
- **Beschreibung bearbeiten:** Die Hinweiszeile „Markdown: **fett** …“ unter dem Quelltext ist weg; alle Schreibweisen zeigt der Spickzettel unter „?“.
- **Beschreibung extern öffnen:** Bilder kommen als Kopie neben die exportierte Datei, damit jeder Markdown-Betrachter sie anzeigt (vorher fehlten sie z. B. in VS Code).
- **Messseite per Doppelklick beim Start:** QuickXCP öffnet die Seite erst, wenn das letzte Projekt mit A2L und ELF fertig geladen ist. Fatale Qt-Fehler und harte Abstürze stehen jetzt in `quickxcp.log`.
- **Messseite per Doppelklick, Nachbesserung:** Die Seite kommt erst, wenn das Fenster angezeigt ist und das Laden seit einer Sekunde ruht. Ein zweiter Doppelklick, während QuickXCP noch hochfährt, wartet auf das erste Fenster, statt ein zweites zu öffnen. Eine `.qxpage` des offenen Projekts ins Fenster gezogen wechselt nur auf diese Seite, statt eine Kopie „(2)“ anzulegen.
- **Claude-Skills:** Eine wieder entfernte eigene Notiz gilt nicht mehr als Änderung, auch wenn der Editor Zeilenenden oder Leerzeilen am Ende anders speichert.
- **Versionsangaben – Tippfehler sofort sehen:** Der Dialog markiert eine falsche Vorlage, eine Variable, die nicht im ELF steht, oder ein unpassendes Format schon beim Eingeben mit einem Warndreieck (Grund im Tooltip), auch ohne Verbindung.
- **Versionsangaben:** Zeilen lassen sich ziehen und mit Alt+↑/↓ verschieben. Das Feld „Variable“ schlägt wie die Suche im Variablenbaum vor – volle Pfade mit Struct-Membern und Array-Elementen, mehrere Wörter in beliebiger Reihenfolge.
- **Messseite per Doppelklick:** Ein Doppelklick auf eine `.qxpage` im Explorer öffnet sie in
  QuickXCP – läuft QuickXCP schon, als neuer Reiter im offenen Fenster statt in einem zweiten.
  Wie beim Ziehen ins Fenster ohne Prüfung; gehört die Datei schon zum offenen Projekt, wechselt
  QuickXCP nur auf die Seite, während einer Aufzeichnung öffnet es nichts. Der Installer fragt
  dafür nach (*Messseiten (.qxpage) per Doppelklick in QuickXCP öffnen*, vorgewählt). Hat Windows
  für `.qxpage` schon ein anderes Programm fest gewählt, einmal *Öffnen mit → QuickXCP → Immer*.
  *Öffnen mit → Standardprogramm* am Reiter und *Bearbeiten* im Explorer öffnen den
  Windows-Editor (INT-06).
- **Plot:** Im dunklen Design leuchten die Kurven in Neonfarben (Cyan, Gelb, Pink, Violett …);
  das helle Design behält seine Farben.
- **Tastenkürzel (F1):** Die Liste öffnet als Seite der Schublade statt als eigenes Fenster,
  mit Suchfeld, Gruppen statt Spalte „Bereich“ und umbrechender Funktion; die Kürzel des
  Hauptfensters bleiben dabei aktiv, Esc bzw. ein zweites F1 schließt sie.
- **Schreibschutz:** Mit dem eingebauten Standardprofil lehnt QuickXCP jedes Schreiben ab
  (Tabelle, Parametersatz, Konsole, CLI) – seine Speicherkarte passt nur zum AURIX TC3xx.
  Der rohe Konsolenbefehl `xcp` schreibt nicht mehr (DOWNLOAD & Co. gesperrt, dafür `write`).
  Konsolenbefehl `write` prüft Grenzen der Messseite und Warnungen (64 Bit, Bitfeld) und
  schreibt dann nicht; `write!` schreibt trotzdem.
- **CLI:** `read` liest nicht mehr still aus dem Simulator; Dateifehler (Tippfehler im
  Dateinamen, kein ELF) erscheinen als eine Zeile statt als Traceback (`-v` zeigt ihn).
- **Dateien aus neueren Versionen** werden nicht mehr automatisch gespeichert; *Projekt
  speichern* fragt vorher einmal („Trotzdem speichern“).
- **VS Code (Erweiterung 0.2.4):** Steht der Cursor außerhalb einer Funktion auf einem einzelnen
  Struct-Element, etwa in der Typdeklaration im Header, nehmen Messen, Live-Plot, Entfernen,
  Lesen und Schreiben den vollen Pfad, wenn das Element nur in einer Variablen vorkommt
  (`speed` → `g_motor.speed`); sonst nennt die Meldung die Kandidaten. Dafür braucht es einen
  C/C++-Sprachserver; der Hover macht das nicht. Die Erweiterung läuft jetzt auch in Ordnern im
  eingeschränkten Modus (*Restricted Mode*, Ordner nicht vertraut); dort gilt `quickxcp.bridgeFile`
  nur aus den Benutzereinstellungen. Erweiterung neu installieren (liegt QuickXCP bei) und das
  VS-Code-Fenster neu laden (*Entwickler: Fenster neu laden*).
- **Behoben:** *Neues Geräteprofil* aus einer Map-Datei mit den Spalten *Used/Free* (HighTec,
  erweiterte Map) ordnete **alle** Speicherbereiche als Flash ein – Schreiben war dann
  nirgends möglich. Jetzt werden Bereiche mit eindeutigem RAM-Namen (z. B. `dspr0`, `pspr1`,
  `lmuram`, `dlmu0`, `dam0`) als RAM vorgeschlagen, alle anderen bleiben gesperrt. Bereits so
  angelegte Profile: bei den RAM-Bereichen `kind = "ram"` eintragen.
- **A2L für andere Werkzeuge nachziehen:** `quickxcp-cli a2lupdate app.elf app.a2l -o neu.a2l`
  schreibt eine Kopie der A2L mit den Adressen aus dem ELF (nur veraltete ECU_ADDRESS bzw.
  CHARACTERISTIC-Adressen; Typabweichungen werden nur gemeldet, das Original bleibt unverändert).
- **doctor erkennt belegte Vector-Kanäle:** Ist der Kanal schon von einer anderen Anwendung mit
  anderer Bitrate oder stummem Ausgang aktiv, meldet doctor das mit Abhilfe, statt zu Bitrate und
  Verkabelung zu raten; „incompatible settings“ ist ein eigener Befund. Eigene offene Ports stehen
  je Kanal in doctor und im Supportpaket.
- **Behoben:** Nach dem Update zeigten Startmenü und Task-Manager noch das alte Programmsymbol
  (die Verknüpfungen zeigen jetzt auf ein Symbol je Version).
- **Behoben:** Wurde QuickXCP hart beendet (Absturz, Task-Manager), lief der Arbeitsprozess für
  das Laden von A2L bzw. ELF weiter und blockierte Installer und Build. Er beendet sich jetzt selbst.
- **Messseite von außen:** `quickxcp-cli page --send SEITE.qxpage` übergibt eine Messseite an die
  laufende QuickXCP (Brücke, `page.import`): Sie wird gegen ELF, A2L und DBC geprüft und als neue
  Seite angelegt; `--dry-run` prüft nur, `--force` übernimmt trotz Befunden. Schreibt nie ins
  Steuergerät, während einer Aufzeichnung abgelehnt.
- **Seitenwechsel:** Seiten mit vielen Messtabellen wechseln nach dem ersten Besuch ohne
  spürbare Verzögerung (Tabellen und Auswahlfelder werden wiederverwendet).
- **Tabelle und Plot gekoppelt:** Namen an einer Kante, feste Plotfarbe je Variable (in der Seite
  gespeichert); Maus, die kurz auf einer Zeile ruht, hebt ihre Kurve hervor (2 px, übrige
  gedämpft), Maus über einer Kurve tönt nur ihre Zeile (die Kurven bleiben ruhig); ausgeblendete
  Kurven haben einen grauen Farbstrich. Strg+P und der
  Variablenbaum springen zu einer schon vorhandenen Variable statt sie doppelt anzulegen.
- **Messtabelle ruhiger:** Ansicht als ein Knopf (Symbol mit ▾), Fensterknöpfe erst beim Überfahren,
  Minimal ohne Spaltenkopf; lange Strukturpfade mit gedämpftem Anfang.
- **Beschreibung der Messseite:** zum Lesen da (Bearbeiten per Doppelklick, Stift oder F2),
  Abschnitte aufklappbar, „extern öffnen“; Überschriften größer, Tabellen mit getöntem Kopf,
  mehr Luft zwischen Aufzählungspunkt und Text. Neu: Hinweiskästen wie auf GitHub
  (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`), Sprünge zu Überschriften
  (`[Text](#anker)`) und lokale Bilder relativ zur Messseite (`![Text](img/aufbau.png)`, keine
  Netzpfade); „?“ in der Schublade öffnet einen Spickzettel mit kopierbaren Beispielen.
  Variablennamen als Inline-Code (`` `g_sine` ``), die auf der Seite stehen, tragen den Farbstrich
  ihrer Kurve; Zeigen tönt die Zeile und hebt die Kurve hervor, ein Klick wählt die Zeile.
- **Claude-Skills:** Das Setup aktualisiert die Skills unter `%USERPROFILE%\.claude\skills` mit
  (Aufgabe vorgewählt, auch beim stillen Update) – nur unveränderte Ordner; geänderte bleiben,
  die neue Fassung liegt daneben in `.quickxcp-neu`. `quickxcp-cli skills` zeigt den Stand.
- **Detail-Log:** Jeder Start beginnt mit einer Zeile zu Version, Python, Windows und Sprache.
- **Behoben:** Mit Vector-Hardware scheiterte das Verbinden nach längerer Sitzung mit offener Liste
  *Busse & Datenbanken* („environment variable is longer than 32767 characters“).

### 0.4.2

**Beim Update von 0.4.1 beachten:** vorher `%APPDATA%\QuickXCP` und die Projektordner sichern;
Messseiten (mit dem Zeitpunkt der letzten Änderung, Beschreibung oder Schutz) und Projekte mit
Versionsangaben, Lage der Cursorbox, ausgeblendeten Seiten oder Gruppen speichert 0.4.2 in Format 5 – 0.4.0 und 0.4.1 öffnen sie mit Warnung, behalten diese Angaben beim Speichern, werten
sie aber nicht aus (dort sind alle Reiter sichtbar), und eine geschützte Seite lässt sich dort nicht speichern (Datei
schreibgeschützt); wer Projekte teilt, aktualisiert alle Plätze zugleich; das Menü *Werkzeuge* ist in *Datei →
Einstellungen …* aufgegangen; 0.4.2 läuft 90 Tage nach dem Bau ab.

- **Alle Seiten: suchen, ausblenden, gruppieren** (BED-45): Knopf **▾** neben **+**
  (Strg+Umschalt+L) öffnet die Liste aller Messseiten – Suche mit Enter, Haken = Reiter
  sichtbar, Ziehen oder Alt+↑/↓ sortiert, Gruppen als zweite Ebene (gemeinsam aus- und
  einblenden). Rechtsklick auf den Reiter → *Ausblenden* bzw. *In Gruppe*, Strg+Z macht es
  rückgängig. Eine ausgeblendete Seite, die man öffnet, hat vorübergehend einen kursiven
  Reiter. Gespeichert im Projekt (`hidden_pages`, `[[group]]`), gilt für alle. Die
  Pfeilknöpfe am Ende der Reiterzeile entfallen.
- **Erklärung im Log** (BED-62, BED-63): `[?]` hinter Meldungen öffnet ein Feld mit Ursache
  und Abhilfe, deutsch und englisch – Verbindungsaufbau, DAQ (Speicher, Überlast, Buslast,
  Polling), Empfangspuffer, Schreiben und ELF-Abgleich (Abschnitt *Fehlersuche*).
- **Einstellungen …** (*Datei*, **Strg+,**): Sprache, Dunkles Design, Projekt automatisch
  speichern, Debug-Meldungen im Log, Update-Suche, Testversionen, Git-Angaben und Fensterrahmen auf
  einer Seite der Schublade; Änderungen gelten sofort, Sprache und Fensterrahmen nach einem Neustart. Das Menü *Werkzeuge* entfällt: Detail-Log unter
  *Hilfe* und per Rechtsklick ins Log, Schreib-Log-Ordner unter *Kalibrierung*. Die Sprache
  wechselt ohne Rückfrage, *Jetzt neu starten* steht unten auf der Seite. *Kompakte
  Titelzeile* heißt jetzt umgekehrt *Windows-Fensterrahmen verwenden* (an = Windows-Rahmen).
- **Rechtsklick in der Messtabelle** (BED-77): je angeklickter Stelle ein Menü, höchstens zwei
  Ebenen. Zeile/Kachel: Plotbereich, Erfassung, Zahlenformat (mit D/H/B), Umrechnung,
  Schrittweite, *In Tabelle* (verschieben/kopieren), Entfernen, *Tabelle „…“*. Spaltenkopf:
  Spaltensatz und – nur hier – die Spaltenauswahl. Titel, Reiter, freie Fläche: *Ansicht*
  (Standard / Minimal / Parametrieren / Große Anzeige) wie der Ansichtsknopf im Titel, Namen,
  Köpfe, Breiten, Neu/Umbenennen/Löschen, *Alle Tabellen anordnen*; die Fensterbefehle
  stehen unter *Ansicht* und *Layout ▾*. *Darstellung* und *Wert* entfallen; Mini-Kurven nur unter *Ansicht → Messtabelle*.
- **Meldungen nach einer Regel** (BED-49): Die Statusleiste zeigt die letzte Meldung im Wortlaut
  des Logs, Warnungen bleiben länger stehen; Log, Statusleiste und Zustandsfelder sagen dasselbe.
- **Legende und Cursorbox sind ein Element** (BED-65): Jeder Plotbereich hat eine Box mit
  Farbstrich, Name und Einheit seiner Kurven; mit Cursor kommen in derselben Box die Werte
  (und auf Wunsch die Statistik) dazu, mit einem Cursor im selben Aufbau wie mit zweien. Eine
  Lage je Bereich (Griff ⠿ erscheint über der Box), ein Rechtsklickmenü (Kurve entfernen bzw.
  anderer Bereich, Statistik, *Lage zurücksetzen*, *Legende ausblenden*); Klick auf den
  Farbstrich blendet die Kurve aus. Die automatische Ecke springt nicht mehr während der
  Messung oder beim Ziehen eines Cursors. Der Legenden-Knopf schaltet genau diese Box; wer bei
  ausgeschalteter Legende einen Cursor setzt, bekommt einmal einen Hinweis in der Statusleiste.
- **Behoben:** Messtabellen nebeneinander ließen sich nicht schmaler ziehen, und das Fenster
  wurde breiter als der Bildschirm – ein langer Tabellenname und die Checkliste „Erste Messung“
  legten die Mindestbreite fest; mit offener Schublade (z. B. *Busse & Datenbanken*) ragte es
  dann über den Bildschirmrand. Lange Titel enden jetzt mit „…“ (voller Name im Tooltip), bei
  wenig Platz verschwinden die Zusatzknöpfe im Titel (Tabellenansicht, Plot-Werkzeuge; Kürzel
  wie **F5**, **L**, **P**, **G** gehen weiter).
- **An Bildschirm einpassen** (Strg+Umschalt+F, Ansicht › Layout und Rechtsklick auf eine
  Titelleiste): Passt das Fenster nicht auf seinen Monitor oder werden die Messtabellen zu
  schmal für Name und Wert (unter etwa 260 px), kommen die rechten Tabellen einer Reihe als
  Reiter auf ihre linke Nachbarin; die übrigen werden gleich breit, die Spaltenbreiten
  automatisch, das Fenster liegt danach ganz auf seinem Monitor. Es wird nichts geschlossen –
  Plot, Konsole, Trace und Variablenbaum bleiben, wie sie sind. Die Logzeile nennt die
  Zahl der gestapelten Tabellen (Namen im Tooltip) und hat gleich dahinter einen Link **Rückgängig** (Anordnung, Fenstergröße und von Hand
  gezogene Spaltenbreiten wie vorher). Wird das Fenster von selbst breiter
  als der Bildschirm (zu viele Bereiche nebeneinander), steht im Log eine Warnung mit dem
  Befehl als Link; umgeordnet wird dabei nie von selbst.
- **Neue Tastenkürzel:** **F3** öffnet und schließt *Busse & Datenbanken*; **Strg+Umschalt+C**
  passt die Spaltenbreiten aller Messtabellen wieder automatisch an (Ansicht › Messtabelle).
- **Checkliste „Erste Messung“** steht nur noch auf der Startseite, nicht mehr als Leiste über
  der Messtabelle. Eine leere Messtabelle nennt stattdessen den nächsten Schritt (noch kein
  ELF geladen, noch keine Hardware für den Bus).
- **Behoben:** Geräteprofil anlegen: In der Speicherkarte lässt sich die Spalte *Name* wieder
  schmaler ziehen; *Art* füllt den Rest und ist nicht mehr zu eng.
- **Behoben:** *Busse & Datenbanken*: Die gesperrte Bitrate des Simulator-Busses bleibt auch
  in der ausgewählten Zeile grau (abgewählte Busse ebenso).
- **Schublade und Seitenreiter:** Die Schublade (Busse & Datenbanken, Geräteprofil, …) ist
  jetzt eine flache Seitenleiste von der Hauptleiste bis zur Statusleiste und gleitet beim
  Öffnen und Schließen; Breite ziehen und Doppelklick wie bisher. Die Messseiten-Reiter sind
  eine eingefasste Leiste mit Unterstrich in der Seitenfarbe.
- **Messseite schützen** (BED-44): Rechtsklick auf den Reiter → *Seite schützen*; die Seite
  lässt sich dann nicht versehentlich ändern, die Datei ist schreibgeschützt (siehe
  [Seite schützen](#seite-schützen)).
- **Beschreibung der Messseite** (INT-03): Ziel und Beschreibung je Seite (Markdown),
  Rechtsklick auf den Reiter → *Beschreibung …*. Die Schublade bleibt beim Seitenwechsel
  offen, Strg+Z wirkt auch in der formatierten Ansicht und nach einem Klick in die Messseite
  (bis an der Messseite etwas geändert wird), Strg+Mausrad ändert die Schriftgröße.
- **Cursorbox je Messseite** (BED-56): Lage und aufgeklappte Statistik der Cursorbox gelten je
  Messseite und stehen im Projekt (bisher je Arbeitsplatz für alle Seiten gleich). Seiten ohne
  eigene Lage übernehmen nach dem Update die bisherige, bis das Projekt gespeichert ist; eine
  geschützte Seite behält ihre Lage.
- **Kopie speichern unter … / Seite aus Datei hinzufügen …** (BED-60): ersetzen *Exportieren*
  und *Importieren*; im Menü *Datei* als zwei Einträge statt Untermenü. Verhalten unverändert:
  ungeschützte Kopie des aktuellen Stands.
- **Reiter ziehen:** Die Reiter folgen beim Ziehen sofort; gespeichert wird erst beim Loslassen.
- **Letzte Seite je Projekt** (BED-72): Jedes Projekt öffnet mit der Messseite, die zuletzt
  aktiv war (gemerkt am Arbeitsplatz, nicht im Projekt).
- **Ruhigere Oberfläche** (BED-76): Schrift in vier klar getrennten Stufen, nie reinweiß oder
  reinschwarz; Menüleiste in Ruhe gedämpft, beim Überfahren voll. Statt vier Layout-Knöpfen ein
  Knopf *Layout ▾* mit Menü.
- **Geändert am und Git** (INT-08): Zeitpunkt der letzten inhaltlichen Änderung je Seite;
  in einem Git-Ordner zusätzlich, wer zuletzt eingecheckt hat und ob die Seite davon abweicht.
- **Versionsangaben** (INT-07): *Datei → Projektdateien → Versionsangaben …* hält fest, welche
  Variablen den Software-Stand enthalten; QuickXCP liest sie beim Verbinden, warnt bei
  Abweichung in der Statusleiste und schreibt sie in den MF4-Kopf.
- **Marker mit Text** (AUF-06): Text am Marker eingeben und bearbeiten, gespeichert in MF4
  und CSV; in der Konsole `mark <Text>`.
- **Plot: Cursorbox** (BED-54, Nachbesserung): Die Cursorbox lässt sich während der
  Messung ziehen, ohne zurückzuspringen, und zeigt je Zeile gleich viele, höchstens drei
  Nachkommastellen nach dem Wertebereich.
- **Erster Start im Design von Windows** (BED-55): Ein neuer Arbeitsplatz startet hell oder
  dunkel wie der App-Modus von Windows; danach gilt die eigene Wahl (Strg+D). Bestehende
  Arbeitsplätze bleiben unverändert.
- **Farben passend zum Erscheinungsbild:** Im hellen Design sind Raster und Achsen im Plot
  leiser, die Kurven tiefer gefärbt (Palette „Juwel“, gleiche Farbfamilien wie im dunklen
  Design); dünne Kurven wirken auf Weiß dadurch satter.
  Messseiten-Reiter bekommen eine neue, gedämpfte Farbpalette; die erste Seite (auch im
  Demo-Projekt) trägt Heide, im dunklen Design etwas heller gezeichnet.
  Schon gespeicherte Seitenfarben bleiben unverändert.
- **Plot: Stufenspur** (BED-48): Ganzzahlen, Schalter und Enums als Stufen statt schräger
  Linien; der Cursor zeigt dort den gehaltenen Wert. Nicht langsamer als bisher (seltene
  Wechsel werden sogar schneller aufbereitet).
- **Plot: Statistik zwischen den Cursorn** (BED-47): Mit beiden Cursorn hängt das Kästchen
  **+** oben links in der Cursorbox (neben dem Griff) oder das Rechtsklickmenü der Box die
  Spalten Δy/Δt (mittlere Steigung), Min, Max und Ø zwischen C1 und C2 an (je Plotbereich,
  Enums ohne Mittelwert und Steigung, Schalter mit Anteil „ein“). Rechnet über alle Messpunkte, auch bei geladener
  Aufzeichnung; zugeklappt bleibt die Box wie bisher. Cursorboxen lassen sich am Griff ⠿
  bzw. an der Kopfzeile verschieben (Doppelklick: wieder automatisch).
- **Haltecheck** (SCH-07): 300 ms nach jedem Schreiben liest QuickXCP den Wert noch einmal;
  hat das Steuergerät ihn überschrieben (z. B. ein Eingang), warnt das Log, die Zeile
  bekommt ein ⚠ und das Schreib-Log einen Eintrag – für alle Schreibwege, beim Parametersatz
  gebündelt. Neues Simulator-Szenario *Eingang überschreibt geschriebenen Wert*, Abschnitt
  [Betriebszustände stimulieren](#betriebszustände-stimulieren).
- **Schliff** (BED-66, BED-67): Nach dem Schließen der Schublade bekommt das Feld von vorher
  den Fokus zurück (nicht mehr das Buslast-Feld). Reitermenü: Seitenfarben mit Namen (Heide,
  Stahlblau, …). Neue Cursor landen im Bereich mit Messwerten. Messpunkte (**P**) erst ab
  8 Pixel Abstand. Zu schmale Spaltenköpfe enden mit „…“; eine Spalte, die der rechte Rand
  der Messtabelle anschneiden würde, bleibt leer, bis man hinscrollt (kein „1“ statt „10“).
  In schmalen Tabellen behalten Array-Elemente den Namensanfang („g_sens…[3]“ statt „…[3]“).
  Das Textfeld für Marker verdeckt die Cursorbeschriftung „C2“ nicht mehr. Cursorbox: Zeiten
  von C1/C2 und Δt als Zeile *t (s)* unter den Spalten statt als breite Kopfzeile – die Box
  ist zugeklappt etwa ein Drittel schmaler; Spaltenkopf *Δ* statt *Δy*, 1/Δt aufgeklappt. **Strg+Umschalt+C**
  setzt auch im CAN-Trace die Spaltenbreiten zurück. *Versionsangaben*: *Entfernen*
  erst mit Auswahl, Hauptknopf *Übernehmen*. Titelzeile ohne Projekt nur „QuickXCP“,
  DAQ-Events in der Tabelle als „10 ms“, Name des eingebauten Profils auf Englisch übersetzt.
- **Behoben:** seltener Fehler im Plot beim Abbau eines Plotbereichs (QS-27). Beschreibung
  der Messseite: Der Haken nach einer Änderung schaltete sofort wieder in den Quelltext.
  Statusleiste: Kurz nacheinander kommende Meldungen stehen je mindestens 1 s.
  Speichern: „Zugriff verweigert“, wenn Virenscanner oder Suchindex eine Seitendatei kurz
  festhielten – QuickXCP fasst nach und meldet sonst verständlich. Beschreibung:
  Inline-Code (`g_motor`) mit leichtem Hintergrund.
  Das Demo-Projekt lässt sich auch nach dem Schützen der Demo-Seite wieder öffnen.
  Geänderte Messseiten tragen einen Punkt hinter dem Namen im Reiter (wie • im Titel).
  Simulator: Bei DAQ-Buslast über 100 % sendet er nur noch so viele Frames, wie die
  Bitrate trägt (wie ein echter Bus) – die Oberfläche bleibt bedienbar. Nach dem DAQ-Start
  zeigt die Statusleiste die Buslast-Warnung statt eines Hinweises „auf n ODTs verteilt“.
  *Vector* (HW-08): Scheiterte das Öffnen eines Kanals (z. B. beim Erkennen der Bitrate
  während einer Messung), blieb der Kanal belegt, bis keine XCP-Verbindung mehr zustande
  kam; er wird jetzt sofort wieder freigegeben.

### 0.4.1

**Beim Update von 0.4.0 beachten:** nichts Besonderes – Projektformat 4 bleibt, Projekte
lassen sich zwischen 0.4.0 und 0.4.1 hin und her öffnen; 0.4.1 läuft 90 Tage nach dem Bau ab.

- **Behoben:** Kurze Eingaben als Karte im Fenster (z. B. Messseite oder Messtabelle
  umbenennen) nahmen unter Windows keine Buchstaben an; Esc, Enter und Tab wirkten weiter.
- **Behoben:** Plot › Rechtsklick › *Weitere Plot-Einstellungen* › *Exportieren …* öffnete
  keinen Dialog. Jetzt öffnet der Export für den Bereich unter der Maus.
- **Behoben:** *Neues Projekt* zeigt ELF- und A2L-Pfad einheitlich mit Backslash.
- **Behoben:** *Busse & Datenbanken*: Die Bitrate des Simulator-Busses ist sichtbar gesperrt
  (grau, Tooltip „Simulator: Bitrate aus der A2L“) und verspricht keinen Klick mehr.
- **Geändert:** Der grüne Messpunkt auf dem Taskleistensymbol ist kleiner und sitzt in der Ecke.

### 0.4.0

**Beim Update von 0.3.0 beachten:** vorher `%APPDATA%\QuickXCP` und die Projektordner sichern;
Projekte, die 0.4.0 speichert, haben Format 4 (Messseiten im Ordner `qxpages`) und gehören
nicht mehr in 0.3.0 – wer Projekte teilt, aktualisiert alle Plätze zugleich; Schreiben aus
VS Code nur mit der Erweiterung 0.2.3 (war VS Code offen: *Fenster neu laden*, im
eingeschränkten Modus dem Ordner vertrauen); 0.4.0 läuft 90 Tage nach dem Bau ab.

- **2× Esc stoppt auch aus der Variablenliste:** Während einer Messung stoppen zwei Esc
  die Messung jetzt auch, wenn der Fokus in der Trefferliste oder im Suchfeld steht.
  Bisher sprang das erste Esc zurück ins Suchfeld und das zweite leerte die Suche – erst
  das dritte und vierte stoppten. Ohne Messung bleibt Esc dort Navigation.
- **Statusspalte mit Obergrenze:** Eine lange Meldung (z. B. „nicht geöffnet: PEAK-Adapter
  nicht angeschlossen …“) macht die Schublade nicht mehr fast fensterbreit; sie wird gekürzt,
  ganz steht sie im Tooltip.
- **Simuliert wird nur, wo „Simulator“ steht:** Lief der XCP-Bus auf dem Simulator, zeigten
  bisher alle Mitlese-Busse simulierte Botschaften – auch ein Bus mit PEAK oder Vector ohne
  angesteckten Adapter. Jetzt öffnet ein solcher Bus seine echte Hardware.
- **XCP-Bus vom Simulator wegwechseln:** Das Fenster hing dabei in einer Fehlerschleife
  (volle CPU). Jetzt entfällt die Simulator-Zeile mit Hinweis in der Statuszeile, Strg+Z holt
  sie zurück.
- **Esc schließt die Schublade immer:** Auch wenn der Fokus nach dem Öffnen in Plot,
  Tabelle oder Trace gewandert ist, schließt Esc zuerst die offene Schublade.
- **Busse & Datenbanken: Breite, Werkzeugzeile, Busnummer** (BED-53): Die Schublade öffnet
  so breit, dass alle Spalten samt *Status* ganz zu sehen sind; die rechte Kante lässt sich
  ziehen (Breite bleibt gemerkt, Doppelklick = Standard). *Erkennen* und die übrigen Knöpfe
  stehen als Werkzeugzeile über der Liste, die XCP-CAN-IDs direkt darunter. **Feste Busse:**
  „CAN n“ steht grau vor dem Namen, die Liste ist nach Nummer sortiert; zugeordnet wird die
  Hardware (ein vergebener Kanal tauscht zwischen den Bussen, das Projekt bleibt). Selten
  umnummerieren per Rechtsklick › *Nummer ändern* – eine vergebene Nummer tauscht,
  Signalpfade der Messseiten ziehen mit. Stift zum Umbenennen, kürzerer Status
  („✓ 131 Frames/s“, Warnkapsel bei abweichender Bitrate), Schublade 700 statt 820 px. Ein Begriff überall: „CAN n“ (Trace „CAN 2 · Antrieb“, Meldungen
  „Antrieb (CAN 2)“ statt „Kanal 2 – Antrieb“). XCP-Markierung als Symbol statt Zeichen.
- **Nach dem Handtest am Gerät** (BED-54): Die Zeitspalte im CAN-Trace passt sich Zeitbasis
  und Zoom an, die Uhrzeit steht samt Stunde da. *Empfang* steht ganz links in der
  Statusleiste, vor den Meldungen, und pulsiert ruhiger (einmal je Sekunde, größerer Punkt).
- **PEAK (PCAN)** (HW-04): Die absolute Zeit der PEAK-Frames stimmt jetzt (Trace,
  DBC-Signale im Plot und in der MF4, DAQ über PEAK); bisher lag sie um die Rechnerlaufzeit
  daneben. *Busse & Datenbanken* zeigt nur angeschlossene PEAK-Kanäle mit Gerätename, auch
  beim *Erkennen*. Verständliche Meldungen bei fehlendem Kanal, abgezogenem Adapter oder
  fehlender PCANBasic.dll. Hinweis auf fehlendes ACK, wenn beim Nur-Lesen eine einzige ID
  endlos wiederholt kommt.
- **Nachbesserungen aus dem PEAK-Handtest** (HW-05): Verstummt ein mitgelesener Kanal, der
  Verkehr hatte, für 3 s (Adapter abgezogen, Kabel gelöst), warnt das Log – bei PEAK mit
  „PEAK-Adapter abgezogen“ – und meldet, wenn wieder Frames kommen. *Erkennen* nimmt keine
  Bitrate mehr, bei der die Error-Frames überwiegen, und nennt nicht geöffnete Kanäle in
  der Abschlusszeile. Ein fehlgeschlagener DAQ-Start steht nur noch einmal im Log; fehlt
  die A2L des Projekts, erinnert QuickXCP beim Verbinden daran.
- **Messtabelle: Spaltensatz im Titel** (BED-36): Vier Symbole *Standard | Minimal |
  Parametrieren | Anzeige* ersetzen *Tabelle | Anzeige*; auch in Strg+P (*Spalten: …*).
  Jeder Satz hat seine eigene Spaltenauswahl (Rechtsklick auf den Spaltenkopf → *Spalten
  für „…“*), auch Minimal und Parametrieren; Variable und Wert bleiben immer.
- **Plot**: Die Cursorbox zeigt Enums, A2L-Texttabellen und DBC-Wertetabellen als
  „Text (Wert)“, z. B. `ST_RUN (1)` statt `1`.
- **Plot**: Jeder Plotbereich hat einen Rahmen rundum in der Farbe der Achsen (zwischen zwei Bereichen eine Linie).
- **Kommazahlen** in Tabelle und Kacheln ohne A2L-Format mit höchstens 4 Nachkommastellen
  (bisher 7 gültige Stellen, also teils 8 und mehr Nachkommastellen).
- **Menü Ansicht**: *Gehe zu* entfällt; Strg+1 … Strg+5 bleiben (F1, Strg+P).
- **Plotbereiche** (BED-35): Ein-/Ausblenden und Umsortieren deutlich schneller
  (Bereiche und ihre Kurven bleiben erhalten). Leere Bereiche im Menü ausgegraut.
- **Tastatur** (BED-33): CAN-Trace mit Strg+L (Filter, dort Strg+F in die Trace-Suche), Enter (in die Messtabelle),
  Strg+C (ganze Zeile) und Befehlen in der Palette; Bild↑/↓ blättert im Konsolen-Log. Ein
  Klick auf einen Messseiten-Reiter gibt ihm den Fokus: F2 benennt um, ←/→ wechselt die
  Seite; auf einem Messtabellen-Reiter benennt F2 die Tabelle um. F1 listet auch die Kürzel von Konsole und Reitern.
- **Plot**: Klick auf den Namen in der Legende bzw. auf die Zeile der Cursorbox wählt die Kurve
  (Cursor und Messtabelle, Zeile wird ins Bild gescrollt). Ein Klick neben einer Cursorbeschriftung „C1“ wird nicht mehr
  verschluckt. Ein angehaltener Plot zeigt wie der CAN-Trace „Angehalten“ am Knopf und
  zeichnet keine neuen Messwerte mehr in den sichtbaren Bereich.
- Handbuch: Abschnitt *Kommandozeile oder Oberfläche?* ([14](#14-kommandozeile-quickxcp-cliexe)),
  Schnellstart ohne doppeltes F9.
- *Hilfe → Testversionen erhalten*: Testbuilds über den eingebauten Updater (Beta-Kanal,
  Standard aus), siehe *Updates*.
- **Busse & Datenbanken**: Ein Bus ohne Hardware heißt „XCP-Bus“ bzw. „CAN 2“ und zeigt ein
  Auswahlfeld; ein Klick, Enter oder F2 öffnet es. Über F9 oder die Checkliste ist die
  Auswahl gleich offen. Ohne A2L steht bei der Bitrate „aus Profil“.
- **Demo-Projekt**: jedes Signal in einem eigenen Plotbereich, geöffnet mit dem Layout *Plot
  groß*; die vorige Anordnung kommt beim Verlassen der Demo wieder.
- **Startgröße**: Das Fenster öffnet nie größer als der Bildschirm.
- **Strg+P**: Variablen zeigen nur Typ und Adresse; ✓ = schon in der Tabelle, + = hinzufügen.
  Was nicht passt, fällt ganz weg (zuerst die Adresse).
- **Falsches Paar**: Passen A2L und ELF offenbar nicht zusammen, warnt das Log schon beim Laden.
- **`doctor`** prüft das ELF zusätzlich per Prüfsumme gegen das Steuergerät; eine gleiche
  EPK allein bestätigt das ELF nicht mehr.
- **Plotbereiche P1–P9** statt 1–4, einzeln ausblendbar (Ziffern in der Titelleiste des
  Plots, Strg+Umschalt+1…9, Alt+Klick = nur dieser Bereich); Einheit an der Y-Achse, wenn
  alle Signale eines Bereichs dieselbe haben. Das „?“ im Plot entfällt (F1). Messseiten mit
  P5–P9 haben Dateiformat 3; ältere Versionen warnen beim Öffnen.

### 0.3.0

**Beim Update von 0.2.2 beachten:** einmal die Lizenzbedingungen bestätigen; 0.3.0 läuft als
0.x-Version 90 Tage nach dem Bau ab (Hinweis 14 Tage vorher); eigene Projekte speichern mit
Strg+S; ein mit 0.3.0 gespeichertes Projekt nicht mehr mit 0.2.2 öffnen; aktive
`master_id`/`slave_id` in einem eigenen Geräteprofil gelten vor der A2L (QuickXCP warnt).

- **Schrittweise verstellen**: − / + in *Neuer Wert*, Strg+↑ / Strg+↓, Umschalt ×10,
  Strg ÷10; Schrittweite automatisch oder je Variable (Rechtsklick → *Wert → Schrittweite …*,
  einblendbare Spalte **Schritt**, gespeichert in der Seite).
- **Enum-Parameter** (auch A2L-Texttabellen) schreiben über eine Auswahlliste „Name (Zahl)“;
  Tippen filtert, eine freie Zahl bleibt möglich.
- **Schreiben freigeben ohne Dialog**: Strg+Umschalt+W gibt sofort frei, der Hinweis steht im Log;
  gesperrt zeigt der Spaltenkopf *Neuer Wert* ein Schloss und die Spalte öffnet keinen
  Editor. Nur wenn das ELF laut Abgleich nicht passt, fragt QuickXCP nach.
- **Bussignale aus dem CAN-Trace** in Messtabelle oder Plot ziehen.
- **CAN-Trace sortierbar** (Klick auf den Spaltenkopf); Variablenbaum ganz per Tastatur
  (Tab/↓ in die Trefferliste, Enter übernimmt, Esc zurück ins Suchfeld).
- **Aktiver Bereich sichtbar**: Der Bereich mit dem Tastaturfokus hat einen blau
  unterstrichenen Titel, die Messtabelle, in die neue Variablen gehen, einen gedämpft
  blauen.
- **Verschieben/Kopieren in eine andere Messtabelle** als getrennte Untermenüs;
  Menü-Überschriften (z. B. *Polling*, *DAQ*) sind jetzt sichtbar und erklären die Werte.
- **Busse erkennen mit ACK**: *Erkennen* beachtet *Nur lesen* des Busses (bisher immer
  Nur-Lesen – ein Steuergerät allein am Kanal wurde so nie erkannt); nur Error-Frames heißt
  jetzt nicht mehr „kein Verkehr“.
- **CAN-Trace zeigt den Hardware-Kanal**: Spalte *Bus* und Kanalfilter „CAN4 · XCP“,
  „CAN1 · Antrieb“ statt der Projektnummer („CAN 2“ klang wie ein Hardware-Kanal).
- **Aufnahme-Knopf** startet bei Bedarf erst die Messung; *Aufzeichnen unter …* fragt erst
  nach dem Verbinden.
- *Datei → Projekt schließen* beginnt leer im Standardprojekt – auch aus dem nie
  gespeicherten Standardprojekt heraus (Rückfrage *Speichern unter …* / *Leeren* /
  *Abbrechen*) und mit ungespeicherten Änderungen.
- **Sitzung nicht lesbar**: Die Datei wird als `session.json.bak` gesichert und im Log
  gemeldet, statt dass die Einstellungen still verschwinden.
- `ccp events`/`doctor`: Die Profilzeilen rasten auf übliche Raster ein (z. B. 10 ms statt
  gemessener 9,7 ms).
- **Warnung bei abweichenden CAN-IDs**: Legt das Geräteprofil `master_id`/`slave_id` fest
  und nennt die A2L andere, meldet QuickXCP das beim Laden deutlich (einmal je Kombination,
  mit beiden Werten und dem Weg zum Ändern). Die CONNECT-Diagnose und `doctor` nennen die
  Abweichung als erste Ursache; nach einem Fehlversuch bietet QuickXCP an, die A2L-IDs für
  das Projekt zu übernehmen –
  wichtig bei älteren Profilen, deren Vorlage noch aktive IDs hatte.
- **Messtabelle sortieren**: Klick auf einen Spaltenkopf sortiert einmalig auf- bzw.
  absteigend (Zahlen numerisch, Text natürlich, leere Werte ans Ende); die Reihenfolge
  bleibt in der Messseite, Strg+Z nimmt sie zurück.
- **Darstellung „Parametrieren“** je Messtabelle (Variable, Wert, Neuer Wert). Die
  Standarddarstellung zeigt ab Werk nur noch Variable, Wert, Erfassung, Rate und Plot;
  *Ist [Hz]*, *Typ*, *Adresse* und *Neuer Wert* lassen sich wieder einblenden. Seiten
  speichern die Darstellung als `columns = "minimal" | "param"`, `compact = true` wird
  weiter gelesen.
- **Bedienung**: Strg+A markiert das ganze Log, Zeilenumbruch im Log umschaltbar
  (Rechtsklick); Strg+P kürzt lange Namen, statt sie unter Typ/Adresse laufen zu lassen; ein
  gelöstes Fenster (z. B. Plot) maximiert auf seinem eigenen Bildschirm; veraltete Werte sind
  gedämpft statt grau/kursiv.
- **Wiederholung nach Timeout korrigiert**: Kam die Antwort auf UPLOAD, DOWNLOAD (CCP:
  DNLOAD) oder WRITE_DAQ zu spät oder gar nicht, hatte das Steuergerät Adresse bzw.
  DAQ-Zeiger schon weitergezählt – die Wiederholung las still einen falschen Wert, schrieb
  an die Nachbaradresse oder verschob DAQ-Einträge. Jetzt werden sie vorher neu gesetzt.
- **Simulator-Szenarien für CCP** (`protokoll = "ccp"`), siehe
  [Simulator-Szenarien](#simulator-szenarien).
- **Offline-Befehle** `params check`, `elfdiff`, `profile new` und fünf neue
  **Claude-Skills** (siehe [13](#13-claude-skills)).
- **Handbuch**: Übersicht *Unterstützte XCP- und CCP-Funktionen* in Abschnitt 1.
- **XCP-Block-Modus**: Bietet das Steuergerät ihn an (CONNECT bzw. GET_COMM_MODE_INFO,
  sonst `COMMUNICATION_MODE_SUPPORTED` der A2L), liest QuickXCP große Bereiche mit einem
  UPLOAD je 252 Byte (Slave-Block) und schreibt mit DOWNLOAD + DOWNLOAD_NEXT, eine Antwort
  je Block (Master-Block, MAX_BS/MIN_ST). Schneller vor allem beim Polling großer Strukturen,
  beim Lesen und Schreiben von Parametersätzen und Kennfeldern. Gestörte Blöcke werden wiederholt, danach geht es ohne
  Block-Modus weiter. Konsole `info` zeigt, ob er genutzt wird.
- **Fehlertabelle der XCP-Norm**: ERR_PGM_ACTIVE → warten und wiederholen; ERR_DAQ_ACTIVE
  bei der DAQ-Konfiguration → alte DAQ-Listen stoppen und wiederholen; ERR_ACCESS_LOCKED
  mitten in der Sitzung → erneut per Seed & Key entsperren; ERR_MEMORY_OVERFLOW beim
  Anlegen der DAQ-Listen → verständliche Meldung mit Listen/ODTs/Einträgen. Behobenes
  steht im Log.
- **Gangkorrektur der ECU-Uhr** (GET_DAQ_CLOCK) für lange DAQ-Messungen mit Zeitstempel.
- **DAQ-Prioritäten**: schnellere DAQ-Listen bekommen die höhere Priorität.
- **Inbetriebnahme-Prüfung** `doctor` (Konsole und `quickxcp-cli doctor`): A2L, ELF, Profil,
  Busse, CONNECT, Seed & Key, Lese- und DAQ-Probe in einem Bericht mit ✓/⚠/✗ und Abhilfe –
  erkennt u. a. falsche Stationsadresse, hängende Sitzung, nicht ladbare (32-Bit-)Seed&Key-
  DLL, fehlendes ACK, A2L ohne `RASTER` (mit Profilzeilen) und Steuergeräte ohne DAQ.
- CLI `read`/`params` (CCP): Seed & Key auch aus `SEED_KEY` der A2L wie in der Oberfläche.
- Installer: `quickxcp-cli` steht im PATH des Benutzers (abwählbar, beim Deinstallieren entfernt).

- **CCP ohne RASTER** in der A2L: nur Polling (wie CANape) – die geratenen Events des
  eingebauten Profils gelten nicht mehr; Events eines eigenen Profils schon. Ein anderes
  Profil wirkt sofort, ohne die A2L neu zu laden.
- **CCP-DAQ**: vor dem ersten DAQ-Start sendet QuickXCP SET_S_STATUS (DAQ, RUN) – manche
  Steuergeräte nehmen den Start sonst an, senden aber nichts.
- **Neues Geräteprofil …** (Menü *Steuergerät*): Speicherkarte aus der Map-Datei, Events,
  XCP-CAN-IDs; *Geräteprofil bearbeiten* öffnet es im Editor.
- **`ccp events`** zeigt zusätzlich, welche DAQ-PIDs ankommen, welche CAN-IDs nur während
  DAQ auftauchen und ob erst START_STOP_ALL sendet.
- **Kanalstatistik**: nur Error-Frames im Nur-Lesen-Modus → Hinweis auf fehlendes ACK.
- **CCP am Fahrzeug nachgebessert**: Seed & Key mit 32-Bit-DLL ohne Profileintrag
  (Hilfsprozess liegt bei), je Ressource die DLL aus `SEED_KEY`; hängende Sitzung wird mit
  DISCONNECT gelöst, nach einem Fehler beim Verbinden wird die Sitzung beendet; DAQ startet
  Listen direkt, wenn das Steuergerät PREPARE ablehnt, und erklärt Ablehnungen; Konsole
  `ccp events` ermittelt Event-Kanäle und Takte; Verbindungsdiagnose spricht CCP.
- **CCP-Steuergeräte** (CCP 2.1, `IF_DATA ASAP1B_CCP` in der A2L): Verbinden mit
  Stationsadresse, Messen per Polling und DAQ (feste DAQ-Listen), Schreiben mit Rücklesen,
  Seed & Key über die DLL aus der A2L bzw. dem Profil (auch die CCP-Schnittstelle
  `ASAP1A_CCP_ComputeKeyFromSeed`), Simulator und Kommandozeile ebenso.
- **CONNECT-Antwort wird geprüft**: Ist sie keine gültige XCP-Antwort (MAX_CTO/MAX_DTO unter
  8), meldet QuickXCP das statt „Verbunden“ – bei einem CCP-Steuergerät mit dem Hinweis
  auf CCP. Bisher galt eine CCP-Antwort als Verbindung, danach schlug jedes Lesen fehl
  („bytes must be in range(0, 256)“).
- **XCP-CAN-IDs je Steuergerätetyp und Projekt**: IDs im Geräteprofil (`[xcp] master_id/
  slave_id`) gelten jetzt vor der A2L, von Hand gesetzte IDs stehen im Projekt statt für
  alle Projekte in der Sitzung (frühere werden einmal im Log genannt und nicht mehr
  übernommen). Statusleiste und Verbindungsdiagnose nennen die Quelle der IDs.
- **DLC 8 auf klassischem CAN** wieder als Standard (wie vor 0.2.2.2 und wie CANape);
  kürzere Frames nur mit `short_frames = true` im Profil. Behebt fehlende Antworten auf
  CONNECT bei Steuergeräten, die kurze Frames verwerfen.
- **A2L ohne IF_DATA XCP** (typisch für CANape) wird geladen: Messgrößen und Umrechnungen
  gelten, Verbindungsdaten kommen aus Profil bzw. Projekt. Schlägt das Laden einer A2L
  fehl, bleibt nichts von der vorher geladenen A2L aktiv (bisher galten deren IDs und
  Bitrate weiter).
- **XCP-Bus frei wählbar, ohne dass Busse ihre Identität tauschen**: Welcher Bus der
  XCP-Bus ist, steht als eigenes Merkmal im Projekt (`xcp = true` unter `[[bus]]`). Beim
  Wechsel behält jeder Bus Nummer und ID – damit bleiben DBC-Zuordnung, Bussignal-Pfade
  und die Hardware je Bus bei ihm, auch an anderen Arbeitsplätzen (bisher hätte dort der
  neue XCP-Bus die Hardware des alten bekommen). Ältere Projekte: Bus 1 ist der XCP-Bus.
- **Seed & Key**: ASAM-DLL (32 oder 64 Bit, 32 Bit über Hilfsprozess) oder Python-Plugin
  im Geräteprofil; entsperrt nur CAL/PAG und DAQ, Meldung im Log. Der Simulator kann es.
- **MAX_DLC_REQUIRED** aus der A2L wird ausgewertet (CAN FD: Auffüllen auf MAX_DLC);
  XCP über CAN FD mit gültigen FD-Längen.
- **XCP-CAN-IDs überschreibbar** (Statusleiste, *Steuergerät → XCP-CAN-IDs …*, CLI
  `--master-id/--slave-id/--extended`), auch 29-Bit-IDs.
- **A2L-Auswertung robuster**: `/include`-Dateien, XCP_ON_CAN mit eigenem PROTOCOL_LAYER/DAQ,
  IF_DATA an Messgrößen werden übergangen, CAN_FD-Block; Fehlendes wird gemeldet und durch
  Profilwerte ersetzt statt durch feste Standardwerte. `quickxcp-cli a2l … --struktur`.
- **Diagnose bei „keine Antwort auf CONNECT“**: Ursachen im Log, Bitrate erkennen, Versuch
  mit vertauschten IDs, Lösung mit einem Klick übernehmen.
- **Befehlszeile im Log**: `read`, `write`, `vars`, `info`, rohe XCP-Kommandos, CAN-Frames –
  über die laufende Sitzung, Schreiben nur mit Freigabe und in der Speicherkarte.
- Lückenanalyse XCP 1.1–1.5: `docs/XCP_LUECKEN.md`.
- **DAQ-Untersetzung (Prescaler)**: in *Rate [ms]* bei DAQ ein Vielfaches des Event-Takts
  wählen (z. B. 10-ms-Event, jeder 10. Zyklus) – weniger Buslast ohne Polling; in der
  Messseite `prescaler`, geprüft von `page`. Ohne Unterstützung im Steuergerät verwirft
  QuickXCP die Zwischenwerte selbst.
- **Konsole**: der Log-Bereich heißt jetzt so; ein Klick ins Log setzt den Cursor in die
  Befehlszeile; neue Befehle `page`, `a2l --struktur [--offen]` und `license` wie in der CLI.
- **Befehlszeile direkt im Log tippen** wie in einem Terminal; neue Befehle `watch`,
  `check`, `wait`, `pause`, `mark`, `run` (Prüfabläufe aus Textdateien), `ids` und
  `scan ids` (XCP-Steuergeräte am Bus finden, GET_SLAVE_ID).
- **Meldungen des Steuergeräts** (EV_*/SERV_*) im Log, Neuverbinden nach Sitzungsende,
  längeres Warten bei EV_CMD_PENDING; **DAQ-Überlast** wird erkannt und gemeldet
  (Statusleiste, Plot, Aufzeichnung).
- **Parametersätze** (*Kalibrierung*): DCM und CSV mit dem Steuergerät vergleichen, Auswahl
  je Parameter, automatische Sicherung, Schreiben mit Rücklesen und Schreib-Log (nur RAM);
  Werte aus dem Steuergerät als DCM/CSV speichern. CLI `params diff` / `params save`.
- **Simulator-Szenarien** (*Steuergerät → Simulator-Szenario*, CLI `--sim-scenario`):
  Timeouts, Fehlercodes, unbekannte Kommandos, fremder Master, Abbruch, Busfehler,
  Seed & Key und Werteverläufe als TOML-Ablauf; sieben Beispiele mitgeliefert.
- **A2L/ELF-Abgleich** (*Steuergerät*, CLI `a2lcheck`): MEASUREMENT und CHARACTERISTIC gegen
  Adresse, Typ und Größe im ELF – übereinstimmend, abweichende Adresse, abweichender Typ,
  nur in A2L, nur in ELF; als Dialog und im Log.
- **A2L-Umrechnungen im Log genauer**: getrennt nach Faktor/Offset, 1:1 und Texttabellen,
  dazu, wofür es keine Umrechnung gibt und warum. Bisher zählte eine RAT_FUNC mit Faktor 1
  nirgends mit, daher „0 mit Faktor/Offset“. `SYMBOL_LINK` wird als ELF-Name genutzt.
- **Speichern wie in einem Editor**: Projektdateien ändern sich nur bei *Projekt
  speichern* (Strg+S) bzw. *Speichern unter*; ungespeichert = „•“ im Titel, beim
  Schließen/Wechseln die Frage „Speichern / Verwerfen / Abbrechen“. Absturzschutz über
  eine Wiederherstellungsdatei. *Werkzeuge → Projekt automatisch speichern* stellt das
  bisherige Verhalten wieder her. Standard- und Demo-Projekt speichern weiter selbst.
- **Busse im Projekt, Hardware am Arbeitsplatz**: Busname, Bitrate, CAN FD, mitlesen und
  welcher Bus der XCP-Bus ist, stehen jetzt im Projekt (`[[bus]]`), die Hardware je Bus
  in der Sitzung. Ein Kollege ordnet nur seine Hardware zu. Bestehende Sitzungen werden
  beim ersten Start übernommen. Das Geräteprofil liefert `[can]` nur noch als Ersatz.
- **Geräteprofil im Projekt**: *Steuergerät → Geräteprofil …*, das aktive Profil steht
  immer in der Statusleiste.
- **Neue Menüs**: Datei (Projekt, Projektdateien, Demo, Messseiten, Aufzeichnung),
  Bearbeiten (Rückgängig, Suche), Ansicht (Bereiche, Messtabelle, Plot, Layout, Design,
  Sprache, Vollbild), Messung (inkl. Schreiben freigeben), neu **Steuergerät** (Busse &
  Datenbanken, Geräteprofil, ELF-Abgleich), Werkzeuge, Hilfe (mit Handbuch).
- **Hauptleiste**: Statt Schnittstelle | Kanal | Bitrate ein Bus-Chip („3× CAN · VN1630A“,
  orange mit ⚠, wenn Hardware fehlt; Klick öffnet Busse & Datenbanken) und rechts Symbolknöpfe
  zum Ein-/Ausblenden von Variablen, Messtabellen, Plot, Konsole (Log) und CAN-Trace.
- **Demo-Projekt** (*Datei → Demo-Projekt öffnen*, auch auf der Startseite) ersetzt
  „Demo-ELF erzeugen“ und „Demo-DBC laden“.
- **Titelzeile** nur noch „Projektname • — QuickXCP <Version>“.
- **Projektwechsel** setzt Log, CAN-Trace, Plot und Messzustand zurück.
- Entfallen: Übernahme alter Sitzungen (JSON) als Messseite; alte Dateien laden weiter
  fehlerfrei. CAN FD ist jetzt eine Eigenschaft des Busses (nicht mehr im Menü).

- **Schreiben nur mit Verbindung**: Der Schreiben-Knopf ist ohne Verbindung gesperrt;
  Trennen, Verbindungsverlust und ein nicht passendes ELF sperren automatisch.
- **Schneller zu den ersten Messwerten**: Der ELF-Abgleich läuft erst nach dem DAQ-Start,
  mit Meldung im Log, Balken in der Statusleiste und Dauer im Ergebnis. Beim erneuten
  Verbinden mit demselben ELF und derselben EPK genügt eine Kurzprüfung (Stichprobe).
- **Laden sichtbar**: Beim Laden von ELF und A2L erscheinen sofort Meldung, Balken in der
  Statusleiste und (A2L) Wartecursor.
- **Papierkorb im Plot** deutlicher: mit Text, unten mittig im untersten Bereich über
  der Zeitachse, deren Beschriftung frei bleibt.
- Zahnrad *Busse & Datenbanken* bleibt beim Darüberfahren im Rahmen des Verbindungsblocks.
- „n Variable(n) nicht im ELF“ erscheint je ELF und Seite nur einmal, nicht bei jedem
  Seitenwechsel.
- Zusatzkanal ohne angeschlossene Hardware: verständliche Meldung („Hardware nicht
  angeschlossen – übersprungen“) statt Treiber-Fehlercode.
- **Busse & Datenbanken**: neuer Dialog statt *Werkzeuge → CAN-Kanäle* und *Datei →
  DBC-Dateien*. Busse mit Namen statt Nummern, Haken = mitlesen, XCP-Bus per Rechtsklick,
  *Erkennen* findet Vector-Kanäle samt Bitrate, DBCs per Ziehen auf den Bus und
  automatische Zuordnung über die gesehenen IDs. Erreichbar über das Zahnrad in der
  Werkzeugleiste und im CAN-Trace.
- **CAN-Trace**: Pause/Play als Symbol mit Leertaste, Ansicht „je Botschaft eine Zeile“
  mit fett gedruckten und aufleuchtenden Änderungen, Spalte *Δt*, Busname statt Nummer,
  aufklappbare Signale (Wert und Rohwert), Zoom mit Strg+Mausrad.
- **Leertaste** hält den Bereich an, in den zuletzt geklickt wurde (Plot oder CAN-Trace).

- **Englische Oberfläche**: *Ansicht → Sprache / Language* schaltet Menüs, Dialoge,
  Tooltips und Meldungen auf Englisch um (wirkt nach einem Neustart). Die Kommandozeile
  folgt dieser Wahl; `--lang en`/`--lang de` wählt die Sprache für einen Aufruf. Weitere
  Sprachen lassen sich als eigene Sprachdatei ergänzen.
- **Papierkorb im Plot**: nur noch ein kleines Symbol unten mittig über der Zeitachse,
  mit durchgezogenem Rahmen; der Text erscheint erst, wenn die Kurve darüber ist.
- **Cursorbox in jedem Plotbereich**: Mit gesetztem Cursor zeigt jeder Bereich seine
  Kurven mit Werten (statt der Legende); t und Δt stehen einmal in der Box des gewählten
  Bereichs. Die Zeilen aller Boxen lassen sich wie die Legende ziehen.
- **Zeilengröße je Messtabelle**: Strg+Mausrad bzw. Strg+Plus/Minus ändert nur die
  angewählte Tabelle; die Größe wird in der Messseite gemerkt.
- **Ziehen in die große Anzeige** aus einer anderen Messtabelle verschiebt die Variable
  (wie umgekehrt), statt sie zusätzlich anzulegen; mit Strg wird kopiert.
- **Spaltenbreiten zittern nicht mehr**, wenn Tabellen niedrig untereinander stehen und
  die Scrollleiste kommt und geht.
- **Log läuft zuverlässig mit**: steht man unten, bleibt die neueste Zeile sichtbar –
  auch wenn sich der Bereich danach noch ändert.
- **Zoom bleibt nach Play**: Play übernimmt die gerade sichtbare Zeitbreite als
  Zeitfenster – egal ob per Mausrad, Rechteck, Achse, +/− oder F gezoomt wurde, auch im
  Live-Betrieb. Wer angehalten das Feld *Zeitfenster* ändert, behält diesen Wert.
- **Leichter zu greifende Trenner**: Die Fugen zwischen den Bereichen bleiben 4 px
  schmal, aber die ganze Fuge ist jetzt Zieh-Fläche (bisher nur 2 px in der Mitte).
- **Maximieren mit offenem CAN-Trace**: Der Trace wird wie die anderen Bereiche
  ausgeblendet, der maximierte Bereich nutzt die ganze Fläche. Der Trace selbst lässt
  sich jetzt auch maximieren (Knopf in seiner Titelleiste oder Kürzel, wenn er
  angewählt ist).
- **Log-Schrift**: etwas kleiner (8 pt); mit Strg+Plus/Minus größer oder kleiner, wenn
  das Log angewählt ist (wird gemerkt).
- *Ansicht → Fenster und Layout* zeigt beim Variablenbaum das Kürzel Strg+B.
- **Plotbereiche fluchten**: Übereinanderliegende Bereiche beginnen links an derselben
  Stelle, auch wenn ihre Y-Achsen verschieden lange Zahlen zeigen.
- **Menü *Ansicht* aufgeräumt**: oben Suchen und Variablenbaum, dann die Untermenüs
  *Messtabelle* (Tabelle/Anzeige, Mini-Kurven, Zeilengröße, *Tabellen dieser Seite*),
  *Plot* (Folgen, Cursor, Marker, Zeitfenster, Y-Achsen, Raster …) und *Markierte
  Variablen*, darunter *Fenster und Layout*, *Dunkles Design* und *Schreiben freigeben*.
- **Ruhigere Fugen**: einheitliche Abstände zwischen den Bereichen und ein gleich
  breiter Rand außen herum, beides in der Farbe der aktiven Messseite (auch im dunklen Design);
  der Reiter der Messseite geht nahtlos in diesen Rand über.
- **Umbenennen per Titelklick**: Ein Klick daneben (auch auf die Titelleiste) beendet die
  Bearbeitung sofort und übernimmt den Namen.
- **Messtabellen anordnen**: Aus *als Reiter* geht es jetzt direkt zu *nebeneinander* oder
  *untereinander* (bisher landeten die Tabellen teils wieder in Reitern).
- **Cursorbox**: Über ihren Zeilen zeigt der Mauszeiger die Greifhand wie in der Legende.
- **Hauptleiste auf schmalen Bildschirmen** (Laptop): Sie passt sich der Fensterbreite
  an, statt Knöpfe hinter » zu verstecken – erst wird das Suchfeld schmaler, dann fallen
  die Beschriftungen *Schnittstelle/Kanal/Bitrate* weg und lange Kanalnamen werden
  gekürzt, zuletzt zeigen *Aufzeichnen* und *Schreiben freigeben* nur ihr Symbol
  (Tooltip mit vollem Text) und der Messknopf heißt kurz *Messen (F9)*.
- **Namen je Messtabelle**: Rechtsklick auf den Spaltenkopf → *Namen: Ganzer Pfad* oder
  *Nur die Variable* (ohne Strukturpfad; bei gleichen Namen mit ganzen Gliedern davor,
  z. B. `g_wheels[1].speed` – ein Index steht nie allein).
- **Name und Wert immer im Bild**: auch in kleinen Tabellen und bei von Hand breit
  gezogener Namensspalte; reicht der Platz nicht, teilen sich Name und Wert die Breite.
  Die Minimaldarstellung passt die Spalten beim Einschalten neu ein.
- **Entfernen** mit Entf oder Rücktaste.
- **Plot**: Mit gesetztem Cursor lassen sich die Zeilen der Cursorbox wie die Legende
  ziehen (anderer Bereich, Papierkorb) und per Rechtsklick bedienen.
- **Aufgeräumte Menüs**: Rechtsklick auf Zeilen zeigt *Plot*, *Erfassung* (mit
  Polling-Rate), *Wert* (Format und Umrechnung), *Verschieben/Kopieren in Tabelle*, *Entfernen* und
  unten alles zur Tabelle; aktuelle Einstellungen sind abgehakt. Der Spaltenkopf zeigt die
  Darstellung direkt, die Spaltenauswahl als Untermenü.
- **Ruhigere Optik**: Bereiche, Kacheln, Legende und Statusleiste ohne Rahmenlinien,
  Spaltenköpfe ohne Trennstriche; Tabelle/Anzeige als Symbole im Titel; Namen in der
  großen Anzeige größer und kräftiger.
- **Strg+Plus/Minus** wirkt auf das, was zuletzt angewählt war: in der Messtabelle
  Schrift- und Zeilengröße, im Plot wie bisher die Y-Achsen.
- **Plot**: Kurven per Legende umräumen – Eintrag auf einen anderen Bereich ziehen
  verschiebt, auf den Papierkorb (erscheint beim Ziehen) nimmt ihn aus dem Plot;
  Rechtsklick auf den Eintrag bietet dasselbe als Menü.
- **Messtabellen umbenennen**: einfacher Klick auf den Titel (Name direkt in der Leiste
  ändern), Doppelklick auf den Reiter. Rechtsklick auf Titel oder Reiter bietet Ansicht
  (Tabelle/Anzeige), Darstellung und Anordnung.
- **Messtabelle**: Spaltenbreiten passen sich selbst an (Name und Wert zuerst), lange
  Namen werden vorne gekürzt, die Variable selbst bleibt lesbar. Je Tabelle
  *Minimaldarstellung* (nur Variable und Wert) und Spaltenköpfe ein-/ausblendbar,
  Mini-Kurven im Rechtsklick-Menü. Ausgegraute Zeilen haben wieder ein Kontextmenü und
  lassen sich entfernen.

- **Bussignale aus DBC-Dateien und CAN-Trace**: DBC laden (*Datei*), dem Projekt
  zugeordnet; Signale erscheinen in Variablenbaum und Strg+P neben den ELF-Variablen
  (Kennzeichen „Bus“) und laufen in Tabelle, Plot, Mini-Kurven und Aufzeichnung mit
  (Pfad `can:Botschaft.Signal`, nur lesbar, Zykluszeit und gemessene Rate, grau bei
  Timeout). CAN-Trace-Bereich (Strg+Umschalt+B) mit Filter, Pause und Export als ASC/BLF.
  CAN FD optional (*Werkzeuge*). Mitgelesen auf dem XCP-Kanal, ohne zu senden.
  Simulator sendet Beispielbotschaften (*Datei → Demo-DBC laden*). CLI: `page --dbc`,
  `vars --dbc`. Neue Abhängigkeit: cantools (MIT).
- **Mehrere CAN-Kanäle**: *Werkzeuge → CAN-Kanäle (Mitlesen)* (heute *Busse &
  Datenbanken*) richtet bis zu 7 weitere
  Kanäle neben dem XCP-Kanal ein (oder `[[bus]]` im Geräteprofil). Sie werden beim
  Verbinden nur lesend geöffnet (Vector, PCAN, Kvaser: kein ACK), DBCs werden einem Kanal
  zugeordnet (Abfrage beim Laden, ändern unter *Datei → DBC-Dateien*). Trace mit
  Kanalfilter, Buslast je Kanal im Tooltip, alle Kanäle auf derselben Zeitbasis wie XCP.
- **Projekt speichern unter** übernimmt jetzt alle Einstellungen der Seiten (mehrere
  Messtabellen, Anordnung, Ansicht).

- **Vector-Kanalauswahl**: kurze Namen („VN1630A · CH4“, „App CAN1 → VN1630A CH1“),
  Liste so breit wie der längste Eintrag, Trennlinie zwischen direkten und App-Kanälen,
  voller Name als Tooltip. Nicht zugeordnete App-Kanäle sind ausgegraut; ist trotzdem einer
  gewählt (Profil, Sitzung), weicht QuickXCP auf den direkten Kanal aus statt mit
  „xlGetApplConfig failed“ abzubrechen.
- **Mini-Kurven**: Y-Skala robust gegen einzelne Ausreißer, Mindestspanne gegen
  aufgeblasenes Rauschen, konstanter Wert mittig. Mit A2L-Umrechnung rechnet der Verlauf
  mit dem physikalischen Wert statt mit dem Anzeigetext.
- **Pfade mit `@datei`**: `name@datei.c.member`, `name@src/datei.c` und ein unnötiges
  `@datei` bei eindeutigem Namen werden aufgelöst (bisher „nicht im ELF“).
  `quickxcp-cli page --write` schreibt die kanonische Schreibweise zurück. Skill
  „messseite-aus-testplan“: Pfade wie von `vars` ausgegeben, Prüfung mit `page --write`
  ist Pflicht, ungeprüfte Seiten werden gekennzeichnet.
- **DAQ bricht nicht mehr wegen einer Zeile ab**: Strukturen/Arrays einer importierten
  Seite werden beim Laden in Elemente aufgelöst (wie `page --write`, max. 64). Was trotzdem
  nicht per DAQ geht, wird auf Polling gestellt und in Log und Zeile (⚠) gemeldet; der
  Rest läuft per DAQ.
- **Detail-Log**: harmlose Hinweise (z. B. optionale DAQ-Befehle, die das Steuergerät
  nicht kennt) nicht mehr im normalen Log, sondern als eine zusammengefasste Zeile in
  `logs\detail.log`; im Log-Bereich mit *Werkzeuge → Details im Log anzeigen*.
- **Farben der Messseiten**: neue, kopierte und importierte Seiten bekommen eine freie
  Palettenfarbe; eine schon vergebene mitgebrachte Farbe wird ersetzt.
- **ELF-Abgleich**: nach dem Build gepatchte Sektionen (Prolog, Epilog, Prüfsummen;
  Muster im Geräteprofil) gelten als erwartet abweichend und werden nicht mehr geprüft.
  Neu: **EPK-Prüfung** aus der A2L („EPK gleich/abweichend“). Behoben: `//` in
  A2L-Strings wurde als Kommentar gelesen.
- **Regex-Suche** für Variablen: Schalter **.\*** im Suchfeld oder `/` am Anfang,
  im vollen Pfad (Member, Index, `@datei`), Trefferzahl „500 von …“, ungültiger Ausdruck
  rot mit Tooltip. Kommandozeile: `quickxcp-cli vars app.elf --regex "…"`.
- **Taskleiste**: kein zweites Symbol mehr neben dem angehefteten. Prozess und
  Verknüpfungen tragen dieselbe feste App-Kennung (AppUserModelID); vorhandene
  Verknüpfungen werden beim Start nachgezogen.
- **Tastenkürzel für die Layout-Vorlagen**: Alt+1 … Alt+4 (*Ansicht → Fenster und
  Layout*, Rechtsklick auf eine Titelleiste, Befehlssuche Strg+P).
- **Steuergerät-Neustart erkennen**: nach dem Wiederverbinden unterscheidet QuickXCP
  Neustart und Busunterbrechung und meldet „Steuergerät neu gestartet – letzter Befehl: …“;
  die letzten 50 XCP-Kommandos landen in `logs\reset_*.txt`. Der ELF-Abgleich wird danach
  nicht sofort wiederholt.
- **Lesen nur innerhalb der Speicherkarte**: Variablen außerhalb der Bereiche des
  Geräteprofils werden nicht gelesen (weder Polling noch DAQ), die Zeile wird markiert.
- **ELF-Abgleich in kleinen Blöcken** (Standard 4 KB, 2 ms Pause; bisher 64 KB am Stück),
  Blockgröße, Pause und Ein/Aus im Geräteprofil unter `[fwcheck]`.
- **Beta-Ablauf und Lizenzdatei**: Beta-Versionen laufen 90 Tage nach dem Build ab
  (Hinweis ab 14 Tage vorher); danach sind Verbinden, Messen, Aufzeichnen und Schreiben
  gesperrt, Ansehen und Updates bleiben frei. Lizenzdateien (`*.qxlic`, Ed25519-Signatur,
  ohne Server) unter *Hilfe → Lizenz …* oder `quickxcp-cli license --install`. Die
  Lizenzbedingungen sind beim ersten Start und nach Textänderungen zu bestätigen
  (`LIZENZ.txt`, derzeit Platzhalter). Alle Funktionen sind frei.
- **Mehrere Messtabellen je Seite**: eigene Bereiche mit Titel, anlegen mit
  Strg+Umschalt+T, umbenennen, löschen (mit Rückfrage), Variablen per Ziehen verschieben
  (Strg = kopieren). Gemessen werden alle Tabellen der Seite, jede Variable einmal. Je
  Tabelle eigener Umschalter Tabelle/Anzeige; Rückgängig für alle Tabellenaktionen.
  Neue Tabellen liegen nebeneinander; umschaltbar auf untereinander oder Reiter.
  Dateiformat: `[[table]]` im Kopf, `table`/`also` je Signal; alte Seiten laden als eine
  Tabelle. `quickxcp-cli page` prüft die Tabellenverweise; der Skill kann nach Rolle
  aufteilen.

### 0.2.2

- **VS-Code-Erweiterung**: Variablen im C-Code messen (Strg+Alt+M), Wert im Hover,
  Live-Werte und Mini-Verlauf am Zeilenende, Live-Plot-Panel (Strg+Alt+P), Parameter
  schreiben (Strg+Alt+W, nur bei Freigabe in QuickXCP). Wird vom Installer optional
  mitinstalliert und mit aktualisiert.
- **Claude-Skill „messseite-aus-testplan“**: stellt aus Code-Änderung und Testplan eine
  Messseite zusammen; liegt im Programmordner und als ZIP am Release.
- **Neuer Befehl `quickxcp-cli page`**: Messseite gegen ELF und A2L prüfen, mit
  Vorschlägen bei Tippfehlern; Strukturen auflösen.
- **Oberfläche aufgefrischt**: Bereiche als Karten, neue Symbole, Startansicht mit
  Drag & Drop; **Befehls- und Variablensuche** (Strg+P); Variablenbaum standardmäßig
  ausgeblendet (Strg+B).
- **Mini-Kurven** in Tabelle und Anzeige (Strg+K / Strg+Umschalt+K).
- **Messtabelle**: Strg+Mausrad für Schrift- und Zeilengröße, Spalten verschiebbar und
  ein-/ausblendbar, Einstellungen werden gemerkt.
- **Plot**: Legende links oben, dünne Cursorlinie zum Ziehen, gleich hohe Bereiche, Zoom
  aus der Pause bleibt erhalten; schneller unter Last.
- **Warnung, wenn ein anderer XCP-Master** auf denselben CAN-IDs sendet.
- DAQ-Daten werden schneller dekodiert.
- Behoben: Cursorbox zeigte nach einem Seitenwechsel ohne Daten noch die alte Seite.
- Dieses Handbuch.

### 0.2.1

- Messseiten-Reiter direkt am Inhaltsbereich; Anordnung der Bereiche je Messseite.
- **Große Anzeige** (Kacheln) als Alternative zur Tabelle, Vollbild Umschalt+F11.
- Zeilen und Kacheln per Ziehen umsortieren, Tabelle auch mit Alt+Pfeil.
- Plot: Klick wählt die Kurve für den Cursor; Cursorbox mit allen Kurven des Bereichs,
  C1, C2, Δy und Δt; *live folgen* und *Pause* in einem Knopf (Leertaste/F5).
- **Messseite während der Messung wechseln** (gesperrt nur bei Aufzeichnung).
- Behoben: Nach einem Timeout konnten XCP-Antworten verrutschen (falsche Werte, Fehler beim
  DAQ-Neuaufsetzen). QuickXCP resynchronisiert jetzt automatisch.

### 0.2.0

Erste verteilte Version mit Installer und **automatischen Updates**. Enthält den
Grundumfang: Variablen aus ELF/DWARF, Verbindungsdaten aus der A2L, Polling und Dynamic
DAQ, Live-Plot mit bis zu vier Bereichen, Cursorn und Markern, Aufzeichnung als MDF4/CSV
und deren Anzeige, A2L-Umrechnungen (physikalische Werte, Einheiten, Texttabellen),
Parameter schreiben mit Schreibschutz und Schreib-Log, Geräteprofile, Projekte und
Messseiten, ELF/Firmware-Abgleich, Buslastanzeige, Wiederverbinden nach
Steuergeräte-Neustart, frei andockbare Bereiche, helles/dunkles Design, Simulator und
Kommandozeile.
