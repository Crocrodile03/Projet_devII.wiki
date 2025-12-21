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

#### Définir: 
<img width="1655" height="606" alt="image" src="https://github.com/user-attachments/assets/59d19a90-8175-4754-8e78-8b03611aefea" />

#### Utiliser:
<img width="1631" height="598" alt="image" src="https://github.com/user-attachments/assets/4e19568a-f191-470c-9995-9e73fac0e4e7" />
<img width="1731" height="590" alt="image" src="https://github.com/user-attachments/assets/7d6d14e9-4374-4ac1-841b-242ea4167282" />

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
*→ Ajouter le lien GitHub correspondant.*
<img width="669" height="987" alt="image" src="https://github.com/user-attachments/assets/95657f4b-3aaa-4b1f-bf36-b1bb72e34eee" />


### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
*→ Ajouter le lien GitHub correspondant.*

Nous utilisons différents containers. Un container _tuple_ qui sert a stocker le nombre maximum de place d'un certain type(visiteur, électrique, handicapé, abonné) dans le parking, un autre _list_ qui est utilisé en parallèle pour le stockage du nombre de véhicule pour un type de place donné. Un contenair _list_ pour y stocker nos instances de Vehicule. Un autre contenair _list_ pour y stocker les payments.

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
*→ Ajouter le lien GitHub correspondant.*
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
<img width="1079" height="101" alt="image" src="https://github.com/user-attachments/assets/98377e92-f7f8-4b17-bc27-0cff9ca49b8a" />

Nous utilisons des expressions régulières. Nous nous sommes rendu compte que nous faisions souvent la même boucle pour retrouver un véhicule et on a donc décidé de mettre une méthode pour ça :

<img width="1085" height="256" alt="image" src="https://github.com/user-attachments/assets/07848af4-7722-4255-89ad-abcc66d3fca3" />

On a aussi mis des décorateurs :
<img width="1037" height="209" alt="image" src="https://github.com/user-attachments/assets/a3921c26-7e14-42af-b996-54a7344b3ba8" />
<img width="693" height="113" alt="image" src="https://github.com/user-attachments/assets/02b26559-4661-458e-a1cb-5deea25f9eab" />
 


---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*
<img width="1047" height="210" alt="image" src="https://github.com/user-attachments/assets/96cb75a3-a409-4070-8a00-7b097e07df7a" />
<img width="854" height="290" alt="image" src="https://github.com/user-attachments/assets/446725a1-614a-4443-953a-dc9ea8fc420d" />

*Deux tests unitaires pertinents.*  
*→ Ajouter le lien GitHub correspondant.*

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
J'ai essayé de faire des commits clairs (donc je précise si c'est un ajout, une modification, une retrait)
- *nombre de commits*
J'ai fait commits
- *utilisation de branches*
Nous travaillons sur des branches personnels qu'on merge toute les semaines sur le dev et puis sur le main une fois que nous devions présenter
- *autres éléments pertinents*
Nous avons parfois du gérer quelques conflits mineur au début car nous travaillons parfois à plusieurs sur le dev ou à partir de différentes machines. J'ai déjà eu le cas en avançant sur mon ordinateur fixe puis sur le portable mais j'avais oublié de push quelque détails donc cela m'a crée un conflit. Bien tout c'est réglé très facilement parce que ce n'était que des petits détails facilement rattrapable. J'ai beaucoup appris sur github durant ce projet.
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

*Dernière mise à jour : [date]*
