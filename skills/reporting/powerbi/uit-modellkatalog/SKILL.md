---
name: uit-modellkatalog
description: Bruk ved alle endringer i de semantiske modellene i ws_okonomi og ws_okonomi_ppu (Okonomimodell, ledelsesrapportmodell, ws_okonomi_ppu-modell, DBH) - endre mål, ny tabell i modellen, ny modell, TMDL, modellkatalog, adopter, ny-profil, generer, sjekk-generert, powerbi-modeling-mcp skriving. Modellene genereres fra uit-powerbi-modellkatalog og TMDL endres aldri for hånd. Ikke for DAX-spørringer (okonomimodell-sporringer) eller PBIR-rapportfiler.
---

# UiT modellkatalog

Fra 16.12.2026 (MD26) er `uit-powerbi-modellkatalog` (C:\repos\uit-powerbi-modellkatalog, remote SigurdHall/uit-powerbi-modellkatalog) eneste kilde for modellene i `modellkatalog-utgaver.json` i ws_okonomi og ws_okonomi_ppu.

## Regelen

- TMDL i disse modellene genereres og endres aldri for hånd.
- Mål, tabeller og profiler endres i katalogrepoet gjennom PR med grønn test.
- Fullstendige oppskrifter står i `BYGGEVEILEDNING.md` i katalogrepoet. Les den før du endrer noe.
- `verktoy/sjekk_generert.py` og GitHub-arbeidsflyten `sjekk-generert` i begge ws-repoene varsler når en generert fil er endret (V24) eller en `.SemanticModel`-mappe står utenfor katalogen (V25).

## Kommandoer

Kjør fra katalogrepoet.

| Formål | Kommando |
|---|---|
| Generer TMDL | `python -m modellkatalog generer` |
| Ta inn endring fra Desktop | `python -m modellkatalog adopter --modell <mappe>` |
| Ta inn endring fra Fabric (Direct Lake) | `python -m modellkatalog adopter --fra-fabric <ws>/<navn>` |
| Ny modell | `python -m modellkatalog ny-profil <kode> --grunn "..."` |
| Kontroller | `sjekk utgaver [--regenerer]`, `sjekk arkiv`, `sjekk arbeidsomraade` |

## Forbud

Skriving med powerbi-modeling-mcp mot en generert modell er forbudt, i Desktop og i Fabric. Lesing, metadata og DAX-spørringer er lov. Interaksjon med MCP går fortsatt gjennom Opus-subagenter.

## Hasteveien

En feil i produksjon kan rettes rett i generert TMDL bare når brukeren sier det. Før unntaket i utgavefila med fil, brukerens ord og utløpsdato. Ta rettingen inn med `adopter` før utløpet.

## Arkivert og uendret

- De gamle generatorene er arkivert (ikke slettet) i katalogrepoets `arkiv/` med `MANIFEST.json`. `tr_alle.py` i uit-powerbi-okonomi og `verktoy/synk.sh` i ws_okonomi_ppu kaller nå `python -m modellkatalog generer`.
- Rapportmapper (PBIR) skrives fortsatt av sine egne generatorer. Rutingen for rapporter byttes i fase 11.

## Før du sier ferdig

- Testene i katalogrepoet er grønne og PR er flettet.
- `python -m modellkatalog sjekk utgaver` er grønn.
- Ingen generert fil i ws-repoene er håndendret.
