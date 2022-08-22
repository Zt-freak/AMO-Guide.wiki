# Een database aanmaken en updaten met tabellen
<sub>*Door: [[Apodemus|author-Zt-freak]]*</sub>

We hebben in de vorige stap twee entities aangemaakt en ze met elkaar verbonden met een relatie. In deze stap gaan we de database aanmaken en tabellen genereren vanuit onze entities.

Check eerst of je lokale MySQL-server runt, daarna gaan we het volgende command uitvoeren:

> **Terminal**
> ```shellsession
> php bin/console doctrine:database:create
> ```

Wanneer de database aangemaakt is, kunnen we de tabellen toevoegen:

> **Terminal**
> ```shellsession
> php bin/console doctrine:schema:update
> ```
> Soms wilt doctrine lastig doen bij het updaten van een database. We kunnen meestal Doctrine wel forceren om de updates uit te voeren met
> ```shellsession
> php bin/console doctrine:schema:update --force
> ```

Controleer in een databaseviewer of de tabellen correct aangemaakt zijn. Bijvoorbeeld MySQL Workbench of PHPMyAdmin.

## Migrations

Een **Migration** definieert de stappen die ondernomen zijn om de Database op te vullen met tabellen en hoe de relaties gelegd zijn. Dit is handig bijvoorbeeld als er op meerdere plekken databases aangemaakt worden, of wanneer de database breekt, dan kan je via migrations stappen terug nemen.

Het is wel aan te raden om bij elke wijziging een migration te maken.

> **Terminal**
> ```shellsession
> php bin/console make:migration
> ```

Een migration uitvoeren doen we zo:

> **Terminal**
> ```shellsession
> php bin/console doctrine:migrations:migrate
> ```

## Volgende stappen

* [[Je database benaderen vanuit je code|Symfony-repository]]