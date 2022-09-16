Bienvenue sur le Wiki Requetes-SQL !

Vous trouverez ici tout le code nécessaire aux cours dispensés sur la chaine YouTube [Data For Business](https://www.youtube.com/channel/UCr-FFU1ce_KbX4X1070PxBw) 👍 

# 1. Formation SQL Pratique des requêtes classiques 

Dans cette formation, nous avons abordé différentes requêtes mêlant plusieurs composantes comme : 
* Select & from
* where
* order by
* group by
* join

voici le contenu nécessaire pour pratiquer sur le site [Paiza](https://paiza.io/)

## Pour la création des tables veuillez saisir le code suivant :

```MYSQL
CREATE TABLE client
( 
    ID_CLIENT integer, 
    NOM varchar(100), 
    PRENOM  varchar(100),
    GENRE varchar(1)
    
);

CREATE TABLE client_ville 
( 
    ID_CLIENT integer,
    VILLE varchar(100)
);
```

Après avoir copié-collé le code permettant de créer les tables, vous pouvez utiliser le code suivant pour créer des lignes dans ces tables. L'objectif n'est pas de générer des millions de lignes mais d'en avoir suffisamment pour faire des requêtes de test.

## Insérer des lignes de données à partir du code suivant :

### Insertion dans la table **client**

```MYSQL
INSERT INTO client (ID_CLIENT, NOM, PRENOM, GENRE) VALUES (1, 'Cathy', 'Tuche', 'F');
INSERT INTO client (ID_CLIENT, NOM, PRENOM, GENRE) VALUES (2, 'Mike', 'Tyson', 'M');
INSERT INTO client (ID_CLIENT, NOM, PRENOM, GENRE) VALUES (3, 'Bill', 'Keaton', 'F');
INSERT INTO client (ID_CLIENT, NOM, PRENOM, GENRE) VALUES (4, 'Billus', 'Mercury', 'M');
INSERT INTO client (ID_CLIENT, NOM, PRENOM, GENRE) VALUES (5, 'Billas', 'Jobs', 'F');
INSERT INTO client (ID_CLIENT, NOM, PRENOM, GENRE) VALUES (6, 'Johhny', 'Depp', 'M');
```

```MYSQL
INSERT INTO client_ville (ID_CLIENT, VILLE) VALUES (1, 'Tokyo');
INSERT INTO client_ville (ID_CLIENT, VILLE) VALUES (2, 'Paris');
INSERT INTO client_ville (ID_CLIENT, VILLE) VALUES (5, 'New-York');
INSERT INTO client_ville (ID_CLIENT, VILLE) VALUES (6, 'Londres');
```

