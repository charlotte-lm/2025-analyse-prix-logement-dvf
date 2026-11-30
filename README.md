# Analyse du marché immobilier résidentiel (DVF) à Paris et en petite couronne (2014-2024)

Préparation, apurement statistique et exploration spatiale multiscalaire des données Demandes de Valeurs Foncières (DVF) à Paris et dans les départements de la petite couronne (Hauts-de-Seine, Seine-Saint-Denis et Val-de-Marne) entre 2014 et 2024.

Scripts adaptés du [travail de Florent Demoraes et Boris Mericskay](https://github.com/ESO-Rennes/Analyse-Donnees-DVF).


## Résultats (rendus html)

* [Rapport DVF 1 : Préparation et exploration](ScriptDVF1.html)
* [Rapport DVF 4 : Analyse](ScriptDVF4.html)


## Contenu du dépôt

- `ScriptDVF1.Rmd` : script R Markdown de préparation, filtrage, dédoublonnage et enrichissement des données DVF opendata
- `ScriptDVF1.html` : rendu HTML du script 1
- `ScriptDVF4.Rmd` : script R Markdown d'exploration spatiale multiscalaire (Iris, sections cadastrales), de lissage spatial, de classification des sous-marchés et d'analyse temporelle en équivalent Smic
- `ScriptDVF4.html` : rendu HTML du script 4
- `data/` *(non versionné)* : données sources brutes (fichiers DVF opendata, référentiels Insee)
- `res/` *(non versionné)* : jeu de données intermédiaire apuré (`dvf-selection.csv`)


# Données

- **Transactions immobilières (DVF géolocalisées 2014-2024)** : DGFiP / Etalab (`data.gouv.fr`)  
  source (2020-2024) : <https://www.data.gouv.fr/fr/datasets/5cc1b94a634f4165e96436c1/>  
  source (archives 2014-2019) : <https://www.data.gouv.fr/fr/datasets/5cc1b94a634f4165e96436c1/>  
  périmètre : départements `75`, `92`, `93` et `94`, ventes simples de maisons et d'appartements

- **Code Officiel Géographique (COG) et typologie urbaine** : Insee  
  fichiers : `COG.csv`, `departement2020.csv`, `TYPOINSEE.csv`

- **Évolution annuelle du Smic horaire brut (2014-2024)** : Insee  
  source : <https://www.insee.fr/fr/statistiques/1375188>  
  fichier : `marc-salair-smic.xlsx`

- **Contours administratifs et découpages statistiques** : IGN (Lambert-93, EPSG:2154)  
  source : flux WFS interrogés via `happign` (`LIMITES_ADMINISTRATIVES_EXPRESS.LATEST:commune`, `STATISTICALUNITS.IRIS:contours_iris`, `CADASTRALPARCELS.PARCELLAIRE_EXPRESS:feuille`)

### Variables et indicateurs mobilisés

Indicateurs calculés et retenus dans le jeu de données apuré (`dvf-selection.csv`) :

- `id` : identifiant unique de la mutation (`id_mutation`)
- `date` : date de la mutation (`date_mutation`)
- `annee` : année de la mutation (extraite de `date`)
- `type` : type de bien (`Maison` ou `Appartement`)
- `prix` : valeur foncière arrondie en euros (filtrée entre `43 000 €` et `5 000 000 €`)
- `surface` : surface réelle bâtie en m² (filtrée entre `10` et `400 m²` pour les maisons, `9` et `300 m²` pour les appartements)
- `prixm2` : prix au m² arrondi (`prix / surface`, filtré entre `1 500 €` et `30 000 €/m²`)
- `codecommune` : code Insee de la commune
- `commune` : libellé géographique de la commune (`LIBGEO`)
- `Dep` : nom du département (`nccenr`)
- `EPCI` : libellé de l'établissement public de coopération intercommunale (`LIBEPCI`)
- `Typo_INSEE` : catégorisation urbaine de la commune selon la typologie Insee
- `latitude`, `longitude` : coordonnées géographiques de la mutation (WGS84, reprojetées ensuite en EPSG:2154)

Indicateurs agrégés et dérivés dans le script 4 :

- `Prixm2` : prix moyen au m² par Iris ou par section cadastrale
- `Nbmutations` : nombre de mutations intersectant chaque Iris ou section cadastrale
- `smic` : montant maximal annuel du Smic horaire brut (2014-2024) pour l'expression des prix immobiliers en nombre d'heures de Smic

## Configuration

**Packages R à installer au préalable :**

- **`tidyverse`**
- **`data.table`**
- **`future.apply`**
- **`openxlsx`**
- **`sf`**
- **`happign`**
- **`mapsf`**
- **`spdep`**
- **`geoR`**
- **`spatstat`**
- **`terra`**
- **`cluster`**

**Paramètres à renseigner en tête des scripts :**

- `dir_Donnees` (`ScriptDVF1.Rmd`) : chemin vers le dossier contenant les fichiers CSV sources DVF (par défaut `"data/dvf/"`)
- `list_select_dep` : vecteur des codes départements retenus (`c("75", "92", "93", "94")`)
- `list_select_reg` (`ScriptDVF4.Rmd`) : code région Île-de-France (`c("11")`) pour l'extraction des communes de contexte via WFS

## Workflow

1. **Préparation et apurement des données (`ScriptDVF1.Rmd`)** : import parallélisé des fichiers CSV DVF, filtrage départemental, sélection des ventes simples de maisons et d'appartements, suppression des doublons et mutations multiventes, élimination des valeurs extrêmes et aberrantes (prix, surface, prix au m²), enrichissement avec les référentiels Insee (COG, départements, typologie communale) et export vers `res/dvf-selection.csv`.
2. **Exploration multiscalaire (`ScriptDVF4.Rmd`)** : reprojection des mutations en Lambert-93 (`EPSG:2154`), récupération des contours communaux, Iris et sections cadastrales via `happign`, calcul des prix moyens au m² et des volumes de transactions à chaque échelon, puis cartographie thématique avec `mapsf`.
3. **Analyse de structure et lissage spatial (`ScriptDVF4.Rmd`)** : calcul des distances au plus proche voisin, mesure de l'autocorrélation spatiale (indice de Moran via `spdep`), modélisation du semi-variogramme empirique (`geoR`), production de surfaces continues lissées (`spatstat`, `terra`), typologie par classification ascendante hiérarchique (`cluster`) et suivi temporel en équivalent Smic.