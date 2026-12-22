# oie-web-client-enchanced

Fork personnel de [gibson9583/oie-web-client](https://github.com/gibson9583/oie-web-client) intégrant plusieurs améliorations UX et de navigation profonde (deep-link) par URL.

## Ajouts intégrés

- **`feat/editor-url-params`** — Paramètres URL dans les éditeurs de canal et d’étapes :
  - `/channels/:id/edit?tab=...&metaDataId=...&script=...`
  - `/channels/:id/{filter|transformer|response}/:metaDataId?step=...` (index 0-based ou chemin d’itérateur)
- **`feat/messages-url-params`** — Paramètres URL dans la vue **Messages** (`/messages/:channelId?...`) pour pré-remplir la barre de recherche (`metaDataId`, `status`, `startDate`, `endDate`, `textSearch`, `textSearchRegex`, `messageId`) et les filtres *Advanced*.
- **`feat/messages-sibling-connectors`** — Action **Show All Connectors** (icône à côté de l’ID, menu contextuel et **Message Tasks**) permettant de charger en place les connecteurs masqués par un filtre.
- **`feat/mappings-table-filters`** — Alignement en haut des cellules et filtres rapides (portée + recherche texte) dans l’onglet **Mappings** d’un message.

La documentation détaillée des paramètres URL pour les plugins se trouve dans [web-administrator/PLUGINS.md](web-administrator/PLUGINS.md).

## Build sur GitHub (WAR & Node.js)

Le workflow [build-war.yml](.github/workflows/build-war.yml) compile, vérifie et génère les livrables sans dépendre de Docker Hub :

- **Artifact automatique** : à chaque push sur `main` ou lancement manuel (*Actions → Build WAR (Fork) → Run workflow*), téléchargez l’artifact `oie-webadmin-build` contenant :
  - `oie-webadmin.war` (déploiement embarqué OIE)
  - `oie-webadmin-node.tar.gz` (déploiement Node.js autonome)
  - `release-receipt.json` et les sommes SHA-256
- **GitHub Release** : poussez un tag `vX.Y.Z` correspondant à la version dans `package.json` pour publier automatiquement ces fichiers dans une Release.

## Développement local

Prérequis : Node.js `22.23.4+` (et JDK `17+` uniquement pour `build:war`).

```bash
npm ci
npm run lint
npm run typecheck
npm test
npm run build:war
```
