# Maquettes initiales — Plateforme de gestion de webinaires

**Statut :** structure basse fidélité à discuter avec le Product Owner. Ce document décrit l'organisation des écrans; il ne constitue pas une maquette graphique finale.

## 1. Catalogue public

### Bureau

```text
┌──────────────────────────────────────────────────────────────┐
│ Logo                 Catalogue  Thèmes       Connexion       │
├──────────────────────────────────────────────────────────────┤
│ Webinaires à venir                                           │
│ [Rechercher une session...] [Thème v] [Date v]               │
│                                                              │
│ ┌ Session ───────────────┐  ┌ Session ────────────────────┐  │
│ │ Thème · Date           │  │ Thème · Date                │  │
│ │ Titre et résumé        │  │ Titre et résumé             │  │
│ │ Intervenant · Places   │  │ Intervenant · Places        │  │
│ │ [Voir le détail]       │  │ [Voir le détail]            │  │
│ └────────────────────────┘  └─────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

Sur mobile, les filtres s'empilent au-dessus d'une liste à une colonne; les informations essentielles et l'action de détail restent visibles.

## 2. Détail et inscription

- En-tête : fil d'Ariane, thème et titre de la session.
- Contenu principal : description, date, durée et présentation de l'intervenant.
- Colonne d'action : statut, disponibilité et bouton d'inscription ou état de l'inscription.
- Le lien de réunion n'apparaît qu'aux utilisateurs autorisés, selon la fenêtre d'accès validée.
- Si la session est complète ou terminée, afficher l'état et expliquer pourquoi l'inscription n'est pas disponible.

## 3. Structure commune des espaces authentifiés

```text
┌───────────────┬──────────────────────────────────────────────┐
│ Logo          │ Titre de page            Notifications Profil│
│ Navigation    ├──────────────────────────────────────────────┤
│ selon rôle    │ Contenu : indicateurs, filtres, liste ou      │
│               │ formulaire selon la page active              │
│               │                                              │
└───────────────┴──────────────────────────────────────────────┘
```

Sur mobile, la navigation latérale devient un menu compact. Le rôle courant est affiché dans l'espace de compte; les autorisations restent contrôlées côté serveur.

## 4. Dashboard administrateur

- Résumé des sessions à venir, inscriptions actives, places occupées et sessions terminées.
- Actions rapides : créer une session, ajouter un thème et gérer un intervenant.
- Tableau des prochaines sessions avec filtres par thème, date et statut.
- Liens séparés vers thèmes, intervenants, sessions, participants et inscriptions.
- Les indicateurs et actions rapides exacts restent à confirmer avec le Product Owner.

## 5. Dashboard intervenant

- Liste des sessions qui appartiennent à l'intervenant connecté.
- Informations visibles : thème, horaire, statut, inscriptions/capacité.
- Accès à la liste des participants inscrits.
- Actions démarrer et clôturer visibles uniquement si la transition est permise.

## 6. Dashboard participant

- Prochaines sessions auxquelles le participant est inscrit.
- État des inscriptions et accès au lien quand autorisé.
- Action d'annulation lorsque la règle de délai le permet.
- Historique des sessions passées séparé des inscriptions à venir.

## 7. Formulaire de session (administrateur)

- Titre et description.
- Thème et intervenant sélectionnés parmi les données existantes.
- Date et heure, durée, lien de connexion et capacité maximale.
- Statut ou état de publication selon les transitions définies.
- Validation au niveau du champ et résumé d'erreurs; confirmation avant suppression.

## 8. États d'interface à prévoir

- Chargement, erreur de chargement et liste vide.
- Session complète, terminée ou non encore publiée.
- Inscription créée, déjà existante, annulée ou refusée.
- Accès refusé pour un rôle ou une ressource non autorisée.
- Erreur de validation et succès d'enregistrement.

La palette, la typographie, les composants Preline et les détails visuels seront définis après revue de ces parcours.