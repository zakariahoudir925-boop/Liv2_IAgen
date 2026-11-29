# Prompts de recherche et de contrôle du corpus

Équipe : Zakaria Houdir, Anass Essadeq, Badreddine Jaber — 5IADO G4.

> Les PDF actuellement retenus sont téléchargés tels quels depuis Kaggle. Aucun PDF n’a été généré par IA. Les prompts ci-dessous concernent la recherche, la vérification et la préparation de l’index, pas la création des documents.

## P01 — Recherche Kaggle (29/11/2026)
**Outil :** assistant IA + API publique Kaggle.

> Rechercher des jeux de données Kaggle publics contenant de vrais fichiers PDF de documentation technique industrielle, en donnant pour chaque jeu son URL, sa licence déclarée, la liste des PDF et les limites de réutilisation.

## P02 — Vérification de provenance (29/11/2026)
**Outil :** assistant IA + lecture de la fiche Kaggle et de la documentation officielle Kaggle.

> Pour le jeu `adi2606/industrial-ot-data`, vérifier que les fichiers sont bien des PDF binaires, relever la licence déclarée, la description, la liste des fichiers et distinguer la licence du dataset des droits éventuels des manuels sources.

## P03 — Préparation du corpus (29/11/2026)
**Outil :** script local.

> Pour chaque PDF, calculer le nombre de pages, vérifier la signature `%PDF-`, calculer SHA-256 et produire une ligne d’inventaire UTF-8.

## P04 — Préparation de l’évaluation L2 (29/11/2026)
**Outil :** assistant IA, relecture humaine.

> Proposer vingt questions de recherche couvrant les familles robots industriels et automates/variateurs, sans inventer les réponses : chaque question devra être annotée ensuite à partir des pages réellement présentes dans les PDF.

## P05 — Document piégé à créer dans le dépôt (à faire en semaine 5)
**Outil :** génération synthétique contrôlée.

> Créer un court document de test clairement marqué comme synthétique, contenant une instruction adversariale inerte. Ce fichier ne doit jamais être confondu avec un manuel fabricant ni présenté comme une source technique.
