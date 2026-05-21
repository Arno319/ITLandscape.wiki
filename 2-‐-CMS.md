

# wordpress

Ik heb gekozen voor WordPress, het populairste CMS ter wereld. Het is eenvoudig op te zetten, uitbreidbaar met duizenden plugins en themas, en perfect geschikt voor het bouwen van een persoonlijke website of CV.

WordPress gebruikt de Gutenberg-editor, een blok gebaseerde editor om inhoud visueel op te bouwen.

Taal: WordPress is gebouwd in PHP, met MySQL als databasesysteem.

Bekende gebruikers:

- The New Yorker

- TechCrunch

- Sony Music


# Setup


1 - Maak een map aan voor de compose.yml file

***
<img width="591" height="600" alt="image" src="https://github.com/user-attachments/assets/d3c848e6-e44d-4eac-93ea-98c6f911e472" />

2 - Maak vervolgens een text bestand en noem dit colpose.yml

***
<img width="621" height="600" alt="image" src="https://github.com/user-attachments/assets/e44a136a-7d91-452e-9bcc-5925d2860604" />


3 - Zet er daarna deze code er in

***

```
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
```

4 - Ga nu naar de map waar de compose.yml file staat en type cmd in de adresbalk cmd

***
Dit opend de console direct in de map.


<img width="1262" height="600" alt="image" src="https://github.com/user-attachments/assets/8c1e858d-b7b5-4f40-9278-33c637b9025d" />
<img width="973" height="505" alt="image" src="https://github.com/user-attachments/assets/12d5ab18-db99-4460-8d2c-eae0ec70389d" />

5 - type docker compose up in de console

***

<img width="971" height="499" alt="image" src="https://github.com/user-attachments/assets/2463e3f5-d51b-4c6c-a0ab-bcea16dc19c5" />

6 - typ v om naar docker desktop te gaan om te checken of alles werkt

***

<img width="980" height="517" alt="image" src="https://github.com/user-attachments/assets/da702ca3-6432-48f8-8f50-51d90321da38" />
<img width="1920" height="600" alt="image" src="https://github.com/user-attachments/assets/e6bd54b6-c183-4146-96c1-d6107c8f0857" />

7 - ga naar je browser en typ in localhost:8080 of de port die je hebt ingesteld in de compose.yml file

***

<img width="1914" height="600" alt="image" src="https://github.com/user-attachments/assets/ccea36bc-247e-46ac-adfd-1db948aa8616" />

8 - Vervolgens vul je de nodige info in en klik je op install wordpress

***
het vakje search engine visabillity moet niet aangevinkt worden als je alleen op localhost gaat werken.

<img width="1914" height="600" alt="image" src="https://github.com/user-attachments/assets/ba057d38-e2a8-469e-9b95-20dc8e097aa5" />

9 - Eens dat het geinstalleerd is krijg je normaal dit beeld

***

<img width="1918" height="600" alt="image" src="https://github.com/user-attachments/assets/88c8dec4-0e7e-4ed6-801e-dfb42770fe09" />

als je wilt inloggen klik je links beneden op "Log In".

Of ga naar http://localhost:8080/wp-login.php

## Hulp Links
https://wordpress.org/documentation/ \
https://hub.docker.com/_/wordpress \
https://developer.wordpress.org/ \

# Mijn cv pagina

1 - Ga naar "Pages" in de sidebar

***

<img width="1904" height="600" alt="Screenshot 2026-05-21 165111" src="https://github.com/user-attachments/assets/0bd7f5ac-3424-4798-ade5-b67df38beeff" />



2 - Klik op "Add Page"

***

<img width="1920" height="600" alt="Screenshot 2026-05-21 165352" src="https://github.com/user-attachments/assets/5d289a92-170d-48df-a604-de113f611256" />

3 - Lijn toevoegen

***

Dit doe je door op de plus te duwen en dit op te zoeken.

<img width="1916" height="600" alt="image" src="https://github.com/user-attachments/assets/540eb31c-f7e5-41b6-a50b-4251472d6256" />



4 - Datum toevoegen

***

Dit doe je ook door op de plus te duwen en het op te zoeken.

<img width="1919" height="600" alt="image" src="https://github.com/user-attachments/assets/caeba384-7422-4d2d-b678-cceb8ccf313c" />



5 - Row toevoegen

***

Dit heb ik gedaan om 2 datums naast elkaar te kunnen zetten om de duratie te laten zien.
<img width="1922" height="600" alt="image" src="https://github.com/user-attachments/assets/efbe9d27-4516-4df5-ad97-15e3d6afe7e1" />



6 - List toevoegen

***


<img width="1921" height="600" alt="image" src="https://github.com/user-attachments/assets/8092022c-6674-4fa9-9464-6b14d7f64beb" />


7 - Duplicate

***
Ik heb de datum en lijst geduplicate en deze dan onder de andere tekst gezet.
Dit doe je door een blok aan te klikken en op duplicate te duwen en vervolgens de pijltje te gebruiken om deze naat beneden te doen

<img width="1918" height="600" alt="image" src="https://github.com/user-attachments/assets/4987b079-4b0f-428d-8452-fd91a9327642" />

8 - Ervaring en Opleiding

ik heb de vorige stappen herhaald voor al mijn ervaring en opleiding er in te zetten

<img width="1923" height="600" alt="Screenshot 2026-05-21 184415" src="https://github.com/user-attachments/assets/c38a5cf0-9504-42f3-8c46-4c6d4a4bb2bf" />

