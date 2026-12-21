# Product Backlog initial — Plateforme de gestion de webinaires

## 1. Règles du backlog

Ce backlog traduit le prompt produit en propositions de User Stories. Il suit INVEST, la priorisation MoSCoW et les estimations relatives Fibonacci (1, 2, 3, 5, 8). Les priorités, estimations, critères et capacités de l'équipe sont à valider avec le Product Owner.

## 2. Epics

1. **Découverte publique :** catalogue, recherche, filtres et détails des sessions.
2. **Comptes et accès :** création de compte, authentification, profils et permissions par rôle.
3. **Gestion des webinaires :** thèmes, sessions, intervenants et suivi de programmation.
4. **Inscriptions :** réservation, annulation, capacité et accès au lien de session.
5. **Pilotage :** espaces de travail et indicateurs pour les rôles.

## 3. User Stories proposées

### Must Have — Indispensable

| ID | User Story | Critères d'acceptation résumés | Epic | Points |
|---|---|---|---|---:|
| US-01 | En tant que visiteur, je veux consulter les sessions publiées afin de découvrir les webinaires à venir. | Seules les sessions visibles au public sont listées; chaque ligne affiche titre, thème, date et statut. | Découverte publique | 3 |
| US-02 | En tant que visiteur, je veux rechercher et filtrer par thème afin de trouver une session pertinente. | La recherche et le filtre actualisent les résultats; un état vide est affiché si aucun résultat ne correspond. | Découverte publique | 3 |
| US-03 | En tant que visiteur, je veux consulter le détail d'une session afin de décider si elle m'intéresse. | Le détail présente description, thème, intervenant, date, durée, capacité/disponibilité et statut. | Découverte publique | 2 |
| US-04 | En tant que visiteur, je veux créer un compte participant afin de pouvoir m'inscrire aux sessions. | Le compte est validé et créé avec le rôle participant; les données sensibles ne sont pas exposées. | Comptes et accès | 5 |
| US-05 | En tant qu'utilisateur, je veux me connecter et me déconnecter afin d'accéder à mon espace autorisé. | L'accès nécessite des identifiants valides; les routes et écrans sont protégés selon le rôle. | Comptes et accès | 5 |
| US-06 | En tant qu'administrateur, je veux créer et gérer les thèmes afin de classer les sessions. | CRUD disponible; les validations sont affichées et les suppressions préservent l'intégrité des sessions liées. | Gestion des webinaires | 3 |
| US-07 | En tant qu'administrateur, je veux créer et gérer les profils d'intervenants afin de les affecter aux sessions. | Un intervenant est associé à un compte; ses informations apparaissent sur ses sessions publiques. | Gestion des webinaires | 5 |
| US-08 | En tant qu'administrateur, je veux créer et gérer les sessions afin de programmer les webinaires. | Une session contient titre, description, thème, intervenant, date, durée, lien, capacité et état validés. | Gestion des webinaires | 5 |
| US-09 | En tant qu'administrateur, je veux gérer les participants et leurs inscriptions afin d'assurer le suivi de la plateforme. | La liste permet de retrouver un participant et ses inscriptions; chaque action est réservée à l'administrateur. | Gestion des webinaires | 5 |
| US-10 | En tant que participant, je veux m'inscrire à une session disponible afin de réserver ma place. | Une inscription active unique est créée; une session terminée, complète ou déjà réservée refuse le doublon; la capacité n'est jamais dépassée, y compris lors de demandes concurrentes. | Inscriptions | 8 |
| US-11 | En tant que participant, je veux annuler mon inscription afin de libérer ma place si je ne peux plus venir. | Seule sa propre inscription annulable peut être annulée; la place redevient disponible selon la règle validée. | Inscriptions | 3 |
| US-12 | En tant que participant inscrit, je veux rejoindre la session afin d'assister au webinaire. | Le lien est proposé au participant autorisé au moment défini par la règle d'accès; les visiteurs non inscrits ne reçoivent pas l'accès privé. | Inscriptions | 3 |
| US-13 | En tant qu'intervenant, je veux consulter mes sessions et leurs inscrits afin de préparer leur animation. | Seules ses sessions et les inscriptions correspondantes sont accessibles. | Gestion des webinaires | 3 |
| US-14 | En tant qu'intervenant, je veux démarrer et clôturer ma session afin d'en refléter le déroulement. | Il ne peut modifier que ses sessions; seules les transitions autorisées sont acceptées; une session terminée n'accepte plus d'inscription. | Gestion des webinaires | 5 |
| US-15 | En tant qu'utilisateur, je veux consulter et modifier mon profil afin de maintenir mes informations à jour. | Un utilisateur ne modifie que son profil; les champs validés sont enregistrés sans changer son rôle. | Comptes et accès | 3 |
| US-16 | En tant qu'administrateur, je veux consulter un tableau de bord statistique afin de suivre l'activité de la plateforme. | Les indicateurs affichés sont cohérents avec les données et réservés au rôle administrateur. | Pilotage | 5 |

### Should Have — Important

| ID | User Story | Critères d'acceptation résumés | Epic | Points |
|---|---|---|---|---:|
| US-17 | En tant que participant, je veux consulter l'historique et l'état de mes inscriptions afin de suivre mes réservations. | Seules ses propres inscriptions sont affichées avec session, date et état. | Pilotage | 3 |
| US-18 | En tant qu'intervenant, je veux mettre à jour les informations autorisées de mon profil afin de présenter mon activité. | Les modifications ne touchent ni son rôle ni les profils d'autres utilisateurs. | Comptes et accès | 2 |
| US-19 | En tant qu'administrateur, je veux filtrer les listes de sessions et d'inscriptions afin de retrouver rapidement un enregistrement. | Les filtres préservent les permissions et affichent un état sans résultat. | Pilotage | 3 |

### Could Have — Facultatif

- Notifications par courriel de confirmation, annulation et rappel, après validation du besoin et de l'infrastructure d'envoi.
- Export des listes d'inscrits pour un administrateur ou l'intervenant concerné.

### Won't Have — Non prévu dans le périmètre initial

- Hébergement ou diffusion vidéo en direct par la plateforme.
- Paiement en ligne et application mobile native.

Ces éléments pourront être reconsidérés avec le Product Owner.

## 4. Règles métier transversales

- Chaque rôle est autorisé côté serveur via les Policies; cacher un lien dans l'interface ne suffit pas.
- Un participant ne possède qu'une inscription active par session.
- Les inscriptions actives ne dépassent jamais la capacité maximale.
- Une session terminée refuse les nouvelles inscriptions.
- Un intervenant ne gère que ses propres sessions.
- L'annulation libère une place; le délai d'annulation et la réinscription après annulation restent à définir.

## 5. Questions à trancher avec le Product Owner

- Les visiteurs ne voient-ils que les sessions publiées ? Qui décide de la publication ?
- Le démarrage et la clôture suivent-ils un état précis, et qui peut corriger un état erroné ?
- Quand le lien de connexion devient-il visible pour les inscrits ?
- Quelles statistiques et informations personnelles sont nécessaires ?
- Faut-il confirmer l'inscription par courriel ? Quelle est la politique d'annulation ?

## 6. Validation

Ce backlog initial est une base de discussion, pas un engagement de livraison. Il sera ordonné, estimé et découpé avec le Product Owner avant chaque sprint.