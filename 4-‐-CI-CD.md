# Wat is CI CD

CI/CD betekent Continuous Integration en Continuous Deployment (of Delivery). Het is een manier van werken waarbij je code automatisch wordt gebouwd, getest en eventueel meteen uitgerold zodra je iets aanpast. Dit gebeurt allemaal via een geautomatiseerde pipeline.

Continuous Integration (CI):
Telkens wanneer een ontwikkelaar code toevoegt of wijzigt en dit naar een gedeelde code-opslagplaats (repository) stuurt, wordt er automatisch een build gestart en worden er tests uitgevoerd. Zo kunnen fouten snel worden opgespoord en blijft de applicatie altijd in een goede, werkende staat.

Continuous Deployment/Delivery (CD):
Als de build en tests goed verlopen, kan de applicatie daarna automatisch uitgerold worden naar een test- of productieomgeving. Bij Delivery gebeurt dit meestal handmatig met een druk op de knop, terwijl het bij Deployment volledig automatisch verloopt.


# Opzetten CI/CD pipeline

**1. Maak eerst een map waar je alles van je project in gaat.**

***

![image](https://github.com/user-attachments/assets/75f53a51-fbb7-4416-bcd3-0aa1699cfe7e)


**2. Open de folder in visual studios**

***

![image](https://github.com/user-attachments/assets/8a6a38f5-f635-4349-83f6-ebf30cd15919)


**3. Ga naar je repository op github en dan naar settings en vervolgens actions onder security en dan new repository secret.**

***

![image](https://github.com/user-attachments/assets/63f68974-371c-4e88-bf46-cd387eaf0694)


**4. Hier vul hier DOCKER_USERNAME en als secret je username**

***

![image](https://github.com/user-attachments/assets/d4c5dc97-e438-4bb1-b034-d8e41f646479)


**5. Doe dit ook voor je password**

***

![image](https://github.com/user-attachments/assets/9ecddddb-d167-4907-a072-957aa04054d7)


**6. Nu gaan we de build.yml file aanmaken**

***

![image](https://github.com/user-attachments/assets/3ddd225d-ed63-4d03-ae2e-70d7824a977d)

**7. zet nu deze code in de build.yml (pas de naam aan naar uw naam)**

***

```
name: Docker image

on:

  push:

    branches: ['main']


jobs:


  push_to_registry:


    name: Push to Docker hub


    runs-on: ubuntu-latest


    steps:
      - name: in the repository
        uses: actions/checkout@v3`

  
      - name: logging in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: docker metadata extraction
        id: meta
        uses: docker/metadata-action@98669ae865ea3cffbcbaa878cf57c20bbf1c6c38
        with:
          images: arnonys/itlandscape

  
      - name: docker image building and pushing
        uses: docker/build-push-action@ad44023a93711e3deb337508980b4b5e9bcdc5dc
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```
**8. nu openen we de terminal en we veranderen deze naar een git bash terminal**

***

> 1. git init
> 2. git add . 
> 3. git commit -m "repofix3"
> 4. git remote add origin https://github.com/arno319/ITLandscape.git
> 5. git push -u origin master

***

![image](https://github.com/user-attachments/assets/8ea1f03d-fd29-48c8-a6fd-5d2ce9b56979)

***

![image](https://github.com/user-attachments/assets/4749dbc2-ad62-4bfe-9f99-ff5dc74fca3b)

***

![image](https://github.com/user-attachments/assets/49960688-6444-45cb-896e-eb7d59c2aaaa)


# Voordelen

Snellere ontwikkeling en levering
> Doordat code automatisch wordt getest en gebouwd, kunnen nieuwe functies en verbeteringen sneller en vaker worden uitgerold.

Minder fouten in productie
> Automatische tests helpen om bugs vroeg te vinden, waardoor je minder problemen krijgt nadat de software live gaat.

Consistente kwaliteit
> Elke wijziging doorloopt dezelfde geautomatiseerde stappen, wat zorgt voor een stabiele en betrouwbare codebasis.

Betere samenwerking
> Ontwikkelaars kunnen tegelijkertijd werken zonder dat ze elkaars werk breken, omdat integraties en tests continu gebeuren.

Automatisering vermindert handmatig werk
> Veel tijdrovende taken zoals testen, bouwen en deployen gebeuren automatisch, zodat teams zich op belangrijkere zaken kunnen richten.