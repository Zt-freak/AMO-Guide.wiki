# Je ontwikkelomgeving voor Symfony-ontwikkeling
<sub>*Door: [[Apodemus|author-Zt-freak]]*</sub>

Dit is een guide over het **opzetten van een ontwikkelomgeving voor Symfony**.

## De Tech stack
Hier is een lijst met software die je nodig hebt:

- Een IDE of editor
- PHP
- Composer
- Symfony CLI

Hiernaast is het ook handig en/of interessant om de volgende software te hebben:

- Database server
- PHP-server voor deployment
- Git
- Docker

### IDE / editor

Een *Integrated Development Environment* (IDE) of een andere editor is belangrijk voor het kunnen schrijven van code. Het is ook vaak handig als er een terminal of console in de editor geïntegreerd zit. Voor deze guide wordt **Visual Studio Code** gebruikt, maar gebruik zelf de editor waar jij een voorkeur voor hebt.

Hier is een lijstje met editors en IDE's:

* [Visual Studio Code](https://code.visualstudio.com/)
* [PhpStorm](https://www.jetbrains.com/phpstorm/)
* [Atom](https://atom.io/)
* [Sublime Text](https://www.sublimetext.com/)

### PHP

*PHP: Hypertext Preprocessor* (PHP) is een general-purpose programmeer- en scriptingtaal. Het is de taal waarmee het Symfony-framework gebouwd is, het is daarom ook noodzakelijk dat we PHP geïnstalleerd hebben, zodat we PHP scripts kunnen uitvoeren.

Pakketten als XAMPP bundelen zelf al PHP samen met een PHP-server, dat maakt het opzetten vrij simpel.

* [XAMPP](https://www.apachefriends.org/) met PHP samengebundeld
* [PHP](https://www.php.net/downloads.php) los downloaden

### Composer
*Composer* is een dependency manager voor PHP. Dit is handig voor het installeren van frameworks en libraries.

* [Composer](https://getcomposer.org/)

### Symfony CLI

Symfony heeft een eigen *command-line interface* (CLI), met deze CLI kan je development builds van Symfony op een lokale PHP-server runnen.

* [Symfony CLI](https://symfony.com/download)

#### Installatie

Afhankelijk van de besturingssysteem en CPU kan je een versie voor jouw setup downloaden. We gebruiken Windows voor deze guide, maar als je bijvoorbeeld Linux gebruikt helpen we je ook even op weg.

##### Windows

Installeren kan heel makkelijk als je een software manager hebt.

> **Scoop**
> ```shellsession
> scoop install symfony-cli
> ```

> **Chocolatey**
> ```shellsession
> choco install symfony-cli
> ```

Als je geen software manager hebt kan je vanaf GitHub binaries downloaden.

* [amd64](https://github.com/symfony-cli/symfony-cli/releases/download/v5.4.13/symfony-cli_windows_amd64.zip)
* [386](https://github.com/symfony-cli/symfony-cli/releases/download/v5.4.13/symfony-cli_windows_386.zip)

Je zul als je het op deze manier doet wel je Environment variables in Windows moeten aanpassen om Symfony CLI overal te kunnen gebruiken.

##### Linux

> **APT**
> ```shellsession
> curl -1sLf 'https://dl.cloudsmith.io/public/symfony/stable/setup.deb.sh' | sudo -E bash
> sudo apt install symfony-cli
> ```

> **YUM**
> ```shellsession
> curl -1sLf 'https://dl.cloudsmith.io/public/symfony/stable/setup.rpm.sh' | sudo -E bash
> sudo dnf install symfony-cli
> ```

> **APK**
> ```shellsession
> sudo apk add --no-cache bash
> curl -1sLf 'https://dl.cloudsmith.io/public/symfony/stable/setup.alpine.sh' | sudo -E bash
> sudo apk add symfony-cli
> ```

### Database server

We hebben een Databaseserver nodig als we data willen opslaan in een SQL- of NoSQL-database. **XAMPP komt met MariaDB** gebundeld. MariaDB en MySQL zijn op dezelfde code gebouwd, MariaDB is een fork van MySQL. Verder heb je nog PostgreSQL, Transact-SQL (Microsoft SQL Server) en PL/SQL (Oracle). Voor deze guide gebruiken we XAMPP's MariaDB-installatie.

* [XAMPP](https://www.apachefriends.org/) komt met MariaDB samengebundeld
* [SQL Server Express LocalDB](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb)

### Git

Git is een *source-control manager* (scm), dit is handig als meerdere mensen aan dezelfde codebase werken en je niet wilt dat hun wijzigingen elkaar in de weg gaan zitten, het is ook als je alleen aan een project werkt handig, om de wijzigingen op een nondestructieve wijze op te slaan.

* [Git](https://git-scm.com/)

Er zijn ook clouddiensten om je Git repositories online te zetten. GitHub, GitLab, BitBucket en Azure DevOps zijn hier enkele van. Je kan ook je eigen Git server maken.

## Verder

Als je dit heb gedaan kan je verder met:

* [[Een Symfony-project maken|Symfony-project-creation]]