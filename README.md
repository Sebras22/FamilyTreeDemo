# Arbora, la démo

Arbora est une application de généalogie. Cette démo fonctionne entièrement dans le navigateur : aucun compte, et **rien n'est enregistré** (tout disparaît au rechargement de la page). Un arbre d'exemple de 54 personnes est chargé.

## Installation

Choisissez une des deux options.

### Avec Node.js

Prérequis : [Git](https://git-scm.com/downloads) et [Node.js 22](https://nodejs.org).

```
git clone https://github.com/Sebras22/FamilyTreeDemo.git
cd FamilyTreeDemo
npm ci
npm run dev
```

Ouvrez <http://localhost:5173>. Arrêt : `Ctrl+C`.

### Avec Docker

Prérequis : [Git](https://git-scm.com/downloads) et [Docker Desktop](https://www.docker.com/products/docker-desktop/), lancé.

```
git clone https://github.com/Sebras22/FamilyTreeDemo.git
cd FamilyTreeDemo
docker compose up -d --build
```

Ouvrez <http://localhost:3000>. Arrêt : `docker compose down`. Si le port 3000 est pris, changez-le dans `docker-compose.yml`.

## Mettre en ligne

`npm run build` produit un site statique dans `dist/`, à déposer chez un hébergeur de sites statiques. Toutes les adresses doivent renvoyer vers `index.html`.

## Développement

```
npm test
npm run lint
```

Technologies : React, TypeScript, Vite, Mantine, React Flow, Motion.

## Licence

Tous droits réservés. Le code est public pour être consulté ; toute copie, modification, redistribution ou réutilisation exige l'accord écrit du titulaire. Voir [`LICENSE`](LICENSE).
