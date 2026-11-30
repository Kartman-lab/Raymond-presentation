# Isoler les données de chaque restaurant

[← Retour à la présentation](../README.md)

## Le problème

Plusieurs restaurants utilisent la même application et la même base. Ils partagent des informations générales sur les vins, mais **leur stock, leurs prix, leurs ventes et leurs équipes doivent rester séparés**.

L'erreur classique serait de faire confiance à un identifiant de restaurant envoyé par le navigateur : il suffirait de le modifier pour demander les données d'un autre.

## Les choix

### Séparer ce qui est commun de ce qui est propre à chacun

| Données communes | Données propres à un restaurant |
|---|---|
| Informations générales sur les vins, comme les cépages ou la région | Stock, prix, emplacements, ventes, accords, équipe, fiche de service |

Cette séparation évite de recopier la description d'un vin pour chaque restaurant.

### Ne pas laisser le navigateur choisir le restaurant

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant A as API
    participant D as Base
    N->>A: Requête + jeton signé
    A->>A: Vérifie la signature du jeton
    A->>A: Lit le restaurant et le rôle dans le jeton
    A->>A: Vérifie les droits nécessaires
    A->>D: Requête limitée à ce restaurant
    D-->>A: Données du restaurant
    A-->>N: Réponse
```

- Pour les données d'un restaurant, l'identifiant vient du **jeton signé**, jamais du contenu de la requête.
- **Le rôle** (gérant ou serveur) et **le mode de stock** limitent aussi les actions possibles.
- Des **contraintes d'unicité par restaurant** évitent par exemple les doublons dans le stock d'un même établissement.

### Tester les accès interdits

Des tests d'intégration tentent d'utiliser les ressources d'un autre restaurant. Ils vérifient que l'API refuse et, pour plusieurs actions sensibles comme la mise à jour du stock, que **les données n'ont pas changé**.

## Les limites

- L'isolation repose sur l'application : chaque requête doit être limitée au bon restaurant. La base ne bloque pas d'elle-même un oubli, d'où l'importance des relectures et des tests.
- Une base par restaurant isolerait davantage les données, mais compliquerait les migrations et le partage des informations sur les vins. Cette option reste possible si une contrainte réglementaire l'exige.

## Le résultat

Les restaurants partagent les mêmes informations générales sur les vins. Pour leurs données propres, les routes suivent la même règle, et des tests couvrent les tentatives d'accès d'un restaurant à l'autre.
