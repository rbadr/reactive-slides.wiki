Installation et configuration
-------------

#### 1. Play avec activator

Pour utiliser ce framework, il vous faut avant tout installer le framework **Play avec activator**.
Suivez ce lien pour se faire : https://www.playframework.com/download#activator
Si l'installation s'est bien passée, vous devriez alors pouvoir faire la commande ```activator``` dans le terminal.

#### 2. Base de données MySQL

Il faut, ensuite, mettre en place une **base de données MySQL**. Celle-ci doit être créé selon les paramètres spécifiés dans le fichier **/examples/conf/application.conf** en particulier les lignes suivantes (~ lignes 45-50) :

```
# Default database configuration using MySQL database engine

db.default.driver=com.mysql.jdbc.Driver
db.default.url="jdbc:mysql://localhost:3306/database_name"
db.default.username=database_username
db.default.password="database_password"
```

Il faut remplacer database_name, database_username et database_password par leurs valeurs correspondantes.

Une fois la base de données créées, pour finir, il est nécessaire d'importer le modèle de données qui se trouve dans le fichier **database.sql** à la racine du projet. 
Plus d'informations pour faire cela : https://dev.mysql.com/doc/refman/5.7/en/mysql-batch-commands.html

#### 3. Lancer le serveur

Pour lancer le serveur en local, il vous suffira alors de lancer la commande ```activator start``` à la racine du framework. 
Par défaut, il vous est alors possible de voir la présentation à l'adresse ```http://localhost:9000``` une fois le serveur bien lancé.

Plus tard, il sera nécessaire de mettre en place votre présentation sur un serveur en ligne pour pouvoir utiliser l'aspect intéractif de l'application.


----------