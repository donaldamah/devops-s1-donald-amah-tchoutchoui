# Charte de collaboration

Cette charte fixe les règles communes de travail sur le dépôt. Elle s'applique à tous les contributeurs.

## 1. Convention de nommage des branches

- `main` : branche stable, toujours livrable. Aucun commit direct : tout passe par une branche et une revue.
- `feature/<sujet-court>` : nouvelle fonctionnalité ou nouveau document (ex. `feature/charte-collaboration`).
- `fix/<sujet-court>` : correction d'une anomalie.
- `docs/<sujet-court>` : modification de documentation seule.
- Noms en minuscules, mots séparés par des tirets, sans accents ni espaces.
- Une branche = un seul sujet ; elle est supprimée après sa fusion.

## 2. Règles de commits

- Commits atomiques : un commit correspond à une seule intention (on peut l'annuler sans casser le reste).
- Message à l'infinitif, explicite, 72 caractères maximum sur la première ligne
  (ex. `Ajouter les critères de revue à la charte`).
- Pas de message vague (`modif`, `update`, `test`).
- Vérifier avec `git status` et `git diff --cached` avant chaque commit.
- Aucun secret (mot de passe, token, clé) ni fichier généré dans un commit ; utiliser `.gitignore`.

## 3. Critères de revue

Une demande de fusion (Pull Request) est acceptée si :

- le changement correspond à un seul sujet, décrit clairement dans la demande ;
- les messages de commits respectent la section 2 ;
- le contenu est lisible et compréhensible par un tiers sans explication orale ;
- aucun secret, fichier temporaire ou donnée personnelle n'est ajouté ;
- la branche est à jour avec `main` et ne présente pas de conflit ;
- au moins un relecteur (pair ou tuteur) a donné son accord.

## 4. Traitement des conflits

1. Mettre à jour sa branche : `git pull origin main` (ou `git pull --rebase origin main`).
2. Lire les zones marquées `<<<<<<<`, `=======`, `>>>>>>>` et identifier les deux versions.
3. En cas de doute sur la bonne version, en discuter avec l'auteur de l'autre modification
   avant de trancher : on ne supprime jamais le travail d'un autre sans accord.
4. Corriger le fichier, puis `git add <fichier>` et `git commit -m "Résoudre le conflit sur <fichier>"`.
5. Revérifier le résultat (`git diff`, relecture) avant de pousser.

## 5. Definition of Done

Une tâche est terminée lorsque :

- le travail est commité sur sa branche avec des messages explicites ;
- la branche est publiée et a fait l'objet d'une revue validée ;
- la branche est fusionnée dans `main` et `main` est publiée sur le dépôt distant ;
- un clone propre du dépôt restitue les fichiers et l'historique attendus ;
- la documentation (README, charte) est à jour ;
- la branche de fonctionnalité est supprimée.
