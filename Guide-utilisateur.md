# Guide utilisateur - GIFT CLI

Ce guide vous accompagne dans l'utilisation de l'utilitaire en ligne de commande pour la gestion de vos examens au format GIFT.

## 1. Installation
Pour utiliser l'outil, assurez-vous d'avoir **Node.js (v16+)** installé.
1. Clonez le dépôt.
2. Installez les dépendances : `npm install`.
3. Vérifiez le fonctionnement : `node caporalCli.js --help`.

## 2. Fonctions principales
L'outil s'utilise via des commandes simples dans votre terminal :

* **Rechercher une question :** Utilisez des mots-clés pour trouver des questions dans la banque.
    `node caporalCli.js search "mot-clé"`.
* **Visualiser une question :** Affichez les détails (titre, énoncé, réponses) d'une question précise par son ID.
    `node caporalCli.js display <id>`.
* **Simuler un examen :** Testez un fichier d'examen existant. Le logiciel affichera les questions une par une et vous donnera un bilan final (score et corrections).
    `node caporalCli.js simulateExamFromFile <fichier.gift>`.
* **Créer votre fiche contact :** Générez votre fichier d'enseignant au format VCard via un formulaire interactif.
    `node caporalCli.js createVCard`.

## 3. Création d'un examen
Le logiciel permet de sélectionner entre 15 et 20 questions pour générer un fichier GIFT conforme aux normes du SRYEM.
* L'outil vérifie automatiquement que vous ne sélectionnez pas de doublons.
* [cite_start]Si le quota de 15-20 questions n'est pas respecté, la génération est bloquée pour garantir la conformité[cite: 50].