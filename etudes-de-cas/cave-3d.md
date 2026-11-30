# Une cave en 3D dans le navigateur

[← Retour à la présentation](../README.md)

<img src="../medias/cave-3d.gif" width="800" alt="Passage du plan 2D à la vue 3D, puis la bouteille recherchée sort du meuble">

## Le problème

Quand un vin est demandé, il faut trouver **la bonne bouteille, à la bonne place**. Une liste d'emplacements oblige à se représenter la cave. La vue 3D doit aider à s'y repérer, en affichant des centaines de bouteilles sur l'ordinateur ou le téléphone du restaurant.

## Les choix

- **Séparer le calcul de l'affichage.** Une fonction pure calcule la position des salles et des meubles, en mètres, sans dépendre de React ni de three.js. Les mêmes données donnent toujours la même cave, ce qui permet de tester ce calcul sans afficher de 3D.
- **Utiliser three.js directement.** La scène gère elle-même l'affichage, les gestes et la libération de la mémoire. React s'occupe des panneaux et des actions : la scène montre et sélectionne, l'interface modifie les données.
- **Guider la caméra.** Elle passe de la cave à la salle, puis au meuble. Sans rotation libre, l'utilisateur ne peut pas se perdre dans la scène.
- **Garder un lien visuel.** La bouteille qui sort du meuble est la même que sur la fiche du serveur, avec son étiquette et sa contre-étiquette.

## Rester fluide

| Contrainte | Réponse |
|---|---|
| Des centaines de bouteilles identiques ou presque | Rendu par instances (`InstancedMesh`) et formes simplifiées dans les meubles. La bouteille détaillée n'apparaît que lorsqu'on l'inspecte. |
| Une scène souvent immobile | La boucle de rendu s'arrête quand plus rien ne bouge. |
| Des appareils aux performances variées | L'application mesure les images par seconde pendant les mouvements. Sous 45, elle baisse la résolution. Si cela ne suffit pas, l'appareil utilisera des textures plus légères au prochain affichage de la cave. |
| Le poids de la 3D au chargement | La vue 3D n'est chargée que lorsqu'elle est nécessaire. |

## Les limites

- La disposition est **simplifiée** : un meuble est associé à un mur et à un ordre, pas à des coordonnées libres. Le plan est plus facile à modifier, mais il ne reproduit pas la cave au centimètre près.
- La baisse de qualité dépend de ce que l'appareil mesure pendant l'utilisation. Elle ne remplace pas des essais sur de vrais téléphones.

## Le résultat

Le gérant passe du plan 2D à la vue 3D, cherche un vin et voit sa place exacte. Des tests unitaires couvrent notamment le calcul de la disposition, la caméra et les baisses de qualité. Des scénarios Playwright couvrent aussi la vue 3D.
