# inleiding MongoDB

MongoDB is een NoSQL database die document georiënteerd is. In plaats van data op te slaan in tabellen zoals bij relationele databases, slaat MongoDB data op in JSON-achtige documenten(BSON), wat zorgt voor meer flexibiliteit in het schema. Hierdoor kun je gemakkelijk verschillende soorten en structuren van data opslaan zonder vooraf een vast schema te moeten definiëren.

## Praktische toepassingen van MongoDB

Content Management Systemen (CMS)
Door de flexibele data-opslag kun je allerlei verschillende soorten content (artikelen, pagina’s, multimedia) makkelijk beheren zonder vast schema.

1. Realtime analytics en dashboards

> MongoDB kan snel grote hoeveelheden data verwerken, wat ideaal is voor realtime data-analyse, monitoring en visualisatie.

2. Internet of Things (IoT)

> IoT-apparaten genereren grote volumes ongestructureerde data die flexibel opgeslagen moeten worden, bijvoorbeeld sensordata met wisselende parameters.

3. Mobile apps

> Apps met wisselende gebruikersdata, berichten, notificaties en gebruikersprofielen profiteren van MongoDB’s schema-vrije structuur.

4. Social media platforms

> Posts, reacties, likes en gebruikersprofielen variëren enorm in structuur en volume. MongoDB kan dit efficiënt opslaan en snel doorzoeken.

5. Gaming

> Speldata zoals spelersprofielen, scores, en dynamische spelomgevingen veranderen voortdurend en passen goed bij een NoSQL aanpak.

# Instalatie

1. Maak een docker-compose.yml file aan met de volgende code
---------------------------------------------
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


2. Open de command prompt
----------------------------
ga vervolgens naar de map waar de docker-compose file zit.
Bij mij was dit het volgende command.


cd C:\Users\User\Desktop\UCLL\IT Landscape\Mongo-DB

hierna gebruik je de volgende command.


docker-compose up -d
![image](https://github.com/user-attachments/assets/039b6bff-3c51-4c4e-ace6-cf7e371f81b1)

## Voorbeeld commandos

1. docker inspect mongodb == Geeft uitgebreide informatie (in JSON) over de container mongodb, zoals netwerk, volumes en configuratie.
----------------------------
![image](https://github.com/user-attachments/assets/2dec64b0-3343-4981-ae00-ef1cbdc3a654)


2. docker start mongodb == Start een bestaande MongoDB-container


3. docker stop mongodb == Stopt de MongoDB-container


4. docker restart mongodb == Stopt en start de container opnieuw.


5. docker rm mongodb == Verwijdert de container volledig.

# Beheer

## Basis acties

### Back-ups

1. docker exec mongodb mongodump --out /data/backup == Dit slaat de dump op in de container in /data/backup.
> Daarna kun je die map kopiëren naar je host => docker cp mongodb:/data/backup ./backup


2. back up terug zetten
> Zet de back-up terug in de container:
> > docker cp ./backup mongodb:/data/restore


> Voer het restore-commando uit:
> > docker exec mongodb mongorestore /data/restore

### Schaalbaarheid

Zet meerdere MongoDB-containers op met dezelfde replicasetnaam:

> --replSet rs0 in je Docker Compose bestand

Initialiseer de replica set vanuit één van de containers:

> docker exec -it mongo1 mongosh
> rs.initiate({ _id: "rs0", members: [ { _id: 0, host: "mongo1:27017" }, { _id: 1, host: "mongo2:27017" }, { _id: 2, host: "mongo3:27017" } ] })

Voor sharding zet je een configserver, meerdere shards en een mongos-router op:

dit gebeurt meestal via een uitgebreider Docker Compose bestand

Schakel sharding in en wijs een shard key toe:

> sh.enableSharding("databaseNaam")
> sh.shardCollection("databaseNaam.collectieNaam", { sleutelveld: 1 })


### Persistente opslag

Definieer een volume in je Docker Compose-bestand:
> volumes:  
  > > mongodb_data:  

> Koppel het volume aan de MongoDB-container:
> > services:  
  mongodb:  
    image: mongo  
    volumes:  
          - mongodb_data:/data/db  





