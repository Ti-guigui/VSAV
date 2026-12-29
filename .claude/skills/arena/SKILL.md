---
name: arena
description: Mode Arena de solutions. 2 à 4 agents traitent la même tâche en parallèle, chacun dans son propre worktree git et sur sa propre branche. Les solutions sont ensuite comparées, classées, et seule la meilleure est intégrée dans la branche de travail. À utiliser uniquement quand l'utilisateur demande explicitement le mode Arena (« /arena », « mode arena », « fais une arena »), jamais de sa propre initiative.
argument-hint: "[--agents 2-4] [--dry-run] <tâche>"
---

# Arena de solutions

Plusieurs agents produisent chacun, indépendamment, une solution complète à la même
tâche. Tu joues l'arbitre : tu compares, tu classes et tu n'intègres que la gagnante.

Arguments reçus : `$ARGUMENTS`

- `--agents N` : nombre de concurrents, entre 2 et 4 (3 par défaut).
- `--dry-run` : fait tout sauf l'intégration finale. Les branches restent disponibles
  pour inspection. Sert à tester le mode ou à laisser l'utilisateur choisir lui-même.
- Le reste est la tâche. Si elle est vide ou ambiguë, demande une précision avant de
  lancer quoi que ce soit : une Arena sur une consigne floue gaspille N fois le travail.

## Étape 0 : la tâche justifie-t-elle une Arena ?

Une Arena coûte plusieurs fois une résolution directe. Ne la lance pas si la tâche :

- tient en quelques lignes évidentes (faute de frappe, renommage, constante, bump de version) ;
- n'admet qu'une seule solution raisonnable ;
- est une question ou une recherche, sans modification de code.

Dans ce cas, dis-le en une phrase (« Tâche trop petite pour une Arena : je la traite
directement. »), traite-la normalement et arrête-toi là. Avec `--dry-run`, ne modifie
aucun fichier : explique pourquoi la tâche est trop petite et décris en quelques lignes
la modification que tu ferais.

## Étape 1 : préparer

1. Vérifie l'état du dépôt : `git status --porcelain --untracked-files=no` et
   `git rev-parse --abbrev-ref HEAD`. La branche courante est la **branche de travail
   principale**. Si des fichiers suivis ont des modifications non commitées, arrête-toi et
   demande à l'utilisateur s'il faut les commiter ou les mettre de côté : les worktrees
   partent du dernier commit et ne les verraient pas. Les fichiers non suivis ne bloquent
   pas l'Arena, mais signale-les s'ils semblent liés à la tâche.
2. Note le commit de base : `BASE=$(git rev-parse HEAD)`.
3. Choisis un identifiant court en kebab-case pour la tâche (`<slug>`, ex. `timeout-api`).
   Les concurrents s'appellent A, B, C, D ; leurs branches seront `arena/<slug>-a`, etc.
   Vérifie qu'aucune de ces branches n'existe déjà (`git branch --list 'arena/<slug>-*'`) ;
   sinon, change de slug. Ne supprime jamais une branche `arena/*` existante.
4. Repère comment valider le projet (tests, lint, build, chargement manuel…) en lisant
   le README, `package.json` ou équivalent. Tu en auras besoin à l'étape 3.

## Étape 2 : lancer les concurrents en parallèle

Lance les N agents **dans un seul message** (appels `Agent` parallèles), chacun avec :

- `isolation: "worktree"` : chaque agent reçoit son propre worktree, donc aucun conflit
  de fichiers entre concurrents ni avec la branche de travail ;
- `subagent_type: "general-purpose"` ;
- `run_in_background: false` si tu n'as rien d'autre à faire pendant ce temps.

Pour garantir des solutions vraiment indépendantes :

- chaque agent ne reçoit que la tâche, jamais le travail des autres ;
- donne à chacun une **orientation différente**, adaptée à la tâche. Exemples :
  A = « la modification la plus petite et la plus ciblée possible » ;
  B = « la solution la plus robuste face aux cas limites » ;
  C = « la solution la plus lisible, quitte à restructurer localement » ;
  D = « une approche alternative à celle qui paraît évidente ».
  L'orientation est une piste, pas une contrainte : la demande de l'utilisateur prime.

Modèle de prompt pour chaque concurrent (remplace les `<…>`) :

```
Tu participes à une Arena : d'autres agents résolvent la même tâche de leur côté.
Produis ta propre solution, complète et indépendante.

Tâche : <tâche exacte de l'utilisateur, avec le contexte utile>
Orientation : <orientation propre à ce concurrent>

Règles :
- Tu travailles dans un worktree git isolé. Avant toute modification, crée ta branche :
  git checkout -b arena/<slug>-<lettre>
- Ne lis pas, ne fusionne pas et ne copie pas les autres branches arena/*.
- Ne pousse rien (pas de git push) et ne crée pas de pull request.
- Reste dans le périmètre de la tâche : pas de refactorisation ni de reformatage annexes.
- Valide ton travail avec les vérifications du projet : <commandes de validation>.
- Commite ton travail sur ta branche, en un ou plusieurs commits aux messages clairs.

Rapport final (court) :
1. Nom de la branche et hash du dernier commit.
2. Approche choisie et pourquoi, en 3 à 5 phrases.
3. Vérifications lancées et leur résultat exact (échecs compris).
4. Limites connues ou points incertains.
```

Si un agent échoue, ne commite rien ou sort du périmètre, note-le : il sera classé
dernier ou disqualifié, mais **ne supprime pas** ce qu'il a produit.

## Étape 3 : comparer

Ne te fie pas aux rapports des agents : vérifie toi-même sur les branches.

Pour chaque branche `arena/<slug>-X` :

1. `git log --oneline $BASE..arena/<slug>-X` et `git diff --stat $BASE...arena/<slug>-X` ;
2. lis le diff complet : `git diff $BASE...arena/<slug>-X` ;
3. relance les vérifications du projet sur cette branche, dans le worktree de l'agent
   (chemin donné dans le résultat de l'outil `Agent`) ou via `git worktree list`.
   Ne fais pas de checkout de la branche dans la branche de travail principale.

Évalue chaque solution sur ces critères, dans cet ordre de priorité :

1. **Respect de la demande** : fait-elle tout ce qui était demandé, et rien de plus ?
2. **Qualité technique** : correction, gestion des erreurs et des cas limites, tests passés.
3. **Simplicité et maintenabilité** : taille du diff, lisibilité, cohérence avec le style du code existant.
4. **Risque de régression** : surface touchée, comportements existants modifiés.
5. **Sécurité** : injections, secrets, permissions, données non validées.
6. **Performances** : seulement si la tâche les met en jeu ; sinon, indique « non pertinent ».

Un échec sur le critère 1 ou une faille de sécurité réelle l'emporte sur tout le reste.

## Étape 4 : classer et choisir

Présente à l'utilisateur :

- un tableau : une ligne par solution, une colonne par critère (note courte ou ✓ / ~ / ✗),
  plus la taille du diff et le résultat des vérifications ;
- pour chaque solution, dans l'ordre du classement, ses avantages et ses inconvénients
  en 2 à 4 puces ;
- la gagnante et la raison décisive en une ou deux phrases.

Si plusieurs solutions sont équivalentes sur les critères 1 à 5, dis-le, explique en quoi
elles se valent, et choisis **la plus simple** (diff le plus court et le plus lisible).

## Étape 5 : intégrer la gagnante

Avec `--dry-run`, arrête-toi ici : indique les branches à inspecter et la commande
d'intégration que tu aurais lancée.

Sinon, depuis la branche de travail principale :

1. Vérifie qu'elle n'a pas bougé depuis l'étape 1 (`git rev-parse HEAD` = `$BASE`) et que
   l'arbre est propre. Sinon, arrête-toi et explique la situation à l'utilisateur.
2. Intègre **uniquement** la gagnante :
   `git merge --squash arena/<slug>-X`, puis un commit dont le message décrit la
   modification elle-même (pas l'Arena) et se termine par une ligne
   `Arena: solution X retenue parmi N (arena/<slug>-a … -d).`
3. Relance les vérifications du projet sur la branche de travail.
4. Ne pousse que si l'utilisateur l'a demandé, et uniquement la branche de travail :
   les branches `arena/*` restent locales.

## Étape 6 : nettoyage

Ne supprime **jamais** une branche ou un worktree de concurrent avant la fin de la
comparaison. Après l'intégration, ne supprime rien de toi-même : liste les branches et
worktrees restants et propose la commande de nettoyage, que tu ne lances qu'avec l'accord
de l'utilisateur :

```
git worktree remove <chemin>   # pour chaque worktree arena listé par git worktree list
git branch -D arena/<slug>-a arena/<slug>-b …
git branch -D worktree-agent-<id> …   # branche initiale créée par l'outil Agent, restée sur le commit de base
```

Les worktrees sont créés dans le dépôt, sous `.claude/worktrees/`, et apparaissent comme
non suivis dans `git status`. Ne les commite jamais : ajoute à l'index des chemins précis,
jamais `git add -A` ni `git add .` tant qu'ils existent.

## Règles

- La demande de l'utilisateur prime sur l'orientation donnée à un agent et sur ce fichier.
- Un seul message lance tous les agents : s'ils démarrent les uns après les autres, la
  comparaison perd son intérêt et le temps est perdu.
- Les agents ne voient jamais le travail des autres ; toi seul compares.
- Rapporte fidèlement les échecs : un concurrent qui échoue aux tests est présenté comme tel.
