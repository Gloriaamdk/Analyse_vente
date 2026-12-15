# Données

## Coffee Shop Sales (Maven Roasters)

| | |
|---|---|
| **Éditeur** | Maven Analytics |
| **Page de la source** | https://mavenanalytics.io/data-playground/coffee-shop-sales |
| **Licence** | Domaine public (« Public Domain »), indiquée sur la page de la source (vérifiée le 15 décembre 2026) |
| **Fichier d'origine** | `Coffee Shop Sales.xlsx` (une feuille : `Transactions`), récupéré depuis le Data Playground de Maven Analytics |
| **Fichier du projet** | `raw/coffee_shop_sales.csv` |
| **Taille** | 149 116 lignes, 11 colonnes |
| **Période** | du 2023-01-01 au 2023-06-30 |

Les données décrivent un café **fictif** (Maven Roasters) qui a 3 boutiques à New York. Chaque ligne est une vente d'un produit.

### Transformation appliquée

Le fichier Excel a été converti en CSV (encodage UTF-8) : la date est écrite au format `AAAA-MM-JJ` et l'heure au format `HH:MM:SS`. Aucune ligne ni valeur n'a été modifiée ou supprimée.

### Description des colonnes

| Colonne | Description |
|---|---|
| `transaction_id` | Identifiant de la vente |
| `transaction_date` | Date de la vente (AAAA-MM-JJ) |
| `transaction_time` | Heure de la vente (HH:MM:SS) |
| `transaction_qty` | Quantité vendue |
| `store_id` | Identifiant de la boutique |
| `store_location` | Nom de la boutique (Lower Manhattan, Hell's Kitchen, Astoria) |
| `product_id` | Identifiant du produit |
| `unit_price` | Prix unitaire (la source ne précise pas la devise) |
| `product_category` | Catégorie du produit (Coffee, Tea, Bakery...) |
| `product_type` | Type de produit (plus précis que la catégorie) |
| `product_detail` | Nom détaillé du produit (avec la taille : Sm, Rg, Lg) |
