# MVP — Pense-bête

> Statut : périmètre fonctionnel minimal de référence. Ce document ne constitue pas une déclaration d’achèvement ; la couverture automatisée existante n’en valide qu’une partie.

## Inclus
- login utilisateur
- administration Django pour créer les usagers
- création rapide d’un item
- édition d’un item
- liste Inbox
- liste Aujourd’hui
- liste En attente
- liste Achats
- liste Tous
- filtres simples
- marquer terminé
- reporter review_at

## Exclu du MVP
- inscription publique
- notifications push
- intégration calendrier
- pièces jointes
- collaboration avancée
- parsing avancé du langage naturel

## Extension prioritaire après MVP
- coffre privé documenté dans `docs/PRIVATE_VAULT.md`
- phrase de passe par utilisateur pour déverrouiller les champs sensibles côté client
- association d'un item à un contact privé sans exposer les données sensibles au backend
- aucune généralisation vers Calendrier, Contact ou le template avant validation de l'expérience dans Pense-bête
