### Description détaillée

| Nom | Create an account |
| --- | ----------------- |
| Résumé | Un internaute désire un compte dans l’application JAMS. |
| Acteurs | User|
| Préconditions | Aucunes |
| Postconditions | L’acteur est enregistré dans l’application. |

**Scénario nominal**   
1.	Le système demande à l’acteur d’entrer un email valide.   
2.	L’acteur fournit un email.   
3.	Le système vérifie la validité de l’adresse mail.   
4.	Le système envoie un email à l’acteur.   
5.	L’acteur utilise l’URL contenu dans l’email pour confirmer sa demande d’enregistrement.   
6.	Le système demande à l’acteur d’entrer l’email précédemment utilisé ainsi qu’un mot de passe valide.   
7.	Le système vérifie la validité des informations.   
8.	Le système connecte l’acteur à l’application.   

**Scénarios alternatifs**  
5a. L’acteur n’a pas reçu l’email. L’acteur demande au système de lui renvoyer l’email. Reprise au point 4.

**Exceptions**   
3a. L’email fourni n’est pas valide. Le système demande à nouveau à l’acteur d’entrer un email. Reprise au point 1.    
8a. L’email fourni n’est pas celui qui a servi à l’enregistrement. Le système redirige l’acteur vers le formulaire initial d’email. Reprise au point 1.    
8b. Le mot de passe n’est pas valide. Le système demande à l’acteur d’entrer le mot de passe à nouveau. Reprise au point 6.


***

### Diagramme d'activité

![Create an account UC](https://github.com/lighting-perspectives/jams-lite/blob/gh-pages/docs/CreateAccount.png)
