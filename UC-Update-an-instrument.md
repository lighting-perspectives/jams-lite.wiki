### Description détaillée

| Nom | Update an instrument |
| --- | -------------------- |
| Résumé | L’administrateur souhaite mettre un instrument en ajoutant ou supprimant un sample. |
| Acteurs | Admin |
| Préconditions  | L’acteur doit être connecté (voir UC « Se connecter »). L’acteur doit avoir en sa possession un ou plusieurs samples. |
| Postconditions | L’instrument mis à jour est disponible pour l’ensemble des Jammers. |

**Scénario nominal**
1.	Le système affiche la page de gestion des instruments.
2.	L’acteur recherche un instrument (voir UC « Rechercher un instrument ».
3.	Le système affiche la fiche de l’instrument.
4.	Le système affiche la page de mappage des samples.
5.	L’acteur ajoute un sample et détermine une correspondance de notes pour ce sample.
6.	L’acteur soumet l’instrument.
7.	Le système valide les fichiers de sample.
8.	Le système met à jour l’instrument.


**Scénarios alternatifs**  
5a. L’acteur souhaite supprimer un sample. LE système retire le sample de l’instrument. Reprise au point 6.
6a. L’acteur possède un autre sample pour l’instrument. Il ajoute le sample et effectue le mappage de notes comme au point 5. Reprise au point 6.


**Exceptions**   
7a. Les fichiers de sample ne sont pas valides. Le système en informe l’acteur. Reprise au point 5.

