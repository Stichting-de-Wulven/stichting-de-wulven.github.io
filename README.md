# stichting-de-wulven.github.io

De website van Stichting de Wulven: <https://stichting-de-wulven.github.io>

Een minimale statische site, vooral bedoeld om te voldoen aan de websitevereisten van Mollie. Gewone HTML met één CSS-bestand: geen framework, geen JavaScript. Bij het publiceren wordt alleen de versiedatum ingevuld (zie hieronder).

## Bestanden

| Bestand                            | Inhoud                                         |
| ---------------------------------- | ---------------------------------------------- |
| `index.html`                       | Omschrijving, betalen, contactgegevens         |
| `aanbod.html`                      | Aanbod en prijsindicatie                       |
| `voorwaarden.html`                 | Deelnamevoorwaarden (concept)                  |
| `privacy.html`                     | Privacyverklaring (concept)                    |
| `style.css`                        | Opmaak                                         |
| `.github/workflows/publiceren.yml` | Publiceert de site en vult de versiedatum in   |

## Concepten

`voorwaarden.html` en `privacy.html` zijn concepten: bovenaan elk bestand staat in een HTML-commentaar wat je moet nalopen.

## Publiceren

De site wordt gepubliceerd met GitHub Pages via GitHub Actions (Settings → Pages → Source: "GitHub Actions"). Bij elke push naar `main` draait de workflow `.github/workflows/publiceren.yml`; na een paar minuten staat de nieuwe versie online. Je kunt de workflow ook met de hand starten via het tabblad Actions.

### Versiedatum

Bovenaan `voorwaarden.html` en `privacy.html` staat `Versie: {{VERSIEDATUM}}`. Bij het publiceren vervangt de workflow dat door de datum van de laatste commit die dat bestand wijzigde, bijvoorbeeld "7 december 2026". Je hoeft de datum dus niet zelf aan te passen.

Let op: elke wijziging aan zo'n bestand geeft een nieuwe datum, ook een kleine, zoals een aanpassing in het menu of de voettekst.

## Lokaal bekijken

Open `index.html` in een browser. Bij "Versie" staat dan nog `{{VERSIEDATUM}}`: de datum verschijnt alleen op de gepubliceerde site.
