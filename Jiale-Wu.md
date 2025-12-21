# Validation individuelle

---

## Nom de l’étudiant
Wu Jiale
---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?* 

Je me suis chargé de compléter et détailler le CDC.

*Les avez-vous relues, complétées et corrigées ?*  

Oui, pendant la vérification de la prof lors du cours de 17/11/25. J'ai relu et corriger certains partie (il aura d'autres changement dans le CDC).
23/11/2025, j'ai amener plusieurs changement et des améliorations dans le CDC. Finalisation du CDC le 1/12/2025

*(Contenu et qualité suffisants.)*

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?* 

La partie Diagramme UML je n'ai pas grandement participer. Nous avons eu un réunion le 15/11/2025 pour y travailler dessus, tout le groupe a collaboré pour l'UML.
Après avoir fait le MVP, le groupe décide de changer l'UML pour que celui-ci soit plus adapter par rapport au code.

*(Contenu et qualité suffisants.)*

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
Pour la partie base OO je me suis chargé de faire la classe Vehicule qui permert de suivre la voiture afin de calculer la durée de stationnement.

*→ Ajouter le lien GitHub correspondant.*

https://github.com/Crocrodile03/Projet_devII/blob/main/vehicule.py

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  

J'ai créer les property et setter dans la class parking des quatres dernier variables (tarif_abonnement, timeout_limit, timeout_subscriber et payment dont payement à été retiré par la suite).

*→ Ajouter le lien GitHub correspondant.*

https://github.com/Crocrodile03/Projet_devII/commit/6f632b50531f02044fbdaa28d84f8e16155e2d53

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  

Dans le code j'ai fait un dictionnaire dans subscriber.p qui sert à stocké les données de voiture pour le fichier json.

*→ Ajouter le lien GitHub correspondant.*

https://github.com/Crocrodile03/Projet_devII/blob/main/subscriber.py

https://github.com/Crocrodile03/Projet_devII/commit/68a6655a44aac200d2b752d2057f15ae9e977689

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  

Pour les exceptions j'ai fait MissingVehiculeError et InvalidTypeError.

*→ Ajouter le lien GitHub correspondant.*
https://github.com/Crocrodile03/Projet_devII/blob/main/exception.py

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  

L'équipe a collaboré ensemble pour faire ceci.

- *expressions régulières*  
- *filtres et maps*  
- *fonctions lambda*  
- *générateurs (hors property)*  
- *décorateurs*  
*→ Ajouter trois liens GitHub correspondant.*

https://github.com/Crocrodile03/Projet_devII/wiki/LAMAND-Cyril#7-s%C3%A9ance-2--avanc%C3%A9

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  

J'ai spécifié les méthodes generer_paiement et calculate_tarif.

https://github.com/Crocrodile03/Projet_devII/blob/main/parking.py

https://github.com/Crocrodile03/Projet_devII/commit/7d6e08303740598ef9621d54147ce33fd4d10336

*Deux tests unitaires pertinents.*  

J'ai fait les premiers tests unitaire dans le fichier vehicule.py et subscriber.py.

*→ Ajouter le lien GitHub correspondant.*

https://github.com/Crocrodile03/Projet_devII/blob/main/test_vehicule.py

https://github.com/Crocrodile03/Projet_devII/blob/main/test_subscriber.py

https://github.com/Crocrodile03/Projet_devII/commit/1ce3461d5b0c1167bc138b8514b676bda7884106

https://github.com/Crocrodile03/Projet_devII/commit/7868bc5a4d6c57ccfdbf49f9ed0190601dbc55e6

https://github.com/Crocrodile03/Projet_devII/commit/9c95e76b5e85e078051a480d9020f5f62ccdb0b3

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique*  
- *dans l’organisation*

Pour la participation, dans les réunions de groupe, je me suis charger de checker quelles sont les taches encore à faire et chercher la documentation des informations pour les autres. Les tâches sont repartis en regardant qu'est-ce qui manque encore comme parties à faire et si besoin nous faisons des appels et travaillons ensembles.

Dans l'organisation, je rappel certains tâches encore à faire (dans le cas si Cyril à oublié de le dire) et nous planifions une réunion quand tous les membres du groupes ont le temps afin de mettre des points en commun et de discuter sur certains points.

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*
- *format de noms de commits :* J'ai fai en sorte que chaque commit que je faisais correspond à la tâche que j'ai fais au moment avec quelques mots.
- *nombre de commits :* J'ai 14 commits 
- *utilisation de branches :* Au début nous avons travailler sur le même branche mais ça peut causer des conflits alors chacun travail sur sa branche personnelle et ensuite on les merge dans dev, s'il n'y pas de problème on merge dev sur main pour avoir une branche qui fonctionne pendant les présentations. 
- *autres éléments pertinents :* On a dû gérer quelque conflits car une fois j'ai travaillé en même temps sur la branche dev avec Gaylor et on a preque push en même temps, il y a eu quelque conflit dans 2,3 fichiers qui a été régler par la suite.

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*  
- *Qualité du travail remarquable*  
- *Concepts avancés bien utilisés*  
- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*  
- *Explications claires et structurées*  
- *Description sous forme de User Story*

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*  
- *Mise en place d’un système de logs adéquat*  
- *Workflow collaboratif Git (branches parallèles)*  
- *Automatisation d’étapes DevOps (CI/CD)*  
- *Pipeline avec GitHub Actions*  
- *Script automatisant des tâches système*
- *...*

---

*Dernière mise à jour : 20/12/25*