# kportfolio

> **Projet arrêté le 25 décembre 2026.** Le CV et ses liens directs (GitHub,
> ORCID, HAL, LinkedIn) remplissent mieux le but. Le site reste en ligne, sans
> mise à jour. Raisons dans [AGENTS.md](AGENTS.md).

Portfolio de Kevin Bosirany Orlando : projets et compétences, en
français, anglais et malgache.

**But** : être recruté ou contacté pour mon expertise en modélisation de
l'eau et des cultures. En une minute, un recruteur ou un partenaire
scientifique doit comprendre ce que je sais faire, en voir des preuves et
savoir comment me contacter.

Un contenu a sa place ici s'il aide ce visiteur à me faire confiance ou à me
contacter. Les décisions du projet sont dans [AGENTS.md](AGENTS.md).

Site statique construit avec [Astro](https://astro.build) et Tailwind CSS,
publié sur GitHub Pages : <https://kbosirany.github.io/kportfolio/>

## Voir le site en local

Avec Docker (rien d'autre à installer) :

```sh
docker compose up
```

puis ouvrir <http://localhost:4321/kportfolio/>. Sans Docker : `npm ci`
puis `npm run dev`.

## Où modifier quoi

| Je veux changer…                         | Fichier                    |
|------------------------------------------|----------------------------|
| Nom, titre, présentation, ORCID          | `data/profil.yml`          |
| Réalisations présentées sur l'accueil    | `data/realisations.yml`    |
| Ajouter un projet ou une catégorie       | `data/projets.yml`         |
| Compétences                              | `data/competences.yml`     |
| Textes de l'interface dans chaque langue | `src/lib/i18n.ts`          |
| Couleurs et polices                      | haut de `src/styles/global.css` |

## Langues (français, anglais, malgache)

Français à la racine (`/`), anglais sous `/en/`, malgache sous `/mg/`.

- **Interface** : `src/lib/i18n.ts`, un bloc par langue.
- **Fichiers de `data/`** : la traduction se met à côté du français avec le
  suffixe `_en` ou `_mg`, par exemple `description`, `description_en`,
  `description_mg`. Sans traduction, le français est affiché.

Les textes malgaches sont à faire relire.

## Ajouter un projet

Dans `data/projets.yml`, ajouter une ligne dans `projets` :

```yaml
- { depot: kmonpaquet, categorie: paquets-r, langage: R,
    site: "https://kbosirany.github.io/kmonpaquet/",
    description: Ce que fait le projet. }
```

`npm run check` vérifie que la catégorie existe et qu'il n'y a pas de doublon.

## Mise en ligne (GitHub Pages)

Une fois : *Settings > Pages > Source = GitHub Actions*. Ensuite, chaque
modification poussée sur `main` est publiée par
`.github/workflows/deploiement.yml`. Les autres branches et les pull requests
sont seulement vérifiées (`verification.yml`).

## Structure

```
data/         Contenu (YAML) : profil, réalisations, projets, compétences
scripts/      verifier.mjs : cohérence de data/
src/lib/      i18n.ts (langues, textes), donnees.ts (lecture de data/)
src/vues/     Contenu de chaque page, partagé entre les trois langues
src/pages/    Routes : racine (fr) et [lang]/ (en, mg)
```
