### Database installeren
1. Download [MariaDB ](https://mariadb.org/download/?m=tripleit&t=mariadb&p=mariadb&r=11.6.2&os=windows&cpu=x86_64&pkg=msi&mirror=bouwhuis)
1. Download [DBeaver](https://dbeaver.io/download/)
1. Volg de installatie instructies
* In DBeaver, klik op 'create new connection' 

![afbeelding](https://github.com/user-attachments/assets/bb2d0fee-ca80-4a84-9e60-50df48d9b887)
* Kies optie voor MariaDB 

![afbeelding](https://github.com/user-attachments/assets/de38a679-9c38-4dd3-a6d7-940ad6d0b86c)
* Vul bij installatie de opgegeven gebruikersnaam en wachtwoord in 

![afbeelding](https://github.com/user-attachments/assets/43c358e2-c6ed-4f98-b25e-6b35d0a14f81)

### Dump gebruiken
In de backend zit er een dump in climatechecker/res: __dump-ontdekstation013-202506121529.sql__. Deze heb je nodig om in DBeaver de database te restoren. 1. Je klikt met rechtermuisknop op de ontdekstation013 database en hovert vervolgens over tools. 
1. Daar druk je op restore database. 
1. Bij input selecteer je de juiste dump en druk je op start.
1. Hiermee heb je de juiste inhoud voor de database. Wat je kan checken door zelf de data te bekijken.