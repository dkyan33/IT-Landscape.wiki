# Basisch docker

## Beschrijving Docker
Docker is een open-source containerization platform dat developers toestaat om applicaties te builden, packagen en deployen als een lichte container.

## Voordelen van Docker
Docker helpt bij snelle ontwikkeling, makkelijke "scalability" van applicaties.

## Dockerfile
een Dockerfile is een script dat de instructies bevat voor het bouwen van een Docker image.

# Docker commando's
### Een image bouwen van een dockerfile
`docker build -t naam`
-t staat hier als Tag voro aan te geven dat je een naam gaat geven aan je image
### Een app container starten
`docker run -dp 127.0.0.1:3000:3000 getting-started`
-dp staat voor detatch en voor publish
### een lijst van je containers in de terminal
`docker ps`
dit geeft een lijst weer van je containers met allerlei info

 