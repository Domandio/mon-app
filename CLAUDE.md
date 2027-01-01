- Projet :
Application Android de planification des repas de la semaine. Le besoin est décrit dans SPEC.md : le lire avant toute tâche.

- Utilisateur :
Je ne sais pas coder. Réponds en français, sans jargon. Après chaque tâche, dis ce qui a changé et comment le tester à la main.

- Choix techniques :
React Native avec Expo et TypeScript.
Données stockées sur le téléphone, fonctionnement hors connexion.
Garder l'application exécutable en version web pour les tests Playwright.

- Méthode :
Avant de coder une fonctionnalité, poser les questions sur les points ambigus.
Une fonctionnalité à la fois.
Ne rien ajouter qui ne figure pas dans SPEC.md sans mon accord.
Mettre SPEC.md à jour quand une décision est prise.

- Git :
Gérer seul les branches, commits, pull requests et fusions.
Une branche par tâche, jamais de commit direct sur main.
Fusionner uniquement si la CI réussit, puis supprimer la branche.

- Tests :
Écrire des tests pour chaque fonctionnalité.
Vérifier l'interface avec Playwright.
La CI GitHub Actions comporte un job nommé "test".
Ne jamais supprimer ni affaiblir un test pour le faire passer.
Ne jamais annoncer "terminé" sans montrer le résultat des tests.
