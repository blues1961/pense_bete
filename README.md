# Pense-bête

Pense-bête est une application personnelle, privée et authentifiée de **capture rapide** et de **suivi léger**.

Elle permet de noter rapidement des éléments à faire, à acheter, à relancer ou à revoir, sans imposer la rigidité d’un agenda centré sur l’heure.

L’application n’est pas publique. Toutes les données utilisateur sont privées, et chaque utilisateur ne doit pouvoir accéder qu’à ses propres items.

---

## Objectif

Le projet vise à fournir une application simple et cohérente avec le reste de l’écosystème applicatif existant.

Pense-bête est conçu pour :

* capturer rapidement une idée,
* suivre un dossier ouvert,
* garder en vue des éléments en attente,
* revoir des sujets à un moment pertinent,
* distinguer ce qui est à faire, à acheter, à relancer ou à archiver.

---

## Documentation de référence

Avant toute modification du projet, appliquer les références dans cet ordre de priorité :

1. [INVARIANTS.md](INVARIANTS.md)
2. [README_DEV.md](README_DEV.md)
3. [docs/INVARIANTS.md](docs/INVARIANTS.md)
4. [docs/MVP.md](docs/MVP.md)
5. [docs/CODEX_START.md](docs/CODEX_START.md)
6. ce `README.md`
7. [CODEX_START.md](CODEX_START.md)

La [spécification fonctionnelle](docs/specification.md) décrit les exigences et les vérifications à effectuer.

### Rôle de chaque document

* **`INVARIANTS.md`**

  * contrat technique racine et source faisant foi pour le bootstrap
  * conventions obligatoires des scripts, de Docker Compose, du `Makefile` et des fichiers `.env*`

* **`README_DEV.md`**

  * workflow d’exploitation et commandes courantes

* **`docs/INVARIANTS.md`**

  * source faisant foi pour le métier, l’UX et l’API propres à Pense-bête
  * conserve aussi des variantes techniques historiques utiles au contexte du produit ; elles ne remplacent pas les conventions racine

* **`docs/MVP.md`**

  * périmètre fonctionnel minimal attendu
  * ce qui doit être livré en priorité
  * ce qui est explicitement hors MVP
  * document de périmètre, pas attestation que toutes les fonctions sont livrées

* **`docs/CODEX_START.md`**

  * guide historique détaillé, centré sur la réalisation du produit
  * références visuelles vers les projets existants
  * variantes conservées tant que leur utilité n’est pas exclue

* **`CODEX_START.md`**

  * point d’entrée opérationnel racine pour les interventions actuelles
  * mandat synthétique reliant les conventions du template et les règles propres à Pense-bête

En cas de conflit, la liste de priorité ci-dessus fait foi. En particulier, **`INVARIANTS.md` prévaut** pour les scripts, le bootstrap, Docker Compose, le `Makefile` et les fichiers `.env*`. Pour les règles métier, UX et API propres à Pense-bête, **`docs/INVARIANTS.md` fait foi**.

---

## Références visuelles

Pour conserver une cohérence visuelle avec les autres applications existantes, les projets de référence sont :

* `~/projets/gestionnaireMDP`
* `~/projets/calendrier`

Le but n’est pas de copier mécaniquement du code, mais de reprendre :

* le même langage visuel,
* la même sobriété,
* les mêmes patterns de formulaires,
* la même logique de navigation,
* des composants homogènes avec l’écosystème existant.

---

## Stack technique

Le projet utilise exclusivement :

* PostgreSQL
* Django
* Django REST Framework
* SimpleJWT
* React
* Vite
* Docker Compose

---

## Principes importants

* application privée et authentifiée
* aucune vue métier accessible anonymement
* chaque utilisateur voit uniquement ses propres items
* toutes les routes backend sous `/api/`
* frontend via `VITE_API_BASE=/api`
* proxy Vite local `/api` vers `http://backend:8000`
* cohérence stricte avec les invariants du projet

---

## Structure attendue du dépôt

```text
.
├── backend/
├── frontend/
├── docs/
│   ├── INVARIANTS.md
│   ├── MVP.md
│   └── CODEX_START.md
├── infra/
├── scripts/
├── docker-compose.dev.yml
├── docker-compose.prod.yml
├── Makefile
├── .env.dev
├── .env.prod
├── .env.local.example
└── README.md
```

---

## Démarrage du travail

Le dépôt doit être préparé localement avant toute génération de code importante.

Ordre recommandé :

1. préparer la structure du dépôt ;
2. valider les fichiers `.env*` ;
3. relire `docs/INVARIANTS.md` ;
4. relire `docs/MVP.md` ;
5. relire `docs/CODEX_START.md` ;
6. seulement ensuite commencer la génération du backend et du frontend.

---

## Statut actuel

Une version de l’application est en production. `docs/MVP.md` décrit le périmètre fonctionnel minimal visé ; il ne vaut pas déclaration d’achèvement. Les tests existants couvrent notamment le filtrage par usager des listes Aujourd’hui et Achats, les endpoints d’intégration Dashboard et le bootstrap administrateur, sans établir à eux seuls que l’ensemble du MVP est livré.
