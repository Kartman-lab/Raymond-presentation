# Chercher un vin à la voix

[← Retour à la présentation](../README.md)

<img src="../medias/phone-recherche.jpg" width="260" alt="Écran de recherche du serveur, avec le bouton du micro">

## Le problème

En plein service, un serveur n'a pas le temps de régler des filtres. Il doit pouvoir dicter une demande comme :

> « un rouge de Bourgogne, pas trop tannique, moins de 80 euros »

Mais une salle est bruyante, et le micro peut aussi capter des morceaux de conversation. **S'ils deviennent des mots-clés, la recherche échoue.**

## Les choix

### Des règles plutôt qu'un modèle de langage

Le navigateur transforme la voix en texte. L'application convertit ensuite ce texte en filtres, avec des règles et le vocabulaire de la carte.

| Dans la phrase | Filtre obtenu |
|---|---|
| « rouge » | Catégorie : rouges |
| « Bourgogne » | Région : Bourgogne, si elle est sur la carte |
| « pas trop tannique » | Tanins : niveau faible |
| « moins de 80 euros » | Prix : 80 au maximum |

Cette conversion n'appelle pas d'API d'IA et n'ajoute pas de coût par recherche. Les mêmes mots et la même carte donnent **toujours le même résultat**, ce qui rend les tests plus simples.

### L'ordre des règles compte

Certains mots ont plusieurs sens. « Champagne » est reconnu comme région avant les catégories, et « chenin blanc » comme cépage avant que « blanc » devienne une couleur. Les nuances comptent aussi : « pas trop léger » n'a pas le même sens que « très léger ».

### Ignorer le bruit

Les mots qui ne correspondent à aucun filtre ne sont gardés que s'ils sont utiles pour chercher dans **la carte du restaurant**. Les mots courants comme « table » ou « service » sont exclus du vocabulaire tiré de la carte, comme ceux présents dans trop de vins. Si le navigateur propose plusieurs transcriptions, l'application choisit celle où elle reconnaît le plus d'éléments.

## Les limites

- La dictée dépend du navigateur, et tous ne la proposent pas. **Certains envoient le son à un service en ligne** pour le transcrire. La recherche au clavier reste disponible.
- Une tournure imprévue peut être mal comprise : il faut alors ajouter une règle et un test.
- Les règles sont écrites pour le français et le vocabulaire du vin. Une autre langue demanderait un nouveau travail.

## Le résultat

Une phrase dictée devient des filtres visibles, que le serveur peut corriger. Les tests couvrent notamment les prix, les régions, les cépages, les nuances de goût, le choix entre plusieurs transcriptions et les phrases qui ne contiennent que du bruit.
