# Starttijd-checker – werkafspraken voor Claude

Stuurt Rik Meeder een pushmelding als er bij Golfbaan Delfland een starttijd vrijkomt die past bij zijn zoekopdracht.

## Hoe het werkt
- `check.py` leest `config.json`, kijkt in het openbare starttijdenoverzicht van Delfland (IntoGolf, `delfland.baan.intogolf.nl/api/`, geen login) en stuurt via **ntfy** een melding (topic in GitHub-secret `NTFY_TOPIC`; Rik heeft de ntfy-app op zijn telefoon).
- `gezien.json` onthoudt wat al gemeld is, zodat elke tijd maar één keer gemeld wordt. De workflow commit dat bestand zelf ("Gemelde starttijden bijgewerkt").
- `.github/workflows/starttijd.yml`: elke ~10 min tussen ca. 06:00 en 22:00 (NL-tijd), plus handmatig starten (`workflow_dispatch`).
- Zoekopdrachten met een datum in het verleden worden genegeerd.

## Een zoekopdracht toevoegen (meest voorkomende vraag)
Voeg een object toe aan `zoekopdrachten` in `config.json`:
```json
{ "naam": "Delfland do 4 dec", "datum": "2026-12-04", "holes": 9,
  "lussen": ["rood", "geel", "blauw"], "van": "09:30", "tot": "14:30", "spelers": 1 }
```
- Standaard (tenzij Rik anders zegt): **9 holes, lussen rood/geel/blauw, 1 speler**. Vraag de datum als die ontbreekt.
- Ruim verlopen zoekopdrachten op.
- Commit en push naar `main`. Let op: de workflow commit zelf ook, dus eerst `git pull --rebase` (of fetch + rebase) vóór het pushen.
- Start daarna één controle: `gh api -X POST repos/Rik2323/Starttijd-checker/actions/workflows/starttijd.yml/dispatches -f ref=main`, en lees in de log de regel `<naam>: X passend, Y nieuw`. Meld Rik kort het resultaat (en welke tijden er al vrij zijn, zie `gezien.json`).

## Werkwijze met Rik
- Nederlands, kort en direct. Rik wil zoekopdrachten ook zelf via de GitHub-app kunnen aanpassen, dus houd `config.json` simpel en leesbaar.
- Rik hoeft normaal niets te doen; zeg dat erbij.
