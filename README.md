# Portfolio — Jonathan B.

Portfolio de développeur logiciel junior, avec une étude de cas commune à Commander’s Forge et Forge Core Engine. Les sources privées des deux projets ne sont pas incluses.

[Voir le portfolio](https://konzhen.github.io/)

## Commander’s Forge — produit

Commander’s Forge est une application mobile qui permet de regrouper, d’organiser et de présenter les données de jeux de plateau de manière ludique, intuitive et esthétique. Pensée pour s’adapter à différents systèmes, elle offre à l’utilisateur une grande liberté de personnalisation, tant dans la structure de ses données que dans leur présentation.

- Bibliothèque de fiches d’unités
- Organisation structurelle et esthétique des données
- Interface conçue pour être instinctive et accessible

<img src="forge-capture-02.png" alt="Accueil de Commander’s Forge" width="270"> <img src="forge-ruleset.png" alt="Éditeur de règles et de profils" width="270">

Au départ, Commander’s Forge était une application indépendante. Au fil du développement, j’ai réfléchi à la création d’une bibliothèque réutilisable, que j’ai appelée [Forge Core Engine](#forge-core-engine--architecture). L’objectif était de séparer les responsabilités entre l’application et le moteur.

## Forge Core Engine — architecture

Fondation Flutter réutilisable conçue pour découpler les données, les blocs d’interface, le thème et le stockage des workflows de l’application hôte. Les décisions architecturales et leurs compromis sont présentés sur le portfolio.

```mermaid
flowchart TD
  App[Application hôte] --> Core[Forge Core Engine]
  Core --> Data[Entités et composants]
  Core --> UI[Blocs et layouts]
  Core --> Theme[Thèmes et rendus]
  Core --> Storage[Stockage]
```

Cette étude de cas sera enrichie avec les explications de Jonathan sur les problématiques rencontrées et les choix techniques. Le dépôt ne contient que les éléments publics de présentation.

## Projets École 42

[Minishell](https://github.com/Konzhen/minishell) · [FT_IRC](https://github.com/Konzhen/FT_IRC) · [Cub3D](https://github.com/Konzhen/Cub3d) · [CPP](https://github.com/Konzhen/CPP) · [Philosophers](https://github.com/Konzhen/philosophers) · [Transcendence](https://github.com/Konzhen/ft_transcendence)


