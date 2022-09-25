# Bienvenue sur le Wiki Requetes-SQL !

Vous trouverez ici tout le code nécessaire aux cours dispensés sur la chaine YouTube [Data For Business](https://www.youtube.com/channel/UCr-FFU1ce_KbX4X1070PxBw) 👍 

# Formation SQL Pratique - Requêtes de niveau intermédiaire.

Dans cette formation, nous allons aborder différentes requêtes mêlant plusieurs composantes comme : 
* Select & from
* Where
* Group by & having
* Join

**Mais aussi et surtout**, comment configurer un espace sur son ordinateur pour exécuter des requêtes en local. Pour y parvenir, vous allez avoir besoin de différents outils open source (c'est à dire gratuit) : 
1. WAMP Server (MAMP Server si vous êtes sur MAC OS)
2. MySQL Workbench (j'utilise la version 8.0 CE)

Contrairement au niveau 1, l'exécution des requêtes se fera sur MySQL Workbench, vous passez maintenant à un autre level :sunglasses:

Dans ce 2ème niveau, nous allons approfondir les requêtes d'interrogation de bases (requêtes avancées) mais aussi les requêtes de paramétrages (modifier une table, ajouter une clé, etc.).

## 1. Installation des outils 

MySQL Workbench vous permettra de créer des bases de données, des tables et d'exécuter des requêtes MySQL en local sur le serveur que vous aurez créé avec WAMP.

### WAMP SERVER

Dans un premier temps vous allez installer Wamp Server en suivant [ce lien](https://sourceforge.net/projects/wampserver/files/WampServer%203/WampServer%203.0.0/wampserver3.2.6_x64.exe/download)

### MySQL Workbench 

Ensuite, vous pouvez installer MySQL Workbench en suivant [ce lien](https://dev.mysql.com/downloads/workbench/)

**Maintenant que vous êtes équipés, nous allons pouvoir passer à la suite**

## 2. Paramétrage des outils

Pour que vous puissiez créer une base de donnée en local ainsi qu'exécuter des requêtes, suivez bien les étapes qui suivent. Si vous rencontrez des difficultés, vous pouvez m'adresser un mail à cette adresse : antoine@dataforbuisness.tech

### WAMP Server

WampServer est une plate-forme de développement Web sous Windows pour des applications Web dynamiques à l’aide du serveur Apache2, du langage de scripts PHP et d’une base de données MySQL. Il vous permettra de créer un serveur en local sur lequel vous pourrez héberger des bases de données.

**a. Exécuter l'application**

Lancer l'application via le menu Windows comme présenté dans la capture d'écran ci-dessous : 

![image](https://user-images.githubusercontent.com/113702465/190924645-f97f2b61-cc44-4201-9e71-d57cebfd8806.png)

Lorsque l'application est lancée vous avez une icone W qui devient verte. Vous pouvez le voir dans le panneau en bas à gauche de votre écran (après avoir cliqué sur la flèche) 

![image](https://user-images.githubusercontent.com/113702465/190924796-551ef8a2-a1cf-4e18-8518-acac093bbe87.png)

**ça y est votre serveur local est actif !** :sparkles:

## 2. Pratiquons le MySQL ! 

Aujourd'hui, les bases sont volumineuses. Il va donc falloir les télécharger en suivant ce lien 


```MYSQL
CREATE TABLE client
( 
    ID_CLIENT integer, 
    PRENOM varchar(100), 
    NOM varchar(100),
    GENRE varchar(1)
    
);

CREATE TABLE client_ville 
( 
    ID_CLIENT integer,
    VILLE varchar(100)
);
```

Après avoir copié-collé le code permettant de créer les tables, vous pouvez utiliser le code suivant pour créer des lignes dans ces tables. L'objectif n'est pas de générer des millions de lignes mais d'en avoir suffisamment pour faire des requêtes de test.

## 2. Insertion des données

Insérer des lignes de données à partir du code suivant :

### Insertion dans la table **client**

```MYSQL
INSERT INTO client (ID_CLIENT, PRENOM, NOM, GENRE) VALUES (1, 'Cathy', 'Tuche', 'F');
INSERT INTO client (ID_CLIENT, PRENOM, NOM, GENRE) VALUES (2, 'Mike', 'Tyson', 'M');
INSERT INTO client (ID_CLIENT, PRENOM, NOM, GENRE) VALUES (3, 'Bill', 'Keaton', 'F');
INSERT INTO client (ID_CLIENT, PRENOM, NOM, GENRE) VALUES (4, 'Billus', 'Mercury', 'M');
INSERT INTO client (ID_CLIENT, PRENOM, NOM, GENRE) VALUES (5, 'Billas', 'Jobs', 'F');
INSERT INTO client (ID_CLIENT, PRENOM, NOM, GENRE) VALUES (6, 'Johhny', 'Depp', 'M');
```

### Insertion dans la table **client_ville**

```MYSQL
INSERT INTO client_ville (ID_CLIENT, VILLE) VALUES (1, 'Tokyo');
INSERT INTO client_ville (ID_CLIENT, VILLE) VALUES (2, 'Paris');
INSERT INTO client_ville (ID_CLIENT, VILLE) VALUES (5, 'New-York');
INSERT INTO client_ville (ID_CLIENT, VILLE) VALUES (6, 'Londres');
```

## 3. Pratiquer les requêtes

Pour s'exercer sur les composantes vues en théorie, je propose ci-dessous différentes requêtes. Pour rappel, vous pouvez tester ces requêtes directement en ligne sur [Paiza](https://paiza.io/). Seul prérequis, avoir suivi les étapes précédentes 1 et 2

a. Retourner l'ensemble des lignes de la table **client** en utilisant les clauses _SELECT_ et _FROM_

```MYSQL
SELECT * FROM client;
```

b. Retourner les lignes dont les prénoms commencent par "Bi" de la table **client**  _SELECT_, _FROM_, _WHERE_ et _LIKE_

```MYSQL
SELECT * FROM client WHERE PRENOM LIKE "Bi%";
```

c. Retourner l'ensemble des lignes de la table **client** en ordonnant par les nom par ordre alphabétique. Utilisez les clauses _SELECT_, _FROM_ et _ORDER BY_

```MYSQL
SELECT * FROM client ORDER BY NOM ASC;
```

d. Retourner le nombre de Femmes et d'Hommes dans la base **client** en utilisant les clauses _SELECT_, _FROM_ et _GROUP BY_

```MYSQL
SELECT GENRE, count(*) as 'Nombre' FROM client GROUP BY GENRE;
```

e. Retourner le prénom, nom, genre et ville de la table **client** (même ceux absent de la table **client_ville**) en utilisant les clauses _SELECT_, _FROM_ et _JOIN_

```MYSQL
SELECT PRENOM, NOM, GENRE, VILLE FROM client cl 
LEFT JOIN client_ville cv on cl.ID_CLIENT = cv.ID_CLIENT;
```