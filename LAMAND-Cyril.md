# Validation individuelle

---

## Nom de l’étudiant
Lamand Cyril

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?*

J'ai rédigé le premier jet du cahier des charges.

*Les avez-vous relues, complétées et corrigées ?*

J'ai ensuite relu avec les autres les différentes versions au fur et à mesure qu'elles ont été faites.
*(Contenu et qualité suffisants.)*

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*

Nous avons tous travaillé de manière équitable sur le diagramme. Cela c'est fait plusieurs discussions. Nous avons aussi dû faire le changer en cours de route parce que nous avons décider de code un peu différemment.

*(Contenu et qualité suffisants.)*

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*
*→ Ajouter le lien GitHub correspondant.*
https://github.com/Crocrodile03/Projet_devII/tree/main

Classe ```Parking``` qui contient les voitures.

    [5abdfa39716187d08fe5c16878a7b4c4b59ed608](https://github.com/Crocrodile03/Projet_devII/commit/5abdfa39716187d08fe5c16878a7b4c4b59ed608)

    Description de la classe: 
    - c'est la classe principale qui contient les véhicules parqués, c'est aussi elle qui gère la sortie et donc ses paiements
    Instanciation dans la variable ```mon_parking```: ligne 31 du main.py.

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
*→ Ajouter le lien GitHub correspondant.*

[fa0369b5ccda921c5eef30084ad4faf34ac1c509](https://github.com/Crocrodile03/Projet_devII/commit/fa0369b5ccda921c5eef30084ad4faf34ac1c509)

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
*→ Ajouter le lien GitHub correspondant.*

https://github.com/Crocrodile03/Projet_devII/blob/main/parking.py

Nous utilisons différents containers. Un container _tuple_ qui sert a stocker le nombre maximum de place d'un certain type(visiteur, électrique, handicapé, abonné) dans le parking, un autre _list_ qui est utilisé en parallèle pour le stockage du nombre de véhicule pour un type de place donné. Un contenair _list_ pour y stocker nos instances de Vehicule. Un autre contenair _list_ pour y stocker les payments.

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
*→ Ajouter le lien GitHub correspondant.*
https://github.com/Crocrodile03/Projet_devII/commit/9e982ef76119a07d9b9e8ca4890dbab7a96820c8
https://github.com/Crocrodile03/Projet_devII/commit/cf0cf42fe6405ae7dff461d317cb9a8a50062e2b
https://github.com/Crocrodile03/Projet_devII/commit/f00a8dd4a4f595c177ed0eff23a7ef27c703ac98

J'ai rédigé l'exeption ```CapacityError```, ```CapacityFullError```
<img width="691" height="195" alt="image" src="https://github.com/user-attachments/assets/cb7b1780-48e5-442c-b8ba-cf0e0581f8d3" />
<img width="1139" height="175" alt="image" src="https://github.com/user-attachments/assets/8bf3a7eb-8734-4bb2-80de-ede2fca267a6" />


### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- *expressions régulières*  
- *filtres et maps*  
- *fonctions lambda*  
- *générateurs (hors property)*  
- *décorateurs*  
*→ Ajouter trois liens GitHub correspondant.*

J'utilise des lambda pour la gestion d'erreur avec l'interface graphique:
https://github.com/Crocrodile03/Projet_devII/commit/e5456da6939eb876295ffb1dce6d631f17e5f4ae
<img width="1079" height="101" alt="image" src="https://github.com/user-attachments/assets/98377e92-f7f8-4b17-bc27-0cff9ca49b8a" />

Nous utilisons des expressions régulières. Nous nous sommes rendu compte que nous faisions souvent la même boucle pour retrouver un véhicule et on a donc décidé de mettre une méthode pour ça :

<img width="1085" height="256" alt="image" src="https://github.com/user-attachments/assets/07848af4-7722-4255-89ad-abcc66d3fca3" />

On a aussi mis des décorateurs :
https://github.com/Crocrodile03/Projet_devII/commit/90a3deffde4db996607be2f1ac16cfbef17b0f65

<img width="1037" height="209" alt="image" src="https://github.com/user-attachments/assets/a3921c26-7e14-42af-b996-54a7344b3ba8" />
<img width="693" height="113" alt="image" src="https://github.com/user-attachments/assets/02b26559-4661-458e-a1cb-5deea25f9eab" />
 


---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*

https://github.com/Crocrodile03/Projet_devII/commit/9e982ef76119a07d9b9e8ca4890dbab7a96820c8#diff-e455e0ce7f6eb69698a7a4b12d3c6ec14a0fadc485d71a88baa1544340404463

ligne 122-127 PRE/POST alert_capacity_full
ligne 173-180 PRE/POST vehicule_entry

*Deux tests unitaires pertinents.*  
*→ Ajouter le lien GitHub correspondant.*

https://github.com/Crocrodile03/Projet_devII/commit/7868bc5a4d6c57ccfdbf49f9ed0190601dbc55e6

Nous avons rédigé les tests unitaire en groupe, je n'ai donc malheureusement pas de commits direct personnel
---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique*
J'ai participé au code, j'ai aidé les autres membres a avancé aussi sur leur partie parce qu'on s'est basé sur une idée que j'ai eu pour le programme donc ils n'hésitaient pas à me demander des renseignements pour qu'on avance tous vers la même vision. 
- *dans l’organisation*
Je donnais les objectifs de chaque semaine, donc ce que on devait avoir fait au minimum pour dire d'avoir correctement avancé sur le projet.

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits*
J'ai essayé de faire des commits clairs (donc je précise si c'est un ajout, une modification, une retrait) :

https://github.com/Crocrodile03/Projet_devII/commits/dev/?author=Crocrodile03
- *nombre de commits*
J'ai fait commits 27 (21/12/2025) :
https://github.com/Crocrodile03/Projet_devII/graphs/contributors

- *utilisation de branches*
Nous travaillons sur des branches personnels qu'on merge toute les semaines sur le dev et puis sur le main une fois que nous devions présenter
- *autres éléments pertinents*
Nous avons parfois du gérer quelques conflits mineur au début car nous travaillons parfois à plusieurs sur le dev ou à partir de différentes machines. J'ai déjà eu le cas en avançant sur mon ordinateur fixe puis sur le portable mais j'avais oublié de push quelque détails donc cela m'a crée un conflit. Bien tout c'est réglé très facilement parce que ce n'était que des petits détails facilement rattrapable. J'ai beaucoup appris sur github durant ce projet.
---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*  
- *Qualité du travail remarquable*
    - Nous avons fait en sorte de crée un ticket (fichier pdf qui est ouvert une fois qu'il y a un paiement à effectuer.
- *Concepts avancés bien utilisés*  
- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*
- *Explications claires et structurées* 
    - Nous avons décrit chacune de nos fonctionnalités avec de la docstring: https://github.com/Crocrodile03/Projet_devII/blob/main/parking.py 
- *Description sous forme de User Story*
    - Nous avons travailler sous forme de EPIC/US: https://github.com/users/Crocrodile03/projects/2/views/6

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*
- *Mise en place d’un système de logs adéquat*
    - Nous avons un système de logs dans notre application pour monter à l'utilisateur que les fonctionnalités se sont correctement effectuée ou justement qu'elles ne se sont pas effectuées correctement. Nous avons essayé d'utilisé des termes simple vu que notre client n'est pas un habitué de la technologie.

- *Workflow collaboratif Git (branches parallèles)*
    - Nous avons travaillé avec plusieurs branches et un branch dev qui rejoint nos branches personnels 
- *Automatisation d’étapes DevOps (CI/CD)*  
- *Pipeline avec GitHub Actions*  
- *Script automatisant des tâches système*
- *...*

---

*Dernière mise à jour : [date]*
