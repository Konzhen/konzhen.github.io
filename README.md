# Portfolio — Jonathan Butte

Portfolio de développeur logiciel junior, avec une étude de cas commune à Commander’s Forge et Forge Core Engine. Les sources privées des deux projets ne sont pas incluses.

**[Voir le site du portfolio](https://konzhen.github.io/)**

## Commander’s Forge — produit

Commander’s Forge est une application mobile qui permet de regrouper, d’organiser et de présenter les données de jeux de plateau de manière ludique, intuitive et esthétique. Pensée pour s’adapter à différents systèmes, elle offre à l’utilisateur une grande liberté de personnalisation, tant dans la structure de ses données que dans leur présentation.

- Bibliothèque de fiches d’unités
- Organisation structurelle et esthétique des données
- Interface conçue pour être instinctive et accessible

<img src="forge-capture-02.png" alt="Accueil de Commander’s Forge" width="270"> <img src="forge-ruleset.png" alt="Éditeur de règles et de profils" width="270">

Au départ, Commander’s Forge était une application indépendante. Au fil du développement, j’ai réfléchi à la création d’une bibliothèque réutilisable, que j’ai appelée [Forge Core Engine](#forge-core-engine--architecture). L’objectif était de séparer les responsabilités entre l’application et le moteur.

## Forge Core Engine — architecture

J’ai conçu Forge Core Engine pour pouvoir développer plus rapidement des applications Flutter dont les interfaces sont cohérentes et esthétiques dès le départ. Plutôt que de reproduire les mêmes structures et composants à chaque projet, je mutualise ce travail dans une bibliothèque réutilisable. L’application hôte conserve ses données et ses fonctionnalités propres, tandis que le moteur fournit une base d’interface et d’organisation prête à l’emploi.

```mermaid
flowchart TD
  App[Application hôte] --> Core[Forge Core Engine]
  Core --> Data[Entités et composants]
  Core --> UI[Blocs et layouts]
  Core --> Theme[Thèmes et rendus]
  Core --> Storage[Stockage]
```

### Une API volontairement spécialisée

Je réduis volontairement le nombre de paramètres exposés par rapport aux widgets génériques de Flutter. Je préfère des composants qui couvrent les usages courants et produisent un résultat cohérent par défaut, quitte à devoir créer un widget spécifique pour un besoin atypique. L’inspiration est proche de celle d’un thème prêt à l’emploi, mais le moteur fournit aussi les composants, leurs interactions et leur disposition.

### Les choix techniques, par l’exemple

#### Des layouts aux espacements maîtrisés

`ForgeContainer`, `ForgeRow` et `ForgeColumn` disposent les widgets sur un axe et insèrent automatiquement des `SizedBox` entre eux. Les espacements sont définis via `Spacing` plutôt qu’avec des valeurs arbitraires répétées dans chaque écran.

**Intérêt :** Je peux modifier la composition d’un écran sans devoir recalculer tous ses espacements.

#### Des éléments visuels imbriquables

Le moteur propose ses propres widgets graphiques : cadres, bannières, boutons et effets visuels. Ils peuvent être imbriqués dans les blocs et layouts pour composer rapidement des interfaces mobiles, sans reconstruire chaque élément de décor. Pour les cartes, les assets sont organisés en quatre catégories : `background`, `accent`, `border` et `shape`.

**Intérêt :** L’apparence se construit par assemblage de composants réutilisables.

#### Un comportement, plusieurs apparences

`AccordionBlock` conserve la logique d’ouverture, l’interaction et l’animation. Son `AccordionRenderer` définit notamment l’en-tête et ses espacements. Je peux ainsi changer son habillage, par exemple du rendu neutre à celui de Commander’s Forge, sans réécrire sa mécanique.

**Intérêt :** Le renderer sépare le rendu du comportement, dans une API moins généraliste que les widgets natifs.

#### Un thème intégré à Flutter

`ForgeTheme` étend `ThemeExtension<ForgeTheme>` et s’insère dans `ThemeData.extensions`. L’application définit ses propres réglages visuels, comme ses couleurs, son rendu de boutons ou ses effets de surface. Les widgets du moteur les récupèrent via le contexte Flutter.

**Intérêt :** Une même bibliothèque peut servir plusieurs applications avec des identités visuelles différentes.

#### Une couleur, deux variantes

`ForgeColor` associe un nom stable à deux teintes, claire et sombre. La méthode `of(context)` choisit la teinte selon la luminosité du thème actif. Le nom peut être conservé dans les données, indépendamment de la valeur graphique.

**Intérêt :** Le développeur n’a pas à redéfinir la couleur d’une faction, par exemple, pour chacun des deux thèmes.

#### Une abstraction pour les listes

`ListBloc<T>` accepte des données de types différents et délègue leur présentation à un `itemBuilder`. Ses constructeurs `factory` proposent des listes à choix simple, multiple ou en chips. Les layouts définissent leur placement ; un callback `onReorder` permet la réorganisation dans les layouts compatibles. Les listes de sélection intègrent le rendu, les interactions et les informations d’accessibilité.

**Intérêt :** L’application reste propriétaire des données et de la sélection ; le bloc mutualise la mécanique de l’interface.

Le dépôt ne contient que les éléments publics de présentation. La migration est en cours de validation.

## Projets École 42

[Minishell](https://github.com/Konzhen/minishell) · [FT_IRC](https://github.com/Konzhen/FT_IRC) · [Cub3D](https://github.com/Konzhen/Cub3d) · [CPP](https://github.com/Konzhen/CPP) · [Philosophers](https://github.com/Konzhen/philosophers) · [Transcendence](https://github.com/Konzhen/ft_transcendence)



