# Architecture logicielle — Laravel MVC

## Vue d'ensemble

L'application suit MVC Laravel, avec des services pour les cas métier, des Form Requests pour la validation et des Policies pour l'autorisation. Les opérations sensibles sont vérifiées côté serveur, quel que soit l'état de l'interface.

```mermaid
flowchart LR
    Browser[Navigateur : Tailwind, Preline, Alpine.js] --> Routes[Routes Web / API]
    Routes --> Auth[Authentification et rôle]
    Auth --> Request[Form Requests]
    Request --> Controller[Controllers]
    Controller --> Policy[Policies]
    Policy --> Service[Services métier]
    Service --> Models[Eloquent Models]
    Models --> DB[(MySQL 8)]
```

## Responsabilités

- **Models :** relations et règles de persistance des utilisateurs, profils, thèmes, sessions et inscriptions.
- **Controllers :** orchestration HTTP et choix de la réponse; pas de règles métier complexes.
- **Services :** inscription, annulation, gestion de capacité et transitions d'état.
- **Form Requests :** validation des données entrantes.
- **Policies :** autorisation selon le rôle, la propriété de la ressource et l'opération demandée.
- **Vues et composants :** interfaces publiques et dashboards par rôle.

## Modèle de données initial

```mermaid
erDiagram
    USER ||--o| SPEAKER_PROFILE : has
    USER ||--o| PARTICIPANT_PROFILE : has
    THEME ||--o{ WEBINAR_SESSION : categorizes
    SPEAKER_PROFILE ||--o{ WEBINAR_SESSION : presents
    WEBINAR_SESSION ||--o{ REGISTRATION : receives
    PARTICIPANT_PROFILE ||--o{ REGISTRATION : makes
```

`WEBINAR_SESSION` désigne l'entité métier Session. Le nom de table `webinar_sessions` évite la confusion avec les sessions HTTP internes de Laravel. Les relations exactes et le choix d'un rôle en colonne ou en table de rôles seront confirmés lors de la conception du schéma.

## Autorisations attendues

- **Visiteur :** lecture des sessions rendues publiques et création de compte.
- **Participant :** lecture des sessions, opérations sur son profil et ses propres inscriptions.
- **Intervenant :** lecture de ses propres sessions, de leurs inscrits et actions autorisées sur leur statut.
- **Administrateur :** accès aux opérations de gestion de la plateforme.

Les Policies doivent appliquer ces règles aux requêtes; les menus et boutons ne sont qu'une aide d'interface.

## Intégrité et concurrence

- Ajouter une contrainte unique sur le couple participant/session pour empêcher les doublons.
- Compter uniquement les inscriptions actives dans la capacité.
- Créer ou réactiver une inscription dans une transaction avec verrouillage/contrôle de capacité afin d'éviter le dépassement concurrent.
- Utiliser des contraintes de clés étrangères pour les thèmes, intervenants, sessions et profils.
- Refuser l'inscription si la session est terminée.

## Décisions à documenter

- Schéma exact des rôles et des profils.
- États d'une session et transitions permises.
- États d'une inscription et règles de réinscription après annulation.
- Routes Web/API et choix d'authentification pour chaque espace.
- Visibilité du lien de réunion avant et pendant l'événement.