### Description détaillée

| Nom | Validate an instrument |
| --- | ---------------------- |
| Résumé | L’administrateur souhaite supprimer un instrument |
| Acteurs | Admin |
| Préconditions | L’acteur doit être connecté (voir UC « Se connecter »). |
| Postconditions | L’instrument est disponible pour l’ensemble des Jammers. |

**Scénario nominal**
1.	Le système affiche la page de gestion des instruments.
2.	L’acteur recherche un instrument (voir UC « Rechercher un instrument » parmi ceux proposés par un Jammer et en attente de validation.
3.	Le système affiche la fiche de l’instrument.
4.	L’acteur vérifie que les samples sont conformes et valide l’instrument
5.	Le système enregistre la validation l’instrument.

**Scénarios alternatifs**     
5a. L’acteur estime que l’instrument n’est pas en conformité (copyright, …). L’instrument est invalidé et le Jammer responsable est notifié de la décision.

