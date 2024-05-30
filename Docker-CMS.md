# Lokale WordPress-website opzetten met Docker

Hier zal ik stap voor stap uitleggen hoe een lokale WordPress-website opzetten met behulp van Docker.

## Vereisten

- Docker Desktop
- Basiskennis van Docker



## Stap 1: Docker-netwerk maken

Open een terminal of PowerShell-venster en voer het volgende commando uit om een Docker-netwerk te maken:

```bash
docker network create wordpress-net
```

## Stap 2: WordPress-container maken

Maak een WordPress-container met het volgende commando:

```bash
docker run -d --name wordpress-container --network wordpress-net -p 8080:80 -v wordpress:/var/www/html wordpress
```

## Stap 3: MySQL-container maken

Maak een MySQL-container voor de database met het volgende commando:

```bash
docker run -d --name mysql-container --network wordpress-net -e MYSQL_ROOT_PASSWORD=jouw_wachtwoord -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wordpress -e MYSQL_PASSWORD=jouw_wachtwoord mysql:5.7
```

Vervang `jou_wachtwoord` door een zelf gekozen wachtwoord.

## Stap 4: WordPress configureren

Ga naar http://localhost:8080 in je webbrowser en volg de instructies om WordPress te configureren. Gebruik de volgende databasegegevens:

- Databasegebruiker: wordpress
- Database wachtwoord: het wachtwoord dat je hebt ingesteld voor de MySQL-gebruiker "wordpress"
- Database host: mysql-container
- Database naam: wordpress

## Stap 5: Voltooi de installatie

Volg de instructies op het scherm om de installatie van WordPress te voltooien.

![installatie foto](https://ibb.co/HgpCmzj)
![installatie foto](https://ibb.co/TbFbRc9)
![installatie foto](https://ibb.co/SJ0sk3b)
![installatie foto](https://ibb.co/Z8h3VZF)


