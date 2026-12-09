# LoL Build-Order-Helfer (Selbst-Hosting)

Statische Webseite ohne Server. Beim Öffnen lädt sie **automatisch** den aktuellen Patch, alle Items,
Champions und die **deutschen Namen** von Riots Data Dragon. Neue Champions erscheinen von selbst
(Klasse wird dann grob aus Riots Tags abgeleitet). Items aus `builds.json`, die es im Patch nicht mehr
gibt, werden rot markiert.

## Kostenlos online stellen (GitHub Pages)
1. Auf github.com ein Konto anlegen, neues **öffentliches** Repository erstellen.
2. Den Inhalt dieses Ordners hochladen (`index.html`, `data/`, `README.md`).
3. Repository → Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
4. Nach ca. 1 Minute erreichbar unter `https://DEINNAME.github.io/REPONAME/`.
5. Auf dem Handy/Tablet öffnen und „Zum Startbildschirm hinzufügen“.

Lokal testen: im Ordner `python3 -m http.server`, dann http://localhost:8000 (nicht per Doppelklick öffnen).

## Builds pflegen (`data/builds.json`)
- `T` = Klassen-Vorlagen, `V` = championspezifische Builds (Lolalytics-Stand: Emerald+, Patch 16.x).
- Itemnamen **englisch exakt wie im Spiel** eintragen, die deutsche Anzeige kommt automatisch.
- Felder: `s` Start, `b` Schuhe, `c` drei Core-Items, `heal`, `pen`, `dAD`, `dAP`, `cc`, `asn` Situativ-Items,
  `js` Jungle-Pet, `kb:1` Schuhe nie tauschen, `J:{...}` Überschreibung nur für Lane Jungle.
- Champion-Klassen/Tags: `data/champs.txt` (`Name|Klasse|AD/AP/MIX|Tags`; t Tank, h Heilung, c CC, a Burst, p Poke).

Neue Builds von Lolalytics (lolalytics.com) bitte manuell übertragen, z. B. nach größeren Patches.
Automatisches Auslesen ist nicht vorgesehen (keine offizielle Schnittstelle).
