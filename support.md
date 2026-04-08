---
layout: default
title: "Support & Kontakt – BloodLab"
description: "So erreichst du den Support – und was wir nicht beantworten können (keine medizinischen Fragen)."
permalink: /support/
---

# Support – BloodLab

**Stand:** 08.04.2026
**Version der App:** 0.1.17
**Kontakt:** FinText@web.de

> Copyright © 2026 Dinesh Vasikaran. Alle Rechte vorbehalten.

---

## Wichtig vorab

**BloodLab ist kein Medizinprodukt.** Bitte stelle über diesen
Support-Kanal **keine medizinischen Fragen** wie „Ist mein Wert X noch
normal?" oder „Was bedeutet mein LDL von Y?". Solche Fragen werden
**nicht inhaltlich beantwortet**. Siehe
[DISCLAIMER.md](DISCLAIMER.md).

Bei gesundheitlichen Fragen wende dich bitte an eine ärztliche
Fachperson. Im Notfall rufe in Deutschland die **112**.

---

## Support-Kanal

Für alles andere gibt es einen Kanal:

**Mail:** [FinText@web.de](mailto:FinText@web.de)

Der Support ist ein **freiwilliges Best-Effort-Angebot**. Es besteht
**kein Rechtsanspruch** auf Antwort, Bearbeitung oder Lösung, siehe
[TERMS.md §9](TERMS.md#9-verfügbarkeit-support-und-updates).
Antworten kommen in der Regel nach Zeit und Muße.

---

## Bevor du schreibst: Self-Service

Viele Fragen lassen sich direkt in der App klären:

- **Werte falsch erkannt?** Tippe auf den Wert → „Bearbeiten". Der
  Wert wird anschließend als `userEdited` gekennzeichnet und als
  verlässlich behandelt.
- **Datum falsch erkannt?** Im Review-Screen oder im Detail eines
  Scans lässt sich das Datum jederzeit korrigieren.
- **Wert fehlt komplett?** Wahrscheinlich konnte der Analyt-Name
  nicht fuzzy gematcht werden. Bitte einen deutlichen Scan erneut
  probieren, bei Bedarf PDF-Import nutzen.
- **App ist gesperrt?** BloodLab nutzt ausschließlich Face ID /
  Touch ID. Wenn die Biometrie am Gerät versagt, entsperre das
  Gerät selbst und starte die App neu.
- **App zeigt gar nichts nach Scan?** Prüfe, ob es wirklich ein
  Blutbild ist (kein Arztbrief, kein EKG, kein Ultraschall) und ob
  der Text auf dem Foto lesbar ist.
- **Trend-Chart zeigt „zu wenige Daten"?** Pro Analyt braucht die
  Trendanalyse mindestens zwei Messwerte. Scanne ein weiteres
  Blutbild.
- **Online-Lookup funktioniert nicht?** Der Online-Lookup ist
  **standardmäßig aus** und muss in den Einstellungen aktiv mit
  Endpoint und SHA256-Fingerprint konfiguriert werden. Siehe
  [PRIVACY.md §6](PRIVACY.md#6-optionaler-online-lookup--der-einzige-netzwerk-pfad).
- **HealthKit-Export schreibt nichts?** Aktuell wird nur
  `bloodGlucose` geschrieben, weil Apple für die meisten anderen
  Analyten keine passenden `HKQuantityTypeIdentifier` definiert.

---

## Wenn du einen Fehler melden willst

Bitte schreibe eine Mail an **FinText@web.de** mit folgenden Infos:

- **Version der App:** (in Einstellungen → Über → steht dort. Aktuell
  0.1.17.)
- **iOS-Version:** (z. B. iOS 17.4)
- **Gerät:** (z. B. iPhone 15 Pro)
- **Was wolltest du tun?** (kurz)
- **Was ist stattdessen passiert?** (kurz)
- **Lässt sich der Fehler reproduzieren?** (ja / nein / gelegentlich)
- **Screenshot** nur, wenn er **keine Gesundheitsdaten** enthält.

**Bitte sende keine Bilder von Blutbildern** an den Support. Der
Support kann und möchte keine realen Labordokumente empfangen. Wenn
ein Parser-Problem nur auf einem bestimmten Laborlayout auftritt,
beschreibe das Layout in Worten oder anonymisiere die Datei
gründlich, bevor du sie teilst.

---

## Wenn du ein Feature vorschlagen willst

Gerne. Bitte beschreibe:

- **Welches Problem löst das Feature für dich?**
- **Wie nutzt du die App aktuell?** (Wie häufig? Welche Werte?)
- **Gibt es eine minimale Form des Features**, die dir schon
  helfen würde?

Feature-Wünsche werden gesammelt und fließen in die Roadmap ein
(siehe [REVIEW.md §11](REVIEW.md#11-zukunftspläne-nicht-im-release-0117)).
Ein Umsetzungs-Versprechen gibt es nicht.

---

## Wenn du Datenschutz-Fragen hast

Siehe vollständig [PRIVACY.md](PRIVACY.md). Zusammengefasst:

- Es gibt **keinen Server**, der deine Daten empfängt.
- Der Entwickler hat **keinen Zugriff** auf deine Werte.
- Datenverarbeitung findet **ausschließlich lokal** auf deinem
  Gerät statt.

Für DSGVO-Auskunftsersuchen nach Art. 15 DSGVO kannst du trotzdem
schreiben. Die Antwort lautet sinngemäß: **keine personenbezogenen
Daten beim Verantwortlichen vorhanden**.

---

## Wenn du einen Sicherheitsmangel gefunden hast

Bitte **keine öffentliche Veröffentlichung** vor Rücksprache.
Verantwortliche Offenlegung (Responsible Disclosure):

1. Schreibe an **FinText@web.de** mit Betreff
   `SECURITY: BloodLab 0.1.17`.
2. Beschreibe den Mangel möglichst konkret, inklusive Schritten zur
   Reproduktion.
3. Gib dem Entwickler Zeit, das Problem zu verstehen und einen Fix zu
   veröffentlichen (angestrebte Reaktionszeit: best effort, in der
   Regel innerhalb weniger Wochen).
4. Nach dem Release eines Fixes darf der Mangel veröffentlicht
   werden. Namensnennung („Credits") auf Wunsch.

Bitte **keine Live-Exploits** gegen fremde Geräte, keine
„Security-Forschung" mit fremden Blutbildern. BloodLab ist ein
Single-User-Tool – es gibt keine Backend-Infrastruktur, gegen die
gerichtet werden kann.

---

## Support, den BloodLab *nicht* leistet

- **Keine medizinische Beratung.** Nie.
- **Keine Rechtsberatung.** Weder zu DSGVO, noch zu MDR, noch zu
  sonstigen Themen.
- **Keine Datenwiederherstellung.** Wenn du die App löschst oder dein
  Gerät verlierst, sind die Daten weg. Es gibt keine Cloud-Kopie.
- **Keine Fernwartung.** Der Entwickler kann deine App-Installation
  weder einsehen noch steuern.
- **Kein Garantie-Versprechen** auf Reaktionszeit, Lösungsquote oder
  Bearbeitung.

---

## FAQ

### Warum gibt es keinen Online-Account?
Weil die App **Offline-First** gedacht ist. Ein Account würde einen
Server erfordern, und ein Server würde Gesundheitsdaten in fremde
Hände geben. Das widerspricht dem Zweck der App.

### Warum ist der Quellcode in einem privaten / öffentlichen Repo?
Siehe [README.md](README.md) und [LICENSE](LICENSE).

### Warum gibt es kein Android?
Die App nutzt Apple-spezifische Frameworks (VisionKit, SwiftData,
HealthKit, Swift Charts). Eine Android-Version wäre eine
vollständige Neuentwicklung, die aktuell nicht geplant ist.

### Warum ist mein Wert als „auffällig" markiert?
Weil er rechnerisch außerhalb des hinterlegten Referenzbereichs liegt.
Das ist **keine medizinische Bewertung** und **kein Hinweis auf eine
Erkrankung**. Bitte mit deiner Ärztin / deinem Arzt besprechen.

### Warum fehlt für meinen Analyten ein Referenzbereich?
BloodLab liefert 28 häufige Analyten mit lokalem Referenzbereich aus.
Für seltenere Werte kannst du den Bereich manuell nachtragen oder
(optional, deaktiviert) den Online-Lookup konfigurieren.

### Wie lösche ich alle Daten?
App deinstallieren. Oder in der App jeden Scan einzeln löschen (in
der Historie → Long-Press → „Löschen").

---

## Kontakt

Dinesh Vasikaran – **FinText@web.de**

---

Copyright © 2026 **Dinesh Vasikaran**. Alle Rechte vorbehalten.
