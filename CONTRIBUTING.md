# Conventions de travail

## Cycle d'une tâche

1. Toute tâche commence par une issue (user story, tâche technique, documentation, bug).
2. L'issue est priorisée, estimée et placée dans un sprint dans GitHub Projects.
3. On crée une branche depuis `main` : `feature/<numéro>-<description>`, `fix/<numéro>-<description>` ou `docs/<numéro>-<description>`.
4. On fait des commits courts et réguliers, en suivant la convention ci-dessous.
5. On ouvre une pull request qui contient `Closes #<numéro>` : l'issue sera fermée automatiquement à la fusion.
6. La pull request est relue, puis fusionnée dans `main`. La carte passe en « Terminé ».

## Messages de commit

Format : `<type>: <description à l'impératif, en minuscules>`, suivi si besoin de `(#numéro)`.

| Type | Usage |
| --- | --- |
| feat | Nouvelle fonctionnalité |
| fix | Correction de bug |
| docs | Documentation |
| style | Mise en forme, sans changement de comportement |
| refactor | Restructuration du code, sans changement de comportement |
| test | Ajout ou modification de tests |
| chore | Configuration, outillage |

Exemple : `feat: créer une demande de congés (#58)`

## Priorisation : MoSCoW

| Priorité | Signification |
| --- | --- |
| Must | Indispensable au socle obligatoire (modules 1 à 5, sécurité, tests, documentation) |
| Should | Important, mais l'application fonctionne sans (notifications, tests de bout en bout) |
| Could | Souhaitable si le temps le permet (fonctions optionnelles des modules) |
| Won't | Exclu de cette version (la décision reste tracée) |

## Estimation

Les tâches sont estimées en points de complexité, sur la suite 1, 2, 3, 5, 8. Une tâche estimée à plus de 8 points doit être découpée.

## Sprints et jalons

Les sprints durent deux semaines. Le Sprint 0 (du 7 au 18 décembre 2026) est consacré à la conception. Les jalons regroupent les issues par livrable :

| Jalon | Objectif | Échéance |
| --- | --- | --- |
| Jalon 1 - Conception validée | Modèle de données, diagrammes UML, schémas d'architecture et de déploiement, maquettes | 18/12/2026 |
| Jalon 2 - MVP congés | Un employé se connecte et pose des congés, que son manager puis la RH valident | 12/02/2027 |
| Jalon 3 - Modules complémentaires | Matériel, notes de frais et tableaux de bord fonctionnels et testés | 26/03/2027 |
| Jalon 4 - Application sécurisée et déployée | Aucune faille critique, pages en moins de 3 secondes, préproduction | 09/04/2027 |
| Jalon 5 - Projet livré | Recette exécutée, documentation complète, livrables remis | 30/04/2027 |
| Jalon 6 - Soutenance | Dossier professionnel, support et démonstration | Août 2027 |

## Définition de prêt

Une issue peut entrer dans un sprint si :

- son objectif est compris (format user story pour un besoin utilisateur) ;
- ses critères d'acceptation sont écrits ;
- elle est estimée ;
- ses dépendances sont identifiées.

## Définition de terminé

Une issue est terminée si :

- les critères d'acceptation sont vérifiés ;
- les droits sont contrôlés côté serveur et les données validées côté serveur ;
- les tests passent et la couverture du code métier reste d'au moins 70 % ;
- le lint passe ;
- l'écran est utilisable au clavier, lisible sur mobile et conforme au niveau AA du WCAG 2.1 ;
- la pull request a été relue et fusionnée ;
- la documentation (README, Swagger) est à jour si nécessaire.
