### Description détaillée

| Nom | Search for instruments |
| --- | ---------------------- |
| Résumé | Le Jammer (ou l’Admin) souhaite rechercher un instrument. Un Jammer recherche un instrument en vue de l’intégrer à une Session. L’Admin recherche un instrument en vue de le mettre à jour (voir UC « Mettre à jour un instrument »). |
| Acteurs | Jammer |
| Préconditions | L’acteur doit être connecté (voir UC « Se connecter »). |
| Postconditions | L’acteur a trouvé l’instrument précis qu’il cherchait. |

**Scénario nominal**
1.	L’acteur lance une recherche à partir d’ensemble de critères : titre, type …
2.	Le système affiche une page de résultat. 
3.	L’acteur sélectionne un instrument.
4.	Le système présente une fiche détaillée de l’instrument permettant la lecture les différents samples.
Scénarios alternatifs
2a. Le système n’a trouvé aucune session correspondante à la recherche. Le système signale l’échec et propose une nouvelle recherche. Reprise à l’étape 1.
3a. L’acteur n’est pas intéressé par le résultat de la recherche. L’acteur revient à l’étape 1 pour lancer une nouvelle recherche.

