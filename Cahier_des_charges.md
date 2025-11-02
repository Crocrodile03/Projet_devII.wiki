# Cahier des charges – Projet Dev II

## 1. Contexte et définition du problème
*Décrire le client ou l'utilisateur, son activité, le problème à résoudre et l'environnement du projet.*

Le client est un gérant de parking qui travail seul et aimerait informatiser son parking. Il a l'habitude de travailler sur papier mais cela devient compliqué pour lui.

## 2. Objectifs du projet
*Lister les objectifs principaux et secondaires, ainsi que les bénéfices attendus.*

## 3. Périmètre et limites
*Préciser ce qui est inclus et exclu du projet, ainsi que les utilisateurs concernés.*

Il faut uniquement gérer les places des clients et pas des employés.

## 4. Fonctionnalités attendues
*Lister les fonctions principales (obligatoires) et secondaires (optionnelles).  
Pour chaque fonction, décrire brièvement l'utilisateur concerné et le résultat attendu.  
Si pertinent, des maquettes peuvent aider.*

Encodage des voitures des clients avec leur plaque. (visible sur la page et encodée sur la base de donnée)
Encodage des voitures des abonnés avec leur plaque et leur nom, prénom et contact
Savoir combien et quel place handicapée, d'abonné et électique sont-prises

## 5. Contraintes techniques et autres
*Spécifier le langage (ex. Python ≥ 3.10), les outils imposés, les performances attendues,  
et les contraintes de temps, budget ou maintenance.*

Nous utiliserons du Python 3.14 avec une base de donnée MYSQL mariaDB.

Interface sur une seule page, pas de connection à internet. *"Je clique, je note et c'est enregistré"*

Le budjet est de 6 000 euros et il faut que ce soit fini pour la saison d'été.
le mvp doit être viable pour dans deux mois et le projet testable dans 4 mois.

## 6. Données, stockage et intégration
*Décrire les types de données, formats (CSV, JSON, base de données) et éventuelles intégrations externes.*
Une base de donnée avec du json pour récupérer les données.
## 7. Livrables et échéances
*Lister les livrables attendus (code, documentation, rapport, démo) et les jalons du projet.*
Mvp pour dans deux mois (Janvier)
Demo dans 4 mois (Mars)
## 8. Critères de validation / acceptation
*Préciser les critères permettant de juger le projet terminé et conforme.  
Exemples : rapidité, clarté, exactitude des résultats, conformité aux besoins.*

Encodage simple sur une page sans devoir se connceter sur un réseau

## 9. Ressources et responsabilités
*Indiquer qui fait quoi, quels outils sont utilisés et les ressources disponibles (temps, matériel, etc.).*

## 10. Annexes
*Ajouter ici les maquettes, diagrammes, schémas, ou tout document complémentaire utile.*

### Schéma UML
![alt text](image.png)
