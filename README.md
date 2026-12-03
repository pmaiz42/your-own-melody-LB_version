# Your Own Melody

## Explication d’une personnalisation faite à partir du prototype de l’équipe

**Personnalisation 09 de Lupe Bosshard, 22 novembre 2026**

https://github.com/user-attachments/assets/31d201e1-636a-4d46-8636-ab9d270c476a


[Essayer le prototype en ligne](https://your-own-melody.jauntyhatch2.chatgpt.site/personnalisation) · [Code commenté de la personnalisation](index.html) · [Dépôt du prototype hackademIA](https://github.com/pmaiz42/your-own-melody-hackathon)
## Un mot pour l’équipe

Your Own Melody est un prototype créé par notre équipe pendant le hackademIA (Université de Genève, 2026), dans le cadre du cours Open Science. Il pose quelques questions, puis compose un prompt sur mesure pour que l’IA de son choix accompagne le travail de chacun selon son rythme et ses préférences.

Cette version est une personnalisation du prototype réalisée sans écrire de code, en donnant le fichier à une IA et en lui demandant les changements souhaités.

Ce document décrit la version personnalisée page par page. Il décrit aussi les éléments qui viennent du prototype de l’équipe, puisqu’ils en font partie.

Le but est d’expliquer comment le prototype fonctionne, pour que chacun puisse le comprendre et faire sa propre version. Les matières, les étapes, les méthodes, les habitudes de travail, les couleurs et la musique peuvent toutes être changées. Chacun peut composer la sienne.

*Lupe Bosshard*

## Sommaire

- [L’en-tête](#len-tête)
- [La mélodie](#la-mélodie)
- [Le menu « Aller à une étape »](#le-menu--aller-à-une-étape-)
- [Étape 1 · Ta matière](#étape-1--ta-matière)
- [Étape 2 · Ce que tu travailles](#étape-2--ce-que-tu-travailles)
- [Étape 3 · Où en es-tu ?](#étape-3--où-en-es-tu-)
- [Étape 4 · Ton objectif](#étape-4--ton-objectif)
- [Étape 5 · Ton rythme](#étape-5--ton-rythme)
- [Étape 6 · Comment veux-tu choisir tes méthodes ?](#étape-6--comment-veux-tu-choisir-tes-méthodes-)
- [Étape 7 · Quelques questions](#étape-7--quelques-questions)
- [Étape 8 · Tes méthodes de révision](#étape-8--tes-méthodes-de-révision)
- [Étape 9 · Ta mélodie se compose et le profil de ta séance](#étape-9--ta-mélodie-se-compose-et-le-profil-de-ta-séance)
- [Étape 10 · Ton prompt](#étape-10--ton-prompt)
- [Repères dans le code](#repères-dans-le-code)

La numérotation suit le parcours **Je veux découvrir**. Avec **Je choisis moi-même**, l’écran **Quelques questions** est sauté et les étapes suivantes portent un numéro de moins.

## L’en-tête

En haut de la page, le bandeau citron présente le logo du groupe et le nom du projet. Juste en dessous, trois cartes résument le fonctionnement.

1. Répondre aux questions sur son cours et sa façon d’apprendre.
2. Écouter sa mélodie se composer, une note par réponse.
3. Coller son prompt dans l’IA de son choix, avec ses notes.

Une dernière ligne rappelle que, si aucune option ne correspond, on choisit « Autre » et on écrit la sienne.

**Depuis hackademIA.** Le bandeau, le logo, les trois cartes et le choix **Autre** viennent du prototype de l’équipe. La troisième carte du prototype citait quelques assistants. Celle de cette version invite chacun à choisir son IA et à y coller sa consigne avec ses notes.

## La mélodie

À chaque réponse, une note s’ajoute sur la portée, en haut de la page. Pour un même chapitre, d’autres choix ou un autre jour peuvent donner une autre mélodie.

La portée sert à voir les choix des méthodes. Chaque famille de méthodes a sa couleur, et la ligne sous la portée indique combien de méthodes ont été choisies par famille. On voit d’un coup d’œil si les choix sont variés ou s’ils se concentrent sur une seule façon de travailler.

La portée sert aussi à se déplacer. En touchant une note, on voit le choix qu’elle représente et on peut revenir à cette étape pour le changer. La clé de sol ramène au début sans effacer les réponses.

L’indication au-dessus de la portée montre le temps de travail choisi. Au moment de commencer, le bouton « Commencer ma séance » lance un minuteur. Une barre avance pendant le travail et un rappel apparaît à chaque pause.

Le son peut être coupé à tout moment avec le bouton « ♪ Son ». On peut modifier le rythme, la vitesse, les notes et l’instrument, ou ajouter d’autres instruments.

![Portée de dix notes, détail de la réponse « Comprendre » et légende des familles](docs/images/image-01.png)

**Depuis hackademIA.** Le prototype dessinait les notes et indiquait leur nombre. Il utilisait une gamme pentatonique, un motif de hauteurs et un motif de durées. La personnalisation reprend la gamme et ajoute un décalage calculé à partir du titre du chapitre ainsi qu’une transposition selon le jour. Elle utilise aussi une basse par mesure et une synthèse différente pour le timbre. Les couleurs, la légende, le clic sur une note et le bouton Début donnent à la portée un rôle supplémentaire de repère et de navigation.

## Le menu « Aller à une étape »

Sous la portée, ce menu donne une vue d’ensemble du parcours. Fermé, il indique l’étape en cours.

Ouvert, il montre toutes les étapes avec le choix fait à chacune, comme la matière, ce qu’on travaille et le rythme. C’est un résumé à relire avant de copier le prompt. À la ligne des méthodes, des pastilles de couleur indiquent combien de méthodes ont été choisies dans chaque famille.

Le menu sert aussi à se déplacer. En touchant une étape déjà faite, on y va directement, en arrière comme en avant, sans cliquer plusieurs fois sur « Précédent » ou « Suivant ». Les étapes après la plus avancée sont grisées. Les réponses restent enregistrées pendant la navigation. Si on change de parcours à l’étape **Choix des méthodes**, la sélection de méthodes est réinitialisée.

![Menu fermé puis ouvert, avec les réponses résumées et les étapes suivantes grisées](docs/images/image-02.png)

**Depuis hackademIA.** Le prototype indiquait l’étape en cours par un compteur et une barre. On changeait d’écran avec les boutons de navigation. La version personnalisée ajoute ce menu et mémorise l’étape la plus avancée pour permettre des retours directs. On peut donc revenir à l’objectif, le relire ou le modifier, puis retrouver un écran déjà visité.

## Étape 1 · Ta matière

La première étape demande quelle matière on veut travailler. La liste contient les matières ajoutées lors de la personnalisation, classées par ordre alphabétique. Si la matière n’y est pas, on choisit « Autre », par exemple dans les cas suivants.

- On doit ajouter un cours ponctuel ou un séminaire.
- Une autre personne utilise cette version et ses matières ne figurent pas dans la liste.

Dans ces cas, on écrit le nom de la matière et le prompt fonctionne de la même façon.

![Écran « Ta matière » et champ de saisie qui apparaît avec le choix « Autre »](docs/images/image-03.png)

**Depuis hackademIA.** Le prototype commençait par le niveau d’études, puis demandait la matière dans un champ de texte libre. La personnalisation commence par neuf matières prédéfinies et garde **Autre** pour saisir un cours différent. Le niveau indiqué dans son prompt est fixé à « bachelor ».

## Étape 2 · Ce que tu travailles

La page commence par la phrase à compléter « Aujourd’hui, tu travailles… ». Elle propose un chapitre entier, une partie du chapitre, une notion précise et le choix « Autre ».

L’IA n’organise pas la séance de la même façon dans chaque cas. Pour un chapitre entier, elle donne d’abord une vue d’ensemble et va à l’essentiel. Pour une notion précise, elle peut aller en profondeur, avec des exemples et des exercices.

Le champ « Son titre (facultatif) » permet d’écrire le titre du chapitre ou de la notion, pour aider l’IA à mieux cibler.

Le champ « Ta sauvegarde (facultatif) » sert à reprendre une séance. À la fin de chaque séance, le prompt demande à l’IA d’écrire un court texte appelé « sauvegarde ». Il dit où l’on s’est arrêté, quels sont les points forts et les points faibles, ce qui marche, ce qu’il faut revoir et quand. On garde ce texte, par exemple dans un fichier par matière.

À la séance suivante, si on continue le même chapitre ou la même notion, ou si on fait une répétition, on colle la dernière sauvegarde dans ce champ. L’IA dispose alors du point où on s’était arrêté. Pour un nouveau chapitre ou une nouvelle notion, on laisse le champ vide.

La sauvegarde est un simple texte. On peut la recopier sur un autre appareil ou dans un autre assistant.

![Choix de l’étendue du travail, champ de titre et champ de sauvegarde](docs/images/image-04.png)

**Depuis hackademIA.** Le prototype demandait déjà un « profil mis à jour » en fin de séance, à conserver et à recoller. La personnalisation fournit un champ dédié pour reprendre ce texte au sein même du questionnaire. Si la sauvegarde est renseignée, le prompt l’insère dans une section dédiée et demande à l’IA de commencer par ce qu’elle indique de revoir. Le choix de l’étendue ajoute aussi une consigne de profondeur adaptée au travail du jour.

## Étape 3 · Où en es-tu ?

Il y a trois réponses possibles, plus « Autre ». Chacune change la façon dont l’IA commence la séance.

- **Première séance, juste après le cours.** L’IA commence par l’arbre du chapitre. Le tronc pour l’essentiel, les branches pour les notions, les feuilles pour les détails. On voit la structure avant d’entrer dans les détails.
- **Je continue un chapitre commencé (2e ou 3e séance).** L’IA fait d’abord retrouver, sans regarder ses notes, ce qu’on a vu la dernière fois, puis elle reprend là où on s’est arrêté. Si on a collé sa sauvegarde à l’étape 2, elle s’en sert. Sinon, elle demande jusqu’où on était allé.
- **Je reviens pour une répétition (chapitre terminé).** L’IA teste directement, sans réexpliquer d’abord, et n’explique que ce qui a été oublié.

Sous le titre « Et le cours lui-même ? », une case à cocher permet de signaler que le cours est dense et mal organisé. Une phrase précise « À cocher seulement si c’est le cas. » Dans ce cas, le prompt demande à l’IA de créer d’abord un sommaire et un arbre clair, avant de commencer à travailler.

Ces réponses influencent aussi les méthodes proposées plus loin, dans le parcours « Je veux découvrir ». La méthode « Frise ou arbre » est ajoutée aux suggestions pour une première séance ou un cours dense, et « Me poser des questions » pour une répétition.

La ligne « Tes habitudes de travail sont déjà dans le prompt (afficher) » s’ouvre d’un clic. Elle montre les habitudes de travail ajoutées au prompt à chaque séance, par exemple comprendre avant de mémoriser, ou savoir quand on maîtrise assez pour s’arrêter. Ici, ce sont les habitudes de la personne qui a fait cette personnalisation. Chacun peut écrire les siennes.

![Choix de l’état du chapitre, case pour un cours dense et volet des habitudes](docs/images/image-05.png)

**Depuis hackademIA.** Le prototype demandait quels obstacles posaient le plus de problèmes, par exemple commencer, rester concentré, se souvenir du cours ou appliquer une notion. La personnalisation demande à quel moment du travail on se trouve et permet de signaler un support dense. L’information sert à déterminer l’ouverture de la séance et à ajuster les suggestions. Les habitudes fixes de la personnalisation sont visibles dans le volet et intégrées automatiquement à la consigne.

## Étape 4 · Ton objectif

La page contient trois questions.

1. **« Qu’est-ce que tu veux faire aujourd’hui ? »** Les cinq réponses proposées sont comprendre, mémoriser, revoir un chapitre déjà travaillé, m’entraîner avec des exercices et préparer un examen. On peut en choisir plusieurs ou écrire la sienne dans « Autre ».
2. **« Comment ce travail sera-t-il évalué ? »** Ce champ facultatif sert à indiquer le type d’examen ou de travail. L’exemple en gris indique « QCM type A et type K′, avec points négatifs, écrit à développer, oral de 15 minutes ». Le prompt demande à l’IA d’adapter ses exercices à ce format.
3. **« Comment sauras-tu que tu le maîtrises assez ? Je suis capable de… »** Fermée au départ, la question s’ouvre d’un clic. Une fois remplie, elle affiche le nombre de critères choisis et une coche.

Onze critères sont proposés.

- Faire une structure du chapitre de mémoire.
- Résumer en quelques mots, avec mes mots, ce que j’ai appris.
- Reconstruire le contenu à partir de mots-clés.
- L’expliquer.
- Répondre à des questions ouvertes.
- Faire plusieurs versions de ce que j’ai appris.
- Faire un exercice sans regarder la solution.
- Faire un tableau de comparaison ou un autre tableau.
- Appliquer ce que j’ai appris à d’autres choses.
- Le lier à d’autres matières.
- Proposer quelque chose de nouveau à partir de ce que j’ai appris.

« Autre » permet d’écrire son propre critère. L’exemple en gris propose « réussir un ancien examen, l’enseigner à quelqu’un ».

L’objectif et les critères passent dans le prompt. Dans le parcours « Je veux découvrir », l’objectif sert aussi à proposer des méthodes. **Exemples du quotidien** et **Carte mentale** pour comprendre, **Cas pratiques** et **Exemple pas à pas** pour s’entraîner, **Me poser des questions** et **Tout réécrire de mémoire** pour revoir, **Tout réécrire de mémoire** et **Cartes question / réponse** pour mémoriser, et **Questions d’examen** pour préparer un examen.

![Écran « Ton objectif », champ sur l’évaluation et volet des critères de maîtrise](docs/images/image-06.png)

**Depuis hackademIA.** Le prototype proposait quatre buts et ouvrait une liste de formats d’examen si **Préparer un examen** était coché. Il posait par ailleurs une question générale sur la manière de vérifier qu’on maîtrise un chapitre. La personnalisation propose cinq buts, un champ libre pour préciser le format d’évaluation et des critères portant sur le chapitre du jour. Au moins un critère doit être renseigné pour avancer. Le prompt s’en sert aussi dans le bilan final.

## Étape 5 · Ton rythme

La page contient deux questions.

1. **« Combien de temps as-tu aujourd’hui ? »** Les choix sont 1 heure, 2 heures, 3 heures ou « Autre ». Une phrase rappelle que les blocs de 59 minutes et les pauses sont déjà dans le prompt.
2. **« Tu es dans quelle période ? »** Les choix sont pendant le semestre, avant les examens ou « Autre ».

Le temps choisi apparaît à côté de la portée, sous la forme « ♩ = 2 h ». Il règle aussi le minuteur sur la page du prompt. Pour les durées proposées, une heure correspond à un bloc. Si on choisit « Autre », le prompt reprend la durée écrite et le minuteur démarre avec un bloc par défaut.

Dans le prompt, le temps devient des blocs. Pour deux heures, le texte indique « La séance dure environ 2 heures, soit 2 blocs de 59 minutes. » Quatre consignes sont ajoutées.

- Travailler par blocs de 59 minutes, avec une pause de 5 à 10 minutes entre deux blocs.
- Ne pas dépasser 3 heures sur un même chapitre.
- Alterner dans la journée des matières et des chapitres assez différents.
- Pendant les pauses, rappeler de boire et de manger.

Ces consignes sont les habitudes de la personne qui a fait cette personnalisation. Chacun peut les changer.

La période ajoute aussi une consigne.

- **Pendant le semestre.** Le chapitre est travaillé sur plusieurs jours, avec des retours réguliers, selon la courbe de l’oubli d’Ebbinghaus. Le prompt demande à l’IA de prendre le temps de construire la compréhension et de prévoir des révisions espacées.
- **Avant les examens.** Le chapitre est travaillé en une fois, selon son planning. Le prompt demande à l’IA d’aller à l’essentiel, de privilégier les questions de type examen et les rappels sans regarder le cours, et de revenir sur les chapitres déjà vus.
- **Autre.** Le texte écrit est ajouté tel quel.

![Écran « Ton rythme » avec les trois durées proposées et le choix de la période](docs/images/image-07.png)

Dans le parcours « Je veux découvrir », « Avant les examens » fait aussi proposer **Questions d’examen** et **Me poser des questions**.

**Depuis hackademIA.** Le prototype proposait notamment 15 minutes, 40 minutes, 2 heures ou un travail réparti sur la semaine. Il pouvait suggérer des pauses dans le prompt à partir d’une réponse sur la concentration. La personnalisation organise son rythme autour de blocs de 59 minutes et sépare la durée du jour de la période universitaire. Le minuteur permet de suivre ces blocs directement dans la page.

## Étape 6 · Comment veux-tu choisir tes méthodes ?

La page a deux boutons.

1. **Je choisis moi-même.** On arrive directement à la liste des méthodes, sans rien de coché à l’avance lors d’un premier passage.
2. **Je veux découvrir.** Une étape de sept questions s’ajoute avant la liste. Dans la liste, des méthodes sont déjà cochées et marquées « proposé ». Elles viennent des réponses aux questions et des étapes précédentes comme l’objectif, la période et l’avancement dans le chapitre. Une méthode de plus est marquée « à découvrir ». Elle est tirée au hasard parmi des méthodes moins habituelles, que la personne n’a peut-être jamais essayées.

Un clic sur l’un des deux boutons fait passer directement à l’étape suivante. Le bouton « Précédent » reste disponible. Si on revient sur cette page et qu’on change de choix, les méthodes déjà cochées sont effacées.

Le choix ajoute une note sur la portée, et le menu « Aller à une étape » s’adapte. L’étape « Quelques questions » y apparaît si on a choisi « Je veux découvrir ».

![Les boutons « Je choisis moi-même » et « Je veux découvrir »](docs/images/image-08.png)

**Depuis hackademIA.** Le choix entre une sélection directe et un questionnaire guidé existait déjà. La personnalisation garde les deux parcours et ajoute la méthode **À découvrir** à la branche guidée. Le code la choisit dans une liste dédiée, parmi les méthodes originales qui ne font pas déjà partie des suggestions calculées.

## Étape 7 · Quelques questions

Cette étape apparaît si on a choisi « Je veux découvrir » à l’étape 6. La page contient sept questions, fermées au départ. Chacune s’ouvre d’un clic.

1. Quand tu découvres un nouveau sujet, qu’est-ce qui t’aide le plus ?
2. Pour comprendre une notion difficile, tu préfères…
3. Quand tu prends des notes, tu…
4. Pour réviser, qu’aimerais-tu utiliser en premier ?
5. Quand tu bloques sur un exercice, quelle aide préfères-tu ?
6. Quand tu ne comprends pas une explication, tu…
7. Est-ce que tu essaies de retrouver une réponse sans regarder tes notes ?

Les six premières portent sur ce qui aide le plus pour apprendre. Chacune propose quatre réponses qui correspondent à lire et écrire, voir, écouter et parler ou pratiquer. Plusieurs réponses sont possibles. Pour la première question, on peut par exemple choisir de lire une explication bien organisée, de regarder un schéma ou une image, d’écouter quelqu’un qui explique ou d’essayer un exemple concret.

La septième propose une seule réponse parmi « presque jamais », « parfois », « souvent » et « presque toujours ».

Chaque question a aussi un choix « Autre ». Une réponse écrite dans « Autre » est ajoutée au prompt.

Les six premières questions donnent un score pour chacune des quatre familles de méthodes. Le prompt indique ensuite ce qui aide le plus, dans l’ordre. Ces scores servent aussi à la page suivante. Le code parcourt son catalogue et retient jusqu’à deux méthodes dans les familles en tête. Les familles restent présentées dans le même ordre à l’écran.

![Les sept questions du parcours guidé, avec les volets fermés](docs/images/image-09.png)

La septième question change une proposition de méthode de rappel si aucune n’a déjà été retenue. Avec « presque jamais » ou « parfois », la méthode proposée est « Tout réécrire de mémoire ». Avec « souvent » ou « presque toujours », c’est « Me poser des questions ». Cette réponse est aussi ajoutée au prompt.

Quand on passe à la page suivante, une méthode « à découvrir » est tirée au hasard. Il faut répondre aux sept questions pour passer à la suite.

**Depuis hackademIA.** Les six questions de préférences et la question sur le rappel viennent du questionnaire initial. Le prototype en avait une huitième sur le temps pendant lequel on peut se concentrer avant une pause. La personnalisation garde sept questions et introduit un rythme par blocs à l’étape précédente. Elle place aussi chaque question dans un volet qui affiche une coche une fois la réponse renseignée, alors que les huit groupes du prototype étaient affichés ensemble.

## Étape 8 · Tes méthodes de révision

La page contient trois parties.

1. Un avertissement rappelle que les possibilités dépendent de l’assistant choisi, notamment pour l’audio, les images, les schémas interactifs et les grilles.
2. Cinq familles, fermées au départ, ont chacune leur couleur.

    - **Écrire (13).** Des méthodes où l’on écrit ou répond par écrit, par exemple tout réécrire de mémoire, les cartes question / réponse et le texte à trous.
    - **Voir (13).** Des méthodes qui passent par l’image ou la mise en forme, par exemple la carte mentale, la frise ou l’arbre et la bande dessinée.
    - **Écouter et parler (9).** Des méthodes à l’oral ou en dialogue avec l’IA, par exemple me poser des questions, le débat et le jeu de rôle.
    - **Pratiquer (10).** Des méthodes où l’on applique, par exemple les cas pratiques, l’exemple pas à pas et l’escape game.
    - **Pour vérifier (14).** Des façons de tester ce qu’on maîtrise vraiment, par exemple parier sur mes réponses, trouver l’erreur et être retestée la prochaine fois.

3. Deux champs facultatifs permettent d’écrire une autre méthode ou quelque chose sur sa façon d’apprendre.

Toutes ces familles et leurs méthodes peuvent être modifiées. On peut en ajouter, en enlever ou les renommer en personnalisant le prototype.

En ouvrant une famille, on coche les méthodes qu’on veut. Chaque méthode a un bouton « ? » pour ses variantes.

Avec « Je veux découvrir », deux étiquettes apparaissent sur les méthodes.

- **Proposé.** La méthode correspond aux réponses données dans les étapes précédentes. Elle est déjà cochée. Cette étiquette peut apparaître dans plusieurs familles.
- **À découvrir.** Une seule méthode sur toute la page est tirée au hasard parmi des méthodes moins habituelles. La famille qui la contient porte aussi cette étiquette sur son titre, même fermée.

Chaque méthode cochée ajoute une note sur la portée et passe dans le prompt.

### Exemple de la famille Écrire ouverte

Il y a 13 méthodes. Chacune a une case à cocher, un nom, une courte explication et un bouton « ? ». Le bouton « ? » ouvert affiche les variantes de la méthode, ici « Tout réécrire de mémoire ». Sur la capture détaillée, « Tout réécrire de mémoire » porte l’étiquette « proposé » et « Journal d’un personnage » porte l’étiquette « à découvrir ».

![Écran des méthodes avec les cinq familles, les compteurs et les deux champs facultatifs](docs/images/image-10.png)

![Famille Écrire ouverte, variante de « Tout réécrire de mémoire » et méthode « Journal d’un personnage » à découvrir](docs/images/image-11.png)

**Depuis hackademIA.** Le prototype présentait 16 méthodes dans une liste unique, avec un nom, une courte description et, dans le parcours guidé, le badge des méthodes proposées. La personnalisation présente **45 méthodes de révision** dans quatre familles et **14 activités de vérification** dans un volet à part. Elle ajoute les variantes consultables, les compteurs de choix et des idées complémentaires. Une méthode de révision se retrouve dans la section des méthodes du prompt. Une activité cochée sous **Pour vérifier** se retrouve dans sa propre section.

## Étape 9 · Ta mélodie se compose et le profil de ta séance

La page a deux parties.

### Ta mélodie se compose…

En arrivant sur la page, la mélodie se joue si le son est activé. Sur la portée, en haut, les notes s’allument l’une après l’autre.

En dessous, un graphique de barres vertes et orange bouge au rythme de la musique. Un bouton « Passer » permet d’aller tout de suite à la fin, si on n’a pas envie d’attendre.

### Le profil de ta séance

Les cinq barres du profil de ta séance correspondent à Écrire, Voir, Écouter et parler, Pratiquer et Pour vérifier.

Chaque barre a la couleur de sa famille, la même que sur la portée. Au départ, toutes les barres sont vides. Pendant la mélodie, chaque note d’une méthode fait grandir la barre de sa famille, et le chiffre augmente.

Les premières notes, celles de la matière, de l’objectif ou du rythme, se jouent sans remplir de barre, parce que ce ne sont pas des méthodes.

Le profil vient des méthodes cochées. Il existe donc dans les deux parcours, « Je choisis moi-même » et « Je veux découvrir ». Une phrase précise « Ce profil décrit cette séance, pas toi. Avec un autre chapitre ou une autre matière, il changera. »

Quand la mélodie est finie, le bouton « Passer » disparaît. À sa place apparaissent « Mélodie terminée ♫ » et le bouton « Écouter ma mélodie ».

On passe au prompt en cliquant sur « Suivant ». Les boutons « Précédent » et « Suivant » apparaissent seulement à la fin de la mélodie ou après « Passer ».

![Profil de séance rempli après la composition, avec les cinq barres et le bouton de réécoute](docs/images/image-12.png)

**Depuis hackademIA.** Dans le prototype, la composition se jouait sur l’écran du résultat et révélait le prompt à la fin ou au clic sur **Passer**. La personnalisation consacre un écran au profil et à la réécoute avant le prompt. Les barres sont calculées à partir des méthodes et des activités cochées. Une personne qui sélectionne ses méthodes directement obtient donc aussi un profil.

## Étape 10 · Ton prompt

La page a cinq parties.

### Partie 1 · Cinq étapes numérotées

1. **Copie ton prompt.**
2. **Choisis ton IA.** Elle s’ouvre dans un nouvel onglet.
3. **Colle le prompt, puis ajoute tes notes ou ton matériel.** Colle le texte ou joins le document, par exemple des notes, un plan de chapitre, un PDF ou un fichier Word.
4. **À la fin de la séance, l’IA t’écrit ta « sauvegarde ».** Copie-la et garde-la, par exemple dans un fichier `sauvegardes_nom de la matière.docx`. Elle te servira pour continuer ce chapitre ou pour ses répétitions. Recolle-la à l’étape 2, « Ce que tu travailles ». Pour un nouveau chapitre ou une nouvelle notion, tu repars de zéro.
5. **Ajoute ce chapitre à Mes révisions.** Le lien dans la page ouvre l’application qui indique quel jour revoir le chapitre.

**Depuis hackademIA.** Le prototype demandait déjà d’ajouter son cours et de conserver un profil mis à jour. La personnalisation indique où recoller la sauvegarde et regroupe les gestes à effectuer avant et après la séance. Elle ajoute un lien vers **Mes révisions**.

### Partie 2 · Le prompt

Le prompt généré est affiché en entier. Il est écrit comme si l’étudiant parlait à l’IA. « Tu » désigne l’IA et « je » désigne l’étudiant. Il peut contenir jusqu’à onze parties, dans cet ordre.

- **Ton rôle.** L’IA est un tuteur personnel pour cette matière et ce chapitre.
- **Avant de commencer : ta mémoire sur moi.** L’IA reprend ce qu’elle sait déjà de l’étudiant si elle dispose de ces informations.
- **Ma sauvegarde de la dernière séance.** Cette section apparaît si une sauvegarde a été collée à l’étape 2.
- **Mon profil.** La date, la matière, ce qu’on travaille, l’objectif, le temps, la période, le critère de maîtrise et où on en est. Avec « Je veux découvrir », le prompt indique aussi ce qui aide le plus pour apprendre.
- **Ma façon de travailler.** Les habitudes de la personne qui a fait cette personnalisation, affichées à l’étape 3. Chacun peut écrire les siennes.
- **Mon matériel de travail.** L’IA se base d’abord sur les notes ou documents donnés.
- **Les méthodes que je veux utiliser.** Les méthodes cochées à l’étape des méthodes de révision.
- **Pour vérifier ce que je maîtrise.** Cette section apparaît si des façons de vérifier ont été cochées.
- **Comment organiser la séance.** Six points décrivent son déroulement.

    1. Le début, avec deux ou trois questions rapides, ou une interrogation sur ce que la sauvegarde indique à revoir.
    2. Une notion à la fois, en partant de ce qui n’est pas encore maîtrisé.
    3. La méthode qui convient le mieux à l’objectif et au format d’évaluation s’il a été indiqué.
    4. La consigne qui vient de l’étape 3, selon qu’il s’agit d’une première séance, d’un chapitre commencé, d’une répétition ou d’un cours dense.
    5. Les blocs de 59 minutes, les pauses et la consigne de la période. Entre 20 h et 5 h du matin, selon l’heure locale de l’appareil, une ligne sur l’heure du coucher est ajoutée.
    6. Le bilan de fin indique si le critère est atteint, ce qui est maîtrisé, ce qui reste fragile et quand revoir le chapitre, avec des dates précises.

- **Règles.** Par exemple, retrouver l’essentiel sans regarder après chaque contenu et attendre la réponse de l’étudiant avant de donner la solution.
- **Mémoire.** L’IA garde le profil en tête et écrit la sauvegarde à la fin, en cinq lignes au maximum, en commençant par la matière, le chapitre et la date.

**Depuis hackademIA.** La trame du prototype contenait déjà le rôle du tuteur, le profil, le cours, les méthodes, l’organisation de la séance, les règles et un bilan à conserver. La personnalisation complète cette trame avec la sauvegarde précédente, les habitudes de travail et les activités de vérification. Elle utilise aussi le critère de maîtrise pour demander au tuteur d’évaluer en fin de séance si le but concret a été atteint.

### Partie 3 · Le bouton « Copier le prompt »

Le bouton copie le texte entier dans le presse-papiers du navigateur et affiche un message lorsque la copie réussit. Le texte reste sélectionnable si le navigateur demande une copie manuelle.

**Depuis hackademIA.** Le bouton de copie et la copie au clic sur un lien d’assistant existaient déjà. La personnalisation rend la confirmation plus visible en changeant le texte du bouton et en mettant le prompt en évidence.

### Partie 4 · Les cartes des IA

Les dix cartes portent les noms de Claude, NotebookLM, ChatGPT, Gemini, Copilot, Perplexity, Apertus, Le Chat, Giotto et DeepSeek. Chaque carte montre les éléments suivants.

- Le drapeau du pays.
- Une étiquette sur le prix, le caractère ouvert ou fermé et la localisation des données, par exemple « gratuit limité + payant · fermé · données : États-Unis ».
- Un bouton « ? » qui affiche les indications enregistrées dans le prototype sur le point fort de l’outil, ce que l’UNIGE en dit et l’utilisation des conversations pour entraîner les modèles.

Un clic sur une carte tente de copier le prompt et ouvre l’IA dans un nouvel onglet. Lorsque la copie réussit, la carte choisie s’entoure de vert et affiche « utilisée », et un message confirme que le prompt est copié.

Le prompt copié contient alors une partie de plus, « L’IA que j’utilise ». Elle demande à cette IA de proposer une autre forme si elle ne peut pas faire un schéma, un audio, une image ou une simulation.

Une note précise que les indications affichées dans les cartes datent de novembre 2026 et peuvent changer.

**Depuis hackademIA.** Le prototype présentait neuf raccourcis, dont Grok. La personnalisation présente dix cartes et inclut Apertus et Giotto. Chaque carte combine le raccourci et un volet explicatif. La version copiée depuis une carte mentionne l’assistant choisi afin de lui demander d’adapter les méthodes à ce qu’il sait faire.

### Partie 5 · Ta séance, avec le minuteur

Une phrase explique que l’IA ne voit pas le temps passer.

- Le bouton « Commencer ma séance » lance des blocs de 59 minutes, un par heure choisie parmi les durées proposées à l’étape 5.
- Pendant la séance, les notes de la portée s’allument au fil du temps. Une barre dorée montre la progression et, à côté, le compteur indique le temps restant.
- À la fin d’un bloc, s’il en reste un à faire, un rappel apparaît et quelques notes se jouent si le son est activé. Le message indique « Pause de 5 à 10 minutes : bois et mange. » Le bouton « Reprendre » lance le bloc suivant.
- À la fin, le rappel dit « Séance terminée : demande ta “sauvegarde” à l’IA. »

La durée des blocs, les pauses suggérées et le contenu des rappels sont ceux de la personne qui a fait cette personnalisation. Chacun peut les changer.

![Écran du prompt avec les cartes d’assistants, les consignes d’utilisation et la zone du minuteur](docs/images/image-13.png)

**Depuis hackademIA.** Dans le prototype, la durée guidait le texte du prompt. Le minuteur de la personnalisation suit le travail dans la page. L’avancement cumule les blocs terminés et le temps passé dans le bloc actif. La pause proposée se termine lorsqu’on clique sur **Reprendre**, puis le minuteur démarre le bloc suivant.

## Repères dans le code

Le fichier `index.html` réunit les écrans, les styles et les fonctions du prototype. Les commentaires indiquent où les réponses sont reprises et comment elles se retrouvent dans la mélodie, le profil de séance et le prompt.

| Ce qu’on veut retrouver | Où regarder |
| --- | --- |
| Les matières, les critères de maîtrise et les informations affichées sur les assistants | [Les catalogues](index.html#L416-L519) |
| Les réponses conservées pendant la visite et l’ordre des écrans | [L’état du questionnaire](index.html#L574-L654) |
| Le calcul de la mélodie, la légende des couleurs et les notes interactives | [La portée musicale](index.html#L721-L964) |
| Le résumé des étapes et le retour à un choix | [Le menu](index.html#L834-L941) et [la navigation par note](index.html#L1125-L1144) |
| Les blocs de travail, la pause et la lecture de la mélodie | [Le minuteur et la lecture](index.html#L968-L1144) |
| L’affichage des écrans et la copie adaptée à l’assistant | [Le rendu et les événements](index.html#L1147-L1433) |
| La validation des réponses et le calcul des suggestions | [Les règles de validation et de recommandation](index.html#L1435-L1495) |
| Les sections du texte et les consignes propres à la sauvegarde | [La construction du prompt](index.html#L1497-L1644) |

## Crédits

Le texte et les treize captures de la personnalisation proviennent du document `description_your_own_melody_personnalisation09_LB_22nov2026.docx` de **Lupe Bosshard**. Les passages **Depuis hackademIA** s’appuient sur les deux versions du code. [Code du prototype de l’équipe](https://github.com/pmaiz42/your-own-melody-hackathon/blob/main/index.html)
