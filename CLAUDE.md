# fcd-demo

@../fcd/CLAUDE.md

Hierboven horen de gezamenlijke regels van fcd-labs te staan. Zie je ze niet, haal dan eerst `fcd` op naast deze repository (`git clone https://github.com/fcd-labs/fcd.git ../fcd`) en lees `../fcd/CLAUDE.md` voordat je iets wijzigt.

De showcase Demo: way of working, configuratie en data. **Geen code**, behalve het Playwright-script van het filmpje van de demo in `film/` (besluit sim007, 27 november 2026).

- `fcd-demo.md`: de way of working (kaders, goedgekeurde afwijkingen op de way of working).
- `fcd/*.fcd.yaml`: de declaratieve bestanden (stappen, gates en drempels, kaders, afwijkingen, uitrollen, releasen, omgeving en de vastgelegde versies van Pipeline en Dashboard). **Een kopie uit `fcd` (`fcd/fcd/*.fcd.yaml`); hier niet wijzigen.** Een gewenste wijziging wordt een issue in `fcd`; na de wijziging daar worden de bestanden overgenomen en met een diff gecontroleerd.
- `log/` en `reports/`: de log en de statusrapporten van de showcase (`fcd report`).
- De backlog van de showcase staat als issues in deze repository; wat het FCD-model nog niet kan, als issue in `fcd`.
- Pipeline en Dashboard zijn van FCD (`fcd-pipeline`, `fcd-dashboard`); hier staat alleen welke versie de showcase gebruikt.
- `film/`: het filmpje van de demo volgens `demo-draaiboek.md` (stap 3 t/m 6) als Playwright-script, met een lib voor Dashboard en ShowKitchen; tegelijk een use case van FCD. Zie `film/README.md`.
