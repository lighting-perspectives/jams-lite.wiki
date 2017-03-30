### Description détaillée

| Nom | Create an instrument |
| --- | -------------------- |
| Résumé | Un Jammer souhaite proposer un nouvel instrument ou l’administrateur souhaite ajouter un nouvel instrument. |
| Acteurs | Jammer |
| Préconditions | L’acteur doit être connecté (voir UC « Se connecter »). L’acteur doit avoir en sa possession un ou plusieurs samples représentant l’instrument. |
| Postconditions | Si l’acteur est un Admin, l’instrument est ajouté et est disponible pour l’ensemble des Jammers. Sinon l’instrument est placé en attente de validation (voir UC « Valider un instrument »). |

**Scénario nominal**
1.	Le système affiche la page de gestion des instruments.
2.	L’acteur demande la création d’un nouvel instrument.
3.	Le système affiche la fiche d’un nouvel instrument.
4.	L’acteur remplit les informations obligatoires (titre, type, …).
5.	L’acteur soumet les informations.
6.	Le système valide les informations.
7.	Le système affiche la page de mappage des samples.
8.	L’acteur ajoute un sample et détermine une correspondance de notes pour ce sample.
9.	L’acteur soumet l’instrument.
10.	Le système valide le fichier de sample.
11.	Le système enregistre l’instrument.

**Scénarios alternatifs**    
9a. L’acteur possède un autre sample pour l’instrument. Il ajoute le sample et effectue le mappage de notes comme au point 8. Reprise au point 9.    
11a. Si l’acteur n’est pas Admin, le système enregistre l’instrument et informe l’acteur que l’instrument doit maintenant être validé par un administrateur.

**Exceptions**   
6a. Les informations ne sont pas valides. Le système en informe l’acteur. Reprise au point 4.   
10a. Le fichier de sample n’est pas valide. Le système en informe l’acteur. Reprise au point 8.   
