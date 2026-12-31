# Demon Deals — Fiche technique pour l’onglet Work

## Objectif

Faire effectuer les traductions directement dans le projet Translator++ **`Demon Deals essai 1.trans`**, sans casser sa structure, sans écraser le travail existant et sans toucher au code du jeu.

Cette fiche décrit le format réel du fichier et la méthode de travail attendue. Elle peut être donnée telle quelle à l’onglet Work.

---

## Prompt court à coller dans Work

```text
Tu travailles sur le fichier « Demon Deals essai 1.trans » du jeu RPG Maker MZ « Demon Deals ».
Modifie directement le fichier, ne te contente pas de proposer des traductions dans ta réponse.

Lis d’abord docs/FICHE_TECHNIQUE_WORK.md et respecte exactement la structure du JSON.
Traduis en français les lignes marquées « purple » qui contiennent du texte destiné au joueur.
Écris uniquement dans la colonne « Initial » (index 1), et uniquement lorsque cette cellule est vide.
Ne modifie jamais « Original Text », les tags, les contextes, les autres colonnes ou les fichiers js/.
Ne remplis pas les identifiants techniques, chemins, couleurs, valeurs de plugins ou noms internes d’événements.
Préserve les variables, escapes RPG Maker, balises, backslashes et nombres de sauts de ligne.
Travaille par petits lots, relis le contexte, valide le JSON et les compteurs après chaque lot.
À la fin, indique le nombre de lignes modifiées par fichier et les contrôles effectués.
```

---

## 1. Périmètre et livraison

- Fichier de travail : **`Demon Deals essai 1.trans`**.
- Moteur : **RPG Maker MZ** (`project.gameEngine == "rmmz"`).
- Langue source : anglais.
- Langue cible : français.
- Le dépôt peut ne contenir que le `.trans` : les dossiers du jeu ne sont pas nécessaires pour modifier ses entrées.
- Les dossiers du jeu sont en revanche nécessaires pour tester l’export dans une **copie** du jeu.
- Ne pas modifier directement les JSON du jeu dans `data/` ni le code dans `js/`.
- **Ne modifier aucun fichier dont le chemin commence par `js/`, même si une ligne y est violette.**
- Conserver le nom du fichier, l’encodage UTF-8 et le format JSON valide.
- Travailler sur une copie ou une branche, puis fournir le `.trans` complet modifié.

## 2. Structure réelle du `.trans`

Le fichier est un document JSON, actuellement stocké sur une seule ligne. Ses clés racines sont :

```text
data
columns
colHeaders
project
fileListLoaded
```

Points importants :

- `colHeaders` contient les noms des colonnes :

```json
["Original Text", "Initial", "Machine translation", "Better translation", "Best translation"]
```

- `columns` contient surtout des réglages d’affichage ; ce ne sont pas les noms des colonnes.
- `project.indexOriginal == 0`.
- `project.indexTranslation == 1`.
- Les traductions se trouvent dans **`project.files`**, pas dans le `data` racine.
- `project.files` est un objet dont les clés sont les chemins logiques des fichiers, par exemple `data/Map002.json`.

### Entrées d’un fichier

Chaque entrée de `project.files` contient notamment :

```text
data
context
tags
parameters
indexIds
progress
```

Exemple simplifié :

```json
{
  "data": [
    ["Hello, Mom.", ""]
  ],
  "tags": [
    ["purple"]
  ],
  "context": [
    ["Map002/events/13/pages/0/list/0/message"]
  ],
  "progress": {
    "translated": 0,
    "length": 1,
    "percent": 0
  }
}
```

Après traduction de la seule cellule autorisée :

```json
["Hello, Mom.", "Salut, Maman."]
```

### Correspondance des index

Pour une ligne `i` :

```text
source          = project.files[fichier].data[i][0]
traduction      = project.files[fichier].data[i][1]
tag             = project.files[fichier].tags[i]
contexte        = project.files[fichier].context[i]
```

`tags[i]` et `context[i]` sont généralement des **listes**, pas des chaînes. Une ligne violette ressemble à :

```json
["purple"]
```

Elle peut aussi porter plusieurs couleurs, par exemple `["blue", "purple"]` ou `["red", "purple"]`. Il faut donc rechercher la présence de `purple` dans la liste.

### Cas particuliers à ne pas casser

- La plupart des lignes de `data` ont deux cellules, mais certaines en ont cinq. **Conserver toutes les cellules supplémentaires.**
- Quelques valeurs `Initial` sont `null`, et non `""`. Ne pas les transformer automatiquement en texte.
- `tags` et `context` peuvent être absents ou plus courts que `data`. Toujours vérifier `i < len(tableau)` avant de lire un index.
- Ne jamais décaler, trier, fusionner ou reconstruire ces tableaux pour « nettoyer » le fichier.

## 3. Règles strictes de modification

Pour chaque traduction :

1. Lire la source et son contexte.
2. Vérifier que le chemin ne commence pas par `js/`.
3. Vérifier que le tag de la ligne contient `purple`.
4. Vérifier que `data[i][1]` est bien une chaîne vide `""`.
5. Ne jamais écraser une traduction déjà présente, y compris une traduction faite par l’utilisateur.
6. Écrire le français uniquement dans `data[i][1]`.
7. Ne changer ni `data[i][0]`, ni les index `2` à `4`, ni les tags, ni les contextes.
8. N’ajouter aucune ligne et n’en supprimer aucune.
9. Recalculer le compteur `progress` du seul fichier modifié.

Ne pas utiliser les colonnes `Machine translation`, `Better translation` ou `Best translation` pour ce travail : la cible convenue est **`Initial`**.

## 4. Texte à ne pas traduire automatiquement

Le tag violet est une sélection de travail, pas la preuve qu’une chaîne est destinée au joueur. Laisser sans nouvel ajout les valeurs techniques telles que :

- identifiants internes : `AA_...`, `AABS_...`, `EV001`, etc. ;
- noms internes d’événements, de maps, de quêtes ou de composants ;
- chemins de fichiers et ressources ;
- couleurs `rgba(...)` et codes hexadécimaux ;
- valeurs et options de plugins ;
- champs techniques `Name` d’UltraHUD ;
- libellés qui servent de commandes internes plutôt que de texte affiché.

Les messages d’interface, instructions de debug et consignes réellement affichés au joueur peuvent être traduits après vérification du contexte.

## 5. Préservation obligatoire du texte source

La traduction doit conserver exactement :

- les variables comme `%1` et `%2` ;
- les escapes RPG Maker comme `\N[001]` et `\n[1]` ;
- le nombre de backslashes de la source ;
- le nombre de retours à la ligne de la source ;
- les balises réelles comme `<center>`, `</center>`, `<b>`, `<i>`, `<u>`, `<br>` ;
- les marqueurs manuels comme `<Hide Button Console>`.

Attention :

- Ne pas convertir un escape littéral `\n[1]` en saut de ligne.
- Ne pas supprimer les espaces ou retours à la ligne pour raccourcir une phrase.
- Ne pas traiter automatiquement tout texte entre `<` et `>` comme du HTML : certaines pensées de personnages utilisent aussi des chevrons.
- Ne pas « corriger » la source anglaise dans `Original Text`.

## 6. Consignes éditoriales françaises

- Privilégier un français naturel plutôt qu’une traduction mot à mot.
- Adapter occasionnellement une tournure qui sonne mieux en français, sans réécrire tout le récit.
- Conserver la structure des dialogues :

```text
Nom du personnage :
première ligne
deuxième ligne
```

- Viser au maximum quatre lignes, nom du personnage compris, lorsque la structure de la source le permet.
- Conserver le nombre de sauts de ligne imposé par la source et répartir les mots proprement.
- Garder le ton direct et les grossièretés lorsque le texte source en contient, sans les ajouter gratuitement.
- Ne pas mélanger les relations familiales et les rapports entre personnages.

### Repères de relations

- Jon est le protagoniste personnalisable, souvent désigné par `\N[001]` ou `\n[1]`.
- Leslie est la mère de Jon et d’Ashley.
- Paul est leur père.
- Ashley est la sœur de Jon.
- Cassie est la sœur de Leslie, donc la tante de Jon.
- Brandy est la fille de Cassie, donc la cousine de Jon.
- Sunny possède un arc narratif séparé.

Conserver les noms propres. Adapter les termes comme `Mom` ou `Dad` selon le contexte (`Maman`, `Papa`) sans changer la relation exprimée.

## 7. Recalcul de `progress`

Après modification d’un fichier, recalculer son objet `progress` à partir de tout son tableau `data` :

```text
translated = nombre de lignes dont data[i][1] est une chaîne non vide après suppression des espaces
length     = nombre total de lignes dans data
percent    = translated * 100 / length
           = 100 si length == 0
```

Ne recalculer que les fichiers effectivement modifiés. Ne pas « réparer » les compteurs d’autres fichiers sans demande explicite : le fichier original contient au moins une incohérence préexistante dans `data/Map119.json`.

## 8. Méthode de travail par lots

1. Faire une copie de sauvegarde du `.trans`.
2. Choisir un petit groupe cohérent : une map, une page d’événement ou une scène.
3. Lire les lignes et leurs contextes avant de traduire.
4. Exclure les valeurs techniques et les lignes déjà traduites.
5. Modifier uniquement les cellules `Initial` visées.
6. Recalculer les compteurs des fichiers touchés.
7. Relire le français, les relations, les noms et les coupures de lignes.
8. Exécuter tous les contrôles de la section suivante.
9. Seulement après validation, passer au lot suivant.

Éviter les remplacements globaux fondés uniquement sur une liste de mots : ils peuvent traduire des identifiants ou rater des euphémismes. La revue du contexte reste nécessaire.

## 9. Checklist de validation obligatoire

### Structure

- [ ] Le fichier complet se parse comme du JSON valide.
- [ ] Les clés racines et les clés de `project` sont inchangées.
- [ ] Aucun fichier n’a été ajouté, supprimé ou renommé dans `project.files`.
- [ ] Chaque fichier conserve le même nombre de lignes.
- [ ] Chaque ligne conserve le même nombre de cellules.
- [ ] Les sources, tags, contextes, paramètres et autres métadonnées sont inchangés.
- [ ] Aucun chemin `js/` n’a été modifié.

### Traductions

- [ ] Chaque différence est un passage de `Initial` vide à une chaîne française non vide.
- [ ] Aucune traduction existante n’a été écrasée.
- [ ] Chaque ligne ajoutée porte le tag `purple`.
- [ ] Les variables, escapes, backslashes, balises et nombres de sauts de ligne correspondent à la source.
- [ ] Les compteurs `progress` des fichiers modifiés sont exacts.

### Contrôle Git et test jeu

- [ ] `git diff --check` réussit.
- [ ] La comparaison sémantique avec la version de référence ne montre que les ajouts prévus.
- [ ] Le `.trans` s’ouvre dans Translator++.
- [ ] L’export a été testé dans **une copie** du jeu.
- [ ] Les dialogues, variables, noms personnalisables et retours à la ligne ont été vérifiés en jeu.

## 10. Rapport attendu après chaque lot

Work doit fournir un rapport court contenant :

```text
Fichier(s) modifié(s) :
Nombre de traductions ajoutées par fichier :
Nombre total d’ajouts :
Lignes laissées vides et raison (technique, déjà traduite, contexte insuffisant, etc.) :
Contrôles JSON/structure/compteurs effectués :
Résultat de git diff --check :
Test Translator++ effectué ou restant à faire :
```

Ne pas annoncer qu’un fichier est terminé si des lignes de contexte n’ont pas encore été relues.

---

## Annexe — État de référence du projet

Photographie du fichier de traduction au commit `82acbedffda0ba7bb5b556c3bcc1195d9b082a52` :

- 195 entrées dans `project.files` ;
- 2 383 traductions ajoutées par rapport à `main`, réparties sur 107 fichiers ;
- 21 798 lignes violettes encore vides hors `js/` ;
- 191 lignes violettes vides supplémentaires dans `js/`, à ne pas modifier ;
- les lignes restantes comprennent des textes à traduire, des valeurs techniques et des passages nécessitant une revue de contexte.

Fichiers avec le plus grand nombre de lignes violettes vides à cette référence :

```text
data/Map085.json  1598
data/Map002.json  1564
data/Map010.json  1150
data/Map049.json   993
data/Map030.json   942
data/Map029.json   734
data/Map095.json   606
data/Map046.json   603
data/Map012.json   593
data/Map009.json   591
```

Ces chiffres sont un point de contrôle, pas un objectif à atteindre en remplissant aveuglément les cases.
