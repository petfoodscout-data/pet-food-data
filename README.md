---
license: odbl
language:
- fr
- en
pretty_name: Pet food composition and price index (France)
tags:
- pet-food
- dog
- cat
- nutrition
- prices
- france
size_categories:
- n<1K
configs:
- config_name: composition
  data_files: pet-food-composition-france.csv
  default: true
- config_name: price_index
  data_files: pet-food-price-index-france.csv
- config_name: composition_fr
  data_files: composition-croquettes-fr.csv
  sep: ";"
- config_name: price_index_fr
  data_files: barometre-prix-croquettes-fr.csv
  sep: ";"
---

# Croquettes et pâtées pour chien et chat : composition et prix au kilo (France) / Pet food composition and price index (France)

Deux tableaux tenus à jour par PetFoodScout, comparateur indépendant de croquettes (export du 16 décembre 2026) :

1. **Composition** de **271 recettes** pour chien (148) et chat (123) de 19 marques vendues en France (210 croquettes,
   50 pâtées, 11 repas frais), recopiée de l'étiquette publiée par la marque : protéines, matières grasses, fibres,
   cendres, humidité, énergie (kcal/kg), premier ingrédient, protéines sur matière sèche, source et date de vérification.
2. **Baromètre du prix au kilo** de **66 recettes de croquettes** (39 chien, 27 chat, 5 marques) : prix au kilo le plus
   bas du jour, prix en abonnement, coût par jour estimé, marchands relevés. Prix Amazon exclus (licence).

Two tables maintained by PetFoodScout, an independent pet food comparison site (export of 16 December 2026):
label composition of 271 dog and cat food recipes from 19 brands sold in France, and the daily lowest price per kg of
66 dry food recipes (Amazon prices excluded).

- Source et mise à jour / Source and updates : [petfoodscout.com/donnees/](https://petfoodscout.com/donnees/) et
  [petfoodscout.com/barometre-prix-croquettes/](https://petfoodscout.com/barometre-prix-croquettes/)
- Méthode / Methodology : [petfoodscout.com/notre-methode/](https://petfoodscout.com/notre-methode/)
- Citation : PetFoodScout (2026). Composition et prix au kilo des croquettes pour chien et chat en France. https://petfoodscout.com/donnees/

## Quelques chiffres / Key figures

- Prix médian du kilo de croquettes au 16 décembre 2026 : **5,24 € pour un chien**, **7,70 € pour un chat**.
  Median price per kg of dry food on 16 December 2026: €5.24 (dog), €7.70 (cat).
- Pour une même recette, le grand sac revient en médiane **32 % moins cher au kilo** que le petit (25 recettes).
- Énergie connue pour 161 recettes sur 271, protéines pour 260 : les autres marques ne la publient pas sur leur site.

## Fichiers / Files

| Fichier | Contenu | Format |
|---|---|---|
| `pet-food-composition-france.csv` | composition | virgule, point décimal, en-têtes anglais / comma, dot decimals, English headers |
| `composition-croquettes-fr.csv` | composition | point-virgule, virgule décimale, en-têtes français (identique au site) |
| `pet-food-price-index-france.csv` | baromètre des prix | virgule, point décimal, en-têtes anglais |
| `barometre-prix-croquettes-fr.csv` | baromètre des prix | point-virgule, virgule décimale, en-têtes français (identique au site) |

## Colonnes : composition / Columns: composition

| Column | Description |
|---|---|
| `brand`, `recipe` | Marque et recette / brand and recipe name |
| `species` | `dog` ou / or `cat` |
| `food_type` | `dry` (croquettes), `wet` (pâtée), `fresh` (repas frais) |
| `life_stage` | `junior`, `adult`, `senior`, `all` |
| `dog_size` | `small`, `medium`, `large`, `all` (chiens seulement / dogs only) |
| `sterilised`, `grain_free` | Recette pour animal stérilisé, sans céréales (d'après la marque) / as stated by the brand |
| `first_ingredient` | Premier ingrédient de la liste / first listed ingredient |
| `protein_pct`, `fat_pct`, `fibre_pct`, `ash_pct`, `moisture_pct` | Constituants analytiques en %, tels quels / analytical constituents, as fed |
| `energy_kcal_per_kg` | Énergie métabolisable annoncée / declared metabolisable energy |
| `protein_dry_matter_pct` | Protéines sur matière sèche, calculées quand l'humidité est connue / computed when moisture is known |
| `source_url`, `verified_on` | Page d'où proviennent les valeurs et date de vérification / source page and check date |
| `page_url` | Fiche détaillée sur PetFoodScout / detailed page |

## Colonnes : baromètre / Columns: price index

| Column | Description |
|---|---|
| `brand`, `recipe`, `species`, `life_stage`, `sterilised`, `grain_free` | Comme ci-dessus / as above |
| `price_per_kg_eur` | Prix au kilo le plus bas du jour, TTC, hors livraison, achat unique / lowest price per kg incl. VAT, excl. delivery |
| `subscription_price_per_kg_eur` | Prix au kilo en abonnement (marques en vente directe) / subscription price per kg |
| `daily_cost_eur` | Coût par jour estimé (chien de 20 kg, chat de 4 kg, repères FEDIAF) / estimated daily cost |
| `merchants` | Marchands relevés / merchants checked |
| `price_date` | Date du relevé / price date |

Une case vide signifie « inconnu » : aucune valeur n'est devinée. / An empty cell means unknown: no value is guessed.

## Limites / Limitations

Valeurs de l'étiquette publiée par la marque, qui peut évoluer : vérifier l'emballage. Les prix changent chaque jour ;
l'échantillon du baromètre couvre les marchands dont les prix sont relevés automatiquement, pas tout le marché.
Label values may change; prices change daily and the price index covers only the merchants we track.

## Licence / License

[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Réutilisation libre, y compris
commerciale, en citant la source : « PetFoodScout, https://petfoodscout.com/donnees/ » ; une base dérivée reste sous
ODbL. / Free to reuse with attribution; derived databases must stay under the ODbL.
