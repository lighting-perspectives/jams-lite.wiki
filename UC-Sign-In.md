### Description détaillée

| Nom | Sign in |
| --- | ------- |
| Résumé | Un internaute désire se connecter à l’application. |
| Acteurs | User |
| Préconditions | L’acteur doit posséder un compte dans l’application. |
| Postconditions | L’acteur est identifié. |

**Scénario nominal**
1.	Le système demande à l’acteur d’entrer un identifiant et un mot de passe.  
2.	L’acteur fournit son identifiant et son mot de passe.  
3.	Le système valide l’identifiant et le mot de passe  
4.	Le système affiche le Studio de l’acteur. L’acteur est connecté au système

**Exceptions**   
3a.  L’identifiant et/ou le mot de passe sont invalides. Le système demande l’identifiant et le mot de passe à nouveau. Reprise au point 2.


***

### Diagramme d'activité

![Sign in UC](https://github.com/lighting-perspectives/jams-lite/blob/gh-pages/docs/SignIn.png)