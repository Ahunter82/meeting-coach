# Rezept → Einkaufsliste (Home Assistant)

Ein Rezept rein, alle Zutaten landen auf eurer gemeinsamen Einkaufsliste. Weil HA nur
im Heimnetz läuft, geht das über **ein Skript in HA**, das ihr in der HA-App am Handy
startet. Alle sehen die Artikel sofort, wie bisher.

---

## 1. Skript einrichten (einmalig, ca. 3 Minuten)

1. HA öffnen → **Einstellungen → Automationen & Szenen → Skripte**
2. **+ Skript erstellen → Neues Skript erstellen**
3. Oben rechts **⋮ → In YAML bearbeiten**
4. Alles löschen und den Inhalt von `skript_rezept_zur_einkaufsliste.yaml` einfügen
5. **Speichern**, als ID `rezept_zur_einkaufsliste` vergeben

> Heißt eure Liste nicht `todo.shopping_list`? Im Skript bei `liste:` → `default:`
> den richtigen Namen eintragen (zu finden unter Einstellungen → Entitäten, nach „todo.“ suchen).

## 2. Knopf aufs Dashboard

Dashboard → Bearbeiten → Karte hinzufügen → **Manuell** → einfügen:

```yaml
type: tile
entity: script.rezept_zur_einkaufsliste
name: Rezept → Einkaufsliste
icon: mdi:chef-hat
tap_action:
  action: more-info
```

Antippen öffnet ein Fenster mit Textfeld, Foto, Personenzahl usw. → **Ausführen**.

---

## 3. So benutzt ihr es

### Weg A – ohne extra Einrichtung: Claude oder ChatGPT am Handy

1. Rezept (Text, Link-Inhalt oder Foto) an Claude/ChatGPT schicken, dazu diesen Satz:

   > Mach mir aus diesem Rezept eine Einkaufsliste für **4** Personen. Gib **nur** die
   > Liste aus, eine Zutat pro Zeile im Format „Menge Einheit Zutat“, gleiche Zutaten
   > zusammengefasst, ohne Salz, Pfeffer, Öl und Wasser, ohne Überschriften.

2. Antwort **kopieren**
3. In HA auf **Rezept → Einkaufsliste** tippen, Text einfügen,
   **„KI verwenden“ ausschalten** → Ausführen. Fertig.

Tipp: In ChatGPT kannst du den Satz als eigenen GPT oder unter „Anpassen“ speichern,
in Claude als Projekt-Anweisung. Dann reicht „Rezept + Foto“.

### Weg B – noch bequemer: KI direkt in HA

Dann musst du nichts mehr kopieren: einfach Rezepttext einfügen **oder ein Foto**
hochladen, „KI verwenden“ an lassen → Ausführen.

Einmalig nötig (HA 2025.8 oder neuer):
1. **Einstellungen → Geräte & Dienste → Integration hinzufügen** →
   **Anthropic** (Claude) *oder* **OpenAI** (ChatGPT) *oder* **Google Gemini**
2. API-Schlüssel eintragen (kostet pro Rezept nur Bruchteile eines Cents;
   Gemini hat ein kostenloses Kontingent)
3. In der Integration einen **„KI-Aufgabe“-Dienst** hinzufügen, falls nicht automatisch da
4. **Einstellungen → System → Allgemein → KI-Aufgaben**: diesen als Standard wählen

HA ruft die KI dafür nur nach außen auf, dein HA muss **nicht** von außen erreichbar sein.

---

## Was das Skript sonst noch macht

- Artikel, die schon auf der Liste stehen (und noch nicht abgehakt sind), werden **nicht doppelt** angelegt
- Aufzählungszeichen wie `-`, `•`, `1.`, `[ ]` und Überschriften wie „Zutaten:“ werden entfernt
- Danach erscheint eine Meldung in HA, was hinzugefügt wurde

## Später möglich

Wenn HA einmal von außen erreichbar ist (z. B. Home Assistant Cloud / Nabu Casa),
kann ChatGPT oder Claude die Artikel **direkt** eintragen, ganz ohne Kopieren.
