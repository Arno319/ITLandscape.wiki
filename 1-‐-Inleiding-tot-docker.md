## Docker
---------------
### Wat is docker?

Docker is een open source platform dat aan de hand van **containers**(softwarepakketten) applicaties samen met alle code, bibliotheken en instellingen verpakt zodat het consistent en betrouwbaar uitgevoerd kunnen worden op verschillende systemen en omgevingen.


### Wat is een container?

Een Docker-containerimage is een lichtgewicht, zelfstandig uitvoerbaar softwarepakket dat alles bevat wat nodig is om een ​​toepassing uit te voeren: 
code, runtime, systeemhulpprogrammas, systeembibliotheken en instellingen.

### De geschiedenis van Docker

Docker werd in 2013 geïntroduceerd door Solomon Hykes als een intern project binnen het platform-as-a-service (PaaS) bedrijf dotCloud. Het project werd open-source gemaakt in maart 2013 en kreeg al snel brede aandacht vanwege de innovatieve benadering van containertechnologie. In plaats van gebruik te maken van bestaande containeroplossingen zoals LXC, ontwikkelde Docker zijn eigen bibliotheek genaamd libcontainer, wat leidde tot verbeterde prestaties en veiligheid.

De snelle adoptie van Docker werd versterkt door samenwerkingen met grote technologiebedrijven. In september 2013 kondigden Red Hat en Docker een samenwerking aan om Docker te integreren met Fedora en Red Hat Enterprise Linux. In juni 2016 maakte Microsoft bekend dat Docker native ondersteuning zou krijgen op Windows 10 

### De huidige toepassing
Tegenwoordig wordt Docker breed ingezet in diverse domeinen binnen de softwareontwikkeling en IT-infrastructuur:

1. Softwareontwikkeling en DevOps
Docker stelt ontwikkelaars in staat om applicaties en hun afhankelijkheden te verpakken in containers, waardoor consistente ontwikkel-, test- en productieomgevingen ontstaan. Dit bevordert de samenwerking tussen ontwikkelteams en operationele teams (DevOps) .

2. Continuous Integration en Continuous Deployment (CI/CD)
Door de lichte en gestandaardiseerde aard van containers is Docker ideaal voor CI/CD-pijplijnen. Het maakt het mogelijk om snel en betrouwbaar software-updates te bouwen, testen en uit te rollen.

3. Cloud-native toepassingen en microservices
Docker wordt vaak gebruikt in combinatie met containerorkestratieplatforms zoals Kubernetes om schaalbare en veerkrachtige microservices-architecturen te implementeren. Dit maakt het eenvoudiger om applicaties te schalen en te beheren in cloudomgevingen.

4. Platformonafhankelijke distributie
Containers zorgen ervoor dat applicaties consistent draaien op verschillende besturingssystemen en infrastructuren, wat de portabiliteit en flexibiliteit verhoogt.

_zie footer voor bron_



# Installatie instructies 

1. Download de Docker Desktop installer van de officiële website: (https://docs.docker.com/desktop/install/windows-install/)
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/f8660969-d541-4ea0-ad2a-63b6b63f8813)


2. Dubbelklik de installer.exe
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/7d973e73-f900-4083-8c04-08514d93f9f9)


3. Tijdens de installatie wordt gevraagd om WSL 2 of Hyper-V te selecteren als backend. Kies de optie die het beste bij jouw systeem past.
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/8ac670fe-4bb3-44ca-813a-c9daa2655b5d)


4. Volg de instructies op de install wizard
-------------------------------------------------------------------------------------------


5. Wanneer het geinstalleerd is kies je **close** en beïndig je het instalatie process
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/82ef5e67-c420-4ebb-9100-4ff97a727132)



# Basiscommando's

1. docker --version == Laat de geïnstalleerde Docker versie zien.
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/758d1812-ed86-4156-8f49-204f2c053707)


2. docker run -dp 80:80 docker/getting-started == dit start een container waarbij als je naar localhost zie je de tutorial voor docker en andere handige dingen.
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/07591be1-a6e2-41fa-8695-3a63cd8d21c7)


3. docker ps == Laat een lijst zien van alle actieve containers.
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/806383c1-8984-4a25-9619-f99d6a86a18a)


4. docker images == Toont alle gedownloade images op jouw systeem.
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/5c724a10-83f8-4aa1-94d6-7476b177b142)


5. docker stop container_id == Stopt een draaiende container.
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/081d07c7-7b3d-4e44-9daf-4914400f5a65)


6. docker start container_id = start de container
-------------------------------------------------------------------------------------------
![image](https://github.com/user-attachments/assets/29d9e691-8689-45e8-9782-b14d778a6cce)



# Wat is een dockerfile?

Een Dockerfile is een tekstbestand met een reeks instructies die Docker gebruikt om een Docker-image te bouwen. Je kunt het zien als een recept of script waarin staat hoe een container-omgeving moet worden opgebouwd, inclusief:

* Welk besturingssysteem gebruikt wordt

* Welke software moet geïnstalleerd worden

* Hoe je app moet starten

--------------------------------------------------
1. Gebruik een lichte Python-basisimage
FROM python:3.9-slim

2. Zet de werkdirectory in de container naar /app
WORKDIR /app

3. Kopieer het requirements-bestand (met dependencies) naar de container
COPY requirements.txt .

4. Installeer de vereiste Python-pakketten
RUN pip install --no-cache-dir -r requirements.txt

5. Kopieer de rest van de app-bestanden naar de container
COPY . .

6. Start de app via Python
CMD ["python", "app.py"]

# Uitleg docker file

```
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    restart: unless-stopped
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    restart: unless-stopped
    ports:
      - "8081:8081"
    environment:
      - ME_CONFIG_MONGODB_SERVER=mongodb
      - ME_CONFIG_MONGODB_PORT=27017
volumes:
  mongo-data:
```

``` 
version: '3.8'
```
> Geeft aan welke versie van de Docker Compose syntax gebruikt wordt. Versie 3.8 is een stabiele, veelgebruikte versie.

```
services:
```
> Hier beginnen de definities van alle containers die opgestart worden.

```
mongodb:
```
> De naam van de eerste service. Docker Compose gebruikt deze naam ook als hostnaam op het interne netwerk.

```
image: mongo:latest
```
> Gebruikt de officiële MongoDB image van Docker Hub, altijd de nieuwste versie (latest).

```
container_name: mongodb
```
> Geeft de container een vaste naam in plaats van een automatisch gegenereerde naam.

```
restart: unless-stopped
```
> De container herstart automatisch bij een crash of na reboot van het systeem — tenzij je hem zelf manueel stopt.

```
ports:
  - "27017:27017"
```
> Mapt poort 27017 van de container naar poort 27017 op je computer. Zo kan je van buitenaf verbinden met MongoDB (bv. via mongosh of een applicatie).

```
volumes:
    - mongo-data:/data/db
```
> Koppelt het named volume mongo-data aan de map /data/db in de container. Daar slaat MongoDB alle data op. Zo blijft je data bewaard als de container herstart of verwijderd wordt.

```
mongo-express:
```
> De tweede service: de webgebaseerde beheerinterface voor MongoDB.

```
image: mongo-express:latest
```
> Gebruikt de officiële Mongo Express image van Docker Hub.

```
container_name: mongo-express
```
> Geeft deze container de vaste naam mongo-express.

```
restart: unless-stopped
```
> Zelfde als bij MongoDB: herstart automatisch tenzij manueel gestopt.

```
ports:
    - "8081:8081"
```
> Mapt poort 8081 van de container naar poort 8081 op je computer. Je bereikt Mongo Express via http://localhost:8081/.

```
environment:
      - ME_CONFIG_MONGODB_SERVER=mongodb
```
> Vertelt Mongo Express op welke server MongoDB draait. De waarde mongodb verwijst naar de naam van de eerste service — Docker Compose zorgt ervoor dat containers elkaar via servicenaam kunnen bereiken.

```
- ME_CONFIG_MONGODB_PORT=27017
```
> Vertelt Mongo Express op welke poort MongoDB luistert.

```
volumes:
  mongo-data:
```
> Declareert het named volume mongo-data. Docker beheert dit volume zelf en zorgt dat de data op de host bewaard blijft, los van de container.




