# Portfolio

Site vitrine de mes projets en science des données, en HTML/CSS simple (aucune dépendance).

## Contenu

- `index.html` : l'accueil (à propos, projets, compétences, contact)
- `projets/` : une page détaillée par projet (question, données, méthode, résultats, limites)
  - `kpop.html` : anglicisation des paroles K-pop (2000–2022)
  - `twitch.html` : qui regarde Twitch ?
  - `doctissimo.html` : Doctissimo et le COVID-19
- `images/` : les graphiques issus des notebooks de chaque projet
  - `apercu.png` : l'image affichée quand le lien du site est partagé (LinkedIn, Discord…)
- `style.css` : la mise en forme, avec thème sombre automatique
- `favicon.svg` : l'icône d'onglet

## Voir le site en ligne avec GitHub Pages

1. Dans le dépôt : **Settings → Pages**
2. **Source** : *Deploy from a branch*
3. Choisir la branche par défaut et le dossier `/ (root)`, puis **Save**

Le site sera disponible quelques minutes plus tard à l'adresse
`https://jinsulgi.github.io/portfolio/`.

## Ajouter un projet

1. Copier une page de `projets/` et remplacer son contenu
2. Exporter les graphiques du notebook en PNG dans `images/`
3. Ajouter une carte dans la section « Projets » de `index.html`
