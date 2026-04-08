---
layout: default
title: "Datenschutz – BloodLab"
description: "Wie BloodLab mit deinen Daten umgeht – kurz: gar nicht. Alles bleibt auf deinem iPhone."
permalink: /privacy/
---

# Datenschutzerklärung – BloodLab

**Stand:** 08.04.2026
**Version der App:** 0.1.17
**Verantwortlicher im Sinne der DSGVO:** Dinesh Vasikaran
**Kontakt:** FinText@web.de

> Copyright © 2026 Dinesh Vasikaran. Alle Rechte vorbehalten.

---

## Kurzfassung (TL;DR)

BloodLab ist **Offline-First**:

- Es gibt **keinen Server**, der die App betreibt.
- Es gibt **keinen Account** und keine Registrierung.
- Es gibt **kein Tracking, keine Analytics, keine Werbe-IDs**.
- Alle Blutwerte bleiben **ausschließlich auf deinem iPhone**.
- Die Texterkennung läuft **lokal** mit dem Apple-Vision-Framework.
- Die Datenbank ist mit iOS-Dateischutz (`FileProtectionComplete`)
  verschlüsselt und zusätzlich per **Face ID / Touch ID** gesperrt.
- Ein optionaler Online-Lookup für Referenzbereiche ist **standardmäßig
  deaktiviert**. Er wird nur aktiv, wenn du in den Einstellungen aktiv
  einen Server-Endpoint **und** einen SHA256-Zertifikats-Fingerprint
  eintragst.
- **Der Entwickler sieht deine Daten nie.** Weder Werte noch Bilder.

Wenn du mehr Details willst: weiterlesen.

---

## Inhalt

1. [Verantwortlicher](#1-verantwortlicher)
2. [Welche Daten verarbeitet BloodLab?](#2-welche-daten-verarbeitet-bloodlab)
3. [Rechtsgrundlage](#3-rechtsgrundlage)
4. [Wo werden die Daten gespeichert?](#4-wo-werden-die-daten-gespeichert)
5. [Werden Daten an Dritte weitergegeben?](#5-werden-daten-an-dritte-weitergegeben)
6. [Optionaler Online-Lookup – der einzige Netzwerk-Pfad](#6-optionaler-online-lookup--der-einzige-netzwerk-pfad)
7. [Apple Health / HealthKit](#7-apple-health--healthkit)
8. [Speicherdauer](#8-speicherdauer)
9. [Deine Rechte nach DSGVO](#9-deine-rechte-nach-dsgvo)
10. [Kinder und Jugendliche](#10-kinder-und-jugendliche)
11. [Sicherheitsmaßnahmen](#11-sicherheitsmaßnahmen)
12. [Keine automatisierte Entscheidungsfindung](#12-keine-automatisierte-entscheidungsfindung)
13. [Änderungen dieser Datenschutzerklärung](#13-änderungen-dieser-datenschutzerklärung)
14. [Beschwerderecht bei einer Aufsichtsbehörde](#14-beschwerderecht-bei-einer-aufsichtsbehörde)
15. [Haftungsausschluss](#15-haftungsausschluss)

---

## 1. Verantwortlicher

Verantwortlicher im Sinne von **Art. 4 Nr. 7 DSGVO** und
**§ 5 TMG** (für die Bereitstellung der App):

**Dinesh Vasikaran**
Kontakt: **FinText@web.de**

Ein Datenschutzbeauftragter ist nicht benannt, weil die App
**keine personenbezogenen Daten erhebt, verarbeitet oder speichert,
die den Entwickler erreichen würden**. Die gesamte Verarbeitung
findet ausschließlich lokal auf deinem Gerät statt.

---

## 2. Welche Daten verarbeitet BloodLab?

### 2.1 Auf deinem Gerät

BloodLab verarbeitet auf deinem iPhone:

- **Bilder / PDFs**, die du aktiv scannst oder importierst.
- **Erkannte Blutwerte** (Analyt, Wert, Einheit, Referenzbereich,
  Messdatum, ggf. Labor-Name).
- **OCR-Rohtext** des Scans (optional gespeichert, nur zur
  Nachvollziehbarkeit deiner Werte).
- **Deine App-Einstellungen** (Biometrie-Gate aktiv ja/nein,
  ausgewählter Online-Endpoint, ggf. Cert-Pinning-Fingerprint).
- **Trend-Cache** für die Chart-Anzeige (bleibt lokal, ist berechenbar
  aus den Blutwerten).

Diese Daten sind nach der Kategorisierung der DSGVO **besondere
Kategorien personenbezogener Daten („Gesundheitsdaten")** nach
**Art. 9 Abs. 1 DSGVO**.

### 2.2 Was BloodLab *nicht* verarbeitet

- **Keine** Klarnamen, keine Adressen, keine Geburtsdaten (außer du
  trägst sie selbst freiwillig ins Profil ein – aktuell nicht
  vorhanden).
- **Keine** Telefonnummern, E-Mail-Adressen, Geräte-IDs.
- **Keine** Standort-Daten.
- **Keine** Kontakte, Fotos außerhalb der importierten Scans,
  Kalender-Einträge, Mikrofon-Daten.
- **Keine** Werbe-IDs (IDFA), Device-Fingerprints, Fingerabdrücke
  von Fonts, Installation-IDs.
- **Keine** Crash-Logs, die an den Entwickler gehen. (Apple-eigene
  Absturz-Berichte an Apple sind vom Nutzer in den iOS-Einstellungen
  steuerbar – das ist unabhängig von BloodLab.)

---

## 3. Rechtsgrundlage

Rechtsgrundlage der Verarbeitung auf deinem Gerät:

- **Art. 6 Abs. 1 lit. a DSGVO** – deine Einwilligung durch die aktive
  Nutzung und die Zustimmung zum Disclaimer im Onboarding.
- **Art. 9 Abs. 2 lit. a DSGVO** – deine **ausdrückliche** Einwilligung
  zur Verarbeitung besonderer Kategorien personenbezogener Daten
  (Gesundheitsdaten). Du erteilst diese Einwilligung, indem du das
  Häkchen im Onboarding setzt und deine Blutwerte selbst in die App
  bringst.

Die Verarbeitung dient **ausschließlich** der Funktion „eigene
Blutwerte dokumentieren und visualisieren". Es gibt keinen
Zweckwechsel, keine Zweitverwertung.

---

## 4. Wo werden die Daten gespeichert?

Alle Daten liegen **ausschließlich auf deinem iPhone**, im privaten
App-Container.

Technisch:
- SwiftData-Store-Datei (`.store`, `.store-shm`, `.store-wal`).
- Zusätzlich: Keychain-Items für ggf. hinterlegten Online-Endpoint und
  Pinning-Fingerprint.
- Jede Store-Datei ist mit `NSFileProtectionComplete` gesichert. Das
  heißt: **solange dein iPhone gesperrt ist, sind die Daten
  hardware-verschlüsselt und nicht lesbar** – auch nicht für die App
  selbst.
- Keychain-Items: `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`
  → nicht synchron über iCloud, nicht im Backup außerhalb des Geräts.

**Es findet keine Cloud-Synchronisation statt.** Auch nicht über
iCloud. CloudKit ist im SwiftData-ModelContainer explizit
deaktiviert (`cloudKitDatabase: .none`).

---

## 5. Werden Daten an Dritte weitergegeben?

**Nein.**

Es gibt keine Weitergabe an:
- Apple (abgesehen von iOS-Betriebssystem-Funktionen wie HealthKit,
  wenn du sie aktiv nutzt – siehe §7).
- den Entwickler dieser App (Dinesh Vasikaran).
- Cloud-Dienste.
- Werbenetzwerke, Analytics-Anbieter, Tracking-Pixel, SDK-Hersteller.
- Versicherungen, Arbeitgeber, Krankenkassen.
- Sonstige Dritte.

Wenn du selbst aktiv in der App auf „Teilen" tippst – z. B. um einen
Chart als PNG zu speichern oder per Mail / Messenger an deine Ärztin /
deinen Arzt zu schicken – dann liegt das in **deiner alleinigen
Entscheidung und Verantwortung**. BloodLab stellt dir dafür nur das
iOS-Share-Sheet bereit und gibt die Daten an das von dir gewählte Ziel.

---

## 6. Optionaler Online-Lookup – der einzige Netzwerk-Pfad

Es gibt in BloodLab **eine einzige Funktion**, die eine
Internet-Verbindung nutzen kann: den optionalen Online-Lookup für
Referenzbereiche.

### 6.1 Standard

**Im Auslieferungszustand deaktiviert.** Die App macht **keine einzige
HTTPS-Anfrage** nach außen, solange du diese Funktion nicht explizit
einschaltest.

### 6.2 Wann er aktiv wird

Nur **alle** folgenden Bedingungen zusammen:

1. Du hast in den Einstellungen → „Referenzbereiche online nachschlagen"
   aktiviert.
2. Du hast dort einen Server-Endpoint (HTTPS-URL) hinterlegt.
3. Du hast zusätzlich einen SHA256-Fingerprint des Server-Zertifikats
   eingetragen (Certificate-Pinning).
4. Die Confidence des Scans für einen bestimmten Wert lag unterhalb
   der Schwelle, und die lokale Datenbank hat keinen passenden
   Fallback.

### 6.3 Welche Daten werden übertragen?

Nur der **kanonische Analyt-Schlüssel** (`"hemoglobin"`, `"ldl"` usw.)
und ggf. die Einheit. **Niemals** ein Wert, **niemals** ein Bild,
**niemals** ein Datum, **niemals** ein Geschlecht, **niemals** eine ID.

### 6.4 Sicherheit des Online-Lookups

- Ephemeral `URLSession` (keine Cookies, kein Cache auf Disk).
- Strikte App-Transport-Security, kein lokales Networking.
- Certificate-Pinning: Wenn der SHA256-Fingerprint des präsentierten
  Zertifikats nicht zum hinterlegten Wert passt, wird die Verbindung
  abgebrochen **bevor** eine Payload übertragen wird.
- Das Ergebnis wird lokal in `CachedReferenceRange` gespeichert. Der
  nächste Lookup für denselben Analyten geht nie mehr raus.

### 6.5 Was der Entwickler damit tut

**Nichts.** Es gibt keinen vom Entwickler betriebenen Server. Du musst
selbst einen Endpoint bereitstellen oder einen vertrauenswürdigen
Dritten wählen. Der Entwickler empfiehlt keinen Anbieter und empfängt
keine Daten.

---

## 7. Apple Health / HealthKit

BloodLab bietet **optional** einen Export ausgewählter Werte nach
Apple Health.

- Die Funktion ist **standardmäßig aus**.
- Erst wenn du in den Einstellungen explizit „HealthKit-Export
  aktivieren" antippst, fragt iOS dich mit dem System-Prompt nach den
  Schreib-Berechtigungen.
- BloodLab schreibt **ausschließlich** und **nie automatisch** – jeder
  Export ist eine explizite Nutzer-Aktion.
- BloodLab liest **keine** Daten aus Apple Health. Der
  Read-Usage-Description-Eintrag in der `Info.plist` existiert nur,
  weil das HealthKit-Framework ihn formal verlangt.
- Es werden nur die Analyten exportiert, für die Apple einen passenden
  `HKQuantityTypeIdentifier` definiert. Aktuell z. B.
  `bloodGlucose`. Für die meisten anderen Analyten gibt es keinen
  passenden System-Typ – diese bleiben ausschließlich in BloodLab.

Rechtsgrundlage: **Art. 9 Abs. 2 lit. a DSGVO** – ausdrückliche
Einwilligung über den iOS-System-Prompt.

Die in Apple Health übertragenen Werte unterliegen ab diesem Moment
zusätzlich Apples eigener Datenschutzerklärung.

---

## 8. Speicherdauer

- **Bilder und Blutwerte bleiben so lange gespeichert, wie du es
  willst.** Du kannst jeden einzelnen Wert, jeden ganzen Scan oder den
  gesamten App-Inhalt jederzeit löschen.
- Beim **Löschen der App** von deinem iPhone werden alle Daten aus dem
  App-Container von iOS entfernt. Es bleibt nichts beim Entwickler,
  weil nie etwas dorthin geflossen ist.
- **Cache für Online-Lookup:** Einträge in `CachedReferenceRange`
  bleiben so lange, bis du in den Einstellungen „Cache leeren" drückst
  oder die App deinstallierst.

---

## 9. Deine Rechte nach DSGVO

Auch wenn der Entwickler keinerlei personenbezogene Daten erreichen,
räumt die App dir die DSGVO-Rechte in ihrer praktikablen Form ein:

| Recht (DSGVO) | Wie die App das erfüllt |
|---|---|
| **Art. 15** Auskunft | Alle Daten sind in der App direkt einsehbar (Tab „Historie") |
| **Art. 16** Berichtigung | Jeder Wert, jedes Datum, jede Einheit lässt sich editieren |
| **Art. 17** Löschung („Recht auf Vergessenwerden") | Einzelne Werte, ganze Scans, oder alle Daten durch App-Deinstallation |
| **Art. 18** Einschränkung | Praktisch durch Nicht-Nutzen einzelner Features (Online-Lookup deaktivieren, HealthKit nicht erteilen) |
| **Art. 20** Datenübertragbarkeit | Export als Textzusammenfassung (Historie → Teilen) und als PNG-Chart. Ein strukturierter JSON-Export ist für eine spätere Version geplant. |
| **Art. 21** Widerspruch | Deinstallation der App |

Ein Auskunfts- oder Löschersuchen an den Entwickler ist technisch
**nicht notwendig**, weil beim Entwickler keine personenbezogenen
Daten gespeichert sind. Falls du trotzdem schreiben willst: **
FinText@web.de**. Dinesh Vasikaran antwortet formal bestätigend, dass
keine Daten vorliegen.

---

## 10. Kinder und Jugendliche

BloodLab richtet sich an **Erwachsene**. Die Verarbeitung von
Gesundheitsdaten Minderjähriger ist nicht der Zweck der App.

Wenn ein:e Erziehungsberechtigte:r die App im Rahmen der elterlichen
Sorge auf einem Gerät von Minderjährigen nutzt, liegt die
datenschutzrechtliche Einwilligung nach **Art. 8 DSGVO** bei der
erziehungsberechtigten Person.

---

## 11. Sicherheitsmaßnahmen

Technisch-organisatorische Maßnahmen nach **Art. 32 DSGVO** auf deinem
Gerät:

- **Verschlüsselung im Ruhezustand:** iOS-Dateischutz
  `NSFileProtectionComplete` auf allen SwiftData-Store-Dateien. Die
  Datenbank ist hardware-verschlüsselt, solange das iPhone gesperrt
  ist.
- **Zugriffsschutz:** Biometrie-Gate mit Face ID / Touch ID.
  Auto-Lock nach 60 Sekunden im Hintergrund.
- **Schutz vor Schulter-Blicken:** Blur-Overlay im App-Switcher.
- **Schutz bei Screen-Recording / AirPlay:** Live-Blur, sobald iOS
  meldet, dass der Bildschirminhalt abgegriffen wird
  (`UIScreen.isCaptured`).
- **Schutz bei Screenshot:** Warnhinweis, kurzes Blur.
- **Keychain-Härtung:**
  `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`.
- **Netzwerk:** Ephemeral `URLSession`, strikte ATS, kein lokales
  Networking, Certificate Pinning beim optionalen Online-Lookup.
- **Privacy Manifest (`PrivacyInfo.xcprivacy`):** Deklariert korrekte
  Required-Reason-APIs. `NSPrivacyTracking = false`, keine
  gesammelten Datenkategorien.
- **Keine Tracking-SDKs:** Die App enthält weder Firebase, noch
  Crashlytics, noch Sentry, noch Amplitude, noch Adjust, noch
  AppsFlyer, noch AdMob, noch Facebook-SDK, noch sonst etwas, was
  Daten nach außen sendet.

---

## 12. Keine automatisierte Entscheidungsfindung

BloodLab trifft **keine automatisierten Entscheidungen im Sinne von
Art. 22 DSGVO**.

Die App:
- stellt keine Diagnose,
- spricht keine Empfehlungen aus,
- schlägt keine Therapie vor,
- warnt nicht vor Notfällen,
- bewertet keinen Gesundheitszustand.

Der Hinweis „außerhalb des Referenzbereichs" ist eine rein
arithmetische Aussage („Wert > Obergrenze"), keine medizinische
Bewertung. Die Trendlinie ist lineare Regression, keine Prognose.

---

## 13. Änderungen dieser Datenschutzerklärung

Diese Datenschutzerklärung ist an die Version **0.1.17** der App
gebunden. Wenn sich die App technisch in einer Weise ändert, die
datenschutzrelevant ist (neue Features, neue Datenkategorien, neue
Netzwerk-Funktionen), wird diese Erklärung entsprechend aktualisiert
und im Repository versioniert.

Die jeweils aktuelle Version findest du im Repository unter dem
Dateinamen `PRIVACY.md`.

---

## 14. Beschwerderecht bei einer Aufsichtsbehörde

Du hast nach **Art. 77 DSGVO** das Recht, dich bei einer
Datenschutz-Aufsichtsbehörde zu beschweren. In Deutschland ist das in
der Regel die Landesbeauftragte / der Landesbeauftragte für
Datenschutz und Informationsfreiheit deines Bundeslandes.

Da BloodLab keine personenbezogenen Daten an den Entwickler sendet,
bezieht sich ein solches Beschwerdeverfahren realistisch auf die
Umgebung, in der die App läuft (dein iOS-Gerät, von dir konfigurierte
Dienste wie Apple Health oder ein von dir ausgewählter Online-Lookup-
Endpoint).

---

## 15. Haftungsausschluss

BloodLab ist **kein Medizinprodukt** im Sinne der **Verordnung (EU)
2017/745 (MDR)** und keine „Software as a Medical Device" (SaMD). Es
ersetzt **keine ärztliche Beratung**, **keine Diagnose**, **keine
Therapie** und **keine Notfall-Warnung**. Alle Angaben in der App
dienen ausschließlich der persönlichen Dokumentation und
Visualisierung.

Der Entwickler (Dinesh Vasikaran) übernimmt **keine Haftung** für
medizinische, gesundheitliche oder sonstige Entscheidungen, die auf
Basis der Anzeigen in BloodLab getroffen werden. Die vollständige
Haftungsbegrenzung steht in [DISCLAIMER.md](DISCLAIMER.md) und
[TERMS.md](TERMS.md).

Im Zweifelsfall und im Notfall: **ärztliche Fachperson aufsuchen oder
in Deutschland die 112 rufen**.

---

Copyright © 2026 **Dinesh Vasikaran**. Alle Rechte vorbehalten.
