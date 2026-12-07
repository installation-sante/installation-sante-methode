# Installation Santé ARA : méthode et sources

Site : https://installation-sante-ara.vercel.app

Indicateurs d'installation pour les masseurs-kinésithérapeutes et les chirurgiens-dentistes libéraux en Auvergne-Rhône-Alpes, calculés à partir de données publiques. Ce dépôt documente les sources et la méthode des pages gratuites du site (recherche par commune et fiches commune).

## Ce que le site affiche pour chaque commune

- La catégorie de zonage conventionnel kiné et dentiste (de « très sous-dotée » à « non prioritaire ») et le territoire de rattachement.
- Le nombre de kinésithérapeutes et de chirurgiens-dentistes en exercice libéral.
- La densité pour 10 000 habitants, comparée au département et à la région (moyennes ARA : 15,8 kinés et 5,9 dentistes libéraux pour 10 000 habitants).
- Les communes du même bassin de vie et leur zonage.

Couverture : 4 033 communes d'Auvergne-Rhône-Alpes et les 9 arrondissements de Lyon.

## Sources

| Donnée | Source |
|---|---|
| Zonage kiné et dentiste par commune | C@rtoSanté (cartosante.atlasante.fr), export par commune |
| Territoires de vie-santé (TVS) | ARS Auvergne-Rhône-Alpes, arrêté de zonage 2026, onglet « Communes » |
| Praticiens libéraux par commune | Annuaire Santé, extraction en libre accès du RPPS ([data.gouv.fr](https://www.data.gouv.fr/datasets/annuaire-sante-extractions-des-donnees-en-libre-acces-des-professionnels-intervenant-dans-le-systeme-de-sante-rpps)) |
| Bassins de vie 2022, cantons | INSEE, table d'appartenance géographique des communes au 1er janvier 2026 |
| Population | Populations légales INSEE (via geo.api.gouv.fr) |

Chaque source reste soumise à sa propre licence.

## Méthode

- **Praticiens** : masseurs-kinésithérapeutes (code profession 70) et chirurgiens-dentistes (code 40) en mode d'exercice libéral, comptés en personnes distinctes par commune d'exercice. Un praticien qui exerce dans plusieurs communes compte dans chacune.
- **Densité** : nombre de praticiens libéraux rapporté à la population de la commune, pour 10 000 habitants.
- **Zonage kiné** : catégorie C@rtoSanté pour toutes les communes. Rattachement au territoire : 3 221 communes sans ambiguïté, 617 avec deux territoires possibles de même catégorie (les deux sont affichés), 196 sans territoire identifié (catégorie seule). La règle exacte de découpage n'est pas publiée par l'ARS.
- **Zonage dentiste** : territoire de vie-santé de l'arrêté 2026, concordance vérifiée avec C@rtoSanté sur 3 817 communes. Les communes rattachées à un territoire d'une autre région prennent la catégorie C@rtoSanté.

## Limites

- Une commune peut être classée sous-dotée tout en ayant une densité supérieure à la moyenne : le zonage repose sur l'APL (accessibilité potentielle localisée, DREES), qui exclut les praticiens de plus de 65 ans et à très faible activité, tient compte de l'activité réelle et pondère la population par l'âge. La densité simple ne fait rien de tout cela.
- Le lieu d'exercice est celui déclaré dans l'Annuaire Santé ; il peut avoir un temps de retard.
- Seul le zonage publié par l'ARS fait foi : vérifiez auprès de l'ARS ou de la CPAM avant toute décision d'installation.
