Bienvenue, docker-symfony wiki!

**application Symfony avec Docker et docker-compose (French)**

![](https://vincent.composieux.fr/assets/img/blog/containers-schema.jpg)

    **Nginx** : Un serveur web,
    **PHP-FPM** : Une instance PHP-FPM qui sera utilisée par Nginx,
    **MySQL** : Une base de données, qui sera utilisée par PHP-FPM,
    **Application Symfony** : Notre code applicatif, qui sera lu par PHP-FPM et Nginx.

Les liens entre conteneurs seront issues de notre fichier **docker-compose.yml**



