## Présentation

### Présentation du projet

**JAMS** (Just Another Music Studio) est une application web qui permet de composer de la musique en ligne et de la partager entre amis.

L’utilisateur désireux de profiter des fonctionnalités de **JAMS** doit s’enregistrer dans l’application, il devient alors un _Jammer_.
Dans son studio, l'environnement de création musicale, le Jammer gère ses _sessions_ qui sont autant de compositions musicales. Il a la possibilité de les créer, les supprimer, les modifier.

#### Session

Un _session_ est une structure comprenant une collection d’_instruments_, le _Jammer_ les choisit parmi une liste. Il a la possibilité d’en ajouter des nouveaux.  
La _session_ possède aussi un type musical (rock, pop, reggae, electronica, …), ainsi qu’un tempo.

Le fonctionnement de la _session_ est similaire à celui d’un séquenceur. Quand un _Jammer_ choisit un nouvel _instrument_ pour sa _session_, une nouvelle piste sonore (_track_) correspondant à l’_instrument_ est ajoutée à la _session_. Dans la _track_, le _Jammer_ a alors la possibilité de jouer de son _instrument_ en posant des événements (_trackEvent_) sur la grille temporelle de la _session_ comme on ajoute des notes sur une portée. 

La _session_ comprend un ensemble de commandes de transport (play, stop, rewind, …). La lecture est cyclique, la grille temporelle correspond à un ensemble de 16 doubles croches (c’est-à-dire 4 noires) qui est répété à l’infini avant que la commande stop ne soit déclenchée.  
Le _Jammer_ dispose de 4 registres permettant de stocker différents ensembles de notes permettant l’enchaînement des motifs.  
Pour rendre dynamique la lecture, le _Jammer_ a la possibilité d’automatiser des traitements sonores (reverb ,chorus, delay, …) sur les _instruments_.

#### Live session

Pour augmenter d’avantage son expérience de création musicale, le _Jammer_ peut inviter des membres à jammer avec lui en partageant une _session_. La _session_ devient une _session live_.  
Le _Jammer_ invité a alors accès à cette _session live_, il peut y ajouter de nouveaux instruments et participer ainsi à la composition musicale.  
Un espace de discussion disponible dans la _session_ permet aux _Jammers_ participants de communiquer entre eux. Les commandes de transport deviennent communes et la lecture se fait synchrone pour tous les participants.

#### TrackEvent

Un _trackEvent_ possède comme propriétés la note de musique associée et la durée relative au tempo (en fraction de noires).

#### Instrument

Un _instrument_ est une structure comprenant un ensemble d’échantillons sonores (_samples_) mappés chacun sur une gamme de notes. Ainsi quand le _Jammer_ pose un évènement sonore (_trackEvent_) sur la grille, cela déclenche la lecture de l’échantillon correspondant.
En standard le _Jammer_ a à sa disposition une liste d’instruments prédéfinis. Mais il peut en proposer d’autres. L’administrateur de l’application vérifie alors la bonne conformité de l’_instrument_ avant de le valider.

#### Public Session

Le _Jammer_ peut partager une composition musicale avec le monde en la déclarant publique.   
Dès lors la _session_ est accessible en lecture seule par n’importe quel internaute anonyme qui peut utiliser les commandes de transport.



### Situation actuelle

Il existe des applications web de type séquenceurs en ligne (https://onlinesequencer.net/) mais la plus-value de l’application est la possibilité d’interaction avec la _session live_.


### Contraintes

Les contraintes sont d’ordre technique, lors d’une _session live_ les communications entre _Jammers_ doivent pouvoir s’effectuer de manière bilatérale que ce soit l’espace de discussion ou la lecture synchrone. Une solution technique de type WebSocket s’impose.


***

## Acteurs

![Actors](https://github.com/lighting-perspectives/jams-lite/blob/master/docs/Actors.png)

| Acteur | Rôle |
| ------ | ---- |
| GenericUser | Représente un internaute anonyme. Il peut effectuer des recherches parmi les _sessions_ déclarées publiques. |
| User | Représente un utilisateur anonyme désireux de s’enregistrer dans l’application JAMS. |
| Jammer | Représente un utilisateur connecté à l’application JAMS. |
| Admin | Représente un administrateur de l’application JAMS. |


## Cas d'utilisation

![Use case](https://github.com/lighting-perspectives/jams-lite/blob/master/docs/System%20Use%20Case%20View.png)

### Créer un compte

**Nom** Create an account   
**Résumé** Un internaute désire un compte dans l’application JAMS.   
**Acteurs** User    
**Préconditions** Aucunes      
**Scénario nominal**     
1. Le système demande à l’acteur d’entrer un email valide.
2. L’acteur fournit un email.
3. Le système vérifie la validité de l’adresse mail.
4. Le système envoie un email à l’acteur.
5. L’acteur utilise l’URL contenu dans l’email pour confirmer sa demande d’enregistrement.
6. Le système demande à l’acteur d’entrer l’email précédemment utilisé ainsi qu’un mot de passe valide.
7. Le système vérifie la validité des informations.
8. Le système connecte l’acteur à l’application.   
 
**Scénarios alternatifs**    
5a. L’acteur n’a pas reçu l’email. L’acteur demande au système de lui renvoyer l’email. Reprise au point 4.    
**Exceptions**   
3a. L’email fourni n’est pas valide. Le système demande à nouveau à l’acteur d’entrer un email. Reprise au point 1.   
8a. L’email fourni n’est pas celui qui a servi à l’enregistrement. Le système redirige l’acteur vers le formulaire initial d’email. Reprise au point 1.   
8b. Le mot de passe n’est pas valide. Le système demande à l’acteur d’entrer le mot de passe à nouveau. Reprise au point 6.     
**Postconditions** L’acteur est enregistré dans l’application.

