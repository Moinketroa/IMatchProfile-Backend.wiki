# Généralités sur les routes

Toutes les routes rafraîchissent le token fournit dans l'entête de la requête (sauf mention contraire).  
Certaines routes auront besoin obligatoirement d'un token car ne sont pas accessibles pour le visiteur.

Le wiki propose une documentation pour chaque route avec le format du payload requis (si la route n'est pas en GET).
Le code de retour associé est précisé avec le format du corps de la réponse.
Un code 204 est possible dans certaines routes.
Il décrit aussi les codes d'erreur possibles avec une brève description. L'erreur est détaillée dans le corps de la réponse.  
Dans tout les cas, un code d'erreur 500 peut être possible.

# Table des routes

## [Candidate](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Candidate)

### GET

Mon profil candidat - [/me](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Candidate#get-me)  
Consulter un candidat - [/{id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Candidate#get-id)  
Consulter les candidats - [/{pagenumber}/{entitiesperpage}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Candidate#get-pagenumberentitiesperpage)  
Rechercher des candidats - [/search/{title}/{pagenumber}/{entitiesperpage}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Candidate#get-searchtitlepagenumberentitiesperpage)  

### POST

Inscription Candidat - [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Candidate#post)

## [Recruiter](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Recruiter)

### GET

Mon profil recruteur - [/me](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Recruiter#get-me)  

### POST

Inscription Recruteur - [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Recruiter#post)

## [Moderator](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Moderator)

### GET

Mon profil modérateur - [/me](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Moderator#get-me)

## [Login](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Login)

### POST

Authentification - [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Login#post)

## [Job](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Job)

### GET

Consulter une offre - [/{id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Job#getid)  
Consulter les offres - [/{pagenumber}/{entitiesperpage}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Job#get-pagenumberentitiesperpage)  
Rechercher une offre - [/search/{title}/{pagenumber}/{entitiesperpage}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Job#get-searchtitlepagenumberentitiesperpage)  
Consulter les offres récentes - [/recent/{pagenumber}/{entitiesperpage}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Job#get-recentpagenumberentitiesperpage)  

### POST

Créer une offre - [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Job#post)

### PUT

Modifier une offre - [/{id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Job#put-id)

## [Media](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Media)

### POST

Ajouter un média à mon compte - [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Media#post)

### DELETE

Supprimer un média à mon compte - [/{id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Media#delete-id)

## [File](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-File)

### GET

Consulter une photo de profil - [/avatar/{filename}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-File#get-avatarfilename)  
Consulter un média de candidat - [/upload/{filename}/{token}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-File#get-uploadfilenametoken)

## [Apply](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Apply)

### POST

Candidater à une offre - [/{jobID}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Routes-Apply#post-jobid) 

 ## [Masters](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Masters)
### POST
Ajouter une compétence - [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Masters#post) 

### DELETE
Supprimer une compétence -[/{skill_id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Masters#delete-job_idskill_id)

## [Needs](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Needs)
### POST
Ajouter une compétence - [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Needs#post)

### DELETE
Supprimer une compétence -[/{job_id}/{skill_id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Needs#delete-job_idskill_id)

## [Trainings](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Trainings)
### POST
Ajouter une formation- [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Trainings#post)

### DELETE 
Supprimer une formation- [/{training_id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Trainings#delete-training_id)

### PUT
Modifier une formation- [/{training_id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Trainings#put-training_id)

## [Matching](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Matching)
### GET

Recuperer les candidats répondant à une offre - [/{job_id}](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Matching#get-job_id) 
### GET

Recuperer les offres correspondant à un candidat - [/](https://github.com/Moinketroa/IMatchProfile-Backend/wiki/Route-Matching#get) 