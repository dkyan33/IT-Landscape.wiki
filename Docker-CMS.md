# Lokale WordPress-website opzetten met Docker

Hier zal ik stap voor stap uitleggen hoe een lokale WordPress-website opzetten met behulp van Docker.

## Welke CMS hebben we gekozen?

### WordPress

**Voordelen:**
- **Gebruiksvriendelijkheid:** WordPress biedt een intuïtieve interface die gemakkelijk te leren en te gebruiken is.
- **Flexibiliteit:** WordPress is zeer aanpasbaar met duizenden plugins en thema's.
- **Community Support:** Er is een grote community die ondersteuning en uitgebreide documentatie biedt.
- **Schaalbaarheid:** Geschikt voor zowel kleine als grote websites.

**Nadelen:**
- **Prestaties:** Kan traag worden als er veel plugins en thema's worden geïnstalleerd.
- **Complexiteit:** Voor geavanceerde aanpassingen kan enige technische kennis vereist zijn.
- **Beveiliging:** Omdat het populair is, is het een vaak doelwit voor aanvallen en vereist het regelmatige updates en beveiligingsmaatregelen.

**Waarom hebben we voor WordPress gekozen?**
We hebben gekozen voor WordPress vanwege de balans tussen gebruiksgemak en flexibiliteit, evenals de brede ondersteuning en documentatie die beschikbaar is. Dit maakt het een uitstekende keuze voor zowel beginners als ervaren gebruikers.

![comparison matrix](https://www.prometsource.com/system/files/2023-09/drupal_wordpress_comparison.jpg)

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

![installatie foto](https://github.com/dkyan33/IT-Landscape/blob/main/wp-main-setup.png)
![installatie foto](https://github.com/dkyan33/IT-Landscape/blob/main/wp-language-select.png)
![installatie foto](https://github.com/dkyan33/IT-Landscape/blob/main/wp-login.png)
![installatie foto](https://github.com/dkyan33/IT-Landscape/blob/main/wp-dashboard.png)

## CV
Verder heb ik nog de elementor plugin geïnstalleerd voor de cv pagina, dit maakt complexere pagina's bouwen in wordpress net iets makkelijker. Het heeft een gratis versie maar voor alle functies betaal je wel een subscription fee.
Dit is mijn uiteindelijke cv pagina geworden.
![installatie foto](https://github.com/dkyan33/IT-Landscape/blob/main/cv-foto.png)

## andere opties
Persoonlijk ind ik het fijner om te werken met een headless CMS, deze zorgt enkel voor de backend waardoor je voor de frontend een framework naar keuze kunt gebruiken. Deze werkt doormiddel van API calls te sturen en ontvangen om zo content zoals tekst en foto's etc door te geven naar je website om deze content te kunnen tonen.