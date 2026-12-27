# Portfolio d'Ayoub Beloua

Site personnel d'une page, en français et en anglais, présentant mon parcours de Senior Data Engineer. Il est généré avec [Hugo](https://gohugo.io/) et le thème [PaperMod](https://github.com/adityatelange/hugo-PaperMod), avec une page d'accueil sur mesure.

## Lancer le site en local

Il faut Hugo 0.158 ou plus récent (testé avec la version 0.173.1 Extended). Sous Windows :

```powershell
winget install Hugo.Hugo.Extended
```

Puis, à la racine du projet :

```powershell
hugo server
```

Le site s'affiche sur http://localhost:1313 et se recharge à chaque modification.

## Modifier le site

| Pour changer | Fichier |
|---|---|
| Textes en français, liens de contact | `data/cv.yaml` |
| Textes en anglais | `data/cv_en.yaml` |
| Titres des sections et libellés des boutons | `i18n/fr.yaml`, `i18n/en.yaml` |
| Couleurs et mise en page | `assets/css/extended/portfolio.css` |
| Structure de la page d'accueil | `layouts/home.html` |
| Titre, menu, description pour les moteurs de recherche | `hugo.toml` |
| Icônes, polices, fichiers à télécharger | `static/` |

Le thème est copié dans `themes/PaperMod`. Mieux vaut ne pas le modifier : les fichiers du projet ont priorité sur les siens.

Le français est à l'adresse `/`, l'anglais à `/en/`. Les deux versions ne se synchronisent pas : toute modification du contenu est à faire dans les deux fichiers.

### Ajouter une expérience

Dans `data/cv.yaml` et `data/cv_en.yaml`, sous `experiences`, la plus récente en premier :

```yaml
  - entreprise: Nom de l'entreprise
    poste: Lead Data Engineer
    periode: Janvier 2027 – Aujourd'hui
    lieu: Toulouse
    missions:
      - client: Nom du client
        points:
          - Ce que j'ai réalisé.
        stack: [Spark, Scala]
```

### Afficher les boutons de contact

Les champs `email`, `telephone`, `github`, `linkedin`, `medium` et `cv` de la section `profil` de `data/cv.yaml` valent pour les deux langues et sont facultatifs : un champ vide masque son bouton. Pour proposer le CV, placer le PDF dans `static/` et indiquer son nom, par exemple `cv: cv.pdf`.

Tout ce qui est publié est public, y compris le téléphone et l'e-mail inscrits dans le PDF.

## Mettre en ligne

Le site est publié sur https://ayouubeloua.github.io par GitHub Pages. Chaque envoi sur la branche `main` le met à jour automatiquement (voir `.github/workflows/deploy.yml`) :

```powershell
git add .
git commit -m "Description de la modification"
git push
```

L'avancement est visible dans l'onglet **Actions** du dépôt. Dans **Settings > Pages**, la source doit être réglée sur **GitHub Actions**.

## Licences

PaperMod est distribué sous licence MIT (`themes/PaperMod/LICENSE`). Les polices Instrument Serif, Inter et JetBrains Mono sont sous licence SIL Open Font License.
