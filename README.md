# Portfolio de Sylvain Devilleneuve — Testeur logiciel junior

[Consulter mon portfolio](https://sylvain74pro-tech.github.io/P12-portfolio-de-testeur-logiciel/)

Ce portfolio présente mon parcours, mes compétences en qualité logicielle et six projets de développement web. Je l’ai personnalisé dans le cadre du projet 12 de la formation Testeur logiciel chez OpenClassrooms, à partir du [code de départ](https://github.com/OpenClassrooms-Student-Center/P12-testeur-logiciel-portfolio).

## Lancer le site en local

Le site utilise `fetch()` pour charger les compétences et les projets. Un serveur HTTP local permet au navigateur de lire ces fichiers JSON.

1. Télécharger le dépôt ou le cloner avec Git.

   ```bash
   git clone https://github.com/sylvain74pro-tech/P12-portfolio-de-testeur-logiciel.git
   ```

2. Ouvrir le dossier du projet dans VS Code.
3. Avec l’extension **Live Server**, faire un clic droit sur `index.html`, puis choisir **Open with Live Server**.

Avec Python 3, on peut aussi exécuter la commande suivante à la racine du projet, puis ouvrir [le site local](http://127.0.0.1:8000/).

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Une connexion Internet est nécessaire pour charger Bootstrap et Font Awesome.

## Organisation du code

| Fichier ou dossier | Rôle |
| --- | --- |
| `index.html` | Structure de la page, navigation, profil et contacts |
| `style.css` | Mise en page, contrastes et adaptation aux écrans mobiles |
| `script/script.js` | Gestion du menu et création des cartes à partir des données JSON |
| `data/skills.json` | Titres, descriptions et icônes des compétences |
| `data/portfolio.json` | Descriptions, images et liens des projets |
| `images/` | Portrait, arrière-plan, icônes et visuels des projets |

## Corrections et optimisations

- Correction de la clé JSON utilisée pour afficher la description d’une compétence.
- Correction de l’appel à `appendChild()` pour afficher les cartes des projets.
- Correction du chargement de Font Awesome pour afficher les icônes de contact.
- Réduction du poids des images, amélioration du contraste de l’accueil et réorganisation des titres.
- Ajout de textes alternatifs, d’une méta-description et d’une icône de site.

## Vérifier le fonctionnement

- Vérifier que les 12 compétences et les 6 projets apparaissent avec leurs illustrations.
- Parcourir le menu au clavier et contrôler son ouverture sur mobile.
- Vérifier que les liens des projets, de GitHub et de LinkedIn ouvrent un nouvel onglet et que le portfolio reste accessible.
- Contrôler l’accessibilité avec WAVE et comparer les performances sur mobile et ordinateur avec Lighthouse et PageSpeed Insights.

## Publication

GitHub Pages publie le site depuis la racine de la branche `main`.
