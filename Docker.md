# Docker Wiki

## Inleiding

Docker is een open-source platform ontworpen om software consistent te bouwen, te verzenden en uit te voeren. Door gebruik te maken van containers, maakt Docker het mogelijk om een applicatie en al zijn afhankelijkheden samen te verpakken in een enkel, eenvoudig te verzenden containerimage.

### Geschiedenis

Docker werd voor het eerst gelanceerd door Solomon Hykes in 2013 als onderdeel van dotCloud, een PaaS-bedrijf. Het project groeide snel en werd in 2014 omgedoopt tot Docker Inc. Het heeft sindsdien aanzienlijke bijdragen geleverd aan de manier waarop softwareontwikkeling en -implementatie plaatsvinden.

## Installatie

Docker kan op verschillende besturingssystemen worden geïnstalleerd. Hieronder vind je een grafisch stappenplan voor de installatie van Docker op Windows, macOS, en Linux.

### Windows

1. Download de Docker Desktop installer vanaf de officiële Docker website.
2. Voer het installatieprogramma uit en volg de instructies.
3. Na de installatie, start Docker Desktop.

### macOS

1. Download Docker Desktop voor Mac vanaf de officiële Docker website.
2. Open het gedownloade .dmg bestand en sleep Docker naar de Applicatiemap.
3. Start Docker vanuit de Applicatiemap.

### Linux (Ubuntu)

1. Update je bestaande pakketlijst:
    ```sh
    sudo apt-get update
    ```
2. Installeer de vereiste pakketten:
    ```sh
    sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
    ```
3. Voeg de Docker GPG-sleutel toe:
    ```sh
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    ```
4. Voeg de Docker repository toe:
    ```sh
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
    ```
5. Installeer Docker:
    ```sh
    sudo apt-get update
    sudo apt-get install docker-ce
    ```

## Basiscommando's

Hieronder volgt een overzicht van essentiële Docker-commando's, inclusief uitleg en voorbeelden.

### `docker run`

Dit commando draait een container gebaseerd op een Docker image.

### `docker run hello-world`

Dit commando downloadt de hello-world image (als deze nog niet lokaal aanwezig is) en draait een container die een welkomstbericht weergeeft.

### `docker ps`

Toont een lijst van draaiende containers.

### `docker stop <container id>`

Stopt een draaiende container.

### `docker rm <container id>

verwijderd een gestopte container.

### `docker rmi <image id>`

verwijderd een docker image.

## Dockerfile

![voorbeeld foto](https://github.com/dkyan33/IT-Landscape/blob/main/dockerFile.png)

### uitleg dockerfile 

- FROM: Specificeert de basisimage.
- LABEL: Maakt metagegevens aan de image toe.
- RUN: Voert commando's uit in de container tijdens het bouwen.
- WORKDIR: Stelt de werkdirectory in.
- COPY: Kopieert bestanden naar de container.
- CMD: Specificeert het commando dat uitgevoerd wordt wanneer de container draait.


