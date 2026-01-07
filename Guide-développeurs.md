# Guide développeurs

Ce guide documente l'architecture actuelle du projet et les étapes nécessaires à sa finalisation.

## Organisation du programme
Le programme s'articule autour d'un **CLI Node.js** qui orchestre les commandes et d'une **couche métier modulaire**.

### Structure des fichiers
* **`caporalCli.js`** : Point d'entrée utilisant le framework Caporal.js.
* **`GIFTParser.js`** : Module d'analyse syntaxique des fichiers GIFT.
* **`GiftGenerator.js`** : Service de génération des fichiers d'examen.
* **`selectionner.js`** : Logique de sélection avec validations réglementaires (15-20 questions).
* **`SimulateExam.js`** : Moteur de simulation interactive.
* **`Question.js`** : Modèle de données de l'objet Question.
* **`spec/`** : Suite de tests unitaires avec **Jasmine**.
* **`SujetB_data/`** : Répertoire de stockage des questions de la banque nationale.

## Pistes d'évolution à moyen terme

### 1. Fiabilisation du Parsing (Priorité Haute)
* **Transition vers un Parser Réel** : Remplacer l'implémentation actuelle basée sur `fakeParser` par un moteur d'analyse syntaxique complet pour les fonctions qui l'utilisent encore.
* **Support de la grammaire GIFT** : Étendre le support de la grammaire ABNF pour traiter l'intégralité des types de questions (notamment les formats complexes comme les "mots manquants" ou les appariements).
* **Gestion des erreurs** : Implémenter des messages d'erreur cohérents et localisés pour guider l'utilisateur en cas de fichier GIFT mal formé.

### 2. Performance et Fiabilité
* **Parsing robuste** : Étendre le support des types GIFT et fiabiliser les messages d'erreur lors de l'analyse syntaxique.
* **Persistance** : Ajouter une couche d'indexation pour accélérer les recherches sur de gros volumes de données.
