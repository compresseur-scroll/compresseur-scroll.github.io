# Compresseur scroll

Dossier technique bilingue (français / anglais) du compresseur scroll de climatisation automobile, réalisé dans le cadre de la SAÉ 1.1 du BUT GMP (IUT de Poitiers, 2026-2027).

Équipe : Maël Donzelot, Jonas Gallato, Lucas Lafon, Nino Lamongie, Titouan Peralta, Mathys Thevenot.

Le site se présente comme une vitrine produit :

- le compresseur en 3D s'ouvre en vue éclatée au fil du défilement, avec ses pièces colorées par classe d'équivalence (une classe peut être isolée d'un clic) ;
- « Son rôle dans la climatisation » : le circuit de climatisation en 3D, étape par étape ;
- « Comment il comprime » : un modèle 3D animé des deux volutes ;
- « Embrayage électromagnétique » : animation en coupe en 5 étapes, mesures du TP d'électronique et calculs ;
- « Démontage » : les 22 étapes de démontage du TP, sur la maquette CAO, et le graphe de montage ;
- « Liaisons et schéma cinématique » : graphe des liaisons, schéma 2D aux symboles du cours et schéma 3D dans la maquette ;
- « Pièces, matériaux et procédés » : fonction, matériau, fabrication et source pour chacune des 40 références ;
- « Justification des choix techniques » : le besoin, la solution retenue et la raison ;
- « Fiche technique » : les caractéristiques du compresseur et l'origine des chiffres ;
- un explorateur 3D pour faire tourner, éclater et identifier chaque pièce ;
- la documentation technique (plan du dossier, nomenclature des 52 pièces en 9 groupes, glossaire français / anglais), en volets dépliables.

Le site existe en français et en anglais, en thème sombre et en thème clair (« bleu plan »).

Projet étudiant : produit présenté à titre pédagogique, sans marque ni offre commerciale.

## Fichiers

- `index.html` : la page du site
- `compresseur.glb` : le modèle 3D (d'après les fichiers CATIA de la SAÉ, exportés en STEP)
- `compresseur_poster.png` : rendu du compresseur, affiché pendant le chargement de la 3D
- `sport-sedan.glb` : la voiture de la scène « Son rôle dans la climatisation »
- `pieces/` : les images des pièces de la section « Pièces, matériaux et procédés »
- `logo-compresseur-scroll.svg` : le logo
- `lib/three/` : la bibliothèque three.js, qui affiche la 3D ; elle est copiée ici pour que la 3D ne dépende pas d'un autre site

## Crédits

- Voiture : "Sport Sedan" par vinish.dev (https://vinish.dev/free-3d-models/), licence CC BY 4.0. Modifiée : carrosserie avant rendue transparente, compartiment moteur ajouté.
- 3D : three.js, version 0.160.0 (https://threejs.org), licence MIT.

Le site est publié avec GitHub Pages.
