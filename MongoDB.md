# MongoDB

## Inleiding

MongoDB is een NoSQL-database die bekend staat om zijn schaalbaarheid en flexibiliteit. In tegenstelling tot traditionele relationele databases, slaat MongoDB gegevens op in JSON-achtige documenten met dynamische schema's. Dit betekent dat de structuur van de gegevens flexibel is en gemakkelijk kan worden aangepast zonder de bestaande gegevens te verstoren.

### Waarvoor wordt het gebruikt?

MongoDB wordt vaak gebruikt voor toepassingen die grote hoeveelheden gegevens verwerken en waarvoor een flexibele datastructuur nodig is. Het is populair in situaties waar snel lees- en schrijfbewerkingen nodig zijn, zoals in webapplicaties, real-time analyses, content management systemen en big data-oplossingen.

### Hoe werkt het?

MongoDB slaat gegevens op in zogenaamde "collections" van documenten. Deze documenten zijn vergelijkbaar met rijen in een relationele database, maar ze zijn flexibeler omdat ze een variërend aantal velden kunnen bevatten. Binnen een document kunnen gegevens worden opgeslagen als sleutel-waardeparen, arrays of zelfs andere documenten.

## Installatie

### Stap 1: Docker Installeren

Voordat je MongoDB kunt gebruiken via Docker, moet Docker op je systeem zijn geïnstalleerd. Docker is een platform waarmee je toepassingen kunt bouwen, delen en uitvoeren in containers. Je kunt Docker downloaden en installeren vanaf de officiële [Docker website](https://www.docker.com/).

### Stap 2: MongoDB Container Opstarten

Om een MongoDB-container op te starten met Docker, moet je eerst de MongoDB Docker-afbeelding ophalen en vervolgens een container starten op basis van deze afbeelding.

1. **Trek de MongoDB Docker-afbeelding**:
    ```bash
    docker pull mongo
    ```

2. **Start een MongoDB-container**:
    ```bash
    docker run --name mongodb -d -p 27017:27017 -v ~/mongo-data:/data/db mongo
    ```
    - `--name mongodb`: Geeft de container de naam "mongodb".
    - `-d`: Start de container in de achtergrond.
    - `-p 27017:27017`: Koppelt de poort 27017 van de container aan de poort 27017 van de host, waar MongoDB standaard naar luistert.
    - `-v ~/mongo-data:/data/db`: Maakt een Docker-volume genaamd "mongo-data" aan en koppelt deze aan de `/data/db` directory binnen de container. Dit zorgt ervoor dat de gegevens persistent worden opgeslagen, zelfs als de container wordt verwijderd.

### Voorbeeldcommando's

- **Container status controleren**:
    ```bash
    docker ps
    ```

- **MongoDB-shell openen**:
    ```bash
    docker exec -it mongodb mongo
    ```

## Beheren

### Docker Volumes

Docker volumes zijn handig voor het bewaren van gegevens buiten de container zelf, zodat je gegevens behouden blijven, zelfs als de container wordt verwijderd.

- **Volume inspecteren**:
    ```bash
    docker volume inspect mongo-data
    ```

### MongoDB Configureren

MongoDB kan worden geconfigureerd via een `mongod.conf` configuratiebestand of via omgevingsvariabelen.

- **Voorbeeld van een configuratiebestand**:
    ```yaml
    storage:
      dbPath: /var/lib/mongo
      journal:
        enabled: true
    systemLog:
      destination: file
      logAppend: true
      path: /var/log/mongodb/mongod.log
    net:
      port: 27017
      bindIp: 0.0.0.0
    ```

- **MongoDB-container starten met aangepast configuratiebestand**:
    ```bash
    docker run --name mongodb -d -p 27017:27017 -v ~/mongo-data:/data/db -v ~/mongod.conf:/etc/mongod.conf mongo --config /etc/mongod.conf
    ```

## Backups maken

Het maken van backups is cruciaal voor het veiligstellen van je gegevens.

- **Backup maken**:
    ```bash
    docker exec mongodb mongodump --out /backup/mongo-backup
    ```

- **Backup naar de host kopiëren**:
    ```bash
    docker cp mongodb:/backup/mongo-backup ~/mongo-backup
    ```

- **Backup herstellen**:
    ```bash
    docker exec mongodb mongorestore /backup/mongo-backup
    ```

## Conclusie

MongoDB is een krachtige en flexibele database die eenvoudig te installeren en te beheren is, vooral met behulp van Docker. Door de juiste configuratie en regelmatige backups kun je ervoor zorgen dat je gegevens veilig en toegankelijk blijven.

## MongoDb Compass foto's
![stap foto](https://github.com/dkyan33/IT-Landscape/blob/main/mdb-compass1.png)
![stap foto](https://github.com/dkyan33/IT-Landscape/blob/main/mdb-compass2.png)
![stap foto](https://github.com/dkyan33/IT-Landscape/blob/main/mdb-compass3.png)
![stap foto](https://github.com/dkyan33/IT-Landscape/blob/main/mongodb-compass4.png)
