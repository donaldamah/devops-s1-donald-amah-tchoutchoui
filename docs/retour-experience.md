# Retour d'expérience — Activité 1.2 : Git collaboratif

## Difficulté rencontrée

La principale difficulté n'a pas été technique au sens des commandes Git, mais liée à l'accès au dépôt distant. Au moment de publier mon travail sur GitHub, j'ai dû m'authentifier avec la double authentification (2FA), que je ne maîtrise pas encore bien. Une fois connecté, GitHub m'a également demandé de revoir ma politique de double authentification.

## Méthode de résolution

Pour avancer, je me suis connecté à l'aide d'une application d'authentification, ce qui m'a permis de réaliser le push de la branche main puis de la branche feature/charte-collaboration. J'ai noté le point de vigilance soulevé par GitHub : je dois compléter la configuration de ma 2FA (méthode de secours, codes de récupération) afin de ne pas perdre l'accès à mes dépôts. Cette expérience montre que la sécurité des accès fait partie intégrante d'une chaîne DevOps, au même titre que le code.

## Pratique DevOps retenue

Je retiens la logique de développement et de déploiement en continu : chaque changement passe par une branche dédiée, des commits atomiques, une Pull Request relue, puis une fusion contrôlée dans main et une publication immédiate. Le clone de vérification confirme que le dépôt distant reste la source de vérité. Cette chaîne branche → revue → fusion est la base sur laquelle viendront s'ajouter les pipelines d'intégration et de déploiement continus des prochaines semaines.
