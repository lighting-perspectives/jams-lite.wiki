### Description détaillée

| Nom | Search for sessions |
| --- | ------------------- |
| Résumé | Un internaute désire trouver une session précise dans l’ensemble des sessions de l’application. Il désire également chercher des sessions avec des critères variés. GenericUser accède à toutes les Sessions en lecture seule, en plus le Jammer accède à ses propres Sessions avec la possibilité de les mettre à jour. |
| Acteurs | GenericUser (internaute anonyme ou connecté) |
| Préconditions | En tant que l’acteur doit être connecté (voir UC « Se connecter »). |
| Postconditions | L’acteur a trouvé la session précise qu’il cherchait, ou une session qui l’intéresse voire plusieurs. |

**Scénario nominal**
1.	L’acteur lance une recherche à partir d’ensemble de critères : session publique ou non, un identifiant de Jammer propriétaire, un type, une plage de tempo, …   
2.	Le système affiche une page de résultat. Les sessions sont triées par date de création, le plus récent en premier.   
3.	L’acteur sélectionne une session.   
4.	Le système présente une fiche détaillée de la Session comprenant les instruments présents et la possibilité de lire la Session.

**Scénarios alternatifs**   
2a. Le système n’a trouvé aucune session correspondante à la recherche. Le système signale l’échec et propose une nouvelle recherche. Reprise à l’étape 1.   
3a. L’acteur n’est pas intéressé par le résultat de la recherche. L’acteur revient à l’étape 1 pour lancer une nouvelle recherche.
