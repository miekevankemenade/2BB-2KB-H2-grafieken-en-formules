# 2BB/2KB H2 Grafieken en formules – oefenen met Professor Pi Pluis

Leergame voor hoofdstuk 2, voor 2BB (basis: *Grafieken en formules*) en 2KB (kader: *Formules*) in één app.

**Voor leerlingen:** https://miekevankemenade.github.io/2BB-2KB-H2-grafieken-en-formules/
**Docentenpagina:** https://miekevankemenade.github.io/2BB-2KB-H2-grafieken-en-formules/docent.html

## Hoe werkt het?

- De leerling kiest bij de start **Basis** of **Kader**.
- **Basis:** 3 levels: § 2.1 Grafieken, § 2.2 Grafieken vergelijken, § 2.3 Aflezen en controleren.
- **Kader:** 6 levels: § 2.1 Assenstelsel, § 2.2 Grafieken vergelijken, § 2.3 Grafiek bij formule, § 2.4 Werken met formules, § 2.5 Formule, tabel en grafiek, § 2.6 Gelijkwaardige formules.
- Elk level begint met een uitleg-animatie van Pi Pluis. De leerling moet de uitleg helemaal bekijken en een controlevraag goed hebben.
- Iedereen maakt eerst de eerste twee opdrachten van een level. Daarna kiest de app de route, net als de leerroutes in het boek:
  - alles in één keer goed → uitdagend (U-opdrachten)
  - de helft van de punten of minder → ondersteunend (O-opdrachten)
  - anders → doorlopend
- Bij elke opdracht: eindterm, hint, **Hulp van Pi Pluis**, rekenmachine en voorlezen. Deelvragen a, b, c staan op één pagina.
- Tekenopdrachten: de leerling klikt punten in het assenstelsel; de app kijkt ze na.
- Spel: munten, reeksen, sterren per level, badges en een winkel voor Pi Pluis.
- Eindtoets: basis 15 vragen, kader 18 vragen. Eén poging, geen hints, met een cijfer. Gaat open als alle opdrachten af zijn.

**Punten:** 2 punten in één keer goed, 1 punt bij de 2e poging of na een hint, 0 punten daarna.
**Cijfer:** (punten ÷ totaal × 9) + 1, afgerond op één decimaal.

De sommen zijn eigen sommen in de stijl van het boek. De nummers volgen het boek.

## Bestanden

| Bestand | Wat is het? |
|---|---|
| `index.html` | De app en alle opdrachten (`CTX`, `SECTIES`, `TOETS_BRON`, `EINDTERM`, `H2VB` voor de animaties). |
| `les.js` | Uitleg-animaties, routes, niveau basis/kader, hulp van Pi Pluis, berekening verplicht, voorleesstem. |
| `pipluis.js` en `pipluis/` | Professor Pi Pluis, munten, badges, levels en winkel. |
| `docent.html` en `docent-extra.js` | De docentenpagina. |
| `config.js` | Supabase-gegevens en de naam van de app (`MODULE`). |
| `supabase.sql` | Script voor de tabellen (bestaan al in het project). |
