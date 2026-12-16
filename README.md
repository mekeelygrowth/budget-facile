# Budget Facile

**Budget Facile** è un'app Android in italiano per tenere d'occhio il budget mensile e le spese quotidiane. Funziona completamente **offline**: non richiede il permesso di rete, non ha pubblicità e salva i dati solo sul telefono (file JSON locale).

## Cosa fa
- **Budget mensile** impostabile, con importo speso, rimanente e percentuale del budget usata.
- **Barra del budget colorata** con stato chiaro: "In linea", "Attenzione" quando ci si avvicina al limite.
- **Grafico a ciambella animato** delle spese per categoria.
- **Categorie**: Regali 🎁, Cibo, Casa, Trasporti, Svago, Altro, ciascuna con il proprio colore e icona.
- **Nuova spesa** con importo, categoria, nota e data.
- **Navigazione tra i mesi** (frecce ‹ ›) per rivedere i mesi precedenti.
- **Eliminazione** di una spesa con possibilità di **annullare**.
- Palette ad alto contrasto (WCAG AA).

Sviluppata in Kotlin con Jetpack Compose. Package: `com.mekeely.budgetfacile`.

## Screenshot

| Home (vuota) | Nuova spesa | Modifica budget |
|---|---|---|
| ![Home vuota](screenshots/01-home-vuota.png) | ![Nuova spesa](screenshots/02-nuova-spesa.png) | ![Modifica budget](screenshots/03-modifica-budget.png) |

| Home con spese | Lista delle spese |
|---|---|
| ![Home con spese](screenshots/04-home-spese.png) | ![Lista spese](screenshots/05-lista-spese.png) |

## Installazione
1. Dal telefono scarica **BudgetFacile.apk** dall'[ultima release](https://github.com/mekeelygrowth/budget-facile/releases/latest/download/BudgetFacile.apk).
2. Apri il file scaricato.
3. Se richiesto, consenti l'installazione da origini sconosciute e conferma.

Richiede Android 7.0 o superiore.
