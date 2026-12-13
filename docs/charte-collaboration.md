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
