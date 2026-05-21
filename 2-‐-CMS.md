

## wordpress

Ik heb gekozen voor WordPress, het populairste CMS ter wereld. Het is eenvoudig op te zetten, uitbreidbaar met duizenden plugins en themas, en perfect geschikt voor het bouwen van een persoonlijke website of CV.

WordPress gebruikt de Gutenberg-editor, een blok gebaseerde editor om inhoud visueel op te bouwen.

Taal: WordPress is gebouwd in PHP, met MySQL als databasesysteem.

Bekende gebruikers:

The New Yorker

TechCrunch

Sony Music

## setup

1 - Maak een map aan voor de compose.yml file
***




2 - Maak vervolgens een text bestand en noem dit colpose.yml

***
<img width="621" height="636" alt="image" src="https://github.com/user-attachments/assets/e44a136a-7d91-452e-9bcc-5925d2860604" />


3 - Zet er daarna deze code er in

***
``
services:
  db:
    image: mysql
    environment:
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: db_user
      MYSQL_PASSWORD: db_user_pass
      MYSQL_ROOT_PASSWORD: securepassword
    volumes:
      - db:/var/lib/mysql

  wordpress:
    image: wordpress
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wordpress_db
      WORDPRESS_DB_USER: db_user
      WORDPRESS_DB_PASSWORD: db_user_pass
    volumes:
      - wordpress:/var/www/html

volumes:
  wordpress:
  db:
``




