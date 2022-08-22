# Een database aanmaken en updaten met tabellen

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