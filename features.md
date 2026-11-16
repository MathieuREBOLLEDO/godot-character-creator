# Features

Registre des fonctionnalités de l'addon : une fiche par fonction, avec son
but, ses interactions et les documents qui la décrivent. Lu par Project Hub
(onglet Features), au même format que le mecaniques.md d'un jeu. Tenu à
jour par Claude quand il crée, change ou coupe une fonction.

Format d'une fiche (garder les noms de champs, une ligne chacun) :
- `type` : famille de la fonction (import, affichage, création, éditeur,
  propre au jeu).
- `parent` : titre de la fiche qui la regroupe (facultatif).
- `statut` : à définir, à faire, en cours, à retravailler, fait ou coupé.
- `but` : à quoi elle sert, en une phrase.
- `commandes` : gestes ou raccourcis, « ; » entre deux.
- `relations` : une sous-ligne par interaction, « ce qu'on touche → effet ».
- `liens` : autres fiches liées, par leur titre.
- `docs` : fichier.md › section ; « ; » entre deux.
- `projets` : projets pour lesquels la fonction est propre, « ; » entre
  deux. Sans ce champ, la fonction est commune à tous les jeux.

## Import du pack
- type : import
- statut : fait
- but : importer le pack Character Creator 2D Fantasy dans le projet, en planches serrées.
- relations :
  - .unitypackage ou dossier extrait → 129 pièces, 30 animations, 8 directions
  - Planches recadrées → environ 106 Mo au lieu de 511, 10 fois moins de mémoire vidéo
  - Ligne de commande import_cli.gd → même import sans éditeur
- docs : README.md › Import

## Presets du pack
- type : import
- parent : Import du pack
- statut : fait
- but : les 15 tenues du pack (Knight, Assassin, Paladin...) prêtes à l'emploi.
- docs : README.md › Presets du pack

## Personnage à calques
- type : affichage
- statut : fait
- but : afficher un personnage 2D à calques en 8 directions et jouer ses animations.
- relations :
  - CcSprite.play(animation, direction) → direction tirée d'une vitesse
  - Origine du nœud → les pieds
- docs : README.md › Afficher un personnage

## Écran de création
- type : création
- statut : fait
- but : laisser le joueur ou le développeur composer un personnage pièce par pièce.
- commandes : glisser : tourner ; molette ou pincement : zoom entier
- relations :
  - Emplacements → pièce et couleur (nuancier peau, équipement, libre)
  - Random, Reset → équipement tiré ou personnage de départ
  - Save preset → .tres d'ennemi, PNJ ou héros (jeu lancé depuis l'éditeur)
- liens : Taille et style
- docs : README.md › Écran de création

## Taille et style
- type : création
- parent : Écran de création
- statut : fait
- but : hauteur et largeur de 50 à 150 %, contour en pixels, moins d'images par animation.
- relations :
  - Contour → CanvasGroup et shader, un rendu de plus par personnage
  - Images → 15 à 4 par animation, style rétro
- docs : README.md › Écran de création

## Onglet Characters
- type : éditeur
- statut : fait
- but : créer vite dans l'éditeur des fiches de personnages (classes, ennemis, PNJ) rangées en .tres.
- relations :
  - Dossiers de character_creator/editor_folders → fiches listées à gauche
  - Fiche du jeu avec une propriété look → son apparence au centre, ses stats dans l'Inspector
- docs : README.md › Onglet Characters (éditeur)

## Fusion pour le jeu
- type : affichage
- statut : fait
- but : fusionner les calques d'un personnage en une planche, pour beaucoup d'unités à l'écran.
- relations :
  - CcBaker.bake → 30 animations en moins d'une seconde sur PC
- docs : README.md › Fusionner pour le jeu

## Personnages de DungeonTactics
- type : propre au jeu
- statut : fait
- but : héros, PNJ et créatures de DungeonTactics faits avec le créateur.
- relations :
  - Création de personnage → écran de création dans le jeu
  - Unités, cartes, sac → personnage à calques affiché
  - Sauvegarde → apparence gardée avec la partie
- projets : DungeonTactics
