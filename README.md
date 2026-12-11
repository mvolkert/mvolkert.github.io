# mvolkert.github.io

Persönliche Website von Marco Volkert: https://mvolkert.github.io/

## Inhalte

- **Startseite** ([index.html](index.html)) – Marco Volkert, Software Engineering, mit den Produkten
  - **Grooviton Labs** – https://grooviton.com/ (Marke & Labor hinter den Apps)
  - **Dancing Moves** – https://moves.grooviton.com/ (Tanz-Notizbuch) + [Google Play](https://play.google.com/store/apps/details?id=io.github.mvolkert.dancingmoves)
  - **C3N1** – https://c3n1.grooviton.com/ (Course Companion · Community Notebook) + [Google Play](https://play.google.com/store/apps/details?id=io.github.mvolkert.c3n0)
  - Social-Media-Profile (GitHub, LinkedIn, XING, Facebook)

## Redirects für Unterseiten

GitHub Pages liefert nur die Wurzel-[404.html](404.html) aus. Diese leitet unbekannte Pfade anhand einer
Regeltabelle weiter und behält den Rest der URL (z. B. `/dancing-moves/dances` → `https://moves.grooviton.com/dances`).

Zusätzlich gibt es statische Weiterleitungs-Ordner (mit `index.html`, JavaScript-frei per Meta-Refresh):

| Pfad | Ziel |
|---|---|
| `/dancing-moves/`, `/dancing-moves/notebook/` | https://moves.grooviton.com/ · https://moves.grooviton.com/notebook/ |
| `/dance-memory/` | https://moves.grooviton.com/notebook/ |
| `/dancing-moves-privacy/` | https://moves.grooviton.com/_/privacy |
| `/c3n1/`, `/c3n1/notebook/` | https://c3n1.grooviton.com/ · https://c3n1.grooviton.com/notebook/ |
| `/grooviton/`, `/grooviton-labs/` | https://grooviton.com/ |
| `/privacy/`, `/terms/` | https://grooviton.com/privacy/ · https://grooviton.com/terms/ |

Weitere Legacy-Pfade (`/c3n0`, `/course-companion`, `/dancingmoves`, `/dancing-dairy`, …) werden über die
Regeltabelle in der `404.html` auf dieselben Ziele verteilt.
