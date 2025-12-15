# Cahier des charges – Projet Dev II

## 1. Contexte et définition du problème
*Décrire le client ou l'utilisateur, son activité, le problème à résoudre et l'environnement du projet.*

Le client, Mr Antoine Stationneur, est un gérant de parking qui travail seul et aimerait informatiser la gestion de son parking pour simplifier l'enregistrement des clients lors de leur arrivée et départ du parking. Il a l'habitude de travailler sur papier mais ce système devient compliqué pour lui car l'utilisation du papier peut entrainer des problèmes sur l'historique des clients ou bien les papiers qui se collent l'un sur l'autre à cause du temps.

## 2. Objectifs du projet
*Lister les objectifs principaux et secondaires, ainsi que les bénéfices attendus.*

(remarque de prof, détailler le but de ce projet et dans quelle situation)

L'objectif de ce projet s'est de simplifier l'enregistrement des clients du parking. Car les travailleurs travaillent sur papier qui cause plusieurs problèmes comme l'historique(souvent des difficultés à retrouver les plaques), les temps pluvieux (les papiers collés et le bic qui ne fonctionne pas).

-Les objectifs principaux de ce projet est de faire un système qui enregistre la plaque des voitures qui vont dans le parking, chronométrer le temps de stationnement, payer selon le temps de stationnement et un système pour les abonnements.

-Les objectifs secondaires sont les demandes en plus par le client comme prévenir les conducteurs quand le parking est complet, avoir les données des abonnés pour les contacter en cas de soucis et montrer les places spéciaux (pour voitures électriques ou des pesonnes handicapées).  

## 3. Périmètre et limites
*Préciser ce qui est inclus et exclu du projet, ainsi que les utilisateurs concernés.*

Il faut uniquement gérer les places des clients et pas des employés. Le client voudrai juste un system très simple qui n'a pas besoin de réseau, quelque chose comme excel. 

## 4. Fonctionnalités attendues
*Lister les fonctions principales (obligatoires) et secondaires (optionnelles).  
Pour chaque fonction, décrire brièvement l'utilisateur concerné et le résultat attendu.  
Si pertinent, des maquettes peuvent aider.*

(remarque de prof : dire quelles sont les fonctions utiliser et donner les détails de ce qu'ils font)

Encodage des voitures des clients avec leur plaque. (visible sur la page et encodée sur la base de donnée)
Encodage des voitures des abonnés avec leur plaque et leur nom, prénom et contact
Savoir combien et quel place handicapée, d'abonné et électique sont-prises

Dans ce projet nous trouverons des fonctionnalités :

-Gérer l'entrée et la sortie de la voiture. Lors de l'entrée la plaque de la voiture sera enregistrer, vérifie de quel type de voiture entre et lors de la sortie la voiture reçoit un montant pour le paiement.

-Gérer les abonnés. Lorsque une personne demande d'être un abonné du parking, elle devra remplir le formulaire de donnés personnel dont le nom, prénom, mail et plaque de voiture. Une place sera réservé pour l'abonné et lors de son entré dans le parking, l'abonné n'a pas besoin de payer car il a déjà payer (normalement) lors du demande d'abonnement.

-Gérer le paiement. Lorsqu'une voiture voudrait quitter le parking, le système calcule l'horaire de l'entré et de la sortie pour avoir le tarif qu'il faut payer(1 euro/h).

-Gérer les places de parking. Quand le parking est complet, les voitures qui voudront rentrer devra attendre ou repartir en attendant qu'une voiture de libère. Le système notera aussi de quel type de voiture est entrée.

-Il aura une interface simple pour pouvoir choisir.


## 5. Contraintes techniques et autres
*Spécifier le langage (ex. Python ≥ 3.10), les outils imposés, les performances attendues,  
et les contraintes de temps, budget ou maintenance.*

(remarque de prof : détailler la contrainte de ce projet. Et d'ajouter une petite recherche pour voir si dans un vrai demande, est-ce que le budget est assez pour 4 personnes selon l'heures de travail)

(Nous utiliserons du Python 3.14 avec une base de donnée MYSQL mariaDB.)

Suite à la demande du client, l'interface doit être très simple qui n'a pas besoin d'utilisation de réseau(un système similaire à Excel) *"Je clique, je note et c'est enregistré"*. Le système sert juste d'enregistrer les plaques des voitures (sauf pour les abonné où les données personnelle comme le nom, prénom, moyen de les contacter seront demandées). Le client demande que l'historique peut être retrouver facilement pour voir quand la voiture est rentré puis parti et combien elle a dû payer.

Le budget est entre 5 000 et 6 000 euros et il faut que ce soit fini pour la saison d'été.
le mvp doit être viable pour dans deux mois et le projet testable dans 4 mois.
(ajouter peut-être est ce que c'est assez, à faire des recherche)

Suite à des recherches, un développeur indépendant junior peut avoir 300-400€ par jour. Un développeur travail en moyenne +- 7-8h par jour (+-50h par semaine). Le client nous donne 5000-6000€, ceux qui fait 1500€ par personne pour les 4 mois de deadline, ceux qui fait un peu trop peu pour des développeur junior indépendant. Mais ceux budget varie aussi avec le temps de travail réel des développeur, si chaque membre du groupe à travailler de 15-30h pour le projet, ça fait 50-100€ par personne(budget assez et raisonnable). Si le travail pour ce projet dépasse les 30h, alors le prix sera en dessous de la moyenne.

## 6. Données, stockage et intégration (pas besoin pour l'instant)
*Décrire les types de données, formats (CSV, JSON, base de données) et éventuelles intégrations externes.*

On récupère les voitures dans un fichier json.

## 7. Livrables et échéances
*Lister les livrables attendus (code, documentation, rapport, démo) et les jalons du projet.*
Mvp pour dans deux mois (Janvier)
Demo dans 4 mois (Mars)

## 8. Critères de validation / acceptation
*Préciser les critères permettant de juger le projet terminé et conforme.  
Exemples : rapidité, clarté, exactitude des résultats, conformité aux besoins.*

(remarque de prof : mettre des différents situation et dire que ce passe-t-il dans ce cas)

Encodage simple sur une page sans devoir se connceter sur un réseau

### Situation
La voiture vienne au parking, sa plaque est enregistrer sur le system. Quand la voiture parte, le montant est calculer et la personne paie au moment où elle sort.

La voiture vienne au parking, la voiture n'est pas accepté car le parking est complet alors il doit attendre ou repart en attendant une place si libère.

Une voiture d'abonné vient, entre dans le parking. Trouve la place réservé pour lui et repart quand elle veut.

La voiture vienne au parking, sa plaque est enregistrer sur le system. La voiture est toujours au parking après 24h alors le client est averti pour repartir.

## 9. Ressources et responsabilités
*Indiquer qui fait quoi, quels outils sont utilisés et les ressources disponibles (temps, matériel, etc.).*

Les 4 membres du groupe ont tous travailler dans chaque partie :

-Chaque membre a eu une partie du code à faire. 

-Cyril et Jiale sont primaire dans le wiki, le review est fait par Gaylor et Timothy.

-Les Epics et les US sont fait par Cyril et Gaylor. Par après, Jiale a fait un changement d'Epic et de quelques US.

-Tous les membres sont des reviewers de code fait par les autres.

-Réunion pour vérifier si le code est-il fonctionnel.

## 10. Annexes
*Ajouter ici les maquettes, diagrammes, schémas, ou tout document complémentaire utile.*

### Schéma UML

<img width="863" height="686" alt="Screenshot_11" src="https://github.com/user-attachments/assets/9f4cd9ea-b357-46b3-9182-1ae0ca56fc7d" />

La classe parking permet de gérer tous les aspects du parking, gestion des emplacements ainsi que la sortie des véhicules.
Dans ses méthodes la classe parking gère les instances de véhicule et de subscriber.

Héritage Subscriber(Vehicule) --> Dans le cadre de notre programme, un abonné est géré comme un vehicule avec un "type_vehicule" spécifique : "abonné", de plus il contient des attributs supplémentaires (nom, prénom, téléphone...)


