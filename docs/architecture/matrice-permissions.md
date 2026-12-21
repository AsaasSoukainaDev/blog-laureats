# Matrice des permissions

Cette matrice est une proposition dérivée du cahier des charges. Les Policies Laravel devront appliquer les permissions côté serveur; l'affichage conditionnel dans l'interface ne suffit pas.

| Ressource ou action | Visiteur | Participant | Intervenant | Administrateur |
|---|---|---|---|---|
| Consulter les sessions publiques | Oui | Oui | Oui | Oui |
| Rechercher et filtrer le catalogue | Oui | Oui | Oui | Oui |
| Créer un compte participant | Oui | Non applicable | Non | Gérer les comptes selon la règle à valider |
| Consulter/modifier son propre profil | Non | Oui | Oui | Oui |
| Consulter ses inscriptions | Non | Oui, les siennes | Non | Oui, toutes |
| S'inscrire/annuler | Non | Oui, si les règles de session le permettent | Non | Suivi/gestion à préciser |
| Voir le lien de réunion | Non inscrit : non | Selon l'état d'inscription et la fenêtre à définir | Pour ses sessions | Selon la règle d'administration |
| Voir les inscrits d'une session | Non | Non | Oui, pour ses sessions | Oui |
| Démarrer/clôturer une session | Non | Non | Oui, ses sessions | Oui, gestion globale à confirmer |
| Gérer thèmes | Non | Non | Non | Oui |
| Gérer sessions et intervenants | Non | Non | Non | Oui |
| Gérer participants et inscriptions | Non | Non | Non | Oui |
| Consulter statistiques globales | Non | Non | Non | Oui |

## Règles d'implémentation

- Associer les routes et contrôleurs aux Policies appropriées.
- Vérifier l'identité de l'utilisateur et la propriété de la session sur chaque action d'intervenant.
- Filtrer côté serveur les inscriptions et profils retournés au participant.
- Tester explicitement les refus d'accès (403) et les ressources invisibles (404 si cette politique est choisie).
- Ne pas considérer le rôle envoyé par le navigateur comme fiable.

## Décisions à valider

- Les visiteurs peuvent-ils voir les sessions complètes et terminées ?
- L'administrateur peut-il effectuer les opérations d'intervenant ?
- Un administrateur peut-il promouvoir ou supprimer un autre administrateur ?
- Quelles restrictions déterminent l'accès au lien de connexion ?