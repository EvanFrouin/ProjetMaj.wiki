# Organisation des fichiers

```
web
 \_ db
 |   \_ __init__.py
 |   \_ patients.csv
 |   \_ rooms.json
 \_ misc
 |   \_ Dockerfile
 |   \_ requirements.txt
 \_ routes
 |   \_ __init__.py
 |   \_ admin.py
 |   \_ auth.py
 |   \_ main.py
 \_ scripts
 |   \_ client.py
 \_ sockets
 |   \_ __init__.py
 \_ static
 |   \_ style
 |      \_ flexWrap.css
 |      \_ loginPage.css
 |      \_ mainPage.css
 |      \_ pageContent.css
 |      \_ signupPage.css
 \_ templates
 |   \_ Jinja_Subparts
 |   |  \_ flexWrap.html
 |   |  \_ roomJinja.html
 |   |  \_ serviceJinja.html
 |   |  \_ serviceJinja_Executable.html
 |   \_ admin
 |   |  \_ home.html
 |   |  \_ rooms.html
 |   |  \_ users.html
 |   \_ auth
 |   |  \_ login.html
 |   |  \_ signup.html
 |   \_ style
 |   |  \_ flexWrap.css
 |   |  \_ pageContent.css
 |   \_ base.html
 |   \_ dashboard.html
 |   \_ homePage_flexWrap.html
 |   \_ profile.html
 |   \_ search.html      
 \_ __init.py__
```

### db

Fichiers relatifs à la base de données. Les fichiers `patients.csv` et `rooms.json` servent à initialiser la base de données lors d'un premier setup. `__init__.py` contient les modèles de la base de données ainsi que les fonctions CRUD.

### misc

Dockerfile pour construire l'image contenant le serveur web, ainsi que le requirements.txt contenant les modules nécessaires.

### routes

Blueprints avec les différentes routes du serveur web :
* `admin.py`, administration des chambres et utilisateurs
* `auth.py`, gestion du login et du signup
* `main.py`, autres pages du site

### script

Script `client.py` simulant l'envoi de données au serveur pour tester l'affichage dynamique à l'aide de graphiques.

### sockets

`__init__.py` pour définir l'ensemble des messages que le serveur doit envoyer ainsi que les listeners qu'il doit mettre en place.

### static

Fichiers CSS pour l'UI du site.

### templates

Fichiers formatés en Jinja utilisés par Flask pour générer dynamiquement les pages web.