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

Cette formation se base sur les ressources trouvées sur le site [SQL.SH](https://sql.sh/)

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

**ça y est votre serveur local est actif !** :sparkles: tu vas pouvoir accéder à l'outil d'administration de tes bases de données : PhpMyAdmin. Pour y accéder clique sur le logo W en bas à droite de ton écran puis sur PhpMyAdmin : 

![Image 1](https://user-images.githubusercontent.com/113702465/193120938-d67fd3de-ea97-4968-85bf-e18433ce15d3.png)

Une fenêtre de connexion va apparaitre avec comme identifiant de connexion "root". Tu n'as pas besoin de saisir de mot de passe : 

![Image 2](https://user-images.githubusercontent.com/113702465/193123467-98e97a7d-4d28-4594-b292-98cc83c807ef.png)

Tu peux maintenant créer une base de données en cliquant sur "Nouvelle base de données : 

![Image3](https://user-images.githubusercontent.com/113702465/193124795-76be14e0-5e66-4766-899e-575e323f8d10.png)

Donne lui le nom que tu veux mais surtout met "utf8_general_ci" 

<img width="567" alt="Image4" src="https://user-images.githubusercontent.com/113702465/193127793-69f95470-3fb4-4a27-b1f6-f7640b14092f.png">

Ta première base de données est créée ! :heart_eyes:

## 2. Création des tables et insertion des données 

Aujourd'hui, les bases sont volumineuses. Nous allons avoir une base de tous les départements français (101 lignes et 6 colonnes) ainsi qu'une base de toutes les villes de France (36 700 lignes et 27 colonnes). Il va donc falloir les télécharger en suivant ces liens : 

1. Accède au code te permettant de créer et d'insérer des données dans la table département : [Table departement](https://github.com/DataforBusiness/Formations-SQL/blob/Principale/departement.sql)

2. Accède au code te permettant de créer et d'insérer des données dans la table villes_france: [Table villes_france](https://github.com/DataforBusiness/Formations-SQL/blob/Principale/villes_france.sql)

Pour créer les tables, tu n'as qu'à copier-coller les deux codes ci-dessus dans l'espace SQL de PhpMyAdmin comme sur l'image ci-dessous : 

<img width="685" alt="Image5" src="https://user-images.githubusercontent.com/113702465/193127344-3d03a91a-8dd0-405b-87b7-4c0f7bdc3c6b.png">

Tu es enfin prêt pour exécuter tes requêtes sur MySQL Workbench ou directement sur PhpMyAdmin.

## 3. Pratiquons le MySQL

### Première partie des requêtes

a. Obtenir la liste des 10 villes les plus peuplées en 2012

b. Obtenir la liste des 50 villes ayant la plus faible superficie

c. Obtenir la liste des départements d’outres-mer, c’est-à-dire ceux dont le numéro de département commencent par “97”

d. Obtenir le nom des 10 villes les plus peuplées en 2012, ainsi que le nom du département associé

e. Obtenir la liste du nom de chaque département, associé à son code et du nombre de commune au sein de ces département, en triant afin d’obtenir en priorité les départements qui possèdent le plus de communes

Pour télécharger les solutions de la première partie clique [ici](https://github.com/DataforBusiness/Formations-SQL/blob/Principale/Solution%20aux%20requ%C3%AAtes%20(MySQL%20niveau%20avanc%C3%A9)%20-%20Partie%201.sql)

### Deuxième partie des requêtes

f. Obtenir la liste des 10 plus grands départements, en terme de superficie

g. Compter le nombre de villes dont le nom commence par “Saint”

h. Obtenir la liste des villes qui ont un nom existants plusieurs fois, et trier afin d’obtenir en premier  celles dont le nom est le plus souvent utilisé par plusieurs communes

i. Obtenir en une seule requête SQL la liste des villes dont la superficie est supérieur à la superficie moyenne

j. Obtenir la liste des départements qui possèdent plus de 2 millions d’habitants

k. Remplacez les tirets par un espace vide, pour toutes les villes commençant par “SAINT-” (dans la colonne qui contient les noms en majuscule)

Pour télécharger les solutions de la deuxième partie clique [ici](https://github.com/DataforBusiness/Formations-SQL/blob/Principale/Solution%20aux%20requ%C3%AAtes%20(MySQL%20niveau%20avanc%C3%A9)%20-%20Partie%202.sql)

