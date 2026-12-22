# TP3 — Mise en place d’une chaîne CI/CD avec GitHub Actions et Render

## 1. Introduction

L’objectif de ce travail pratique est de mettre en place une chaîne d’intégration et de déploiement continus (CI/CD) pour une application web Node.js. Cette chaîne repose sur GitHub Actions pour l’automatisation des vérifications et Render pour l’hébergement et le déploiement de l’application.

## 2. Architecture et réalisation

Le projet utilise un dépôt GitHub permettant de centraliser le code source et de gérer les différentes versions de l’application.

Le workflow GitHub Actions est déclenché automatiquement lors d’un Push sur la branche `main` ou lors de la création d’une Pull Request vers cette branche. Il réalise trois opérations principales :

- Vérification du typage TypeScript (`npm run typecheck`).
- Exécution des tests automatisés (`npm test`).
- Compilation de l’application (`npm run build`).

Une branche principale protégée a été configurée afin de contrôler les modifications avant leur intégration.

Le service Render assure le déploiement de l’application. L’intégration des Pull Request Previews permet également de créer un environnement temporaire pour tester les modifications avant leur fusion dans la branche principale.

## 3. Tests et résultats obtenus

Plusieurs scénarios ont été réalisés :

- Validation du workflow CI avec succès.
- Simulation d'un échec de test afin de vérifier le blocage d'une modification incorrecte.
- Correction du problème et validation des deux tests automatisés.
- Déploiement de l'application sur Render.
- Vérification des endpoints `/api/health` et `/api/version`.
- Création d'une Pull Request avec génération automatique d'un environnement Preview.
- Comparaison de l'environnement Preview avec la production.
- Fusion de la Pull Request et destruction automatique de l'environnement temporaire.

Les tests finaux ont réussi avec deux tests sur deux validés.

## 4. Comparaison avec le TP2

Dans le TP2, le déploiement reposait sur Coolify et un mécanisme de webhook. Cette approche permettait de déclencher le déploiement à partir d'un événement Git.

Dans le TP3, GitHub Actions et Render proposent une chaîne plus structurée : les vérifications automatisées sont exécutées avant l'intégration du code, tandis que Render assure le déploiement et la création d'environnements temporaires.

Cette architecture améliore la traçabilité des modifications, la fiabilité des livraisons et la validation des fonctionnalités avant leur mise en production.

## 5. Difficultés rencontrées

Les principales difficultés concernaient la configuration de l'intégration entre GitHub et Render, l'activation des déploiements automatiques et la gestion des statuts des vérifications CI.

Une autre difficulté a été la simulation volontaire d'un échec de test, suivie de sa correction. Enfin, l'autorisation de l'application GitHub Render a été nécessaire pour activer les Pull Request Previews.

Ces problèmes ont permis de mieux comprendre le fonctionnement des pipelines CI/CD et l'importance des contrôles automatisés.

## 6. Conclusion

Ce TP a permis de mettre en œuvre une chaîne CI/CD fonctionnelle avec GitHub Actions et Render. Les tests automatisés, la protection de la branche principale et les environnements Preview constituent des mécanismes essentiels pour améliorer la qualité et la sécurité du processus de livraison logicielle.

Le travail réalisé démontre l'intérêt de l'automatisation dans un processus DevOps moderne.