# Guide développeurs

Ce guide documente l'architecture actuelle du projet et les étapes nécessaires à sa finalisation.

## 1. Organisation du programme
Le projet est structuré comme suit :
* **`caporalCli.js`** : Point d'entrée principal utilisant le framework Caporal.js pour l'interface CLI.
* **`Question.js`** : Modèle de données simplifié représentant une question (ID, titre, type, énoncé, réponses).
* **`src/services/`** : Contient la logique métier (sélection, simulation, génération VCard).
* **`spec/`** : Tests unitaires réalisés avec **Jasmine**.

## 2. État actuel et Limitations
> **Note critique :** Suite à des difficultés techniques, le parseur automatique de fichiers GIFT n'est pas encore pleinement intégré. Actuellement, le système utilise des données de test simulées (`fakeParse`) pour démontrer les fonctionnalités de recherche et d'affichage.

## 3. Pistes d'évolution à moyen terme
Pour rendre l'outil totalement opérationnel, les axes de développement suivants sont prioritaires :
1.  **Réparation du Parser GIFT :** Implémentation de la grammaire ABNF pour supporter tous les types de questions (notamment les "mots manquants").
2.  **Persistance des données :** Implémenter une véritable base de données ou un système d'indexation robuste pour remplacer les données "fake".
3.  **Comparaison de profils :** Finaliser l'outil de comparaison statistique entre un examen et la moyenne nationale.
4.  **Exportation :** Ajouter des formats d'export comme le PDF pour les versions papier des examens.