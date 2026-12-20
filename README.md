# Les biopics au cinéma : entre représentation des personnalités et succès commercial

**Équipe :** Néomie Migan · Statistiques exploratoires · 20 décembre 2026

**Jeu de données :** biopics ([fiche](catalogue/biopics/FICHE.md))

## Question

Je voulais savoir si le type de personnalité racontée dans un biopic a un lien avec son succès en salles, et quelle place ont les femmes dans ces films. Mes trois questions de départ :
1. Les recettes changent-elles selon le domaine de notoriété de la personne racontée ?
2. Quelle est la part des femmes, selon le domaine ?
3. Les films américains rapportent-ils plus que les films britanniques ?

## Jeu de données

Les données viennent de FiveThirtyEight, qui a sélectionné des biopics à partir d'IMDb (films US, UK et canadiens, de 1915 à 2014). Une ligne correspond à une personne racontée dans un film : 761 lignes, toutes gardées. Pour les recettes, j'ai fait un second tableau avec une ligne par film (673 films), pour ne pas compter plusieurs fois la recette d'un même film.

## Reproduire l'analyse

```bash
git clone https://github.com/Neomie05/stats-exploratoires-neomiemigan.git
cd stats-exploratoires-neomiemigan
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **Le domaine compte, mais pas tant que ça :** les biopics de chanteurs ont une recette médiane de 30,8 M$ contre 1,3 M$ pour les écrivains. L'ANOVA est significative (p = 0,002), mais le domaine n'explique qu'environ 9 % des écarts (η² = 0,087).
2. **Les femmes sont sous-représentées :** elles ne sont que 23,3 % des personnes racontées, avec de grosses différences selon le domaine (0 % chez les humoristes, 51,6 % chez les acteurs/actrices).
3. **Les films US rapportent plus aux États-Unis que les films UK :** médianes de 9,6 M$ contre 1,2 M$ (test de Welch, p ≈ 10⁻¹²), et l'écart tient avant comme après 2000.

## Limites

- La sélection n'est pas aléatoire (FiveThirtyEight, à partir d'IMDb) : on ne peut pas généraliser à tous les biopics.
- 42,6 % des recettes manquent (89 % avant 1980), et ce sont des recettes américaines seulement, sans le budget : on ne peut pas parler de rentabilité, et les films britanniques sont désavantagés.

## Répartition du travail

Projet réalisé seule.

## Usage de l'IA

- **ChatGPT :** pour reformuler mes questions et clarifier l'approche pour y répondre.
- **Claude Code :** pour vérifier si j'utilisais les bonnes méthodes et valider mes résultats tout au long du notebook. Il m'a aussi proposé des formulations pour certaines lectures (parties 2 et 3), a écrit le code des parties 4 et 5, et a rédigé la partie 6 et ce README à partir de mes réponses, que j'ai relus.

## Sources

- Données : FiveThirtyEight. *'Straight Outta Compton' Is The Rare Biopic Not About White Dudes*, données `biopics/biopics.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : aucun, à part le modèle du cours.
